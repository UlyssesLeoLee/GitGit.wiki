# Design — Detailed（详细设计书）

位置：`docs_archive_rust_impl_2026_08_26/design/detailed-design/`，**15 个文件**（README + `00-`~`13-` 共 14 章）+ `diagrams/`(5) + `engineering/`(3)。

与基本设计的关系（README 逐字）：基本设计答「做什么」，详细设计答「怎么做」。新增标签 `[IMPL]`。

**5 条重要前置条件**：Rust 已选定｜PostgreSQL 14+｜5 原语｜AISEC-REQ-009(a)｜**Git 写路径必须 shell git**

⚠️ 第 3、4 条前置条件在当前实现中尚未落地（无 PG 依赖、无图谱引擎）。

---

## 1. 章节索引

| 文件 | 标题 | 核心内容 |
|---|---|---|
| `00-overview.md` | 00. 总体概述 | 顶层模块划分｜语言与运行时｜错误处理约定｜日志约定｜配置约定｜并发模型｜测试约定｜性能预算｜关键依赖｜部署包 |
| `01-data-layer.md` | 01. 数据层 | DB role 分离 + 完整 DDL + 索引策略 + RLS + 事务边界 + migration 管理 |
| `02-graph-engine.md` | 02. 图谱引擎 | 5 原语类型注册表、Edge 软删除与更正、递归 CTE 遍历（防环 + 深度双控制）、View 系统 + 调用日志、LRU 缓存 |
| `03-policy-engine.md` | 03. 策略引擎 | 决策模型 schema、规则匹配、决策缓存与失效、RBAC 角色解析、**§3.9 AI 特有策略 5 小节** |
| `04-agent-runtime.md` | 04. Agent 运行时 | 生命周期状态机、工作区隔离（Docker Engine API）、凭据签发 Token、资源限制、**§4.9 人类审批门**、产物捕获 |
| `05-ai-gateway.md` | 05. AI 网关 | Provider 接口 + OpenAI 兼容适配、提示词清洗、密钥过滤、预算、流式响应 |
| `06-git-server.md` | 06. Git 服务器 | §6.3 写路径 CLI 子进程｜§6.4 读路径 **libgit2**（⚠️ 与 gix 决策冲突）｜Graph-Aware 钩子（含**失败回滚**）｜smart HTTP｜SSH｜LFS｜GC |
| `07-app-coordination.md` | 07. App 协调 | 存储过程注册表 + 版本治理 + App 命名空间、LISTEN/NOTIFY 发布订阅、**§7.6 Outbox + Relay**、**§7.7 Saga 引擎**、跨群组隔离 |
| `08-api-handlers.md` | 08. API 处理器 | 路由表 + Middleware 链 + 错误响应格式 + Pagination + MCP Tool + CLI 子命令 + OpenAPI 治理 |
| `09-security-impl.md` | 09. 安全实现 | 信封加密实现、网络策略 |
| `10-observability.md` | 10. 可观测性 | OTel 仪表化、指标、追踪、结构化日志、Span 跨进程传播 |
| `11-error-handling.md` | 11. 错误处理 | 错误接口、**错误码注册表**、HTTP 状态映射、重试策略、公开消息 vs 内部消息、Panic 恢复、死信处理 |
| `12-app-registry-and-plugin-loader.md` | 12. App Registry & Plugin Loader | App/AppInstance DDL（基于 nodes 表扩展）、事件 schema 注册表、心跳表、状态机日志、RLS 沙箱策略、中心事件总线 Publish/Subscribe/DLQ |
| `13-admin-api-and-ops-ui.md` | 13. Admin API & Ops UI | Admin API 6 分组、鉴权中间件、`admin_audit` DDL（哈希链 + 防篡改 trigger）、Ops UI 前端架构、V1+ K8s 部署清单 |

⚠️ `08-api-handlers.md` 与 `11-error-handling.md` 的 `[IMPL]` 代码块是 **Go 语法**（`cobra.Command`、`errors.Is(err, context.DeadlineExceeded)`、`.go` 文件路径），与技术选型的 Rust 强制决策冲突。

---

## 2. 数据库：24 张表

分布：`01-data-layer.md` 定义 **20 个表名**，其中 `events_default` / `events_y` 是 `events` 的按月范围分区，即 **18 张实体表**；另有 `07-app-coordination.md` +1、`12-app-registry-and-plugin-loader.md` +4、`13-admin-api-and-ops-ui.md` +1（`admin_audit`）——合计 **24 张实体表**。

### 核心五原语（`002_primitives.sql`）

