# 智能体生成型 H5 应用的存储实现框架（PostgreSQL 版）

> 状态：草案（实现框架基础文档）
> 定位：面向研发与架构评审，描述"用户一句话生成 H5 + 后端存储"场景下的数据层设计、档位演进与 PostgreSQL 落地细节。
> 前提：H5 页面托管在自有服务器；平台已有用户体系；CloudBase 作为运行时接入层（认证、网关、文件存储、资源编排），数据层使用 CloudBase PostgreSQL。

---

## 0. 结论摘要

1. **数据库默认选 PostgreSQL**，且是硬性依赖，不是偏好。核心原因：需要 `jsonb`、表达式索引、部分索引、GIN、分区、RLS、事务性 DDL。
2. **物理上只有三张核心表**：`apps`、`app_models`、`app_records`；文件与协作成员按需增加，不做默认。
3. **所有应用共用同一套表**，用 `app_id` 做行级隔离；不按应用建表。
4. **存储分 L0–L4 五档**，默认 L0，按指标逐级升级；档位是"同一套接口下的不同物理实现"。
5. **DDL 只由平台执行**：终端用户表达业务意图，Agent 只提交受限的字段变更指令，模型不掌握建表/建索引权限。
6. **投影表（L2）按模型共享，不按应用创建**；只有 L3 才出现"应用专用表"。
7. 默认**不分区**；单表规模达到阈值后再走 L2 迁移流程转为分区表（原因见 §6.7）。
8. **CloudBase 承担运行时接入层**：认证与 JWT、PostgREST / JS SDK 网关、文件存储、资源编排；数据层仍是标准 PostgreSQL，前面的表结构与档位设计不变。

---

## 1. 前提与边界

### 1.1 业务前提

- 终端用户为非技术人员，通过对话描述需求；
- Agent 生成 H5 页面（HTML/CSS/JS）与后端数据模型；
- 页面由平台托管，访客直接访问；
- 平台已有账号体系，不需要额外注册云服务账号。

### 1.2 技术前提

- 平台具备一个服务端（部署服务 / API 层），持有数据库凭证；
- 页面通过平台 API 访问数据，或通过平台签发的身份直连 PostgREST；
- 数据库为 PostgreSQL 13+（推荐 14+）。

### 1.3 非目标

- 不追求"每个应用一个独立数据库"作为默认形态；
- 不把 CloudBase 控制台、密钥、集合等概念暴露给终端用户；
- 不在本文讨论页面生成质量、模型选型、内容审核策略。

---

## 2. 术语表

| 术语 | 通俗解释 |
|---|---|
| 逻辑模型 | 用户看到的"有哪些字段、什么类型"，存于 `app_models`，不是真实表 |
| 物理表 | 数据库中真实存在、可建索引的表 |
| 表达式索引 | 索引里存的是"计算出来的值"，如 `data->>'building'` 的取值，而非原始列 |
| 部分索引 | 建索引时带 `WHERE` 条件，只为满足条件的数据建索引条目 |
| GIN 索引 | PostgreSQL 中面向 JSON、数组、全文检索的索引类型，加速"包含/存在"类查询 |
| 投影表 | 从主表中挑出查询所需列，单独构成的小表；只复制必要部分，可删除重建 |
| 物化视图 | 把一条查询的结果持久化成表，需要刷新；投影表可视为更可控的物化视图 |
| 分区 | 把一张大表按规则切成多个子表，查询自动路由；删除/归档可按分区进行 |
| CDC | 变更数据捕获：监听数据库变更日志，把增删改同步到另一套结构 |
| 双写 | 同一份数据同时写入主表与新结构，用于迁移期保持一致 |
| 影子读 | 新结构先只被内部读取并与旧结果比对，不对外提供服务 |
| 最终一致 | 主表写入后，派生结构稍晚更新，存在短暂不一致窗口 |
| RLS | 行级安全：数据库层强制"每行只给有权限的人看" |
| 数仓 / OLAP | 面向分析查询的数据库（多为列式存储），不擅长高频小事务 |
| L0–L4 | 存储方案的五个档位，不是产品版本号 |

---

## 3. 为什么必须是 PostgreSQL

### 3.1 依赖的能力清单

