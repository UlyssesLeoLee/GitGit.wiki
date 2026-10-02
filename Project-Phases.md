# Project Phases

整个项目分两段：**需求定义期（Phase 1–16）** 与 **实现期（V0 WBS）**。

---

## 1. 需求定义期全景

```
主程序（Phase 1-13）
Phase 1-5   竞品调研 & Gap 分析     ──▶ phase1-5-research.md
Phase 6     产品原语发现            ──▶ phase6-primitives.md
Phase 7     需求草拟（带ID）        ──▶ phase7-elicitation.md
Phase 8     55节正式需求定义书      ──▶ 00-requirements-definition.md
Phase 9     MVP 精简（最小完整闭环）──▶ phase9-mvp-reduction.md
Phase 10    架构设计（能删就删）    ──▶ phase10-architecture.md
Phase 11    红队评审（自我攻击）    ──▶ phase11-red-team.md
Phase 12    UX 红队评审             ──▶ phase12-ux-review.md
Phase 13    最终基线 Baseline v1.0  ──▶ phase13-final-baseline.md

补充阶段
Phase 14    日本 IPA 标准合规评审    ──▶ phase14-ipa-compliance-review.md
Phase 15    终审验收（一致性核查）  ──▶ phase15-final-audit.md
Phase 16    v1.1 收口（9 条 F14 全闭合）──▶ 内嵌于 phase15 §6 与主文档 §48/§52
```

每个阶段的产出都以独立文件保存、独立提交、经过 PR 走查后合入，任何阶段都可以单独回溯查阅推理过程，**不是一次性生成的「完整幻觉」**。

---

## 2. 各阶段要点

| Phase | 产出文件 | 关键结论 |
|---|---|---|
| **1–5** | `phase1-5-research.md`（424 行） | 能力矩阵 18 行 × 9 产品；「Knowledge graph」行除 Linear/Sourcegraph 为 ⚠️ 外全部 ❌；4 个 Differentiator；43 条去重来源书目（全部 `accessed 2026-08-18`）；GitHub Enterprise 确认 `$21 USD per user/month` |
| **6** | `phase6-primitives.md`（235 行） | 显式链条 Observation → Pattern → Constraint → Primitive → Interaction → Workflow → Platform Capability；10 个候选原语经存活测试裁到 **5 个** |
| **7** | `phase7-elicitation.md`（513 行） | 10 前缀 ID 方案；schema = `ID, Title, Description, Rationale, Priority, Source, Acceptance Criteria, Dependencies, Risks, Evidence tag`；6 条质量门槛 Atomic/Testable/Traceable/Unambiguous/Necessary/Feasible |
| **8** | 主文档 55 节 | 无独立文件，产出物即主文档本身 |
| **9** | `phase9-mvp-reduction.md`（213 行） | 支配原则逐字引自原 spec：「*Minimum Complete Loop, not Minimum Feature Count.*」参考回路 10 步：Repository→Issue→AI Context→Agent Branch→Code Change→CI→AI Review→Human Approval→Merge→Graph Update |
| **10** | `phase10-architecture.md`（244 行） | 姿态逐字引自 §46：「act as a **Principal Architect** whose job is to find what can be **deleted or simplified**」；单一存储引擎 PostgreSQL；Reject for MVP = Memgraph / gRPC / K3s / 自研 Git server |
| **11** | `phase11-red-team.md`（284 行） | 姿态逐字引自 §45：「adopt the persona of a genuinely adversarial Red Team Reviewer. This is not a validation pass.」17 角度 → 17 条发现，一角一条；3 条 Critical |
| **12** | `phase12-ux-review.md`（269 行） | 回答原问题逐字：「**是否为了"涌现式 UI"破坏了稳定性?**」→「no, provided the boundary above is enforced; yes, if it isn't」；边界规则逐字「emergent content changes **what**, never **where**」；Ambient AI 预算检查 80/15/5 |
| **13** | `phase13-final-baseline.md`（328 行） | 26 条发现逐条处置；三大护城河；终极判断题；宣告 Baseline v1.0 |
| **14** | `phase14-ipa-compliance-review.md`（188 行） | 三个框架（非機能要求等級／上流工程共通フレームワーク／情報セキュリティ関連ガイド）；F14-1~F14-9；新增 6 条需求；⚠️ 全篇零 `[FACT]`（`ipa.go.jp` 不可达） |
| **15** | `phase15-final-audit.md`（128 行） | 只问一个问题逐字：「**Do the documents actually say what they claim to say, and do they agree with each other?**」7 项机械检查 C1–C7，3 处缺陷 A-1~A-3 |

