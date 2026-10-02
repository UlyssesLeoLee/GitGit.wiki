# Architecture

本页是**设计期技术选型**（`docs_archive_rust_impl_2026_08_26/architecture/tech-selection.md`，状态 `Accepted (2026-08-19)`）与**当前实现实际状态**的对照。两者并不完全一致，差异见本页末尾与 [Known-Inconsistencies](Known-Inconsistencies)。

---

## 1. 一句话主线

> Rust（edition 2021，MSRV 1.75）+ Tokio + Axum + sqlx + gix（读路径） + shell `git`（写路径）

`design/README.md` 逐字原文：「**主语言选型：** Rust（edition 2021，MSRV 1.75）+ Tokio + Axum + sqlx + gix（读路径） + shell `git`（写路径）」。

---

## 2. 选型决策表

表头逐字为 `维度 | 决策 | 备选 | 状态`（原文无「理由」列，理由在各章展开）：

| 维度 | 决策 | 备选 | 状态 |
|---|---|---|---|
| **主语言** | **Rust（edition 2021，最低 MSRV 1.75）** | Go 1.22+ | 已选定 |
| **异步运行时** | **Tokio 1.x（多线程 runtime）** | smol / async-std | 已选定（Rust 决策的后果） |
| **Web 框架** | **Axum 0.7+（基于 hyper + tower）** | actix-web / Rocket | 已选定 |
| gRPC 框架 | Tonic 0.12+ | grpc-rs | 已选定 |
| **PostgreSQL 驱动** | **sqlx 0.8（compile-time checked queries）** | tokio-postgres / diesel | 已选定 |
| **Git 协议库** | **gix (gitoxide) 0.66+** | libgit2 绑定 / shell git CLI | 已选定 |
| **Git CLI 调用** | **写路径（pack/negotiation）继续 shell `git` 进程** | 全部走 gix | 强约束 |
| 认证 / 凭证 | jsonwebtoken 9.x | josekit | 已选定 |
| 密码哈希 | argon2 0.5+（Argon2id，OWASP 推荐） | bcrypt | 已选定 |
| 加密原语 | RustCrypto 套件（aes-gcm / chacha20poly1305 / sha2 / hmac） | ring / openssl | 已选定 |
| 可观测性 | opentelemetry 0.24+ | 其它 | 已选定 |
| 图遍历查询 | **原生 sqlx + 递归 CTE** | Memgraph | **拒绝** |
| 消息队列（V1+ Cloud） | **PostgreSQL LISTEN/NOTIFY + 现有 outbox** | NATS / Redis Streams | **拒绝** |
| 配置 | figment + serde_yaml | — | 已选定 |
| App 沙箱 | OCI containerd（Agent workspace）/ Wasmtime（V1+ 可选） | — | 已选定 |

### 为什么是 Rust（原文 5 条理由，按重要性排序）

1. 内存安全 + 无 GC —— 引 Phase 10 §2「Memory safety without a GC matters for a process handling untrusted agent input (AISEC-REQ set) and long-running Git/CI workloads.」
2. 生态成熟度
3. 二进制小 + 启动快 —— 逐字：「**Rust 单二进制 ~10-30MB vs Go ~30-50MB**，冷启动 ≤ 5s」
4. 类型系统表达力
5. 错误处理

### 关键拒绝项 6 条

| 被拒 | 理由（逐字） |
|---|---|
| Memgraph 独立部署 | 与「能 PostgreSQL 解决不增加」原则冲突；图遍历用 PG 递归 CTE 已足够 |
| NATS JetStream | 中心事件总线用 PG Outbox + LISTEN/NOTIFY 即可；不引入新组件 |
| MinIO / S3 | 拒绝（暂缓到 V1+）。理由：MVP 本地文件系统足够 —— ⚠️ **V0 实施时已反转**，见 [Credential-Vault](Credential-Vault) |
| Valkey / Redis | 决策缓存用 in-process LRU；不引入独立缓存服务 |
| 自实现 Git 协议 | 禁止为 Rust 原则重复实现成熟高风险 Git 基础设施 |
| 独立 Admin 进程用不同语言 | 所有进程统一 Rust |

### 最强的一条硬约束

> **禁止为「纯 Rust」原则重复实现成熟、高风险的 Git 基础设施。**

具体含义（原文）：写路径（clone / push / fetch / GC）**必须**用 shell `git`——「pack 格式、negotiation、HTTP 协议细节复杂，gix 在这些路径上的成熟度不足」；读路径（commit 遍历、tree 解析、blob 读取、log 格式化）用 gix。

gix 写路径成熟度在对比表中被标为 `[UNVERIFIED-FACT] 仍不够稳定`。

---

## 3. 实施前 QA 检查表：26 项顾虑