| 表 | 关键字段 | 关键约束 |
|---|---|---|
| `nodes` | `id` `node_type` `properties` JSONB `created_at` `updated_at` `deleted_at` | |
| `edges` | `id` `from_node_id` `to_node_id` `edge_type` `properties` `created_at` | `CHECK (from_node_id <> to_node_id)`；两侧 `ON DELETE RESTRICT` |
| `events` | `id` `seq` BIGSERIAL `subject_node_id` `event_type` `actor_id` `payload` `occurred_at` | `PRIMARY KEY (id, occurred_at)`；`PARTITION BY RANGE (occurred_at)` 不可变按月分区 |
| `policies` | `id` `policy_type` `rules` JSONB `version` `active` `created_at` | `CHECK (version > 0)` |
| `views` | `id` `view_type` `parameters` `owner_id` `created_at` | |

### 其余表组

| 组 | 表 |
|---|---|
| 权限（`003_permissions.sql`） | `users`（`password_hash` Argon2id，SSH-only 用户为 NULL）｜`roles`｜`user_roles`｜`permissions`（`effect` CHECK IN allow/deny） |
| 类型注册表（`004`） | `node_type_registry`｜`edge_type_registry`（`from_types`/`to_types` TEXT[]） |
| 密钥（`005_secrets.sql`） | `secrets`（`encrypted_blob` BYTEA AES-256-GCM、`dek_wrapped`、`iv` 96-bit nonce、`aad`、`kek_id`、`version`），独立 schema + `REVOKE ALL ... FROM platform_runtime` |
| 协调（`006_coordination.sql`） | `app_groups`｜`app_group_members`｜`cross_group_policies`｜`outbox`｜`saga_instances`｜`saga_step_log` |
| 视图（`007_view_snapshots.sql`） | `view_invocations`（含 `event_seq_watermark`） |
| App Registry（§12.1.x） | `event_schema_registry`｜`event_stream`｜`app_heartbeats`｜`app_state_transitions` |
| Admin（§13.3） | `admin_audit`（含 `prev_hash` / `row_hash`，`sha256(本行内容 + prev_hash)`） |

> 📌 注：项目内**没有**「Work / Transaction / Master 三类分门别类」这一 DB 分类法——全目录检索 0 命中。`01-data-layer.md` §1.4 的分节维度是 6 个功能域。

### 内置 17 种 node_type

`organization` `project` `repository` `requirement` `issue` `adr` `commit` `symbol` `pull_request` `review` `test` `deployment` `release` `human` `agent` `agent_run` `incident`

### DB role 矩阵（6 个角色）

| role | 权限 |
|---|---|
| `platform_owner` | ALL，仅 DBA 持有 |
| `platform_runtime` | 全部表 SELECT/INSERT/UPDATE/DELETE，**但 events 表只有 INSERT** |
| `platform_readonly` | 全部表 SELECT |
| `platform_outbox_relay` | `outbox` SELECT/UPDATE |
| `platform_saga` | `saga_instances` / `saga_step_log` 全部权限 |
| `platform_external_app` | 预定义存储过程 EXECUTE |

防御核心：`REVOKE UPDATE, DELETE ON TABLE events FROM platform_runtime` + RLS（只建 SELECT/INSERT policy，「UPDATE/DELETE 没有 policy, 等同拒绝」）。

---

## 3. 状态机

| 状态机 | 状态集合 | 关键迁移 |
|---|---|---|
| **Agent**（8 态） | `pending` `running` `awaiting_approval` `approved` `rejected` `compensating` `completed` `failed` | 批准超时**默认 24h**；终止态 = `rejected`/`completed`/`failed` |
| **中心事件总线**（7 态） | `Persisted` `OutboxQueued` `Dispatching` `Delivered` `RetryQueued` `DLQ` `ManualReplay` | `Dispatching→DLQ`（`retry_count > MAX(3)`）；`RetryQueued→DLQ`（24h 未成功） |
| **App 生命周期**（7 态） | `draft` `installed` `upgrading` `healthy` `degraded` `disabled` `rolled_back` | 每次转换产生一条 `app_deployment` 事件 |
| **Saga**（5 态） | `pending` `running` `completed` `compensating` `failed` | step 状态 `success`/`failed`/`compensated` |
| **Outbox**（4 态） | `pending` `in_flight` `sent` `dlq` | |

`admin_audit` 强制 append-only：`CREATE TRIGGER trg_admin_audit_no_update BEFORE UPDATE OR DELETE ... RAISE EXCEPTION 'admin_audit is append-only'`，每小时 cron 跑 `verify_admin_audit_chain()`。

---

## 4. API 端点

### 详细设计 §8.3 路由表（12 组）

