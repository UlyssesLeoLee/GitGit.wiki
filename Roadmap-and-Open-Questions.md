# Roadmap and Open Questions

---

## 1. 当前状态

**Baseline v1.0 → v1.1**（Phase 1–13 主程序完成，Phase 14 IPA 合规、Phase 15 终审、Phase 16 收口已并入）。

**实现侧 V0**：11 个工作块中 3 个完整落地（T1 / T2 / T6）、1 个部分落地（T4）、1 个存在但方向已变（ADR-0023）、6 个未落地（T5 / T7 / T8 / T9 / T10 / T11）。详见 [Project-Phases](Project-Phases) 第 5 节。

---

## 2. 范围分层

主文档 §48 定义四层：

| 层 | 定义（逐字） |
|---|---|
| **MVP** | first usable, self-hostable release — the graph substrate, basic Git/collaboration, minimal agent runtime, minimal security |
| **V1** | hardening and completeness — most P1s not already pulled into MVP, plus the domains explicitly deferred as conventions |
| **V2** | Emerging-tier and genuinely deferrable enhancements |
| **Future** | Experimental tier per Phase 5, explicitly not near-term |

MVP 需求数：**45**（Phase 9 的 37 → Phase 13 的 43 → Phase 14 的 45）。

---

## 3. 未决问题全表

Phase 13 §合并清单共 **7 类 31 条**。

### 🔴 需人类决策（仅 1 条真正开放）

**RT-16**（High）——「why would a user choose this over GitHub/GitLab? (switching cost / cold-start graph)」

- 本程序 100+ 需求中**没有对称导入能力**
- 原文逐字：「This is the one finding in the entire disposition log that genuinely cannot be resolved by further analysis.」
- 定性：It is a **go-to-market positioning decision**（先攻新项目/新团队，还是建导入工具争取迁移）
- 两个选项：① 把对称导入作为 V1/V2 需求域；② 在 Non-Goals 明确写明 MVP 面向新项目、接受冷启动图谱成本
- 状态：**v1.1 未处置，仍开放**

### 🔬 Research Needed（8 条）

Gerrit / Argo CD / CodeQL / Sentry 未研究（影响 CI-REQ-006 验收标准）｜Git LFS 竞品平价未独立验证｜`gix` vs `libgit2` 成熟度需实现时复核｜MinIO / Grafana OSS 许可证需 V1+ 采用前重验｜PostgreSQL 单主写入上限需基准｜RT-04 的 GitHub GraphQL 对比基准（NEW）｜RT-13 的大型 monorepo 单次 push 图谱摄入上限（NEW）｜GDPR 保留/删除对不可变 Event log 的要求

### 📊 Benchmark Needed（6 条）

§44 全部 7 类性能项｜BKP-REQ-002 的 RTO/RPO｜REL-REQ-001 的可用性目标｜递归 CTE 默认深度/行数上限（ADR 14）｜RT-04 对比基准｜RT-11 混沌测试期间峰值 RAM/CPU

> 全部 `[TBD] – Benchmark Required`，**没有一个数字被编造**。

### 🎯 Product Decision（11 条）

CLOUD-REQ-004 是否早期发布｜AGT-REQ-006 资源限值默认值｜AGT-REQ-002 默认需人工审批的 Agent 动作｜GRF-REQ-009/010 是否升格为一等原语｜Context 是否物化｜Policy 默认是否同步阻塞｜Draft/WIP PR 与堆叠 PR｜通知/@提及投递｜平台自身许可证/治理（R11）｜架构 fitness-function 是否统一为一条 CI 纪律（NEW）｜**OPS-REQ-004「immediate V1」无强制机制（Phase 13 未解决）**

### 🏗 Architecture Decision（10 条）

云层 Policy 求值模型｜agent/CI 沙箱技术｜`git`/`libgit2`/`gix` 操作边界｜secrets store｜MCP 工具作用域机制｜GDPR 例外路径｜图状态版本化/快照保留压实｜**实现语言（Rust vs 备选）**｜RT-05 的 revisit trigger 措辞（NEW）｜RT-15 的 Gitea/Forgejo embed-vs-build 与 Apache AGE 预实现 ADR（NEW）

### ⚖️ Legal Review（2 条）

GDPR / 删除权｜许可证 / 治理模型（R11）

### 🔒 Security Review（3 条）

AISEC-REQ-009 的 DB 角色修复是否充分——原文建议「**recommend a dedicated security-architecture review before V1 treats AISEC-REQ-009 as closed**」｜CDX-REQ-003 外部 agent 委派任务的溯源完整性｜AISEC 全集需在实现时做独立的红队/渗透性检查

### 🎨 UX Validation（5 条）

Phase 12 §5 渐进披露默认级别须经强制用户测试｜UX-REQ-005 结构化 diff 测试能否自动化（需原型）｜动态区域屏幕阅读器语义（需原型）｜固定区域 MVP 数据提案的真实 persona 验证｜§50 六条 persona journey 仍为 stub

---

## 4. F14-7：人类签核缺口（v1.1 已关闭）

Phase 14 的 F14-7 记录：整个 13 阶段程序**全程没有人类干系人正式签核环节**（「Every one of Phases 1–13 is an AI-research-and-authoring process」），对照 IPA 共通框架的合意过程属于真实缺口。

| 项 | 内容 |
|---|---|
| v1.0 状态 | Needs-human-decision |
| v1.1 处置 | **Closed**——由 Ulysses 签署 `docs/process/templates/{requirements,design,test,release,closure}/` 8 份评审记录模板，commit `b11f6c5` |
| 残留 | `docs/adr/0001-ide-boundary-contract.md` 仍是「⏳ 待签」；Phase 15 明确声明本审计「does not claim to」自行关闭该问题 |

Phase 15 的定性值得逐字引用：

> **a document set auditing itself is not a substitute for a human accountable party accepting it.**

---

## 5. 明确不在范围内的东西

见 [Requirements-Baseline](Requirements-Baseline) 第 7 节：§15 Non-Goals 8 条 + Phase 13 §6 六项（Implementation / UI 线框图 / 法律审查 / Benchmark 执行 / RT-16 决策 / 正式 ADR 文档集）。

---

## 6. 实现侧的下一步候选

按当前代码状态与 QA 清单，最直接的候选（**未经拍板，仅供参考**）：

| 候选 | 依据 |
|---|---|
| 修 CI 门禁（`cargo fmt` 存量 diff + pnpm 顺序） | `CI.md` 自述 8 次 run 全红，实质门禁零验证 |
| 给 `apps/gm-desktop/**` 加 CI 覆盖 | 两条 workflow 的 paths 都不含它 |
| 决定 `migrations/` 是否入库 | 当前 untracked，5 张表无运行时消费者 |
| 对齐 License（Cargo.toml Apache-2.0 vs LICENSE AGPL-3.0） | 未决争议，且 R11「平台自身许可证/治理」本身就在 Legal Review 清单里 |
| 修 README 的失效路径 | README 指向的 4 个目录在 `dev` 上已迁移 |
| 统一「基本设计文件数」计数口径 | 4 种口径并存，见 [Known-Inconsistencies](Known-Inconsistencies) 第 1 条 |
| 兑现 `change_note` 或改 API 契约 | 现在接收但静默丢弃 |

---

返回 [Home](Home) ｜ 上一篇：[Known-Inconsistencies](Known-Inconsistencies)
