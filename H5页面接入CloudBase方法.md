# H5 页面接入 CloudBase 数据层方法

> 状态：草案（待审核）
> 定位：描述 H5 页面如何连到 CloudBase PostgreSQL、如何把接入契约传递给智能体，以及上线前的检查项。
> 配套文档：
> - 《H5应用存储实现框架-PostgreSQL.md》
> - 《H5应用Agent工具框架.md》
> 前提：H5 页面托管在自有服务器；平台已有用户体系；数据层使用 CloudBase PostgreSQL。

---

## 0. 结论摘要

1. H5 接入有两条路：**页面直连 CloudBase**、**页面经平台代理**。本文以直连为主，代理作为对照。
2. 直连的核心链路：`JS SDK 初始化 → 换取用户 JWT → app.rdb() 或 RPC → 网关校验 JWT → PostgreSQL 执行 RLS`。
3. 页面里只允许出现 **Publishable Key**（可公开）；**API Key 永不进入前端**。
4. **Agent 不需要知道直连细节**，只需要知道 `AppData` 接口；接入逻辑由页面模板固化。
5. 把接入契约传给 Agent 要靠四层：**模板固化 → 系统提示红线 → Skill 示例 → 生成后校验**。
6. 复杂查询、聚合、导出用 **RPC（数据库函数）** 封装，不让生成代码直接拼 PostgREST 查询。

---

## 1. 术语表

| 术语 | 通俗解释 |
|---|---|
| JWT | 登录凭证，里面携带用户 ID（`sub`），请求时放在 `Authorization: Bearer` 中 |
| RLS | 行级安全，数据库层强制“每行只给有权限的人看” |
| PostgREST | 把数据库表自动映射成 REST 接口的组件，`app.rdb()` 底层使用它 |
| Publishable Key | 可公开的匿名访问钥匙，权限等同匿名用户，不是管理员密钥 |
| API Key | 环境管理员凭证，只能放服务端 |
| 安全域名 | 允许调用 CloudBase 的页面域名白名单，不配置会直接 CORS 失败 |
| RPC | 调用数据库函数，用于封装复杂查询与写入逻辑 |
| `auth.uid()` | CloudBase PG 在 RLS 中识别当前用户 ID 的函数 |

---

## 2. 页面直连方案

### 2.1 链路

```
浏览器（H5）
   │  1. 加载页面，读取 meta app-id
   │  2. 向平台服务器换 ticket（同源，带登录态）
   │  3. signInWithTicket → 获得 JWT
   ▼
@cloudbase/js-sdk
   │  4. app.rdb().from(...) 或 db.rpc(...)
   ▼
CloudBase 网关（<envId>.api.tcloudbasegateway.com）
   │  5. 校验 JWT / Publishable Key
   ▼
PostgreSQL
   │  6. 执行 RLS 策略，只返回有权访问的行
   ▼
返回 JSON
```

### 2.2 前置四件套

| 项 | 从哪来 | 放哪 |
|---|---|---|
| `envId` | 平台创建环境后获得 | 页面 SDK 初始化 |
| `Publishable Key` | 环境设置生成，每环境一个 | 页面 SDK 初始化（可公开） |
| 用户 JWT | 平台服务端 `createTicket(userId)` 签发 | 页面登录后由 SDK 持有 |
| 安全域名 | 页面域名加入环境的安全域名 | 环境配置 |

**安全域名**是最容易漏的一项：不配置时浏览器直接报 CORS，请求到不了数据库。域名需与协议、端口完全匹配，支持 `*.example.com` 这类通配写法。

### 2.3 环境侧配置步骤

1. 创建环境，数据库选择 **PostgreSQL**（类型创建后不可切换）；
2. 生成 Publishable Key，记录 `envId`；
3. 把页面域名加入**安全域名**；
4. 开启**自定义登录**，在平台服务端配置私钥用于 `createTicket`；
5. 如允许游客提交，开启**匿名登录**；
6. 建表并**开启 RLS**，编写策略（见 §2.5）；
7. 复杂查询按需创建 RPC 函数。

