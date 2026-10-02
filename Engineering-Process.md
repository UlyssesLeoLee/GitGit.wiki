# Engineering Process

位置：`docs_archive_rust_impl_2026_08_26/process/`（8 个文件 + `templates/` 12 子目录 70 个模板）。

基于日本 IPA 上流工程共通框架，保留 **76 个 IPA 日文工程术语原文**作为术语对照。

---

## 1. 150 任务模型

`workflow.md` 的 H1 逐字是「工作流文档 / Engineering Workflow (**150 阶段**)」。

⚠️ **阶段数有三种口径**：章节标题写「13 阶段」、表格合计行写「**15 大阶段**」、而表体实际列出 **16 个分组行**。任务数 150 与编号 01-150 本身逐行核实无误。详见 [Known-Inconsistencies](Known-Inconsistencies) 第 2 条。

| 任务范围 | 阶段名 | 任务数 | 关键特征 | IPA 映射 |
|---|---|---|---|---|
| 01-09 | 超上流 | 9 | 业务调研与立项 | P1 系统化计划 |
| 10-21 | 需求定义 | 12 | 9 类需求 + 评审 + Baseline | P2 需求定义 |
| 22-41 | 基本设计 | 20 | 18 文件 + 评审 | P3 系统方式设计 |
| 42-52 | 详细设计 | 11 | 14 文件 + 评审 | P4 + P5 |
| 53-58 | 实现 | 6 | 编码 + SAST + Build + CI | P6 软件构建 |
| 59-65 | 单元测试 | 7 | 计划 + 规格 + 实施 + 批准 | P7 |
| 66-75 | 集成测试 | 10 | 内部/外部/API/DB + 回归 | P8 |
| 76-89 | 系统测试 | 14 | 性能/负载/压力/安全/恢复 | P9 软件受入 |
| 90-95 | 验收测试 | 6 | UAT + 业务场景 + 验收 | P9 软件受入 |
| 96-101 | 迁移 | 6 | 计划 + 演练 + 数据 + 系统 | 迁移过程（特殊） |
| 102-108 | 发布 | 7 | 计划 + 判定 + 部署 + Go-Live + Hypercare | 运用开始 |
| 109-117 | 运维 | 9 | 监视 + 作业 + 备份 + 容量 + 事件 | 运用·保守过程 |
| 118-126 | 维护 | 9 | 变更 + 影响 + CM + 补丁 + 改修 | 运用·保守过程 |
| 127-130 | 质量管理 | 4 | 计划 + 评审 + 评价 + 审计 | 全程并行 |
| 131-144 | 管理 | 14 | PJ/WBS/进度/课题/风险/CM/Deliverable/Review/Meeting/工数/成本/范围/Baseline | 全程并行 |
| 145-150 | 终结 | 6 | 完成 + 交付 + 复盘 + KT + 归档 | 项目终结 |
| **合计** | | **150** | 9+12+20+11+6+7+10+14+6+6+7+9+9+4+14+6 = 150 ✓ | |

---

## 2. 9 道 Gate

格式统一为「进入条件 + 退出条件」，复选框均已勾选（即声明为已满足）。

| Gate | 阶段 | 退出条件要点 |
|---|---|---|
| 2.1 RD | 要件定义 | 全部 37 项 MVP 需求（QA-007）有对应文档位置｜全部 9 条 AISEC-REQ 在需求层定义｜PO + 工程负责人 + 安全审计三方签核（QA-001）｜Phase 15 终审零缺陷 |
| 2.2 BD | 基本设计 | 18 个文件齐全（00-14 + 4 附录）｜Appendix C IPA 对照表覆盖率 100%（**22+1 项**）｜Appendix A 可追溯性 100%｜PO + 工程负责人签核 |
| 2.3 DD | 详细设计 | 14 个文件齐全｜sqlx 编译期 SQL 校验全部通过｜gix 读路径兼容性测试通过（QA-011）｜工程负责人签核 |
| 2.4 Impl | 实现 | cargo build 无 error｜clippy / fmt / test 全通过｜cargo deny（许可证）通过｜SAST / CR 通过 |
| 2.5 UT | 单元测试 | 覆盖率 **≥ 80%**｜全部 UT 用例通过｜缺陷密度 **≤ 1/KLOC** |
| 2.6 IT | 集成测试 | 集成测试规格书 100% 执行｜leader lock 互斥测试通过（QA-004）｜App 升级 rolling 回滚测试通过（QA-013）｜中心事件顺序保证测试通过（QA-014） |
| 2.7 ST | 系统测试 | 全部 ST 用例通过｜性能 benchmark 满足 Provisional 等级（QA-009）｜**72h soak test** 通过（QA-019）｜安全测试通过 |
| 2.8 UAT | 验收测试 | PO 正式签核（QA-001）｜验收证书签发｜**F14-7 缺口补全** |
| 2.9 Release | 发布 | Go-Live 决策（Go/No-Go 会议）｜Hypercare 团队就位｜回滚方案演练通过 |

---

## 3. 责任矩阵（RACI）

`role-matrix.md`：16 行 × 10 角色（PO / BA / EM / TL·SA / 实施 / QA / SRE / DBA / SEC / SM）。
A = Accountable｜R = Responsible｜C = Consulted｜I = Informed

抽样：