| 能力 | 用途 | PostgreSQL 支持情况 |
|---|---|---|
| `jsonb` 类型 | 业务字段免 DDL 扩展 | 原生 |
| 表达式索引 | 对 `data->>'field'` 建索引 | 原生 |
| 部分索引 | 按 `model` 缩小索引体积 | 原生 |
| GIN | JSON 包含查询 | 原生 |
| 声明式分区 | 大表切分、归档、删除 | 原生（PG 10+） |
| RLS | 租户行级隔离兜底 | 原生（PG 9.5+） |
| 事务性 DDL | 迁移失败可整体回滚 | 原生（MySQL 不具备） |
| `CREATE INDEX CONCURRENTLY` | 在线建索引不锁表 | 原生（分区表除外，见 §6.7） |
| 物化视图 | 统计结果缓存 | 原生 |
| 窗口函数 / CTE | 报表与分页 | 原生 |

### 3.2 文档型数据库的差距

- 索引只能对应"字段路径 → 值"，不能对任意表达式建索引；
- 无法对 `data->>'age'` 做类型转换后的范围查询索引；
- 无部分索引（或能力受限）；
- 复杂 join、聚合能力弱，分析需求会提前外溢到数仓；
- 事务性 DDL、在线建索引等能力缺失或受限。

结论：如果产品要承接"筛选、排序、统计、关联"中的任意两项，文档型数据库会在早期撞墙。

### 3.3 部署形态与 CloudBase 的角色

数据层使用标准 PostgreSQL，CloudBase PostgreSQL 是首选部署形态。分层职责：

| 层 | 由谁提供 | 具体内容 |
|---|---|---|
| 接入层 | CloudBase | 认证与 JWT、PostgREST / JS SDK 网关、安全域名与 CORS、文件存储与临时凭证、资源编排 API |
| 生成层 | 平台 | H5 产物、逻辑模型、受限指令校验、页面部署、迁移执行 |
| 数据层 | CloudBase PostgreSQL（标准 PG） | 固定表、`jsonb`、表达式/部分索引、RLS、分区 |

三种部署形态可直接互换，差异只在连接方式、认证集成与计费，不在数据模型与 SQL：

1. CloudBase PostgreSQL（自带网关、认证、控制台）——**推荐**；
2. 托管 PostgreSQL（只提供数据库）；
3. 自建 PostgreSQL（成本最低，运维自担）。

> 选择 CloudBase 的理由不是"数据库更强"，而是它把"每个应用一套 REST API + 登录态 + 文件上传凭证"这件重复工作变成了平台能力。

"组装"落到的具体接入三元组是：`envId` + `publishable key` + 用户 JWT。Agent 生成页面时只需注入这三项，数据访问走网关，权限由 RLS 兜底；平台负责签发 ticket、应用逻辑模型、发布页面。

### 3.4 版本与扩展建议

- PostgreSQL 14+（`gen_random_uuid()` 内置、扩展统计支持表达式）；
- 可选扩展：`pg_stat_statements`（慢查询）、`pg_trgm`（模糊搜索）、`pgcrypto`（低版本 UUID）。

---

## 4. 数据模型

### 4.1 三张核心表

| 表 | 作用 | 说明 |
|---|---|---|
| `apps` | 应用注册表 | 一行一个应用，记录所有者与状态 |
| `app_models` | 逻辑模型元数据 | 一行一个"模型"（用户视角的数据表定义） |
| `app_records` | 全部业务数据 | 业务字段统一存于 `data jsonb` |

### 4.2 可选表

| 表 | 何时引入 |
|---|---|
| `app_files` | 需要文件上传时；文件实体放对象存储，表里只存元数据 |
| `app_members` | 一个应用需要多人协作时；单人所有则不需要 |
| `schema_migrations` | 平台自身的 DDL 版本记录，必须有 |

### 4.3 核心 DDL

