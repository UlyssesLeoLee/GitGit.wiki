# Fact Marking

这是本项目最该被继承的规矩。**在读任何 GitGit 文档之前，先读这一页。**

---

## 1. 五级证据标记

| 标记 | 含义 |
|---|---|
| `[FACT]` | 有官方/一手来源支撑并标注访问日期的可验证事实 |
| `[UNVERIFIED-FACT]` | 有来源但未经一手验证（如仅见于第三方聚合站），**不可直接当作确证事实使用** |
| `[INFERENCE]` | 基于已知事实的合理推论，未独立核实 |
| `[PROPOSAL]` | 本项目自己的设计主张，**明确不归因于任何竞品** |
| `[TBD]` | 现阶段无法确认，留待后续调研/评审/决策 |

---

## 2. 两条硬规则（原文）

**规则一**：禁止把自己的设计构想包装成竞品已有的事实。

**规则二**：禁止为了让文档「看起来完整」而编造未经证实的数字——例如**性能指标一律标注 `TBD – Benchmark Required`，而不是凭空给出数字**。

Phase 13 的收尾声明把这条延伸到了 benchmark 上：「**no number is fabricated here either**」。

---

## 3. 各阶段的标记实践差异

不是所有文件都规规矩矩用同一套口径，实际是有演进的：

| 文件 | 实际做法 |
|---|---|
| `phase1-5-research.md` | 首次定义五级；`[UNVERIFIED-FACT]` 是 v1.1 pass **新引入**的，用途是「replace `[FACT]` tags that were previously applied to this kind of claim」 |
| `phase6` ~ `phase13` | 逐字「Tagging convention (inherited unchanged)」 |
| `phase7-elicitation.md` | Evidence 标签作用于「the requirement's *claim about the world/competitors*」——因此**大多数需求合法地是 `[PROPOSAL]`** |
| `phase14-ipa-compliance-review.md` | ⚠️ **全篇零 `[FACT]`**，因 `ipa.go.jp` 被网络策略阻断，无法取得一手来源 |
| `phase15-final-audit.md` | 「Every finding in this document is `[FACT]` — each was produced by a reproducible command against the repository」 |
| `docs/plan/v0-tasks.md` | 规定状态只承认三类证据：① `git log` 中的具体 commit SHA；② 磁盘上实际存在的文件；③ ADR 条款 |

---

## 4. 设计书额外的两个标记

| 标记 | 用在 | 含义 |
|---|---|---|
| `[IMPL]` | 详细设计 | 实现层细节，标注具体工程文件路径（如 `[IMPL] internal/api/http/router.go`） |
| `[TEMPLATE]` | 过程模板 | 必填字段 |

模板体系共 7 种标记：`[TEMPLATE]` / `[OPTIONAL]` / `[REFERENCE]` / `[TBD]` / `[FACT]` / `[PROPOSAL]` / `[IMPL]`。

---

## 5. 为什么这条规矩重要

Phase 11 / Phase 12 / Phase 15 三个阶段存在的唯一目的，就是**防止前面的阶段自说自话**：

- Phase 11 用 17 个角度攻击自己的方案（姿态逐字：「adopt the persona of a genuinely adversarial Red Team Reviewer. **This is not a validation pass.**」）
- Phase 12 攻击 UX（问的是「是否为了"涌现式 UI"破坏了稳定性?」）
- Phase 15 只问一个问题逐字：「**Do the documents actually say what they claim to say, and do they agree with each other?**」

Phase 15 的结果是**确实查出了 3 处记账错误**（A-1 §48 计数过期、A-2 README 未提 Phase 14、A-3 发现数误计），全部已修复。这个「自己查自己确实查出东西」的记录，是本项目标记纪律可信的证据。

同样地，Phase 14 诚实地声明自己一条 `[FACT]` 都没有——这种「主动降级自己可信度」的行为，比多写十条 `[FACT]` 更值得继承。

---

## 6. Wiki 的自我约束

本 GitHub Wiki 是对上述文档的**二手转述**，因此：

- 所有数字、标题、命令、路由均逐字取自源文件，未做四舍五入或概括性改写
- 源文档之间冲突的地方，本 Wiki **并列呈现两边并标注证据位置**，不替源文档裁定对错——全部集中在 [Known-Inconsistencies](Known-Inconsistencies)
- 源文档标注为 `[TBD]` 的事项，本 Wiki 一律保留 `[TBD]`
- 未能核实的项（如未访问 GitHub Actions API 核验 CI 运行记录）明确标注为「文档自述」

---

返回 [Home](Home) ｜ 上一篇：[Testing-and-CI](Testing-and-CI) ｜ 下一篇：[Known-Inconsistencies](Known-Inconsistencies)