### 2.4 页面侧代码

初始化：

```js
import cloudbase from '@cloudbase/js-sdk'

const app = cloudbase.init({
  env: 'your-env-id',
  accessKey: 'your-publishable-key'   // 可公开，不是管理员密钥
})
```

用自有账号换 ticket：

```js
// 页面带着自己的登录态，向平台服务器要 ticket
const res = await fetch('/api/cb-ticket', { credentials: 'include' })
const { ticket } = await res.json()

// 登录 CloudBase，之后 auth.uid() 等于平台用户 ID
await app.auth().signInWithTicket(ticket)
```

平台服务端签发：

```js
// node-sdk，需配置自定义登录私钥
const ticket = app.auth().createTicket(`user_${userId}`)
```

公开访客二选一：

```js
await app.auth().signInAnonymously()   // 需在控制台开启匿名登录
// 或只用 Publishable Key，走 anon 角色
```

读数据：

```js
const db = app.rdb()

const { data, error } = await db
  .from('app_records')
  .select('id, data, created_at')
  .eq('app_id', 'app_7f3a')
  .eq('model', 'signup')
  .order('created_at', { ascending: false })
  .limit(20)
```

写数据：

```js
await db.from('app_records').insert({
  app_id: 'app_7f3a',
  model: 'signup',
  data: { name: '张三', phone: '138...', plan: 'A' }
})
// owner_id 由数据库默认值从 JWT 的 sub 自动填充
```

### 2.5 数据库侧配置

开启 RLS：

```sql
alter table app_records enable row level security;
```

给 `owner_id` 设默认值，避免前端伪造：

```sql
alter table app_records
  alter column owner_id set default auth.uid();
```

策略示例：

```sql
-- 应用所有者：可读自己应用的全部记录
create policy app_records_owner_read on app_records
for select to authenticated
using (
  exists (
    select 1 from apps a
    where a.id = app_records.app_id
      and a.owner_id = auth.uid()
  )
);

-- 访客提交：只允许写，不允许读
create policy app_records_public_insert on app_records
for insert to anon
with check (
  exists (
    select 1 from apps a
    where a.id = app_records.app_id
      and a.status = 'active'
      and (a.settings->>'public_submit')::boolean = true
  )
);
```

`a.settings` 是权限模板的落库位置之一；也可以单独建 `app_permissions` 表。模板与策略的对应关系：

| 模板 | SELECT | INSERT | UPDATE / DELETE |
|---|---|---|---|
| `owner_only` | 所有者 | 所有者 | 所有者 |
| `public_submit` | 所有者 | 访客 | 所有者 |
| `public_read` | 所有人 | 所有者 | 所有者 |
| `members` | 成员 | 成员 | 成员 |

### 2.6 JSON 字段查询与 RPC

PostgREST 支持把 JSON 取值表达式当列名：

```js
.eq('data->>building', '3号楼')
```

只适合简单等值。数字比较、聚合、多条件组合，用 RPC 封装：

```sql
create or replace function query_records(
  p_app_id uuid,
  p_model  text,
  p_filters jsonb,
  p_limit  int default 20
) returns jsonb
language plpgsql
security invoker
set search_path = public
as $$
begin
  -- 1. 校验字段是否在 app_models 中且 filterable
  -- 2. 用参数化动态 SQL 拼 where
  -- 3. limit 夹在 1..100
  -- 4. 返回 jsonb 数组
end;
$$;
```

RPC 的三条原则：

1. `security invoker`：保留 RLS 约束，不要用 `security definer` 绕过权限；
2. 函数内部做字段白名单与类型校验；
3. 动态 SQL 只允许“校验过的字段名 + 参数化值”，不接收原始 SQL 片段。

页面调用：

```js
const { data, error } = await db.rpc('query_records', {
  p_app_id: 'app_7f3a',
  p_model: 'signup',
  p_filters: [{ field: 'building', op: 'eq', value: '3号楼' }]
})
```

HTTP 等价写法：