```sql
-- 应用注册表
create table if not exists apps (
  id          uuid primary key default gen_random_uuid(),
  owner_id    text not null,
  name        text not null,
  status      text not null default 'active'
              check (status in ('active', 'archived', 'deleted')),
  created_at  timestamptz not null default now(),
  deleted_at  timestamptz
);

-- 逻辑模型（用户视角的“表结构”）
create table if not exists app_models (
  app_id      uuid not null references apps(id) on delete cascade,
  model       text not null,
  fields      jsonb not null default '[]'::jsonb,
  version     int  not null default 1,
  created_at  timestamptz not null default now(),
  updated_at  timestamptz not null default now(),
  primary key (app_id, model)
);

-- 全部业务数据
-- 主键包含 app_id，为未来按 app_id 分区预留
create table if not exists app_records (
  id          uuid not null default gen_random_uuid(),
  app_id      uuid not null references apps(id) on delete cascade,
  model       text not null,
  owner_id    text,
  data        jsonb not null default '{}'::jsonb,
  created_at  timestamptz not null default now(),
  updated_at  timestamptz not null default now(),
  deleted_at  timestamptz,
  primary key (app_id, id)
);
```

### 4.4 基础索引

```sql
-- 列表页：按应用 + 模型 + 时间倒序，带 id 保证分页稳定
create index if not exists idx_records_list
  on app_records (app_id, model, created_at desc, id desc)
  where deleted_at is null;

-- JSON 包含查询（data @> '{"plan":"A"}'）
-- 注意：GIN 有写入成本，确认确有包含查询再建
create index if not exists idx_records_data_gin
  on app_records using gin (data jsonb_path_ops);
```

### 4.5 可选表 DDL

```sql
-- 文件元数据（实体文件放对象存储）
create table if not exists app_files (
  id          uuid primary key default gen_random_uuid(),
  app_id      uuid not null references apps(id) on delete cascade,
  owner_id    text,
  object_key  text not null,
  file_name   text,
  mime_type   text,
  size_bytes  bigint,
  created_at  timestamptz not null default now()
);
create index if not exists idx_files_app on app_files (app_id, created_at desc);

-- 应用成员（需要多人协作时）
create table if not exists app_members (
  app_id      uuid not null references apps(id) on delete cascade,
  user_id     text not null,
  role        text not null default 'editor'
              check (role in ('owner', 'editor', 'viewer')),
  created_at  timestamptz not null default now(),
  primary key (app_id, user_id)
);

-- 平台自身的迁移版本
create table if not exists schema_migrations (
  version    text primary key,
  checksum   text,
  applied_at timestamptz not null default now()
);
```

### 4.6 逻辑模型示例

`app_models.fields` 的推荐结构：

```json
[
  { "key": "name",     "type": "text",   "label": "姓名", "required": true,  "filterable": false },
  { "key": "phone",    "type": "phone",  "label": "电话", "required": true,  "filterable": false },
  { "key": "building", "type": "text",   "label": "楼栋", "required": false, "filterable": true  },
  { "key": "plan",     "type": "select", "label": "套餐", "required": true,  "filterable": true,
    "options": ["A", "B", "C"] },
  { "key": "note",     "type": "text",   "label": "备注", "required": false, "filterable": false }
]
```

平台据此：
- 校验提交数据；
- 生成页面表单；
- 决定是否创建表达式索引（`filterable = true` 的字段）。

### 4.7 字段类型白名单

| 类型 | 存储形态 | 可索引方式 |
|---|---|---|
| `text` | 字符串 | 表达式索引、`pg_trgm` |
| `number` | 数字 | 表达式索引 + 类型转换（谨慎，见 §6.5） |
| `date` / `datetime` | ISO 字符串 | 表达式索引 + 类型转换 |
| `phone` | 字符串 | 表达式索引 |
| `select` | 字符串 | 表达式索引 + 部分索引 |
| `bool` | 布尔 | 表达式索引 |
| `file` | 文件元数据 | 走 `app_files` |

禁止 Agent 自定义类型、禁止自由 SQL 片段。

---

## 5. 存储档位 L0–L4

### 5.1 总览

| 档位 | 一句话 | 物理形态 | 表数量 | 用户感知 |
|---|---|---|---|---|
| L0 | 全部塞进统一 JSON 表 | `app_records` | 固定 3 张 | 无 |
| L1 | 同一张表加全局索引 | 同 L0 + 索引 | 固定 3 张 | 无 |
| L2 | 另建"只放常用列"的投影表 | 投影表（按模型） | 主表 + N 个热点模型 | 无 |
| L3 | 给单个应用独立库房 | 独立 schema / 实例 | 随大客户数增长 | 无 |
| L4 | 另建分析系统 | 数仓（列式） | 外部系统 | 报表变快 |

