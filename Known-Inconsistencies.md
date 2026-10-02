# Known Inconsistencies

本页汇总**已逐条核实**的文档内部冲突与代码落差。每条都给出两边证据，不替源文档裁定对错——这本身就是 [Fact-Marking](Fact-Marking) 纪律的一部分。

建议在读任何设计文档**之前**先扫一眼本页，否则很容易把互相矛盾的表述当成一致。

---

## A. 设计文档的计数冲突

| # | 冲突 | 证据 A | 证据 B |
|---|---|---|---|
| **1** | basic-design 文件数有 **4 种口径**：14 / 15 / 16 / 18，实际 20 个文件 | `basic-design/README.md:26` 写「14 章正文 + 4 附录」，但同文件表格实列 **15 行**（`00-`~`14-`） | `appendix-c-ipa-mapping.md:8,21,72` 写「16」；`workflow.md:226,292,491` 写「18」 |
| **2** | workflow 阶段数有 **3 种口径**：13 / 15 / 16 | `workflow.md:51` 标题「13 阶段」；表体实列 **16 个分组行** | `workflow.md:543` 合计行「**15 大阶段**」 |
| **3** | 模板子目录数：README 称 14 | 实测 **12** 个子目录、70 个模板文件 | `process/README.md:36` |
| **4** | DB 表数：`engineering/README.md` 称「14 表」 | 实测 `01-data-layer.md` 定义 **20 个表名**（含 2 个 `events` 分区）= 18 张实体表；全 `detailed-design` 目录另加 6 张，合计 **24 张实体表** | — |
| **5** | DLQ 重试次数 | `basic-design/13` 「默认 **5 次**」 | `diagrams/02` `retry_count > 3 (MAX_RETRIES)` |
| **6** | 事件总线表名 | `diagrams/02` 用 `coord_outbox` / `event_dlq` / `event_subscriptions` | 数据层定义 `outbox`；Registry 定义 `event_stream` |
| **7** | Git 读路径库 | `tech-selection.md` 决策为 **gix**（ADR-0002 同） | `detailed-design/06-git-server.md` H2 逐字「6.4 读路径：**libgit2**」；`detailed-design/README.md:35` 写「CLI+**libgit2** 混合」 |
| **8** | 代码语言 | `tech-selection.md` + `crate-map.md` 强制 **Rust**（14 crate） | `08-api-handlers.md` / `11-error-handling.md` 的 `[IMPL]` 块是 **Go** 语法（`cobra.Command`、`errors.Is(...)`、`.go` 路径） |
| **9** | 子系统数 | `appendix-c:139` 写「全部 **6 个**子系统功能」 | 同句括号内列 **8** 个；`03-functional-design.md` §3.1–3.8 也是 8 个 |
| **10** | NFR-REQ 条数 | `appendix-c:137` 称「全部 **3 条** NFR-REQ」 | `basic-design/13:476`、`14:252` 引用 NFR-REQ-004~007 |
| **11** | 可观测性计数 | `observability/README.md` 标题「**9 大盘**」，实列 **10** 个编号看板；写「**14 YAML**」，实列 **16** 行 | — |
| **12** | App 沙箱选型 | `tech-selection.md` 「OCI containerd（Agent workspace）/ Wasmtime（V1+ 可选）」 | ADR-0010（**Accepted**）「App 沙箱采用 **Wasm + WASI**」 |
| **13** | RACI 定义 vs 实际 | `role-matrix.md:22` 定义「A = Accountable（**每行唯一**）」 | `role-matrix.md:39,42` 的 102-108 发布行、127-130 质量行各有 **两个 A** |

---

## B. 仓库与实现层的落差

