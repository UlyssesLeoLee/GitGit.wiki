# Design — Basic（基本设计书）

位置：`docs_archive_rust_impl_2026_08_26/design/basic-design/`，**全部中文书写**，严格按日本 IPA 共通框架 2013（情報処理推進機構）编写。

IPA 定位：`系统方式设计过程`（P3）的全部 4 活动 + `软件受入过程`（P9）的支持部分。

---

## 1. 文件结构

实际 **20 个 .md** = 1 个 README + 15 个编号正文（`00-` ~ `14-`）+ 4 个附录（A–D）。

⚠️ 文件内并存 4 种互不一致的计数口径（14 / 15 / 16 / 18），详见 [Known-Inconsistencies](Known-Inconsistencies) 第 1 条。仓库根 `README.md` 写的是「16 章正文 + 4 附录（共 20 个文件）」，但正文实际是 15 章（`00-` ~ `14-`）。

---

## 2. 正文逐章索引

| 文件 | 标题 | 主要 H2 |
|---|---|---|
| `00-introduction.md` | 00. 介绍 / Introduction | 0.0 依据宣言｜0.1 目的｜0.2 范围｜0.3 用语定义｜0.4 参考文档｜0.5 设计原则（继承需求定义书 §13）｜0.6 IPA 过程地图｜0.7 本书构成 |
| `01-system-overview.md` | 01. 系统概述 / System Overview | 1.1 系统名称与目标｜1.2 系统定位｜1.3 系统边界｜1.4 运行环境前提 |
| `02-architecture.md` | 02. 系统方式设计 / System Architecture Design | 2.1 逻辑架构｜2.2 部署单位（来自 Phase 10 §4）｜2.3 物理架构｜2.4 存储架构（采用 Phase 10 §1）｜2.5 进程间通信｜2.6 Git 存储实现（采用 Phase 10 §3） |
| `03-functional-design.md` | 03. 功能设计 / Functional Design | **8 个子系统**：3.1 Git Server｜3.2 工程图谱｜3.3 AI 网关｜3.4 上下文引擎｜3.5 Agent 运行时｜3.6 CI/CD｜3.7 安全与访问控制｜3.8 API/MCP/Webhook |
| `04-data-design.md` | 04. 数据设计 / Data Design | 4.1 概念数据模型｜4.2 物理 schema（PostgreSQL）｜4.3 图遍历｜4.4 Git 对象存储｜4.5 数据生命周期｜4.6 数据所有权与可移植性（DATA-REQ） |
| `05-interface-design.md` | 05. 接口设计概述 | 5.1 协议栈总览｜5.2 HTTP API 端点目录｜5.3 Git 协议｜5.4 MCP（V1+）｜5.5 Webhook（V1+）｜5.6 UI 概述 |
| `06-non-functional-design.md` | 06. 非功能设计 | IPA/SEC《非功能要求等级 (2018 改订版)》**6 大项**：6.1 可用性 Grade①｜6.2 性能与扩展性 Grade②｜6.3 运行与维护性 Grade③｜6.4 可迁移性 Grade④｜6.5 安全性 Grade⑤｜6.6 系统环境与生态 Grade⑥｜6.7 App 集群扩展 NFR |
| `07-security-design.md` | 07. 安全设计 | 7.1 认证/授权｜7.2 审计｜7.3 AI 安全（AISEC-REQ）｜7.4 网络安全（SEC-REQ-008）｜7.5 密钥管理（SEC-REQ-005, SEC-REQ-010）｜7.6 信任边界｜7.7 App 沙箱权限边界｜7.8 Admin 独立鉴权域 |
| `08-operations-design.md` | 08. 运维设计 | 8.1 部署｜8.2 备份/恢复（BKP-REQ）｜8.3 监控（OBS-REQ, V1）｜8.4 日志｜8.5 支持与 FAQ｜8.6 V1+ K8s 部署形态 |
| `09-migration-design.md` | 09. 迁移设计（Local → Cloud） | 9.1 迁移场景｜9.2 迁移步骤（以 L→C 1 为例）｜9.3 架构一致性（CLOUD-REQ-001）｜9.4 数据迁移工具｜9.5 兼容性矩阵 |
| `10-acceptance-test-policy.md` | 10. 验收测试方针 | 10.1 测试级别｜10.2 MVP 验收条件｜10.3 验收测试清单｜10.4 发布判定｜10.5 回归测试策略 |
| `11-api-design.md` | 11. API 设计 | 见下方专章 |
| `12-app-group-intercommunication.md` | 12. App 群组信息互通设计 | 见下方专章 |
| `13-app-cluster-and-plugins.md` | 13. App 集群与可热插拔架构 | 见下方专章 |
| `14-admin-ops-ui.md` | 14. 管理员运维界面 | 见下方专章 |

### 附录