> 档位不是产品版本，而是同一套 API 下的不同物理实现；每个应用可独立选档，多档并存。

---

### 5.2 L0：统一 JSON 表

**类比**：一个大仓库，所有应用的货按"所属应用"贴标签堆放。

- **物理**：`apps`、`app_models`、`app_records` 三张表。
- **写入**：业务字段整体写入 `data jsonb`。
- **读取**：先按 `app_id + model` 收窄，再取 JSON 字段。
- **优点**：零 DDL、上线快、成本最低。
- **缺点**：
  - 数据库不了解 JSON 字段的类型与分布，选择性估计差；
  - 复杂筛选、排序、关联、统计能力弱；
  - 更新整行会放大写开销（JSONB 膨胀）。
- **离开条件**：出现固定模式的慢查询，或单模型数据量上升。

**这是默认档，大多数 H5 应用会长期停留在此。**

---

### 5.3 L1：索引增强

**类比**：同一个仓库，给常找的货加更细的货位标签；货没搬家，也没新增仓库。

- **做什么**：在**同一张主表**上加全局表达式索引、部分索引。
- **不新增表**，不改变接口。
- **解决**：按固定 JSON 路径等值过滤、排序。
- **不解决**：多字段组合筛选、join、聚合、范围查询。
- **代价**：索引占存储，写入略慢；索引数量需要治理。
- **原则**：只建全局索引（所有应用共用），禁止"每个应用一套索引"。

触发信号：慢查询日志反复出现同一个 JSON 路径，且查询是等值或排序。

---

### 5.4 L2：投影表（读模型）

**类比**：仓库门口开一个"拣货区"，只放常用货和常用信息；要完整资料再回仓库取。

- **物理**：为热点模型新增一张表，只包含筛选/排序所需列，带真实类型与复合索引。
- **粒度**：按**模型**建，所有应用共用，`app_id` 区分；不随用户数增长。
- **同步**：
  - 同事务双写（强一致，写入变慢）；
  - 触发器同步（实现简单，仍在同事务）；
  - CDC / outbox 异步（最终一致，吞吐更好）。
- **优点**：列表、筛选、分页走 typed 列 + 索引，稳定在毫秒级；可加计算列。
- **代价**：额外存储、同步逻辑、历史回填、短暂不一致。
- **可逆**：投影表可随时删除重建，主表永远是唯一事实来源。

触发信号（参考值，需压测校准）：
- 单模型 300–500 万行；
- p95 读延迟 200–300ms；
- 高频的"多条件筛选 + 排序 + 分页"。

---

### 5.5 L3：独立 schema / 独立实例

**类比**：给大客户单独一间库房，独立钥匙、独立盘点；可在同一园区（同实例不同 schema），也可在隔壁园区（独立实例）。

- **物理**：
  - L3a：同一实例内独立 schema（一组专属表）；
  - L3b：独立数据库实例。
- **这是唯一真正出现"应用专用表"的档位。**
- **优点**：专用索引、独立备份/恢复、独立限流、故障隔离、独立扩容。
- **代价**：运维对象增加；需要"应用 → schema/实例"注册表；跨应用统计变难；迁移成本高于 L2。
- **可逆性**：可迁回，但需要完整数据搬迁与切换，成本高。

触发信号：
- 单应用 3000–5000 万行；
- 客户要求独立备份/恢复或合规隔离；
- 单应用明显拖累其他应用。

---

### 5.6 L4：数仓 / OLAP

**类比**：在仓库旁建分析中心，专门跑报表，不碰交易仓库。

- **物理**：通过 CDC 或定时批量同步到列式数据库（Doris、ClickHouse、CDW 等）。
- **分工**：交易写入仍在 PostgreSQL；统计、多维分析、大范围 join 走数仓。
- **优点**：分析不抢交易资源，亿级扫描仍可接受。
- **代价**：多一套系统、数据有延迟、口径需对齐、SQL 方言差异、成本最高。

触发信号：
- 分析查询占比高；
- 单次报表扫描上千万行；
- 需要跨应用、跨模型的复杂 join。

---

### 5.7 档位并行与选择

