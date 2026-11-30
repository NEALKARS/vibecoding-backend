# 智能体后端工具框架（Agent Tool Framework）

> 状态：草案（待审核）
> 定位：定义智能体可调用的后端工具、参数与返回契约，以及工具到 SQL、页面接入的映射。
> 前提：H5 页面的生成、预览、发布、回滚由现有页面流水线负责；本工具层只负责应用、模型、权限、数据、导出。
> 配套文档：《H5应用存储实现框架-PostgreSQL.md》

---

## 0. 结论摘要

1. 工具面共 **10 个**，分五类：应用、模型、权限、数据、导出。
2. **不包含页面工具**（`page_save` / `page_read` / `page_publish` / `page_rollback`），页面能力由现有流水线提供。
3. 所有工具都是**业务动作**，不暴露 SQL、DDL、建表、建索引、密钥。
4. 参数中**没有 `owner_id` / `user_id`**，身份由平台从会话注入。
5. 页面与后端的衔接点只有三个：`app_id`、模型定义、运行时 SDK（`window.AppData`）。
6. 数据工具最终落到统一表 `app_records`，用参数化 SQL 操作 `data jsonb`。

---

## 1. 职责边界

| 能力 | 负责方 | 说明 |
|---|---|---|
| H5 生成、预览、发布、回滚 | 现有页面流水线 | 不由本工具层处理 |
| 页面托管、域名、二维码 | 现有页面流水线 | 本工具层不感知 |
| 应用注册 | 本工具层 | `apps` |
| 模型定义 | 本工具层 | `app_models` |
| 权限模板 | 本工具层 | RLS / 策略 |
| 数据读写、导出 | 本工具层 | `app_records` |
| 文件存储 | 暂不纳入 | 有需求时再增加 `app_files` 与工具 |
| 表结构、索引、分区 | 平台内部 | 模型不可见、不可调 |

### 1.1 页面与后端的衔接

页面流水线消费三样东西：

1. `app_id`：由 `app_create` 返回，发布时注入页面；
2. 模型定义：通过 `model_get` 获取，用于渲染表单和列表；
3. 运行时 SDK：页面通过 `window.AppData` 访问数据，不出现密钥与表名。

---

## 2. 工具总览

### 2.1 应用

| 工具 | 用途 | 何时调用 | 写数据 |
|---|---|---|---|
| `app_create` | 创建应用 | 用户第一次要做某个页面 | 是 |
| `app_get` | 查应用详情 | 需要确认状态、模型、配额 | 否 |
| `app_list` | 列我的应用 | 用户问“我做过哪些” | 否 |
| `app_update` | 改名 / 归档 / 恢复 / 删除 | 用户要整理或删除应用 | 是 |

### 2.2 模型

| 工具 | 用途 | 何时调用 | 写数据 |
|---|---|---|---|
| `model_get` | 查字段定义 | 页面渲染、修改前读取 | 否 |
| `model_apply` | 批量增改字段 | 用户要加 / 改 / 删字段 | 是 |

### 2.3 权限

| 工具 | 用途 | 何时调用 | 写数据 |
|---|---|---|---|
| `permission_set` | 设置读写权限模板 | 用户说“只有我能看”“别人能提交” | 是 |

### 2.4 数据

| 工具 | 用途 | 何时调用 | 写数据 |
|---|---|---|---|
| `data_query` | 查记录 / 统计 | 用户问“多少人报名”“按楼栋看看” | 否 |
| `data_mutate` | 改 / 删单条记录 | 用户说“改一下张三的电话”“删掉这条” | 是 |
| `export_create` | 导出 Excel / CSV | 用户要下载名单 | 否 |

---

## 3. 统一约定

### 3.1 返回信封

成功：

```json
{
  "ok": true,
  "data": { "app_id": "app_7f3a", "revision": 2 },
  "meta": { "request_id": "req_9c1", "elapsed_ms": 84 }
}
```

失败：

```json
{
  "ok": false,
  "error": {
    "code": "VALIDATION_FAILED",
    "message": "字段 emergency_phone 的类型不在允许范围内",
    "hint": "可用类型：text / phone / number / date / select / bool",
    "fields": [{ "path": "ops[3].field.type", "reason": "unsupported_type" }],
    "retryable": false
  }
}
```

### 3.2 错误码