```http
POST https://<envId>.api.tcloudbasegateway.com/v1/rdb/rest/rpc/query_records
Authorization: Bearer <access_token 或 publishable key>
Content-Type: application/json

{ "p_app_id": "app_7f3a", "p_model": "signup", "p_filters": [...] }
```

### 2.7 常见问题

| 现象 | 原因 | 处理 |
|---|---|---|
| 浏览器报 CORS | 页面域名未加入安全域名，或协议/端口不匹配 | 补白名单，注意 `https` 与端口 |
| 401 / 403 | 未登录、ticket 过期、凭证类型错误 | 重新换 ticket；确认用的是 Publishable Key 而非 API Key |
| 查不到数据 | RLS 策略不匹配，或缺少 `app_id` 条件 | 用 `auth.uid()` 逐条验证策略 |
| 游客写不进去 | 未开启匿名登录，或 `anon` 没有 INSERT 策略 | 开匿名登录并补策略 |
| 数据串户 | 未开 RLS，或策略只校验 `app_id` 未校验归属 | 开启 RLS，补负向测试 |
| ticket 频繁失效 | 有效期短、页面长时间停留 | 页面启动时重新换取；失败时提示刷新 |

---

## 3. 直连与代理对比

| 维度 | 页面直连 CloudBase | 页面经平台代理 |
|---|---|---|
| 页面密钥 | Publishable Key（可公开） | 不需要 |
| CORS / 安全域名 | 必须配置 | 不需要 |
| 平台服务器压力 | 小 | 承担全部读写 |
| 复杂查询 | 需要 RPC 封装 | 服务端自由实现 |
| 与 CloudBase 耦合 | 页面依赖 CB SDK | 可随时替换后端 |
| 上线速度 | 快 | 需要先写 API 层 |
| 适用 | 快速上线、读写模式标准 | 强管控、需要审计与限流 |

建议：**页面不直接写 `cloudbase.init`，统一调平台封装的 `AppData`**；`AppData` 内部直连 CloudBase，复杂查询走 RPC。这样既用上 CloudBase 的网关与 RLS，也保留以后切换成代理的余地。

---

## 4. 如何把接入方法告诉 Agent

### 4.1 核心原则

Agent **不需要知道**“页面直连 CloudBase”这件事，只需要知道 `AppData` 接口。

把 `envId`、密钥、JWT 换取的细节放进提示词，会诱导模型把这些写进页面；正确做法是把它们固化在模板与 SDK 里。

### 4.2 四层传递

| 层 | 放什么 | 可靠性 | 维护成本 |
|---|---|---|---|
| 1. 页面模板（代码） | SDK 引入、初始化、`__APP_ID__` 占位、业务代码区 | 最高，不依赖模型记忆 | 低 |
| 2. 系统提示（硬规则） | 禁止事项、必须用 `AppData`、字段来自模型 | 高 | 低 |
| 3. Skill（说明书） | `AppData` 方法签名、字段类型映射、示例、自检清单 | 中，按需加载 | 中 |
| 4. 生成后校验（代码） | 扫描禁止项、字段名比对、冒烟测试 | 最高，能兜底 | 低 |

### 4.3 页面模板骨架

```html
<head>
  <meta charset="utf-8">
  <meta name="app-id" content="__APP_ID__">
  <script src="/sdk/app-data.v1.js"></script>
</head>
<body>
  <!-- AGENT_REGION_START -->
  <!-- Agent 只生成这一段：表单结构 + 提交逻辑 -->
  <!-- AGENT_REGION_END -->

  <script>
    const appData = AppData.init(); // 平台模板固定
  </script>
</body>
```

模板保证三件事：

- 页面里有 `app-id` 占位，发布时由平台替换；
- SDK 版本固定，不会被新版本破坏；
- Agent 的生成范围被限制在业务区，接入代码不可改动。

### 4.4 系统提示硬规则