- 档位是**每应用独立**的，不是全平台统一；
- 可以跳级：分析型应用可直接从 L0 上 L4；
- 可以降级：L2 删投影表即回 L0；L3 迁回成本较高；
- 每升一档，成本与运维复杂度上升，**默认不升**。

---

## 6. PostgreSQL 实现细节

### 6.1 统一使用 `jsonb`

- 使用 `jsonb`，不用 `json`：`jsonb` 支持 GIN、解析后存储、等值比较；
- 业务字段命名统一小写下划线，避免大小写与转义歧义；
- 单条 `data` 建议上限（如 64KB），超限引导使用文件存储。

### 6.2 表达式索引

```sql
-- 元数据：普通复合索引
create index if not exists idx_records_app_model_time
  on app_records (app_id, model, created_at desc);

-- 业务字段：表达式 + 部分索引（所有应用共用）
create index if not exists idx_signup_building
  on app_records (app_id, (data->>'building'), created_at desc)
  where model = 'signup' and deleted_at is null;
```

要点：
- 表达式外层需要**双层括号**：`((data->>'building'))`；
- 索引表达式必须与查询写法完全一致才会命中；
- `where model = 'signup'` 让索引只覆盖该模型，体积更小；
- 该索引是**全局一张**，不是每个应用一张。

跨模型通用写法（字段名统一时）：

```sql
create index if not exists idx_records_status
  on app_records (model, (data->>'status'))
  where data ? 'status';
```

### 6.3 部分索引

- 谓词必须是 immutable，`now()`、`random()` 不可用；
- 查询需显式包含相同谓词（如 `model = 'signup'`）才可能命中；
- 适合"状态 = 有效"、"未删除"、"某模型"这类稳定子集。

### 6.4 GIN 的适用边界

```sql
create index if not exists idx_records_data_gin
  on app_records using gin (data jsonb_path_ops);
```

- `jsonb_path_ops`：只支持 `@>` 包含查询与 `@@` jsonpath，索引更小；
- 默认 `jsonb_ops`：支持 `?`、`?|`、`?&` 等键存在判断，索引更大；
- **不能**加速 `data->>'plan' = 'A'`，等值查询要用表达式索引；
- GIN 有写入放大，确认确有包含查询再建。

### 6.5 类型转换的坑

```sql
-- 能用，但有风险
create index if not exists idx_signup_age
  on app_records (((data->>'age')::int))
  where model = 'signup';
```

- 任意一行非法数字会导致建索引或写入失败；
- 优化器对 JSON 字段的数值分布估计偏保守，范围查询效果差；
- 排序 + 范围 + 多条件组合难以覆盖。

**出现数值/日期范围查询，就是升级 L2 投影表的信号。**

### 6.6 索引治理

| 事项 | 做法 |
|---|---|
| 在线创建 | `create index concurrently`（不能在事务块中执行） |
| 数量上限 | 单表索引数设上限（如 10–15 个），超限先清理 |
| 无用索引 | 查 `pg_stat_user_indexes.idx_scan = 0` |
| 覆盖查询 | `include (id)` 减少回表 |
| 前缀匹配 | `text_pattern_ops`；中缀模糊用 `pg_trgm` |
| 验证 | `explain (analyze, buffers)` 确认命中 |
| 决策来源 | 慢查询日志 + `app_models.filterable` 标记 |

### 6.7 分区

**默认不分区**。原因：
- 分区表的索引变更需要逐分区执行，日常优化成本更高；
- 部分 PostgreSQL 版本不支持对分区表直接 `CREATE INDEX CONCURRENTLY`；
- MVP 阶段数据量通常不足以抵消复杂度。

**转为分区的触发条件**：
- 单表超过 5000 万–1 亿行；
- 删除/归档操作成本过高；
- 单表 VACUUM 时间不可接受。

转换方式：走 L2 迁移流程（新分区表 + 双写 + 回填 + 影子读 + 切流）。

分区 DDL 参考：

```sql
create table app_records_part (
  id          uuid not null default gen_random_uuid(),
  app_id      uuid not null references apps(id) on delete cascade,
  model       text not null,
  owner_id    text,
  data        jsonb not null default '{}'::jsonb,
  created_at  timestamptz not null default now(),
  updated_at  timestamptz not null default now(),
  deleted_at  timestamptz,
  primary key (app_id, id)          -- 分区键必须包含在主键中
) partition by hash (app_id);

do $$
begin
  for i in 0..15 loop
    execute format(
      'create table app_records_part_p%s partition of app_records_part for values with (modulus 16, remainder %s)',
      i, i
    );
  end loop;
end $$;
```