[`architecture/qa-checklist.md`](https://github.com/UlyssesLeoLee/GitGit/blob/dev/docs_archive_rust_impl_2026_08_26/architecture/qa-checklist.md) 列出 26 项顾虑，编号 QA-001~026 连续无缺：

| 等级 | 数量 | 代表项 |
|---|---|---|
| 🔴 Critical | 6 | QA-001 F14-7 签核缺口｜QA-002 AISEC-REQ-009(a) DB role 分离 DDL｜QA-003 App 沙箱拒绝授权清单｜QA-004 Plugin Loader 与 Relay 的 leader lock｜QA-005 admin_audit 哈希链 + SIEM 转发｜QA-006 8 个 ADR 待写 |
| 🟠 High | 8 | QA-007 MVP 需求覆盖度验证｜QA-010 sqlx 编译期校验需 CI 有 PostgreSQL｜QA-011 gix 写路径成熟度｜QA-014 中心事件总线的顺序保证 |
| 🟡 Medium | 9 | QA-017 Cargo workspace crate 拆分｜QA-018 MCP 自实现客户端兼容性｜QA-019 长时间运行 Tokio task 内存增长 |
| 🟢 Low | 3 | QA-024 `[IMPL]` 标记的 Rust 代码示例｜QA-025 数据导出/导入验证流程 |

---

## 4. 存储架构决策（Phase 10）

- **单一存储引擎**：`Single storage engine for MVP: PostgreSQL`
- **Reject for MVP**：Memgraph、gRPC、K3s/Kubernetes（本地）、自研 Git server、graph-store + event-log 拆分
- **Defer to V1+**：NATS JetStream、Valkey、pgvector、MinIO/S3、OpenTelemetry、Prometheus、Grafana
- **Not decided**：Rust / Tokio / Axum（Phase 10 时尚未拍板，后续由技术选型文档定为 Rust）

Phase 10 的姿态是逐字引自需求定义书 §46：「act as a **Principal Architect** whose job is to find what can be **deleted or simplified**」，并给出四条中文规则：

1. 能单体解决，不提前微服务化
2. 能 PostgreSQL 解决，不提前增加数据库
3. 能事件解决，不直接形成服务耦合
4. 能标准协议解决，不发明私有协议

---

## 5. 设计目标架构 vs 当前实现

| 设计目标 | 当前实现 | 状态 |
|---|---|---|
| Rust + Tokio + Axum | Rust + Tokio + Axum | ✅ 一致 |
| PostgreSQL + sqlx | `Cargo.toml` **无 sqlx、无 PostgreSQL driver**；`src/` 内无任何 SQL 执行代码 | ❌ 未落地 |
| gix 读路径 | shell out 到系统 `git`（`src/server/subprocess.rs`） | ⚠️ 偏离 |
| shell `git` 写路径 | shell out 到系统 `git` | ✅ 一致 |
| 中心事件总线 + App 集群 + Admin UI | 尚未实现；V0 走的是「本地 vault + Web console + Tauri」路线 | ❌ 延后 |
| 本地文件系统 vault | 已实现（`FileVault`）+ minIO（`MinioVault`） | ✅ 已实现（且超出原「拒绝 MinIO」决策） |

---

## 6. 计划中的系统架构（设计期，供理解全貌）

基本设计书 `03-functional-design.md` 定义 8 个子系统：

1. Git Server
2. 工程图谱子系统（Node / Edge / Event / Policy / View 五原语）
3. AI 网关子系统
4. 上下文引擎子系统
5. Agent 运行时子系统
6. CI/CD 子系统
7. 安全与访问控制子系统
8. API / MCP / Webhook 子系统

### 五原语（Phase 6 存活测试后的裁定）

| 原语 | 裁定 |
|---|---|
| **Node** | MVP ——「Yes — required as the base case.」 |
| **Edge** | MVP ——「directly targets Phase 5's #1 differentiator」 |
| **Event** | MVP ——「directly fixes the O2 failure mode」 |
| **Policy** | MVP ——「lets Agent actions be gated the same way human actions are」 |
| **View** | MVP ——「Yes, once carrying Context's job too.」 |
| Agent | MVP，但**降级为 Node 子类型**，不是结构原语 |
| Action | V1 ——「build as an Event convention for MVP」 |
| Evidence | V1 —— 降级为专门的 Edge 类型 |
| Intent | 作为原语**砍掉**，保留为 Node 类型 |
| Context | 作为独立原语**砍掉**，并入「logged View invocation」 |

详细表述见 [Requirements-Baseline](Requirements-Baseline)。

---

## 7. 可观测性目标架构（设计期）

`observability/` 18 个文件定义了 4 层架构：

```
Layer 1 Application（gitgit-observability 是唯一 OTel 入口）
   → OTLP gRPC :4317
Layer 2 采集层（Collector DaemonSet 每节点 1 副本 + Gateway Deployment 2 副本 tail_sampling）
Layer 3 后端（Prometheus + Alertmanager / Loki / Tempo）
Layer 4 接入（Grafana 看板 + OIDC）
```

8 阶段实施路线，总周期 12.5–16 周，Phase 0（现状 + ADR，1 周）已标 ✅。

⚠️ 该目录的 README 标题写「9 大盘」但列了 10 个编号看板，写「14 YAML」但表列 16 行。

---

返回 [Home](Home) ｜ 上一篇：[Repository-Layout](Repository-Layout) ｜ 下一篇：[Current-Implementation](Current-Implementation)