| 错误码 | 含义 | 模型应如何处理 |
|---|---|---|
| `APP_NOT_FOUND` | 应用不存在或无权限 | 不要重试，向用户确认 |
| `FORBIDDEN` | 当前用户无权操作 | 不要重试 |
| `VALIDATION_FAILED` | 参数不合法 | 按 `fields` 修正后重试 |
| `CONFLICT` | 版本冲突 | 先重读再重试 |
| `QUOTA_EXCEEDED` | 超出配额 | 缩小范围或提示升级 |
| `RATE_LIMITED` | 触发限流 | 稍后重试 |
| `UNSUPPORTED_TYPE` | 字段类型不支持 | 换成白名单类型 |
| `INTERNAL` | 服务内部错误 | 可重试一次 |

### 3.3 版本与并发

- `revision`：应用配置版本，`model_apply` 与 `permission_set` 都会递增；
- 写工具带 `expected_revision`，不匹配返回 `409 CONFLICT`；
- 模型自身另有 `version`，记录字段变更历史。

### 3.4 幂等

`app_create` 接受 `request_id`（一次对话轮次一个），重复调用返回同一结果。

### 3.5 身份

- 参数中**没有** `owner_id`、`user_id`；
- 平台从会话注入，模型传了也忽略；
- 数据工具只能操作当前用户拥有或有权访问的应用。

### 3.6 输出预算

- `data_query` 默认 20 行，上限 100 行；
- 单字段值截断到 500 字符；
- 不返回内部表名、SQL、密钥、其他应用数据。

---

## 4. 工具详细规格

### 4.1 `app_create`

参数：

```json
{
  "name": "周末水果团购",
  "description": "小区团购报名，收集姓名/电话/楼栋/套餐",
  "template": "form_collect",
  "request_id": "turn_20261130_01"
}
```

`template` 枚举：`form_collect` | `list_board` | `rsvp` | `survey` | `blank`。只用于预置模型（如 `signup`），不生成页面。

返回：

```json
{
  "ok": true,
  "data": {
    "app_id": "app_7f3a",
    "status": "draft",
    "revision": 1,
    "default_model": "signup",
    "limits": { "max_models": 10, "max_fields_per_model": 30, "max_records": 100000 }
  }
}
```

### 4.2 `app_get`

参数：

```json
{ "app_id": "app_7f3a", "include": ["models", "permissions", "quota", "last_error"] }
```

返回：

```json
{
  "ok": true,
  "data": {
    "app_id": "app_7f3a",
    "name": "周末水果团购",
    "status": "active",
    "revision": 3,
    "models": [{ "model": "signup", "version": 2, "field_count": 5 }],
    "permissions": [{ "model": "signup", "template": "public_submit" }],
    "quota": { "records_used": 37, "records_limit": 100000, "storage_used_bytes": 0 },
    "last_error": null
  }
}
```

### 4.3 `app_list`

参数：

```json
{ "status": "active", "limit": 20, "cursor": null }
```

返回：

```json
{
  "ok": true,
  "data": {
    "items": [
      { "app_id": "app_7f3a", "name": "周末水果团购", "status": "active", "updated_at": "2026-11-30T10:00:00Z" }
    ],
    "next_cursor": null
  }
}
```

### 4.4 `app_update`

参数：

```json
{ "app_id": "app_7f3a", "action": "rename", "name": "周末水果团购（11月）" }
```

`action` 枚举：`rename` | `archive` | `restore` | `delete`。`delete` 必须带 `confirm: true`，执行软删除并进入保留期。

返回：

```json
{ "ok": true, "data": { "app_id": "app_7f3a", "status": "active", "revision": 4 } }
```

### 4.5 `model_get`

参数：

```json
{ "app_id": "app_7f3a", "models": ["signup"] }
```

返回：

```json
{
  "ok": true,
  "data": {
    "models": [
      {
        "model": "signup",
        "label": "报名",
        "version": 2,
        "fields": [
          { "key": "name", "type": "text", "label": "姓名", "required": true, "filterable": false },
          { "key": "phone", "type": "phone", "label": "电话", "required": true, "filterable": false },
          { "key": "building", "type": "text", "label": "楼栋", "required": false, "filterable": true },
          { "key": "plan", "type": "select", "label": "套餐", "required": true, "filterable": true, "options": ["A", "B", "C"] }
        ]
      }
    ]
  }
}
```

### 4.6 `model_apply`

参数：

```json
{
  "app_id": "app_7f3a",
  "expected_revision": 2,
  "dry_run": false,
  "ops": [
    { "op": "upsert_model", "model": "signup", "label": "报名" },
    { "op": "add_field", "model": "signup",
      "field": { "key": "name", "type": "text", "label": "姓名", "required": true } },
    { "op": "add_field", "model": "signup",
      "field": { "key": "plan", "type": "select", "label": "套餐",
                 "options": ["A", "B", "C"], "filterable": true } },
    { "op": "update_field", "model": "signup", "key": "phone", "patch": { "required": false } },
    { "op": "remove_field", "model": "signup", "key": "note" }
  ]
}
```