约束提醒：
- 主键/唯一索引必须包含分区键 `app_id`；
- 按 `id` 单列查询必须带 `app_id`，否则全分区扫描；
- 外键引用非分区表可行，反向引用分区表需谨慎。

### 6.8 RLS（行级安全）

作为"租户隔离兜底"，即使应用层漏了条件也不会串数据。

```sql
alter table app_records enable row level security;

create policy app_records_owner on app_records
using (
  exists (
    select 1 from apps a
    where a.id = app_records.app_id
      and a.owner_id = current_setting('app.user_id', true)
  )
)
with check (
  exists (
    select 1 from apps a
    where a.id = app_records.app_id
      and a.owner_id = current_setting('app.user_id', true)
  )
);
```

请求级注入身份：

```sql
set local app.user_id = 'u_123';
```

要点：
- `set local` 只在当前事务生效，配合连接池不会串身份；
- 未设置时 `current_setting(..., true)` 返回 NULL，策略默认拒绝，属于安全默认；
- 若走 PostgREST，可将 `current_setting` 换成 JWT claims 的取值方式；
- 应用层仍要显式带 `app_id`，RLS 是兜底不是唯一防线；
- 公开表单（访客可提交）需要单独策略：只允许 `INSERT`，且限定所属应用为 `active`，读策略仍只给所有者——不要用一条策略同时放开读写。

### 6.9 投影表与同步

投影表 DDL：

```sql
create table if not exists proj_signup (
  record_id   uuid primary key,
  app_id      uuid not null,
  owner_id    text,
  name        text,
  building    text,
  plan        text,
  created_at  timestamptz not null,
  updated_at  timestamptz not null
);

create index if not exists idx_proj_signup_list
  on proj_signup (app_id, building, created_at desc, record_id desc);
```

触发器同步（MVP 首选，强一致、实现简单）：

```sql
create or replace function sync_proj_signup() returns trigger as $$
begin
  if tg_op = 'DELETE' then
    delete from proj_signup where record_id = old.id;
    return old;
  end if;

  if new.model <> 'signup' then
    return new;
  end if;

  insert into proj_signup (record_id, app_id, owner_id, name, building, plan, created_at, updated_at)
  values (
    new.id, new.app_id, new.owner_id,
    new.data->>'name', new.data->>'building', new.data->>'plan',
    new.created_at, new.updated_at
  )
  on conflict (record_id) do update set
    owner_id   = excluded.owner_id,
    name       = excluded.name,
    building   = excluded.building,
    plan       = excluded.plan,
    updated_at = excluded.updated_at;

  return new;
end;
$$ language plpgsql;

create trigger trg_sync_proj_signup
after insert or update or delete on app_records
for each row execute function sync_proj_signup();
```

同步方式对比：

| 方式 | 一致性 | 写入开销 | 适用 |
|---|---|---|---|
| 同事务触发器 | 强一致 | 中 | MVP、热点模型少 |
| outbox + 异步 worker | 最终一致 | 低 | 写入吞吐优先 |
| CDC（逻辑复制） | 最终一致 | 很低 | 多消费方、跨系统 |

回填方式：

```sql
insert into proj_signup (record_id, app_id, owner_id, name, building, plan, created_at, updated_at)
select id, app_id, owner_id,
       data->>'name', data->>'building', data->>'plan',
       created_at, updated_at
from app_records
where app_id = $1 and model = 'signup' and deleted_at is null
on conflict (record_id) do update set
  name = excluded.name, building = excluded.building, plan = excluded.plan;
```

### 6.10 分页

使用键集分页，避免大偏移：

```sql
select id, data, created_at
from app_records
where app_id = $1
  and model = $2
  and deleted_at is null
  and (created_at, id) < ($3, $4)
order by created_at desc, id desc
limit 20;
```

---

## 7. 升级执行流程

以 L0 → L2 为例，平台内部固定五步：