Phase 15 的 3 处缺陷：

| ID | 级别 | 缺陷 |
|---|---|---|
| A-1 | Medium | §48 的 MVP 计数与清单过期，漏 Phase 14 的两条 MVP 项 |
| A-2 | Medium | `README.md` 完全未提 Phase 14 |
| A-3 | Low | Phase 11/13 发现数误计（RT-08 漏计、Phase 11 声称 RT-19 实为 RT-17、F-5 漏行），两处误差相互抵消使总数看似正确 |

原文定性：「**All three are bookkeeping errors in summary tables and headline counts.**」

---

## 3. 三大护城河（Phase 13 §4，诚实版）

方法声明逐字：七个维度打分——Competitor Difficulty / User Value / Technical Defensibility / Data Flywheel / Network Effect / Switching Cost（双向）/ AI Advancement Resistance——「**including admitting where a dimension is weak or absent**」。

| # | 护城河 | 裁决逐字 |
|---|---|---|
| 1 | 统一可查询的工程图谱 | 「**Survives as a real moat**, but weaker on Day 1 and stronger the longer a team stays — a retention moat more than an acquisition moat.」 |
| 2 | 真自托管 + 云一致 + Agent 原生执行 | 「**Survives, but only the self-hosting-parity half is genuinely durable**; the "agent-native execution" half is the most AI-advancement-exposed component of any of the three moats and should be understood as time-limited value, not permanent differentiation.」 |
| 3 | 人机统一审计轨迹 | 「**Survives, and is the moat most likely to *strengthen* as frontier models improve**」 |

护城河 1 的 Data Flywheel 判定是「**Yes, and this is the strongest property of this moat.**」，但 Network Effect 是「**No, and this document says so plainly rather than inventing one.**」。

跨护城河诚实检查逐字：「None of the three moats has a genuine network effect — this is the most important honest admission in this section. … This is a **retention-moat portfolio, not an acquisition-moat portfolio**」。

> 📌 本项目自己也有一个 Wiki 上的讽刺：§15 Non-Goals 第一条就是「Wiki / freeform documentation product — Out of scope」，而你现在正在读的这个 GitHub Wiki。

---

## 4. 终极判断题

> **"If GitHub and GitLab shipped 10x better AI tomorrow, why would this product still exist?"**

诚实回答首句逐字：

> it would still exist, but only for the subset of organizations for whom self-hosted control, agent-inclusive audit rigor, and an accumulated engineering graph already matter more than raw AI capability — and it would exist as a smaller, more durable niche than "AI-native platform" positioning implies, not as a mass-market GitHub/GitLab replacement.

最终定位逐字：「**not "better AI than GitHub/GitLab" … but "the same frontier-model quality everyone else has, running against a graph and audit substrate GitHub/GitLab's own product history (15+ years of independently-built Issues/PR/Discussions) makes structurally expensive for them to retrofit."**」

---

## 5. 实现期：V0 WBS