`op` 枚举：`upsert_model` | `add_field` | `update_field` | `remove_field` | `reorder_fields`。

约束：

- `key` 只能小写字母 / 数字 / 下划线，不可冲突；
- `type` 只能取白名单：`text / phone / number / date / select / file / bool`；
- 不允许改类型，只能新增字段再迁移；
- `remove_field` 为软删除，历史数据保留；
- `filterable = true` 才进入索引候选；
- 字段数与模型数受配额限制。

返回：

```json
{
  "ok": true,
  "data": {
    "app_id": "app_7f3a",
    "revision": 3,
    "applied": 5,
    "models": [{ "model": "signup", "version": 3, "field_count": 5 }],
    "warnings": ["remove_field 为软删除，历史数据保留"]
  }
}
```

`dry_run: true` 只校验不落库，返回同样的错误或“可执行”提示。

### 4.7 `permission_set`

参数：

```json
{
  "app_id": "app_7f3a",
  "model": "signup",
  "template": "public_submit"
}
```

模板：

| 模板 | 读 | 写 |
|---|---|---|
| `owner_only` | 仅所有者 | 仅所有者 |
| `public_submit` | 仅所有者 | 访客可提交 |
| `public_read` | 所有人 | 仅所有者 |
| `members` | 成员按角色 | 成员按角色 |

返回：

```json
{
  "ok": true,
  "data": {
    "app_id": "app_7f3a",
    "model": "signup",
    "template": "public_submit",
    "summary": "访客可以提交报名，只有你能查看和修改名单",
    "revision": 4
  }
}
```

`summary` 是给用户确认的人话描述，模型应原样转述。

### 4.8 `data_query`

参数：

```json
{
  "app_id": "app_7f3a",
  "model": "signup",
  "filters": [{ "field": "building", "op": "eq", "value": "3号楼" }],
  "order": [{ "field": "created_at", "dir": "desc" }],
  "limit": 20,
  "cursor": null,
  "aggregate": { "group_by": ["plan"], "metrics": [{ "fn": "count", "as": "cnt" }] }
}
```

`op` 枚举：`eq` | `ne` | `gt` | `gte` | `lt` | `lte` | `in` | `contains` | `prefix`。

约束：

- 过滤字段必须 `filterable`；
- 最多 5 个过滤条件、3 个排序键；
- 聚合最多 2 个分组字段；
- 敏感字段默认不返回，除非显式在 `select` 中指定。

返回：

```json
{
  "ok": true,
  "data": {
    "rows": [
      { "id": "r_1", "created_at": "2026-11-30T10:00:00Z", "name": "张三", "building": "3号楼", "plan": "A" }
    ],
    "total": 37,
    "next_cursor": "c_2",
    "aggregates": [{ "plan": "A", "cnt": 20 }, { "plan": "B", "cnt": 17 }]
  }
}
```

### 4.9 `data_mutate`

参数：

```json
{
  "app_id": "app_7f3a",
  "model": "signup",
  "id": "r_1",
  "action": "update",
  "patch": { "plan": "B" }
}
```

`action` 枚举：`update` | `delete`。`delete` 必须带 `confirm: true`。单次只允许一条记录。

返回：

```json
{ "ok": true, "data": { "id": "r_1", "action": "update", "record": { "id": "r_1", "plan": "B" } } }
```

### 4.10 `export_create`

参数：

```json
{
  "app_id": "app_7f3a",
  "model": "signup",
  "filters": [{ "field": "building", "op": "eq", "value": "3号楼" }],
  "format": "xlsx",
  "columns": ["name", "phone", "building", "plan"]
}
```

约束：仅所有者可调用；单次最多 5000 行；超过返回 `QUOTA_EXCEEDED` 并提示缩小范围；`columns` 必须在模型字段白名单内。

返回：

```json
{
  "ok": true,
  "data": {
    "file_name": "报名-20261130.xlsx",
    "download_url": "https://.../export/exp_123.xlsx",
    "row_count": 37,
    "expires_at": "2026-12-01T10:00:00Z"
  }
}
```

---

## 5. 数据工具到 SQL 的映射

### 5.1 统一骨架

三个数据工具最终都落到 `app_records`：

```sql
select ...
from app_records
where app_id = $1        -- 平台注入，不由模型传
  and model = $2         -- 模型名，白名单校验
  and deleted_at is null
  and <业务过滤条件>
order by ...
limit ...;
```

