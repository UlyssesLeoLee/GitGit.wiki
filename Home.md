# GitGit

> 山寨的 Git —— 但真正在做的是《AI-Native Engineering Platform 需求定义书》

GitGit 的 Git 管理代码版本；这个项目要调研并定义一个更进一步的平台——管理「软件工程状态」本身的版本。它管理的对象不止 Repository / Branch / Commit / Tag，还包括 Requirement、Issue、ADR、PR、Review、Test、CI、Artifact、Release、Deployment、Incident、Agent、AgentRun、Prompt、Skill、Policy 等，最终形成一个可查询的 **Engineering Knowledge Graph**。

本 Wiki 汇总两件东西，请先分清：

| | 内容 | 状态 |
|---|---|---|
| **需求定义 / 设计书** | 走完 13 个主阶段 + 3 个补充阶段的完整需求定义程序 + 日本 IPA 共通框架 2013 基本设计书 / 详细设计书 / 工程过程模型 | Baseline v1.0（Phase 16 后 v1.1），已归档在 [`docs_archive_rust_impl_2026_08_26/`](https://github.com/UlyssesLeoLee/GitGit/tree/dev/docs_archive_rust_impl_2026_08_26) |
| **当前实现（V0）** | 真实可运行的 Rust 单 crate Git HTTP server + 凭据保险库 + Web 控制台 + Tauri 桌面壳 | 在 `dev` 分支，MVP 形态 |

---

## 现在能跑起来的东西

一个 Local-First 的 Git HTTP server（smart HTTP）+ 版本化 Credential Vault：

```bash
cargo build
cargo run -- serve --bind 127.0.0.1:8088 --repos-dir ./repos
cargo run -- init-repo demo --repos-dir ./repos
```

```powershell
pwsh scripts/smoke.ps1 -Bind '127.0.0.1:8088' -RepoName 'demo'
```

完整上手见 [Getting-Started](Getting-Started)。

---

## 快速导航

**想搞懂这个项目是什么**
- [Requirements-Baseline](Requirements-Baseline) —— 55 节需求定义书、需求 ID 体系、MVP 范围演进
- [Architecture](Architecture) —— 技术选型与「为什么是 Rust + shell git」
- [Roadmap-and-Open-Questions](Roadmap-and-Open-Questions) —— 三大护城河、终极判断题、已知未决问题

**想动手**
- [Getting-Started](Getting-Started) —— 工具链、构建、运行、测试
- [Repository-Layout](Repository-Layout) —— 目录地图
- [Current-Implementation](Current-Implementation) —— HTTP 路由 / CLI / 错误信封的完整清单
- [Credential-Vault](Credential-Vault) —— 版本化凭据库、MinIO、JSON sidecar
- [Gm-Console](Gm-Console) / [Gm-Desktop](Gm-Desktop) —— Web 控制台与桌面壳
- [Testing-and-CI](Testing-and-CI) —— 回归三层、baseline、GitHub Actions

**想读文档**
- [Project-Phases](Project-Phases) —— Phase 1–16 全景与 V0 实施阶段
- [Design-Basic-IPA](Design-Basic-IPA) —— 基本设计书 20 文件索引 + IPA 对照
- [Design-Detailed-IPA](Design-Detailed-IPA) —— 详细设计 14 章 + 24 张表 + 状态机 + 48 个错误码
- [Engineering-Process](Engineering-Process) —— 150 任务工程过程模型、9 道 Gate、RACI
- [ADR](ADR) —— 架构决策记录（当前 5 条 + 归档 20 条）
- [Fact-Marking](Fact-Marking) —— `[FACT]` / `[PROPOSAL]` / `[TBD]` 标记纪律
- [Known-Inconsistencies](Known-Inconsistencies) —— 已核实的 31 处文档冲突与代码落差（**读之前建议先看**）

---

## 本项目的两条自我约束

**1. 禁止把设计构想包装成竞品已有的事实。** 全部文档统一使用五级证据标记，性能指标一律 `[TBD] – Benchmark Required` 而非凭空给数字。见 [Fact-Marking](Fact-Marking)。

**2. 红队先行。** Phase 11（17 条红队发现）、Phase 12（9 条 UX 发现）、Phase 14（9 条 IPA 合规发现）、Phase 15（终审）存在的目的，是防止前面的阶段自说自话。Phase 15 确实查出 3 处记账错误并已修正。

---

## 仓库

- 代码仓库：https://github.com/UlyssesLeoLee/GitGit
- 主要分支：`dev`（当前实现与全部文档）、`main`（需求定义期文档）
- 本 Wiki 所有仓库内链接统一指向 `dev` 分支

> 注意：仓库根 `README.md` 仍指向 `docs/requirements/`、`docs/design/` 等路径，这些目录在 `dev` 上已迁移至 `docs_archive_rust_impl_2026_08_26/`（2026-08-26 Rust 实现启动时归档）。详见 [Known-Inconsistencies](Known-Inconsistencies)。
