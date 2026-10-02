# Requirements Baseline

主文档：[`docs_archive_rust_impl_2026_08_26/requirements/00-requirements-definition.md`](https://github.com/UlyssesLeoLee/GitGit/blob/dev/docs_archive_rust_impl_2026_08_26/requirements/00-requirements-definition.md) —— **55 节 + ADR 附录，约 1,276 行**。

---

## 1. 五级证据标记

全文强制区分事实与设计：

| 标记 | 含义 |
|---|---|
| `[FACT]` | 有官方/一手来源支撑并标注访问日期的可验证事实 |
| `[UNVERIFIED-FACT]` | 有来源但未经一手验证，不可直接当作确证事实使用 |
| `[INFERENCE]` | 基于已知事实的合理推论，未独立核实 |
| `[PROPOSAL]` | 本项目自己的设计主张，明确不归因于任何竞品 |
| `[TBD]` | 现阶段无法确认，留待后续调研/评审/决策 |

规则原文：禁止把自己的设计构想包装成竞品已有的事实，也禁止为了让文档「看起来完整」而编造未经证实的数字——**性能指标一律标 `[TBD] – Benchmark Required`，而不是凭空给出数字**。

Phase 7 有一条关键限定：Evidence 标签作用于「the requirement's *claim about the world/competitors*」，而非「we propose this」——因此**大多数需求合法地是 `[PROPOSAL]`**。

---

## 2. 55 节结构（逐字标题）

| # | 标题 | # | 标题 |
|---|---|---|---|
| 1 | Executive Summary | 29 | Codex Integration Requirements |
| 2 | Research Methodology | 30 | Intent Commit Requirements |
| 3 | Product Vision | 31 | Semantic Diff Requirements |
| 4 | Product Positioning | 32 | Repository Digital Twin Requirements |
| 5 | Personas | 33 | Emergent Workflow Requirements |
| 6 | Jobs To Be Done | 34 | UX Requirements |
| 7 | Competitive Landscape | 35 | Security Requirements |
| 8 | GitHub Deep Dive | 36 | AI Security Requirements |
| 9 | GitLab Deep Dive | 37 | Permission Requirements |
| 10 | AI Coding Agent Landscape | 38 | Audit Requirements |
| 11 | Competitive Matrix | 39 | Local Deployment Requirements |
| 12 | Gap Analysis | 40 | Cloud Requirements |
| 13 | Product Principles | 41 | Offline/Air-Gapped Requirements |
| 14 | Scope | 42 | Observability Requirements |
| 15 | Non-Goals | 43 | Backup/Recovery Requirements |
| 16 | Core Domain Model | 44 | Performance Requirements |
| 17 | Git Requirements | 45 | Reliability Requirements |
| 18 | Repository Requirements | 46 | Data Ownership / Portability |
| 19 | Collaboration Requirements | 47 | API / MCP / Webhook Requirements |
| 20 | Issue Requirements | 48 | MVP Definition |
| 21 | MR/PR Requirements | 49 | V1/V2/Future Roadmap |
| 22 | CI/CD Requirements | 50 | User Journeys |
| 23 | Artifact Requirements | 51 | Acceptance Criteria |
| 24 | Search Requirements | 52 | Traceability Matrix |
| 25 | Engineering Graph Requirements | 53 | Risk Register |
| 26 | Context Engine Requirements | 54 | Open Questions |
| 27 | AI Gateway Requirements | 55 | Research Sources |
| 28 | Agent Runtime Requirements | — | Appendix: ADR Required List |

---

## 3. 需求 ID 体系

Phase 7 定义 10 个前缀，主文档实际用了 **25 个前缀 / 128 个唯一 ID**：

| 前缀 | 域 |
|---|---|
| `GIT-REQ` | Git-native compatibility |
| `GRF-REQ` | Engineering graph（Node/Edge/Event/Policy/View） |
| `AGT-REQ` | Agent runtime |
| `AI-REQ` | AI Gateway / model routing |
| `CTX-REQ` | Context engine |
| `SEC-REQ` | Security（RBAC/ABAC, agent privilege, audit） |
| `CI-REQ` | CI/CD |
| `UX-REQ` | High-level UX principles |
| `OPS-REQ` | Local-first deployment |
| `CLOUD-REQ` | Cloud-readiness |

Phase 7 未定义但主文档引入的 15 个前缀：`A11Y`(1) `AISEC`(9) `API`(5) `ART`(3) `BKP`(3) `CDX`(4) `DATA`(5) `DIFF`(2) `DTWIN`(3) `ITC`(2) `NFR`(3) `OBS`(3) `REL`(3) `SRCH`(4) `WKFL`(2)。

ID 稳定性规则（逐字）：「IDs are stable once assigned — Phase 8 may renumber for the final document but should carry a mapping back to these Phase 7 IDs so traceability isn't lost.」

⚠️ 口径差异：`phase15-final-audit.md` 与主文档 Phase 16 同步块均称 **126 unique requirement IDs**，而按 `*-REQ-NNN` 正则统计当前主文档为 **128**。文件内无对账说明——引用时建议直接引用原文的 126 并注明该差异。

---

## 4. MVP 原语集合

见 [Architecture](Architecture) 第 6 节的完整表格。核心结论逐字：

> the MVP primitive set is **five**, not ten: **Node, Edge, Event, Policy, View**

---

## 5. MVP 需求数演进

主文档逐字：

> **Revised MVP requirement count:** 45 (Phase 9 baseline) → 37 (Phase 9 revision) → 43 after Phase 13's additions → **45** after Phase 14's IPA-compliance additions (**NFR-REQ-001** and **NFR-REQ-002** [+2], both MVP-timed)

| 步骤 | 变化 | 原文理由 |
|---|---|---|
| Phase 8 → 9 | **45 → 37**（−8，≈18%） | 「7 full demotions + 1 partial narrowing + 1 soft V1-adjacent demotion」，集中在 AI-REQ（−67%）与 DATA-REQ（−100%） |
| Phase 9 → 13 | **37 → 43**（+4 新 ID） | `AISEC-REQ-009`(RT-10) / `UX-REQ-005` / `UX-REQ-007` / `A11Y-REQ-001` |
| Phase 13 → 14 | **43 → 45**（+2） | IPA 非功能要求等级方法论把「无等级」视为与「等级已定、数值待定」不同的缺陷 |
| Phase 15 修正 | 43 → 45 | §48 停留在 43 且漏列 Phase 14 两条 MVP 项，属记账错误（A-1） |

数字有涨有落，每一步增减理由可追溯，不是单向膨胀。

---

## 6. 评审发现处置统计

| 阶段 | 发现数 | 已接受并修复 | 延后 | 驳回 | 需人类决策 |
|---|---|---|---|---|---|
| Phase 11 红队 | 17 | 11 | 3 | 2 | 1 |
| Phase 12 UX 红队 | 9 | 8 | 1 | 0 | 0 |
| **Phase 13 合并** | **26** | **19** | **4** | **2** | **1** |
| Phase 14 IPA 合规 | 9 | 5 | 3 (V1) | 0 | 1 |
| Phase 15 终审 | 3 | 3 | 0 | 0 | 0 |

Phase 13 有一条值得逐字引用：「**No requirement was downgraded in priority or removed from scope as a result of Phase 11/12.**」

### 4 条 Critical 级发现全部已实际修复

| ID | 发现 | 修复 |
|---|---|---|
| **RT-10** | 平台进程被攻陷是未覆盖的威胁模型 | 新增 `AISEC-REQ-009`（DB 角色级 `events` 表 append-only 授权）+ 新增风险 R13。原文：「This is the single most consequential finding of the entire program.」 |
| **RT-14** | MVP 对「直接付账的人」零 AI 成本可见性 | `AI-REQ-002` 拉入 MVP 最小累计支出可见切片 |
| **RT-17** | MVP 可能只交付管道而没有 10 倍时刻 | 由 `UX-REQ-005` 的 MVP 最小固定区域切片承担 |
| **F-1** | `UX-REQ-002` 原文没有可执行的 Stable Skeleton 约束 | Phase 12 §2/§3 **逐字采纳**为 `UX-REQ-005` |

Phase 13 记录了一处多角度收敛：RT-01、RT-17、Phase 12 §9 三个独立角度收敛到同一个修复 `UX-REQ-005`，该单一修复同时处置了 RT-01、RT-09、RT-17、F-1、F-5 五条发现。

---

## 7. 明确排除范围

### §15 Non-Goals（8 条，全部标 `[PROPOSAL]`，原文自述「each item below is a decision, not a placeholder」）

| 非目标 | 裁定 |
|---|---|
| Wiki / freeform documentation product | Out of scope ——「Knowledge belongs in the graph as typed Nodes with real Edges」 |
| 完整项目管理套件（Jira/Linear 级） | 超出 Issue Node 类型 + 其图边 |
| Chat / 实时通讯产品 | Out of scope |
| Codespaces 等价物 | MVP/V1 外，V2 起再议 |
| 完整 Kubernetes 集群管理 | Out of scope ——「Deployment *of* the platform may use K8s; the platform does not become a K8s management product.」 |
| 内建 IDE / 代码编辑器 | Out of scope |
| 微调 / 自托管基础模型 | Out of scope |
| 非 Git 版本控制后端 | Out of scope ——「Contradicts the Git-Native principle by definition.」 |

### Phase 13 §6 明确留在基线范围外（6 条）

Implementation（无代码）· 详细 UI 线框图与原型 · 法律/许可证审查 · Benchmark 实测 · RT-16 的 go-to-market 决策 · 正式 ADR 文档集本身

---

## 8. Phase 14 新增的 6 条需求（IPA 合规）

| ID | 名称 | 落位 | Timing |
|---|---|---|---|
| `NFR-REQ-001` | Availability Grade tier | §45 | **MVP** |
| `NFR-REQ-002` | Performance/Scalability + Operability/Maintainability Grade tier | §44/§42 | **MVP**（仅范围承诺文字，数值仍 `[TBD]`） |
| `NFR-REQ-003` | System Environment/Ecology minimum disclosure | §39 | V1 |
| `SEC-REQ-008` | Network-layer security controls | §35 | V1 |
| `SEC-REQ-009` | Ongoing security risk management process | §35 | V1 |
| `SEC-REQ-010` | At-rest and in-transit encryption of graph and Git object stores | §35 | V1 |

新前缀 `NFR-REQ` 的引入理由逐字：「cuts across REL-REQ/BKP-REQ/OBS-REQ/OPS-REQ rather than belonging to one」。

⚠️ Phase 14 有个必须带上的限定：`ipa.go.jp` 当时不可达，**该文全篇零 `[FACT]`**。

---

返回 [Home](Home) ｜ 下一篇：[Project-Phases](Project-Phases)