`$1`、`$2` 是参数化占位符：值单独传给数据库，不拼进 SQL 字符串。

### 5.2 JSONB 查询方式

| 写法 | 含义 | 可用索引 |
|---|---|---|
| `data->>'building'` | 取出字段的文本值 | 表达式索引 |
| `(data->>'age')::int` | 取出后转数字 | 表达式索引（带转换） |
| `data @> '{"plan":"A"}'` | JSON 包含该键值 | GIN 索引 |
| `data ? 'note'` | 是否存在该键 | GIN（`jsonb_ops`） |

注意：`->>` 取出的是文本，数字/日期比较必须先转换：

```sql
-- 错误：字符串比较，"9" > "18"
data->>'age' > '18'

-- 正确
(data->>'age')::int > 18
```

### 5.3 `data_query` 生成示例

请求：

```json
{
  "model": "signup",
  "filters": [
    { "field": "building", "op": "eq", "value": "3号楼" },
    { "field": "plan", "op": "in", "value": ["A", "B"] }
  ],
  "order": [{ "field": "created_at", "dir": "desc" }],
  "limit": 20
}
```

SQL：

```sql
select id, created_at, data
from app_records
where app_id = $1
  and model = $2
  and deleted_at is null
  and data->>'building' = $3
  and data->>'plan' = any($4::text[])
order by created_at desc, id desc
limit $5;
```

操作符映射：

| `op` | SQL |
|---|---|
| `eq` | `data->>'f' = $n` |
| `ne` | `data->>'f' <> $n` |
| `gt` / `gte` | `(data->>'f')::numeric > $n`（按类型转换） |
| `lt` / `lte` | 同上 |
| `in` | `data->>'f' = any($n::text[])` |
| `contains` | `data->>'f' ilike '%' || $n || '%'` |
| `prefix` | `data->>'f' like $n || '%'` |

分页使用键集，避免大偏移：

```sql
and (created_at, id) < ($k1, $k2)
order by created_at desc, id desc
limit 20;
```

聚合示例：

```sql
select data->>'plan' as plan, count(*) as cnt
from app_records
where app_id = $1 and model = $2 and deleted_at is null
group by data->>'plan'
order by cnt desc;
```

### 5.4 `data_mutate` 生成示例

修改（JSON 浅合并）：

```sql
update app_records
set data = data || $4::jsonb,
    updated_at = now()
where app_id = $1
  and model = $2
  and id = $3
  and deleted_at is null
returning id, data, updated_at;
```

`||` 是浅合并：同名键覆盖，嵌套对象整体替换，不做递归合并。

删除（软删除）：

```sql
update app_records
set deleted_at = now(), updated_at = now()
where app_id = $1 and model = $2 and id = $3 and deleted_at is null
returning id;
```

物理删除由保留期清理任务执行，不开放给模型。

### 5.5 `export_create` 生成示例

CSV 使用 `COPY` 流式导出：

```sql
copy (
  select data->>'name'   as name,
         data->>'phone'  as phone,
         data->>'plan'   as plan,
         created_at
  from app_records
  where app_id = $1 and model = $2 and deleted_at is null
  order by created_at
) to stdout with (format csv, header true);
```

Excel 按列白名单逐行读取，再生成 `.xlsx`，限制 5000 行。

### 5.6 防注入规则

1. 字段名必须存在于 `app_models.fields`，且匹配 `^[a-z][a-z0-9_]{0,63}$`；
2. 字段名内联为 JSON 键时做单引号转义，禁止直接拼接用户输入；
3. 所有值走参数；
4. 操作符只从枚举取值；
5. `limit` 夹在 1–100；
6. 排序方向只允许 `asc / desc`；
7. 模型无法提交 SQL 片段。

### 5.7 索引选择

查询构建器先查索引注册表，再决定写法：

- 存在 `(data->>'building')` 表达式索引 → 使用 `data->>'building' = $n`；
- 存在 GIN `jsonb_path_ops` → 多个等值条件合并为 `data @> $n::jsonb`；
- 两者都没有 → 顺序扫描（L0 小数据量可接受），或由索引顾问补建。

两条路径不能混用：`@>` 不走表达式索引，`->>` 不走 GIN。

---

## 6. 页面接入契约

### 6.1 模板占位

页面流水线的模板固定包含 SDK 与 `app-id` 占位：

