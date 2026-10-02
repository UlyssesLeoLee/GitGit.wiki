# ADR

两套并存：当前实现期的 5 条（`docs/adr/`）+ 归档设计期的 20 条（`docs_archive_rust_impl_2026_08_26/architecture/decisions/`）。

归档那套遵循 [Michael Nygard 格式](https://cognitect.com/blog/2011/11/15/documenting-architecture-decisions)，命名规约 `NNNN-short-kebab-case.md`，状态机为 `Proposed` → `Accepted` → `Deprecated` / `Rejected` / `Superseded by ADR-NNNN`，流程 5 步：提出 → 评审 → 决策 → 落地 → 归档。

---

## 1. 当前实现期 ADR（`docs/adr/`）

### ADR-0001 —— IDE 边界契约

- 状态：`🟡 草案 v0.1`（签批 `⏳ 待签`，2026-08-26）
- 决策一句话：**GitGit 对任何 AI Agent / IDE 来说就是标准 Git。任何「理解 AI / IDE 概念」的 PR 必拒。**
- §2.1 列出 12 项「不应拥有」：Issue 面板 / Task 面板 / AI Chat / RAG / Knowledge Graph / Code Review Workflow / CI/CD 编排 / Web UI 等
- §2.2 列出 14 项「可以拥有」，§2.3 允许提供「代码智能底座」
- 配套文档：`docs/ide-boundary.md`、`docs/ide-boundary-test-checklist.md`

⚠️ 这是**唯一一条未签批**的 ADR，状态与 [Known-Inconsistencies](Known-Inconsistencies) 里的 F14-7 签核缺口直接相关。

### ADR-0020 —— V0 GUI：Tauri + Svelte

- 状态：`Accepted (2026-08-26)` / `Revised (2026-08-30 — Credential Vault → minIO)`
- 决策：Tauri 2 + Svelte 5 单窗口 + axum 同进程 embed + sqlx + PG 18.6 落库，axum 端口 38080
- 被 `migrations/*.sql` 头部注释（`Per ADR-0020 §2.6`）引用

### ADR-0021 —— V0 Credential Vault 改用 minIO

- 状态：`Accepted (2026-08-30 15:42 JST)`
- 决策：Credential Vault V0 默认实现改为 `MinioVault`（minIO S3 兼容对象存储），落 `gitgit-vault` bucket；`FileVault` 降级 fallback，`WindowsVault` 暂不实现
- 正面后果逐字：「跨节点访问原生支持（V1+ 多机部署无重写）」「备份 / 版本化 / 审计 内建，省 5+ 个自建组件」
- 被 `src/error.rs:58`（`per ADR-0021`）引用

### ADR-0022 —— 版本化 Credential Vault

- 状态：`Accepted V0.2 (revised 2026-09-20 JST; V0 Accepted 2026-09-16 18:00 JST)`
- 决策：新增子 trait `VersionedVault` + JSON sidecar 元数据层
- 正面后果逐字：「不破 V0 单 crate + 零原生依赖边界」「`Vault` 9 unit test 不退化（新 trait 平行，不改 `Vault` 接口）」
- 实现细节见 [Credential-Vault](Credential-Vault)

### ADR-0023 —— 桌面壳合并

- 状态：`Accepted (2026-09-26 JST)`
- 决策：以 `apps/gm-desktop` 为主干吸收 `apps/desktop` 的 knowledge-graph 能力
- 详见 [Gm-Desktop](Gm-Desktop)

---

## 2. 归档设计期 ADR（20 条）

### Accepted 11 条（0001–0011，2026-08-19 / 08-20）

| # | 决策 |
|---|---|
| 0001 | 采用 Rust 作为主语言 |
| 0002 | Git 读路径用 gix，写路径用 shell `git` |
| 0003 | 采用 PostgreSQL 单一存储（不引入 Redis / NATS / Memgraph 等） |
| 0004 | App 一级化与中心事件总线（不引入独立 Service Mesh） |
| 0005 | Admin 运维界面独立子进程 + 独立鉴权域 |
| 0006 | 采用 OCI 容器化（Docker / containerd）+ K8s 用于 V1+ Cloud |
| 0007 | 密钥管理用 Vault / KMS（不在 DB 直接存明文） |
| 0008 | Plugin / App Manifest Schema（`app.yaml`）与版本兼容策略 |
| 0009 | SIEM 适配策略（wal2json → Kafka / Vector / 直接 webhook） |
| 0010 | App 沙箱采用 Wasm + WASI |
| 0011 | 可观测性平台采用 OpenTelemetry + Prometheus + Loki + Tempo + Grafana |

### Proposed 8 条（0012–0019，2026-08-23）

| # | 决策 |
|---|---|
| 0012 | gix 读路径与 shell `git` 写路径的模块边界 |
| 0013 | Agent Workspace 容器标准 — OCI / containerd vs Docker-only |
| 0014 | WebAuthn 凭证库选型（V1+ Cloud Admin 双因素） |
| 0015 | SIEM 适配器（`admin_audit` / events 转发） |
| 0016 | OpenTelemetry Collector 部署模式 |
| 0017 | HashiCorp Vault 集成细节（MVP 本地文件 / V1+ Vault KV v2） |
| 0018 | OCI Plugin 包格式（App / Plugin Image Manifest schema） |
| 0019 | ADR 编号体系化收尾（0012-0018 批次） |

✅ QA-006 记录的「8 个 ADR 待写」与这 8 条 Proposed 状态 ADR 数量一致。

---

## 3. ADR 与 QA 的交叉

`qa-checklist.md` 中与 ADR 直接相关的顾虑：

| QA | 级别 | 内容 |
|---|---|---|
| QA-006 | 🔴 | 8 个 ADR 待写 → 对应上表 8 条 Proposed |
| QA-011 | 🟠 | gix 写路径成熟度（gitoxide）→ 对应 ADR-0002 的强约束 |
| QA-014 | 🟠 | 中心事件总线的顺序保证 → 对应 ADR-0004 |
| QA-021 | 🟡 | Admin UI 鉴权域分离的具体测试 → 对应 ADR-0005 |
| QA-026 | 🟢 | OCI Plugin Image Manifest Schema 标准化 → 对应 ADR-0018 |

⚠️ 两处待解冲突：`tech-selection.md` 的沙箱选型是「OCI containerd / Wasmtime」，ADR-0010 是「Wasm + WASI」；详细设计 `06-git-server.md` 写读路径用 `libgit2`，与 ADR-0002 / `tech-selection` 的 gix 冲突。详见 [Known-Inconsistencies](Known-Inconsistencies)。

---

返回 [Home](Home) ｜ 上一篇：[Gm-Desktop](Gm-Desktop) ｜ 下一篇：[Requirements-Baseline](Requirements-Baseline)