1. **双写**：新数据同时写主表与投影表；
2. **回填**：历史数据分批补入投影表（按 `updated_at + id` 推进水位线）；
3. **影子读**：内部读取新结构，与旧路径结果比对，不一致报警；
4. **切流**：按应用或百分比灰度切换读请求；
5. **回滚**：旧路径保留观察窗口，异常时立即切回。

补充机制：

- **对账**：定时比对行数与关键校验和；
- **幂等**：回填与同步使用 `on conflict do update`；
- **版本化**：每次结构变更记录版本与校验和；
- **观察窗口**：切换后至少保留一个业务周期再删除旧结构。

---

## 8. 控制边界与职责

| 决策 | 控制方 | 机制 |
|---|---|---|
| 物理表结构 | 平台研发 | 固定表 + 版本化迁移脚本 |
| 逻辑字段 | Agent 提议 + 平台校验 | 类型白名单 + 配额 |
| 权限规则 | 平台模板 + Agent 选择 | 禁止自由编写规则 |
| 索引 | 平台索引顾问 | 慢查询 + `filterable` 标记 |
| 分区/投影/独立 schema | 平台存储规划器 | 阈值触发，自动迁移 |
| 运行时接入（认证、网关、文件存储） | CloudBase | 自定义登录 ticket + PostgREST / JS SDK + 安全域名 + 对象存储 |
| 业务数据 | 用户 | 走应用 API，带权限校验 |

Agent 只提交受限指令，例如：

```json
{
  "op": "add_field",
  "app_id": "7f3a",
  "model": "signup",
  "field": { "key": "emergency_phone", "type": "phone", "label": "紧急联系人电话", "required": false }
}
```

平台校验：字段名格式、类型白名单、字段数上限、模型数上限、单条数据大小；通过后更新 `app_models` 并递增版本，**不执行 DDL**。

---

## 9. 监控指标与阈值

### 9.1 采集指标

| 指标 | 来源 |
|---|---|
| 单模型行数 | 定时聚合 `app_records` |
| p95 / p99 读延迟 | API 层埋点 |
| 慢查询与扫描行数 | `pg_stat_statements` |
| 索引命中率 | `pg_stat_user_indexes` |
| 表与索引体积 | `pg_total_relation_size` |
| 写 QPS 与死元组 | `pg_stat_user_tables` |
| 连接数 | `pg_stat_activity` |

### 9.2 参考阈值（需压测校准）

| 迁移 | 触发条件（参考） |
|---|---|
| L0 → L1 | 同一 JSON 路径反复出现在慢查询中，且为等值/排序 |
| L1 → L2 | 单模型 300–500 万行，或 p95 读 > 200–300ms，或高频多条件筛选 |
| L2 → L3 | 单应用 3000–5000 万行，或要求独立备份/合规隔离 |
| L2/L3 → L4 | 分析查询占比高，或单次扫描 > 1000 万行 |

阈值放配置中心，不写死在代码里。

---

## 10. 风险与已知限制

| 风险 | 说明 | 缓解 |
|---|---|---|
| JSONB 膨胀 | 频繁整行更新产生死元组 | `fillfactor` 调低、autovacuum 调优、避免大字段频繁更新 |
| 表达式索引统计弱 | 范围查询计划不准 | 范围/多条件需求升级 L2 |
| GIN 写放大 | 每次写入维护索引 | 确认有包含查询再建 |
| 触发器同步延迟/阻塞 | 同事务内增加写延迟 | 热点高时改 outbox/CDC |
| 分区表索引变更 | 需逐分区执行，`CONCURRENTLY` 受限 | 默认不分区，按需迁移 |
| RLS 漏配 | 应用层条件遗漏导致越权 | 负向测试 + RLS 兜底 + 代码评审 |
| 按应用备份/导出 | 共享表无法整库按租户恢复 | 提供按 `app_id` 导出；大客户升级 L3 |
| 迁移期间不一致 | 双写/回填遗漏 | 对账 + 影子读 + 可回滚 |
| 成本 | 实例常开，与用量无关 | 共享实例、按规格扩容；大客户独立实例 |
| 接入层绑定 | 认证、网关、RLS 身份映射与 CloudBase 耦合 | 数据层保持标准 PG；访问层做适配器，预留迁移 |

---

## 11. 落地清单