```
生成 H5 页面时：
1. 只能通过 window.AppData 访问数据，禁止引入 @cloudbase/js-sdk。
2. 禁止出现 envId、accessKey、secret、api_key、数据库表名。
3. 字段 key 必须来自 model_get 返回的 fields，不得自造。
4. 单页只操作当前 app_id，不得跨应用查询。
5. 提交失败按 error.code 提示，不得把原始错误直接抛给用户。
```

这五条放系统提示，不放 Skill：它需要常驻，不能因上下文裁剪而丢失。

### 4.5 Skill 结构

Skill 只放“长、但不需要常驻”的内容：

```
skills/h5-page-backend/SKILL.md

1. 何时使用
2. AppData API
3. 字段类型 → 表单控件
4. 页面骨架（必须包含的 meta 与 script）
5. 三个示例：表单提交 / 列表筛选 / 详情编辑
6. 禁止清单
7. 生成后自检清单
```

规则放系统提示，示例放 Skill，避免两份文档冲突。

### 4.6 工具返回运行时契约

比 Skill 更实时的做法：`model_get` 或 `app_get` 返回里带上当前运行时信息。

```json
{
  "app_id": "app_7f3a",
  "models": [ ... ],
  "runtime": {
    "sdk_url": "/sdk/app-data.v1.js",
    "app_id_placeholder": "__APP_ID__",
    "methods": ["list", "get", "create", "update", "remove"],
    "sdk_version": "v1"
  }
}
```

SDK 升级时只改返回值，不用同步改 Skill。

### 4.7 生成后校验

| 检查项 | 处理 |
|---|---|
| 出现 `cloudbase.init` / `accessKey` / `secret` | 拒绝，要求改用 `AppData` |
| 未调用 `AppData.init` | 拒绝 |
| 表单字段名不在 `model_get` 列表中 | 拒绝，指出具体字段 |
| 写死 `app_id` | 拒绝，要求使用占位符 |
| 引入非白名单外部脚本 | 拒绝 |
| 文件数量 / 大小超限 | 拒绝 |

校验失败返回结构化错误：

```json
{
  "ok": false,
  "error": {
    "code": "PAGE_CHECK_FAILED",
    "message": "页面中出现了 cloudbase.init，接入逻辑必须使用 AppData",
    "hint": "删除第 42 行的初始化代码，改为 appData.create(...)",
    "retryable": true
  }
}
```

### 4.8 Agent 实际拿到的上下文

```
系统提示：5 条硬规则
Skill：AppData 方法 + 示例（按需加载）
工具返回：model_get 的 fields + runtime.sdk_url
模板：已含 SDK 和 __APP_ID__ 的骨架
```

Agent **看不到** `envId`、密钥、CloudBase 概念。

---

## 5. 端到端时序

```
1. app_create            → app_id
2. model_apply           → 模型字段
3. model_get             → 字段定义 + runtime 契约
4. 页面流水线渲染模板    → 注入 SDK 与 __APP_ID__ 占位
5. 发布/预览             → 平台替换为 app_7f3a
6. 浏览器加载页面        → 引入 /sdk/app-data.v1.js
7. AppData.init()        → 读取 meta app-id
8. 页面请求 /api/cb-ticket → 平台用 createTicket 签发
9. signInWithTicket      → 获得 JWT
10. appData.create(...)  → 网关校验 JWT → PG 执行 RLS
11. 返回结果             → 页面展示成功/错误
```

---

## 6. 上线检查清单

- [ ] 环境已创建，数据库为 PostgreSQL；
- [ ] `envId` 与 Publishable Key 已获取；
- [ ] 页面域名已加入安全域名（含协议、端口，必要时通配）；
- [ ] 自定义登录私钥已配置，`createTicket` 可用；
- [ ] 需要游客提交时已开启匿名登录；
- [ ] `app_records` 已开启 RLS，`owner_id` 默认值为 `auth.uid()`；
- [ ] 权限模板与 RLS 策略一一对应；
- [ ] Publishable Key 在页面，API Key 只在服务端；
- [ ] SDK 地址带版本号，CSP 允许自身与 SDK；
- [ ] 冒烟测试通过：
  - [ ] 所有者能读自己应用的数据；
  - [ ] 其他用户读取被拒绝；
  - [ ] 游客按模板可以/不可以提交；
  - [ ] 跨应用查询返回空或被拒绝；