[`docs/plan/v0-tasks.md`](https://github.com/UlyssesLeoLee/GitGit/blob/dev/docs/plan/v0-tasks.md)：
`Plan ID: V0` · `Branch: feature/v0-gui-and-keychain` · `Anchor: gitgit MVP commit 1da5f2c on simplify/2026-08-26-mvp` · `Started: 2026-08-26 17:06 JST` · 「11 个工作块，约 8-10 个工作日」。

| # | 任务 | 工时 | 状态（2026-10-02 核验） |
|---|---|---|---|
| T1 | Tauri 2 脚手架 | 0.5 d | `[FACT]` 已落地，但 `productName` 实为 `"gitgit Desktop"` 与验收的 `"gitgit"` 不一致 |
| T2 | axum 同进程 embed | 0.5 d | `[FACT]` 已落地；验收的 HTTP 200 未复现 → `[TBD]` |
| T3 | Svelte 5 基础 | 1 d | `[FACT]` 桌面侧已落地；⚠️ `apps/gm-console` 是 React 18，非 Svelte |
| T4 | 仓库视图 | 1.5 d | `[FACT]` **部分落地**（列表 + refs + commit graph 在盘；working tree status 与 diff 视图未找到） |
| T5 | PG 18.6 + sqlx | 0.5 d | `[FACT]` **未落地，且该路线与现行代码冲突** |
| T6 | Credential Vault (minIO) | 1 d | `[FACT]` 已落地；但 CLI 真实形态是 `gitgit key set`，非计划中的 `gitai key set` |
| T7 | AI provider 注册表 | 2 d | `[FACT]` **未落地** |
| T8 | remote provider 注册表 | 1.5 d | `[FACT]` **未落地** |
| T9 | AI 评审 UI | 1 d | `[FACT]` **未落地** |
| T10 | MSI 打包 + 烟测 + ADR 收尾 | 0.5 d | `[UNVERIFIED-FACT]` 部分落地；仓内无 `.msi` 产物 → `[TBD]` |
| T11 | minIO 部署前置 | 0.5 d | `[UNVERIFIED-FACT]` 仓内无任何 docker-compose → `[TBD]` |

**总：约 10.5 天（1.5 周强）**。

### 关键路径

```
T1 (Tauri 脚手架) → T2 (axum embed) → T4 (仓库视图)
                                       ↘ T9 (AI 评审 UI)
T11 (minIO 部署) ─┐
T5 (PG/sqlx) ─→ T6 (MinioVault) → T7 (AI provider)
                                → T8 (remote provider)
                         T10 (打包) ← 全部
```

「**T11 必须在 T6 之前完成**（minIO bucket 就绪 → MinioVault 才有写入目标）」。

### 完成标志（证据分级）

该文档规定状态只承认三类证据：① `git log` 中的具体 commit SHA；② 磁盘上实际存在的文件；③ ADR 条款。标签集即 [Fact-Marking](Fact-Marking) 五级。

### 两处矛盾更正（文档自带）

- `A` = T5 的 PG/sqlx 路线与现行代码冲突 → 结论：T5 未落地且当前无 PG 依赖，T8「存 PG」因此无落点
- `B` = T3「Svelte 5」与「不做（out of scope）」列表矛盾 → i18n / 主题切换已随 ADR-0023 §2.4 落地，故从 out of scope 移出

---

## 6. 实施报告时间线（`docs/reports/`）

| 日期 | 报告 | 结论 |
|---|---|---|
| 2026-08-30 | V0-MINIO-MIGRATION-REPORT | docs-only commit，Vault 默认实现 FileVault → minIO，**不动任何 Rust 代码**（「合计 4 个文件操作：2 改 + 2 新增」） |
| 2026-08-31 | T6-MINIO-VAULT-IMPL-REPORT | 新增 `src/server/vault.rs` +685，让 `MinioVault` / `FileVault` 脱离 `unimplemented!()`；补 11 个 unit test + 1 个 `#[ignore]` 集成 test |
| 2026-09-16 | v0-credential-vault-e2e | 「All 5 items implemented + committed」跨两仓把 vault 推到「工业可用」门槛 |
| 2026-09-16 | gitgit-vault-versioning-commit | `VersionedVault` + JSON sidecar，**不引入 PG / sqlx**；`vault_versioned.rs` +660；12 个 unit tests |
| 2026-09-20 | minio-versionId-investigation | 「rust-s3 0.37.2（最新）不暴露 `versionId` API」；决策保留 attachment slot fallback |
| 2026-09-21 | REGRESSION-TEST-REPORT | 「UT + ST fully green; IT passes 47/47 standalone, flakier under orchestrator due to cross-workspace contention」 |

---

返回 [Home](Home) ｜ 上一篇：[Requirements-Baseline](Requirements-Baseline) ｜ 下一篇：[Engineering-Process](Engineering-Process)