1. **初始化 schema**：执行 §4 DDL，建立迁移版本表；
2. **迁移执行器**：支持事务性 DDL 与非事务性的 `CONCURRENTLY` 语句分离；
3. **模型校验器**：类型白名单、字段/模型配额、命名规范；
4. **记录 API**：统一 `list / get / create / update / delete`，强制带 `app_id`；
5. **RLS 兜底**：请求级注入 `app.user_id`，负向测试覆盖；
6. **索引顾问**：从慢查询与 `filterable` 生成候选索引，评审后执行；
7. **投影构建器**：生成 DDL、触发器/outbox、回填与对账任务；
8. **监控看板**：§9 指标 + 阈值告警；
9. **导出与删除**：按 `app_id` 导出、级联删除、保留期策略；
10. **压测**：单模型 100 万 / 500 万行下的列表、筛选、分页延迟。

---

## 12. 附录：初始化 SQL（单文件版）

```sql
-- 0. 迁移记录
create table if not exists schema_migrations (
  version    text primary key,
  checksum   text,
  applied_at timestamptz not null default now()
);

-- 1. 应用
create table if not exists apps (
  id          uuid primary key default gen_random_uuid(),
  owner_id    text not null,
  name        text not null,
  status      text not null default 'active'
              check (status in ('active', 'archived', 'deleted')),
  created_at  timestamptz not null default now(),
  deleted_at  timestamptz
);

-- 2. 逻辑模型
create table if not exists app_models (
  app_id      uuid not null references apps(id) on delete cascade,
  model       text not null,
  fields      jsonb not null default '[]'::jsonb,
  version     int  not null default 1,
  created_at  timestamptz not null default now(),
  updated_at  timestamptz not null default now(),
  primary key (app_id, model)
);

-- 3. 业务数据
create table if not exists app_records (
  id          uuid not null default gen_random_uuid(),
  app_id      uuid not null references apps(id) on delete cascade,
  model       text not null,
  owner_id    text,
  data        jsonb not null default '{}'::jsonb,
  created_at  timestamptz not null default now(),
  updated_at  timestamptz not null default now(),
  deleted_at  timestamptz,
  primary key (app_id, id)
);

-- 4. 索引
create index if not exists idx_records_list
  on app_records (app_id, model, created_at desc, id desc)
  where deleted_at is null;

-- 5. updated_at 自动维护
create or replace function set_updated_at() returns trigger as $$
begin
  new.updated_at = now();
  return new;
end;
$$ language plpgsql;

drop trigger if exists trg_app_models_updated_at on app_models;
create trigger trg_app_models_updated_at
before update on app_models
for each row execute function set_updated_at();

drop trigger if exists trg_app_records_updated_at on app_records;
create trigger trg_app_records_updated_at
before update on app_records
for each row execute function set_updated_at();

-- 6. RLS
alter table app_records enable row level security;

drop policy if exists app_records_owner on app_records;
create policy app_records_owner on app_records
using (
  exists (
    select 1 from apps a
    where a.id = app_records.app_id
      and a.owner_id = current_setting('app.user_id', true)
  )
)
with check (
  exists (
    select 1 from apps a
    where a.id = app_records.app_id
      and a.owner_id = current_setting('app.user_id', true)
  )
);

-- 7. 记录迁移版本
insert into schema_migrations (version, checksum)
values ('0001_init', 'sha256:replace-me')
on conflict (version) do nothing;
```

---

## 附：决策记录（ADR）

| 编号 | 决策 | 理由 |
|---|---|---|
| ADR-001 | 数据层使用 PostgreSQL | 需要 jsonb、表达式/部分索引、GIN、RLS、事务性 DDL |
| ADR-002 | 共享表 + `app_id` 行级隔离 | 避免表数量随应用增长；成本最低 |
| ADR-003 | DDL 仅由平台执行 | 终端用户与模型不掌握表结构 |
| ADR-004 | 投影表按模型共享，不按应用 | 控制对象数量，可回收 |
| ADR-005 | 默认不分区，按阈值迁移 | 分区表索引变更成本高、`CONCURRENTLY` 受限 |
| ADR-006 | CloudBase 作为运行时接入层，PostgreSQL 作为数据层 | 认证、网关、文件存储、资源编排复用平台能力；数据仍是标准 PG，可迁移 |