| 任务范围 | RACI |
|---|---|
| 22-41 基本设计 | C/C/A/R/I/C/C/C/C/I |
| 42-52 详细设计 | —/—/A/C/R/C/C/C/C/I |
| 96-101 迁移 | C/—/A/C/C/C/**R**/**R**/C/I（运维 + DBA 双 R） |
| 102-108 发布 | **A**/—/**A**/C/C/C/R/C/C/I ⚠️ 两个 A，与「A 每行唯一」定义冲突 |

### 关键决策的签核权（7 条）

需求范围冻结 = PO + EM（任务 21）｜架构选型 = SA + TL｜重大技术变更 = SA + TL + EM｜发布 Go/No-Go = PO + EM + SRE｜安全豁免 = SEC + EM｜**Baseline 化 = EM + SA + PO 三方**｜项目完成 = PO + EM + TL

### 角色兼任约束 4 条（均为**未勾选**复选框）

PO 与 SEC 不能同一人｜TL 与 EM 在小项目可兼任但签核时需明确分离签核权｜QA 与实施不建议同一人｜DBA 在迁移阶段必须独立签核数据完整性

---

## 4. 关键交接物（11 条）

21 Baseline → Git Tag `v1.0-baseline`｜41 BD Review｜52 DD Review｜65 UT Done → CI Artifact｜75 IT Done｜89 ST Done｜95 UAT Done → `templates/test/test-report.md`｜101 Migration Done｜108 Go-Live → `templates/release/107-go-live.md`｜145 PJ Done｜150 Archive

---

## 5. 模板库（12 子目录 / 70 文件）

| 子目录 | 文件数 | 覆盖 |
|---|---|---|
| `upstream/` | 9 | 01-09 超上流 |
| `requirements/` | 1 | `20-requirements-review` |
| `design/` | 5 | `27-report-design` `32-batch-design` `41-bd-review` `49-batch-detailed` `52-dd-review` |
| `implementation/` | 6 | `53-dev-env-checklist` `54-coding-guideline` `55-sast-report` `56-code-review` `57-build-deliverable` `58-ci-pipeline` |
| `test/` | 4 | `test-plan` `test-specification` `test-report` `bug-fix-record`（跨 UT/IT/ST/UAT 四级综合模板） |
| `migration/` | 6 | 96-101 |
| `release/` | 7 | 102-108 |
| `operations/` | 9 | 109-117 |
| `maintenance/` | 9 | 118-126 |
| `quality/` | 4 | 127-130 |
| `management/` | 14 | 131-144 |
| `closure/` | 6 | 145-150 |

**7 种模板标记**：`[TEMPLATE]` 必填｜`[OPTIONAL]` 可选｜`[REFERENCE]` 参考链接｜`[TBD]` 未确定｜`[FACT]` 可验证事实｜`[PROPOSAL]` 本项目主张｜`[IMPL]` 实现层细节

**设计理念**逐字：「模板简短（**80-150 行**），可作为 git 友好的 PR 单元」。

⚠️ `process/README.md` 写「共 14 子目录」，实测 12 个。

---

## 6. 测试规格书

`specs/test-specification.md`（37 KB，状态 `v1.0 draft (2026-08-23, AI 起草)`）：

- 范围逐字：「覆盖 14 章详细设计的全部可测单元 + MVP 37 项需求 + SEC-REQ 集合 + NFR-REQ 集合。粒度到"可执行的测试用例"（TC-NNN），但不包含具体测试代码」
- **14 个用例 ID 前缀**：`TC-DL` `TC-GE` `TC-PE` `TC-AR` `TC-AI` `TC-GIT` `TC-ACO` `TC-API` `TC-SEC` `TC-OBS` `TC-ERR` `TC-APP` `TC-ADM` `TC-NFR`
- 严重度 4 级 P0-P3；测试级别 4 级 UT/IT/ST/UAT
- **3 条强制规则**：「**MVP 37 项需求 100% 覆盖**：每条 MVP 需求至少 1 个 ST 用例 + 1 个 IT 用例」／「**AISEC-REQ 集合强制覆盖**：所有 AISEC-REQ-NNN 至少 1 个 ST 安全用例 + 自动化回归」／「**测试资产复用**：所有 ST 用例需在 CI 中可重复执行」
- AI 网关安全套件基于 **OWASP LLM Top 10**
- ⚠️ 目录中缺 §04（Agent 运行时）的顶级章节，编号从 §03 直接跳到 §05

---

## 7. 其余过程文件

| 文件 | 内容 |
|---|---|
| `role-matrix.md` | RACI 矩阵 |
| `decision-log.md` | 决策日志（⚠️ 「本项目实际决策列表」标注**待填**） |
| `risk-register.md` | 风险登记（⚠️ 「本项目当前风险列表」标注**待填**） |
| `glossary.md` | 过程角色 / 阶段术语 / 管理术语 / 签核术语 / IPA 用语简表 |
| `writing-plan.md`（28 KB） | 写作计划书 12 节，含 §6 成本管理（**AI 协作 token 单位**） |
| `F14-7-signoff-gap.md` | 人类签核缺口专档 |

---

返回 [Home](Home) ｜ 上一篇：[Project-Phases](Project-Phases) ｜ 下一篇：[Testing-and-CI](Testing-and-CI)