```html
<head>
  <meta charset="utf-8">
  <meta name="app-id" content="__APP_ID__">
  <script src="/sdk/app-data.v1.js"></script>
</head>
<body>
  <form id="signup-form">
    <input name="name" placeholder="姓名">
    <input name="phone" placeholder="电话">
    <select name="plan"><option>A</option><option>B</option></select>
    <button type="submit">提交</button>
  </form>

  <script>
    const appData = AppData.init(); // 从 meta 读取 appId

    document.getElementById('signup-form').addEventListener('submit', async (e) => {
      e.preventDefault();
      const f = e.target;
      await appData.create('signup', {
        name: f.name.value,
        phone: f.phone.value,
        plan: f.plan.value
      });
      location.href = '/thanks.html';
    });
  </script>
</body>
```

- `__APP_ID__` 由平台在发布或预览时替换；
- SDK 地址固定带版本号，避免新版本破坏旧页面；
- 页面中没有 `envId`、密钥、数据库表名。

### 6.2 分工

| 内容 | 谁写 |
|---|---|
| `script src`、`meta app-id`、`AppData.init()` | 页面流水线模板 |
| 表单结构、提交逻辑、展示逻辑 | Agent 生成 |
| `app_id` 替换 | 平台注入 |
| 密钥、数据库地址 | 永不进入页面 |

### 6.3 兜底注入

模板不可改时，平台可在返回 HTML 时反向代理注入：

```html
<script>window.__APP_CONTEXT__ = { appId: "app_7f3a" };</script>
<script src="/sdk/app-data.v1.js"></script>
```

该方式依赖 HTML 结构，建议只作过渡。

### 6.4 同源原则

页面与 API 同域时：

- 不需要在页面放 `publishable key`；
- 不需要配置安全域名与 CORS；
- 鉴权使用同站 Cookie 或平台签发的短期 token；
- 更换后端实现时页面代码不变。

CloudBase 放在同源代理之后，页面只与平台 API 通信。

### 6.5 完整时序

```
1. app_create            → app_id
2. model_apply           → 模型字段
3. model_get             → 页面流水线读取字段，渲染表单
4. 页面流水线生成 HTML   → 含 SDK 和 __APP_ID__ 占位
5. 平台发布/预览时替换   → app_7f3a
6. 浏览器加载 SDK        → 自动带会话身份
7. 用户提交              → appData.create → 平台 API → PostgreSQL
```

### 6.6 运行时 SDK 方法

```js
AppData.init()                       // 读取 appId
appData.list(model, options)         // 对应 data_query
appData.get(model, id)
appData.create(model, data)
appData.update(model, id, patch)     // 对应 data_mutate
appData.remove(model, id)
```

SDK 不提供 SQL、表名、跨应用访问；字段校验、权限、限流均在服务端执行。

---

## 7. 典型调用序列

1. `app_create`
2. `model_apply`（定义 `signup`）
3. `permission_set`（`public_submit`）
4. 现有页面流水线生成并发布页面
5. 用户问“多少人报名” → `data_query`（带 `aggregate`）
6. 用户说“加一个紧急联系人” → `model_apply` → 页面流水线同步表单
7. 用户说“删掉张三” → `data_mutate`（`confirm: true`）
8. 用户说“导出名单” → `export_create`

---

## 8. 明确不暴露的能力

| 不暴露 | 原因 |
|---|---|
| `sql_execute` / 任何 DDL | 模型不能碰表结构 |
| `create_table` / `create_index` | 索引由平台顾问生成 |
| `env_create` / `secret_get` | 环境与密钥不进模型上下文 |
| `permission_freeform` | 权限只允许模板 |
| `page_*` | 已由现有流水线负责 |

---

## 9. 待确认问题

1. 页面流水线与后端是否同域？决定 `AppData` 走同源代理还是 CloudBase 网关。
2. 是否需要 `public_read`（列表展示类页面公开可读）？
3. 导出上限 5000 行是否合适？
4. 是否需要多人协作（决定 `members` 模板与成员表）。
5. 模型变更后，选 A（Agent 显式调用页面工具重建）还是 B（`model.updated` 事件驱动自动同步）。

---

## 10. 与存储框架的对应关系

| 工具 | 读写对象 | 涉及表 | 对存储档位的影响 |
|---|---|---|---|
| `app_create` / `app_update` | 应用元数据 | `apps` | 无 |
| `model_get` / `model_apply` | 模型定义 | `app_models` | `filterable` 字段触发 L1 索引候选 |
| `permission_set` | 权限策略 | `apps` / `app_models` + RLS | 无 |
| `data_query` | 业务数据 | `app_records` | 慢查询触发 L1 / L2 |
| `data_mutate` | 业务数据 | `app_records` | 无 |
| `export_create` | 业务数据 | `app_records` | 大范围导出触发 L4 或限流 |