- [ ] 错误码能映射为用户可读提示；
- [ ] 限流与配额生效。

---

## 7. 版本与维护

- **同版本号**：SDK、页面模板、系统提示、Skill 使用同一个主版本（如 `v1`），一起发布；
- **回归测试**：准备 20 条固定提示，每次改模板或 Skill 后跑一遍，检查生成页面是否通过校验与冒烟测试；
- **弃用策略**：旧版 SDK 至少保留一个版本周期，页面按版本号固定引入，不做静默升级；
- **文档分工**：系统提示只放红线，Skill 只放示例与差异，避免内容重复和漂移。

---

## 8. 待确认问题

1. 页面与后端是否同域？影响 SDK 走同源还是跨域，以及安全域名配置。
2. 是否需要 `public_read`（列表展示页公开可读）？
3. 游客身份用匿名登录，还是只用 Publishable Key 走 `anon` 角色？
4. 数据查询统一走 RPC，还是简单查询允许 `db.from()`、复杂查询走 RPC？
5. 权限模板存 `apps.settings`，还是单独建 `app_permissions` 表？
6. `AppData` 由平台团队维护，还是随页面流水线一起发布？

---

## 附：Skill 草稿

```markdown
---
name: h5-page-backend
description: 生成或修改需要持久化数据的 H5 页面时使用
---

# 何时使用
页面需要保存、查询、修改用户提交的数据时。

# 硬规则
1. 只能通过 window.AppData 访问数据。
2. 禁止出现 envId、accessKey、secret、api_key、表名、SQL。
3. 字段 key 必须来自 model_get 返回的 fields。
4. 单页只操作当前 app_id。
5. 提交失败按 error.code 给出人话提示。

# AppData API
| 方法 | 签名 | 说明 |
|---|---|---|
| init | AppData.init() | 从 meta 读取 appId |
| list | appData.list(model, { filters, order, limit, cursor }) | 查询列表 |
| get | appData.get(model, id) | 查询单条 |
| create | appData.create(model, data) | 新增 |
| update | appData.update(model, id, patch) | 修改 |
| remove | appData.remove(model, id) | 删除 |

# 字段类型 → 控件
text → input
phone → input[type=tel]
number → input[type=number]
date → input[type=date]
select → select
bool → checkbox
file → 暂不支持

# 页面骨架
（包含 meta app-id、SDK script、AppData.init）

# 示例
1. 表单提交
2. 列表 + 筛选 + 分页
3. 详情 + 编辑 + 删除

# 常见错误
| code | 提示 |
|---|---|
| VALIDATION_FAILED | 请检查填写内容 |
| FORBIDDEN | 没有权限执行该操作 |
| RATE_LIMITED | 操作太频繁，请稍后再试 |
| INTERNAL | 服务暂时不可用，请稍后重试 |

# 自检清单
- [ ] 没有出现密钥与 envId
- [ ] 字段名与 model_get 一致
- [ ] 每个提交都有成功与失败提示
- [ ] 列表有空态与加载态
```

---

## 附：参考来源

- [PostgreSQL 快速体验（`app.rdb()`、匿名登录）](https://docs.cloudbase.net/database/postgresql/quickstart)
- [连接数据库（前端访问、JWT、`auth.uid()`）](https://docs.cloudbase.net/database/postgresql/connecting-to-postgresql)
- [PostgreSQL 初始化（RLS、Publishable Key、`owner_id` 自动填充）](https://docs.cloudbase.net/database/postgresql/initialization)
- [RPC 调用（PostgREST RPC）](https://docs.cloudbase.net/database/postgresql/rpc)
- [安全域名管理](https://docs.cloudbase.net/cli-v1/cors)
- [自定义登录（createTicket）](https://docs.cloudbase.net/authentication/method/custom-login)