| # | 冲突 | 证据 A | 证据 B |
|---|---|---|---|
| **14** | **License** | `Cargo.toml:11` → `license = "Apache-2.0"` | `LICENSE:1` → `GNU AFFERO GENERAL PUBLIC LICENSE Version 3` |
| **15** | **README 文档路径失效** | `README.md` 指向 `docs/requirements/`、`docs/design/`、`docs/architecture/`、`docs/process/` | 这些目录在 `dev` 上已迁移至 `docs_archive_rust_impl_2026_08_26/`；`origin/main:docs` 下只有 `requirements` |
| **16** | **gm-console lock 文件** | `.github/CI.md:47-49` 「`apps/gm-console/` 下**没有任何** lock 文件」 | `git ls-files "*pnpm-lock*"` → `apps/gm-console/pnpm-lock.yaml`、`apps/gm-desktop/pnpm-lock.yaml` 均 tracked |
| **17** | **`migrations/` 是否入库** | `docs/plan/v0-tasks.md:60-61` 「`dev` 上**无 `migrations/` 目录**」「该文件**从未被提交**」 | 磁盘上存在 `migrations/20260826120000_v0_gui_keychain.sql`；`git status --porcelain` → `?? migrations/`（**未 tracked**） |
| **18** | **技术选型与实际依赖不符** | `README.md` 写 `Rust + Tokio + Axum + sqlx + gix` | 实际 `Cargo.toml` **无 `sqlx`、无 `gix`**，无 PostgreSQL driver；`src/` 内无任何 SQL 执行代码 → 5 张迁移表无运行时消费者 |
| **19** | **14-crate vs 单 crate** | `engineering/crate-map.md` 规划 14 个 crate（QA-017 仍在追踪） | `Cargo.toml` 逐字「This is intentionally a single crate, NOT a workspace.」 |
| **20** | **MinIO 决策反转** | `tech-selection.md` 关键拒绝项：「MinIO / S3 — 拒绝（暂缓到 V1+）」 | ADR-0021（2026-08-30）：默认实现改为 `MinioVault`，落 `gitgit-vault` bucket |
| **21** | **ADR-0022 表述差异** | ADR-0022 V0.2 称 minIO 服务端 versioning 已「真接」 | 同期（2026-09-20）调研报告称「不真接、保留 attachment slot fallback」——代码层两套路径都在 |
| **22** | **V0 验收措辞** | `docs/plan/v0-tasks.md` T3「Svelte 5 基础」、T6 验收 `gitai key set` | `apps/gm-console` 是 React 18；CLI 真实形态是 `gitgit key set`，无 `gitai` / `gitremote` 子命令 |
| **23** | **`change_note` 被丢弃** | `POST /api/vault/keys/:key/versions` 接受 `{value, change_note?}` | `set_with_version(&key, &body.value)` 的 trait 签名无 note 参数，仅 `tracing::debug!` 记录 |
| **24** | **注释提到的功能不存在** | `cli.rs:56-61` 注释提及 `vault raw-set`；`config.rs:19-20` 提及 `GITGIT_VAULT_BACKEND=minio` | `enum KeyCommand` 8 变体无 `RawSet`；`src/` 内无该环境变量读取代码 |
| **25** | **测试规格书缺章** | `specs/test-specification.md` 声称覆盖「14 章详细设计」 | 目录中缺 §04（Agent 运行时）顶级章节，§03 之后直接跳到 §05 |
| **26** | **CI step 编号错位** | `.github/CI.md` 表格记首个失败为 step 5 / step 3 | yml 实际编号是 4/5/6/7/8（CI.md 把 checkout 另计） |
| **27** | **需求 ID 计数** | `phase15-final-audit.md:33` 与主文档 Phase 16 同步块称 **126 unique requirement IDs** | 按 `*-REQ-NNN` 正则统计当前主文档为 **128**（25 前缀）；文件内无对账说明 |
| **28** | **桌面壳 CI 覆盖缺口** | 两条 workflow 都存在，CI.md 也讨论了 Tauri | `paths` 过滤均**不含** `apps/gm-desktop/**` → 桌面壳零 CI 门禁 |

---

## C. 流程性缺口

| # | 项 | 说明 |
|---|---|---|
| **29** | **F14-7 人类签核缺口** | 整个 13 阶段程序**没有任何人类干系人正式签核环节**。Phase 15 的定性逐字：「**a document set auditing itself is not a substitute for a human accountable party accepting it.**」→ v1.1 已由 Ulysses 签署 8 份评审模板关闭（commit `b11f6c5`），但 `docs/adr/0001` 至今仍是「⏳ 待签」 |
| **30** | **decision-log / risk-register 空表** | `process/decision-log.md` 与 `risk-register.md` 的「本项目实际列表」均标注**待填** |
| **31** | **CI 实质门禁零验证** | `CI.md` 自述 8 次 run 全红；结论句「本仓当前没有任何一道实质 CI 门禁真正跑通过」 |

---

## D. 「不存在的东西」清单

以下内容经检索确认**在仓库中不存在**，避免下次再找：

| 项 | 状态 |
|---|---|
| `docs/requirements/` `docs/design/` `docs/architecture/` `docs/process/` | 已迁移至 `docs_archive_rust_impl_2026_08_26/`（`main` 分支上 `docs/requirements/` 仍在） |
| `phase8-*.md` | 不存在——Phase 8 的产出物就是主文档本身 |
| `requirements/README.md` | 不存在 |
| `tests/` 顶层目录 | 不存在（集成测试仍是 Phase 2 计划） |
| `gitai` / `gitremote` 子命令 | 不存在（V0 T7 / T8 未落地） |
| 根级 `docker-compose*` / `compose.yml` | 不存在（minIO 部署前置无仓内落点） |
| `.gitattributes` | 不存在 |
| README 中的 CI 徽章 | 不存在 |
| `.github/` 下的 PR / issue template | 不存在（`.github/` 内仅 `CI.md` + 2 个 workflow） |
| 「Work / Transaction / Master」DB 三分法 | 设计文档中检索 0 命中；实际分节维度是 6 个功能域 |

---

返回 [Home](Home) ｜ 上一篇：[Fact-Marking](Fact-Marking) ｜ 下一篇：[Roadmap-and-Open-Questions](Roadmap-and-Open-Questions)