| 文件 | 对应 IPA |
|---|---|
| `appendix-a-traceability.md`（40 KB，最大文件） | T-A3-1 方式评价的输出（追溯性矩阵 RTM） |
| `appendix-b-tbd.md` | P3 活动未决项 |
| `appendix-c-ipa-mapping.md` | IPA 过程·交付物对照表 |
| `appendix-d-glossary.md`（25 KB） | 用语集：D.1 IPA 标准术语｜D.2 NFR Grade 6 大项｜D.3 平台专有术语｜D.4 略语｜D.5 命名规约｜D.6 阶段标记 |

---

## 3. Chapter 11 — API 设计

IPA 定位：`P3.A2.T4 研讨接口构成 (详细)`

**6 大原则**：契约优先 (Contract-first)｜可演进 (Evolvable)｜幂等 (Idempotent)｜可观测 (Observable)｜Policy 在前 (Policy-first)｜错误标准化 (Standardized errors)

**协议栈 6 行**：

| 协议 | 路径形态 |
|---|---|
| HTTP(S) REST + JSON | `/api/v{MAJOR}/...` |
| MCP over HTTP/JSON-RPC | `/mcp/v{MAJOR}/...` |
| Git Smart HTTP | `/git/{repo}.git/...` |
| SSH | `git@host:{repo}.git` |
| Webhook | (outbound) |
| CLI (subprocess) | `platform {verb} {target} --flag=...` |

版本策略：「**当前稳定版本：v1**」。

**URI 约定 6 项**：名词复数 kebab-case｜嵌套深度 ≤ 3 层｜ID 用 UUID v7（时间排序）｜集合端点支持过滤｜cursor 分页｜关联端点用 `/relationships/`

**主要端点目录（v1）24 条**覆盖 repos(7) / issues(3) / pulls(3) / graph(3) / agents(3) / agent-runs(1+1) / policies(2) / audit(1) / views(1) / webhooks(1) / healthz(1) / readyz(1)，权限列含 `repo:create`、`pr:merge` + Policy、`agent:invoke` + Policy、`agent:cancel`、`policy:read`、`policy:write`、`audit:read`、`webhook:write`。

**Admin API 端点族**：`/admin/v1/` 统一前缀，13 个子路径（apps / events / users / audit / secrets / security / config / backup / health / metrics / slo / openapi.json），7 项关键不变量 `PROPOSAL-REQ-API-ADMIN-001`~`005`（含：Admin 写操作必须在 `admin_audit` 留痕；关键写操作必须双因素 + 二次确认头）。

**Plugin API 端点族**：`/api/apps/<app_id>/...`，由 Plugin Loader 在 App 安装时按 `app.yaml` 的 `entrypoints.http` 动态注册。

---

## 4. Chapter 12 — App 群组信息互通

**App Group 4 属性**：共同身份（`app_group_id` UUID v7）｜共同数据契约｜共同 Policy 命名空间｜共同审计范围
示例群组：`app_group:acme-cicd`、`app_group:acme-observability`、`app_group:platform-internal`

**模式选择决策表**：

| 场景 | 模式 |
|---|---|
| 多表原子写 | ① 存储过程 |
| 异步通知 | ② LISTEN/NOTIFY |
| 可靠送达外部 | ③ Outbox + Relay |
| 长流程（>1 分钟） | ④ Saga |
| 互斥资源访问 | ⑤ Advisory Lock |

核心立场逐字：「存储过程承担**同步 / 事务性**协调；LISTEN/NOTIFY 承担**快速通知**；Outbox 承担**跨边界可靠投递**；Saga 承担**长流程**。四种模式互补，不互斥。」

**存储过程 4 分类**：`C` Coordination｜`Q` Query｜`T` Transform｜`S` Sync
命名规约：`{verb}_{noun}_{qualifier} (p_param_name IN type, p_actor_id IN uuid, OUT o_result jsonb)`，`verb ∈ {get_, list_, create_, update_, delete_, transition_, merge_, sync_, archive_}`

安全边界逐字：「存储过程必须与 HTTP API 等价安全，绝不能成为 Policy 绕过路径。」

---

## 5. Chapter 13 — App 集群与可热插拔

设计主张逐字：「将"App"从 §12 的"协调对象"**升级为平台一级部署单元**，与 Repository / Agent 平级。」

**4 条关键决定**：「**App 是 Node subtype**（不是独立表）」｜AppInstance 是 Node subtype｜**AppDeployment 是 Event**（不可变）｜App 间依赖用 Edge 表达

**中心事件总线**逐字：「= **PostgreSQL LISTEN/NOTIFY + 现有 §7.6 Outbox + 现有 §7.7 Saga 引擎**的扩展，**不引入新组件**」

**5 条关键不变量**：`REQ-EVT-001` 强一致性（同一 PG 事务）｜`002` 不丢（从 `outbox.processed_at IS NULL` 续传）｜`003` 至少一次（`event_id` 去重）｜`004` 顺序保证（`partition_key` 默认 `producer.app_id`）｜`005` schema 兼容（`schema_ref` 匹配）