公共(3)｜仓库(5)｜Issue(5)｜PR(4)｜Graph(3)｜Agent(6)｜Policy(3)｜Audit(1)｜View(1)｜Webhook(3)｜Coordinate(1)｜MCP(1)｜内部(2)

内部端点 `POST /internal/git/hook/post-receive`、`POST /internal/coord/proc-invoked` 均标 `InternalOnly`。

### Admin API §13.1（6 分组共 45 条）

| 分组 | 条数 |
|---|---|
| App 集群管理 | 12 |
| 中心事件总线管理 | 7（含 SSE `GET /admin/v1/events/stream`） |
| 用户与权限 | 10 |
| 审计与安全 | 6 |
| 系统配置 | 6 |
| 健康与监控 | 4 |

通用约定 6 条：`application/json`（除 SSE）｜`Idempotency-Key` 写操作必填 **24h TTL**｜Rate Limit **500 req/min**｜cursor 分页 `?page=&per_page=` 最大 **200**｜独立 `/admin/v1/openapi.json`

---

## 5. 错误码：6 组 48 个

| 组 | 数 | 样例 |
|---|---|---|
| 通用 | 12 | `validation_failed` `policy_denied` `idempotency_key_conflict` `resource_state_conflict` |
| 数据层 | 7 | `db_deadlock` `db_serialization_failure` |
| 存储过程 / 协调 | 6 | `coord_unknown_proc` `outbox_no_target` `saga_step_timeout` |
| Git | 6 | `git_hook_policy_fail` `git_push_rejected` |
| Agent / AI | 11 | `agent_privilege_escalation` `ai_budget_exceeded` `ai_secret_redacted` |
| 安全 | 6 | `kek_not_configured` `aisec009a_violated` |

HTTP 映射：`context.DeadlineExceeded` → **504**；`context.Canceled` → **499**；default → **500**。
`IsRetryable` 默认返回 **false**，注释逐字：「默认: 未知错误不可重试 (避免放大问题)」。

---

## 6. `diagrams/`（5 个 Mermaid 图）

| 文件 | 关联 REQ / 流程任务 |
|---|---|
| `01-agent-state-machine.md` | `AGT-REQ-001`；任务 62 (UT) / 83 (ST) |
| `02-event-bus-state-machine.md` | `APP-REQ-001/004`、`AISEC-REQ-013`；任务 67 (IT) / 83 (ST) |
| `03-auth-flow.md` | `SEC-REQ-001`/`SEC-REQ-004`；任务 62 / 69 / 83 |
| `04-git-push-flow.md` | `GIT-REQ-005/006`、`GRF-REQ-002`；任务 67 / 69 / 75 |
| `05-app-upgrade-flow.md` | `APP-REQ-007`、`AISEC-REQ-013`；任务 67 / 104 / 105 |

`04` 的 Fail-Closed 结论逐字：「任何一步失败 → 拒绝 push，事务回滚，零数据写入。`GIT-REQ-006` 强约束。」

---

## 7. `engineering/` — 「在哪里写代码」

**14 crate 分层**：

| 层 | crate |
|---|---|
| Layer 0 无业务依赖 | `gitgit-errors`(500 行 ✅ 已就位) `gitgit-config`(800) `gitgit-observability`(1200) |
| Layer 1 领域核心 | `gitgit-core`(2500) `gitgit-proto`(生成) |
| Layer 2 领域引擎 | `gitgit-graph`(3500) `gitgit-policy`(2800) |
| Layer 3 应用服务 | `gitgit-ai`(3000) `gitgit-agent`(4000) `gitgit-app`(3500) `gitgit-git`(4500) |
| Layer 4 binary | `gitgit-server`(5000) `gitgit-admin`(3500) `gitgit-cli`(1500) |

**依赖图 5 条关键观察**：errors 是叶子｜observability 不依赖业务但被所有业务 crate 依赖｜server 依赖 9 crate｜**admin 不依赖 ai/agent/git（独立鉴权域的设计强约束）**｜cli 极简

**依赖反转 2 条**：proto 不应被 core/graph 依赖，proto 置于 Layer 1 由 server/admin 在 binary 层使用。

> 📌 重要对照：14-crate 方案是**设计期规划**，实际实现走了**单 crate**路线（`Cargo.toml` 注释逐字确认：「This is intentionally a single crate, NOT a workspace. The previous 14-crate design is archived in `docs_archive_rust_impl_2026_08_26/`」）。QA-017「Cargo workspace crate 拆分」即为此项。

---

返回 [Home](Home) ｜ 上一篇：[Design-Basic-IPA](Design-Basic-IPA) ｜ 下一篇：[Engineering-Process](Engineering-Process)