**DLQ**：「事件消费失败 N 次（默认 **5 次**，指数退避）后转入 `outbox_dead_letter` 表，触发 `dlq.alert` 事件。」⚠️ 与状态机图的 `retry_count > 3` 冲突，见 [Known-Inconsistencies](Known-Inconsistencies)。

**升级策略 3 种**：rolling（默认，health check 5s → 20% → 5s → 50% → 100%）｜blue-green｜canary（默认 10% 流量，观察 5 分钟）
**回滚触发**：错误率 > `rollback.on_error_rate_above`（默认 5%）｜平均延迟 > baseline 1.5 倍｜事件 DLQ 数量激增

**优雅停机 6 步**：停止接受新请求(503) → 等待 in-flight(最多 30s) → 取消订阅 → flush outbox → 写心跳 `status=draining` → 退出

新增 **11 条 REQ**：`APP-REQ-001`~`APP-REQ-011`

---

## 6. Chapter 14 — 管理员运维界面

设计主张逐字：「管理员运维界面是**独立子进程 + 专用鉴权 + 双因素认证**，与终端用户 UI 物理隔离。」

**独立进程 6 维度对比**：

| 维度 | 终端用户 UI | Admin UI |
|---|---|---|
| 端口 | 3000 | **3001** |
| 鉴权 | OIDC + JWT | **mTLS + 双因素（TOTP / WebAuthn）** |
| 网络可达 | 同网段 | **仅 ops 网络** |
| 角色 | `role:user` | `role:admin`（独立 RBAC 域） |
| 日志 | 普通审计 | **强审计 `admin_audit` + OTel span + SIEM 转发** |
| 进程故障 | — | **不影响**终端用户 |

Local-First（MVP）：主进程 3000 + Admin 子进程 3001；「默认 **禁用** Admin UI（仅在 `local-ops` 模式下启用）」，启用时强制要求 `ADMIN_BOOTSTRAP_TOKEN`。

**6 个页面**：仪表盘｜App 详情页｜中心事件流｜用户与权限｜审计日志｜系统配置

**SEC-REQ-011 独立鉴权边界 6 条**：不同 JWT issuer（`iss=platform-admin` vs `iss=platform-user`）｜不同签名密钥（`ADMIN_JWT_SECRET` / `USER_JWT_SECRET`）｜不同 cookie 域｜不同 RBAC 表（`admin_roles` / `user_roles`）｜双向 403

**关键非功能 5 行**：首屏加载 ≤ 1s(本地)/≤ 3s(Cloud)｜Admin API P99 ≤ 200ms/≤ 1s｜强审计完整性 100%｜故障隔离 崩溃 ≤ 30s 重启｜双因素旁路防御

新增 **5 条 REQ**：`ADMIN-REQ-001`~`ADMIN-REQ-005`

---

## 7. Appendix C — IPA 对照

**6 套对照维度**：

1. 过程级覆盖矩阵（`IPA 共通框架 2013 过程` / `阶段` / `本书覆盖` / `主要交付物`）
2. P3 任务映射（任务 ID `T-A1-1`~`T-A4-4`）
3. P4 任务映射（`T-P4-A1-1`~`T-P4-A1-7`）
4. P5 任务映射（`T-P5-A1-1`~`T-P5-A1-6`）
5. P9 任务映射（`T-A1`~`T-A4`）
6. IPA 以外标准对应 10 项：非功能要求等级 2018 改订版｜信息安全管理策｜ISO/IEC 25010｜W3C Trace Context｜OpenTelemetry｜JSON Schema Draft 2020-12｜JWT (RFC 7519)｜REST (RFC 9110)｜OpenAPI 3.1｜CEL

**过程级覆盖逐行结论**：

| IPA 过程 | 覆盖 |
|---|---|
| P1 系统化计划 | ➖ 不在本书范围 |
| P2 需求定义 | ➖ |
| **P3 系统方式设计** | ✅ **本书主体** |
| P4 软件方式设计 | ✅ |
| P5 软件详细设计 | ✅ |
| P6 软件构建 | ➖ |
| P7 软件单体测试 | 🟡 部分 |
| P8 软件结合测试 | 🟡 |
| **P9 软件受入** | ✅ |
| P10 软件保守过程 | 🟡 |

**C.7 受入基准**：21 个复选框 `[x]`，1 个 `[ ]` 未勾选——「全部章节"人类签核"获取 — **F14-7 缺口**，标注 `[TBD]`」。

---

## 8. 签核状态

基本设计 README 以「⚠️ F14-7 签核状态 (2026-08-23)」开头，声明 **AI 起草 + 未人类签核**。`process/F14-7-signoff-gap.md` 记录了该缺口的背景、受影响签核位、实质影响与建议关闭方案。

v1.1 已由 Ulysses 签署 8 份评审记录模板（commit `b11f6c5`）关闭该缺口，见 [Roadmap-and-Open-Questions](Roadmap-and-Open-Questions)。

---

返回 [Home](Home) ｜ 下一篇：[Design-Detailed-IPA](Design-Detailed-IPA)
