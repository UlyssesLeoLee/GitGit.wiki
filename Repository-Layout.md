# Repository Layout

```
GitGit/
├── Cargo.toml                    # 单 crate manifest（非 workspace）
├── Cargo.lock
├── rust-toolchain.toml           # channel = "1.98.1"
├── LICENSE                       # ⚠️ 内容是 AGPL-3.0，与 Cargo.toml 的 Apache-2.0 冲突
├── README.md                     # ⚠️ 文档索引仍指向迁移前的路径
├── GITGIT-UT-COVERAGE-REPORT.md  # 2026-08-28 的单元测试覆盖报告
├── src/                          # Rust 核心（bin + lib 双 target）
├── apps/
│   ├── gm-console/               # React 18 + TS + Vite Web 控制台
│   └── gm-desktop/               # Tauri 2 + Svelte 5 桌面壳
├── migrations/                   # ⚠️ 未 git tracked
├── scripts/                      # 回归测试 / 冒烟 / 推送 / 锚点审计
├── repos/                        # bare 仓库存放目录（含 demo.git）
├── docs/                         # 当前实现期的 ADR / 计划 / 报告
├── docs_archive_rust_impl_2026_08_26/   # 需求定义 + 设计 + 过程模型（全量归档）
├── .github/                      # CI.md + 2 条 workflow
└── target-regression/            # 回归测试专用 CARGO_TARGET_DIR
```

---

## `src/` —— Rust 单 crate

`Cargo.toml` 头注释逐字说明这是刻意为之：「This is intentionally a single crate, NOT a workspace. The previous 14-crate design is archived in `docs_archive_rust_impl_2026_08_26/`.」

同时暴露 `[lib]`（`src/lib.rs`）供 `apps/gm-desktop/src-tauri/` 复用 vault / config / repos / subprocess 逻辑，注释明确「does *not* duplicate any vault / config / repo logic」。

| 文件 | 行数 | 职责 |
|---|---|---|
| `src/lib.rs` | 19 | 库入口，只把 5 个 `mod` 提升为 `pub mod`（cli / config / error / repo / server） |
| `src/main.rs` | 173 | `#[tokio::main]`；`init_tracing` → `build_config` → `build_vault` → 四路 dispatch（`serve` / `init-repo` / `list` / `key`） |
| `src/cli.rs` | 113 | clap 定义：3 个全局 flag + `Command`(4) + `KeyCommand`(8) |
| `src/config.rs` | 113 | 4 个默认值常量、`Config`、`ensure_repos_dir` / `ensure_vault_root`、`repo_path`、`validate_repo_name` |
| `src/error.rs` | 71 | `GitGitError`(9 变体) + `Result<T>` + `From<S3Error>` |
| `src/repo/refs.rs` | 145 | HEAD / ref 读写 |
| `src/repo/store.rs` | 157 | `create_bare_repo` / `list_repos` / `repo_exists` |
| `src/server/mod.rs` | 9 | 7 个子模块 + `pub use http::{build_router, AppState}` |
| `src/server/api.rs` | 1097 | gm-console 用的 REST API + 错误信封 |
| `src/server/http.rs` | 455 | Git smart HTTP 路由与鉴权 |
| `src/server/smart.rs` | 94 | pkt-line 编解码 |
| `src/server/subprocess.rs` | 249 | shell out 到系统 `git` |
| `src/server/vault.rs` | 804 | `Vault` trait、`FileVault`、`MinioVault` |
| `src/server/vault_versioned.rs` | 1246 | `VersionedVault` 子 trait + JSON sidecar 版本时间线 |
| `src/server/auth.rs` | 85 | HTTP Basic |

---

## `apps/gm-console/` —— Web 控制台

| 目录 | 内容 |
|---|---|
| `src/routes/` | `Home` `RepoDetail` `Vault` `VaultDiff` `VaultRestore` `VaultKeyDetail` `Settings` `NotFound` |
| `src/components/` | 11 个展示型组件 + `index.ts` barrel（`AppShell` `CopyButton` `EmptyState` `ErrorBoundary` `ErrorState` `Loading` `LocaleSwitcher` `Sidebar` `StatusDot` `ThemeToggle` `Toast`） |
| `src/api/` | `client.ts` / `errors.ts` / `health.ts` / `repos.ts` / `vault.ts` / `types.ts`（15 个 interface） |
| `src/stores/` | zustand：`theme` / `locale` / `toasts` |
| `src/i18n/` | `zh-CN` + `en`，强类型键树，缺失 key 回退为 `__key__` 标记而非抛错 |
| `src/mocks/` | MSW v2，11 条 handler 与后端 `/api/*` 一一对应 |
| `tests/unit/` | 14 个测试文件 |
| `docs/` | 回归报告 |

## `apps/gm-desktop/` —— 桌面壳

| 目录 | 内容 |
|---|---|
| `src/routes/` | `Home` `Repos` `RepoDetail` `Vault` `Graph` `Settings` `NotFound`（`svelte-spa-router`） |
| `src/lib/` | `api/`（`graph.ts` / `http.ts` / `tauri.ts` / `types.ts`）、`utils/`（clipboard / debounce / format） |
| `src/stores/` | 7 个 store：graph / locale / repos / server / theme / toasts / vault |
| `tests/unit/` | 5 个测试文件 |
| `src-tauri/src/commands/` | 6 个子模块：`auth` `graph` `repos` `server` `system` `vault` |
| `src-tauri/src/` | `lib.rs`（builder / 托盘 / command 注册）、`state.rs`、`error.rs`、`graph.rs` |
| `src-tauri/capabilities/default.json` | 35 个 core 权限 + 6 个 fs scope |

---

## `scripts/`

| 脚本 | 作用 |
|---|---|
| `regression.ps1` | 三层回归编排器（参数 `-Tiers` / `-SkipBuild` / `-ContinueOnFail` / `-Utc`） |
| `regression-ut.ps1` | UT 层：经 bash 跑 `cargo test --color=never --no-fail-fast --offline`，正则解析结果并按模块分桶断言 |
| `regression-it.ps1` | IT 层：seed 两个 bare 仓、起 server、18 条 baseline endpoint 逐条 curl 校验 |
| `regression-st.ps1` | ST 层：包 `smoke.ps1`，12 条里程碑断言 + PASS marker |
| `regression-baseline.json` | 已提交基线契约（76 UT / 18 endpoint / minAssertions 7） |
| `smoke.ps1` | 真实 git 客户端端到端冒烟 |
| `ci-push.ps1` | 推送前断言 + 预估命中 workflow + 打印 Actions URL |
| `check-anchors.ps1` | 文档锚点审计（⚠️ 硬编码 `D:\GitGit\docs`） |
| `lib/regression-common.ps1` | 22 个共享函数（日志、断言、探活、清理） |
| `.archive/` | 已归档的一次性文档修补脚本，与测试无关 |

---

## `docs/`（当前实现期）

| 路径 | 内容 |
|---|---|
| `docs/adr/` | 5 条 ADR：0001 IDE 边界契约 / 0020 Tauri+Svelte / 0021 minIO Vault / 0022 版本化 Vault / 0023 桌面壳合并 |
| `docs/plan/v0-tasks.md` | V0 WBS：11 个工作块（约 10.5 天） |
| `docs/reports/` | 6 份实施报告（2026-08-30 ~ 2026-09-21） |
| `docs/ide-boundary.md` | GitGit 对 IDE / Agent 的能力边界 |
| `docs/ide-boundary-test-checklist.md` | 边界测试检查表 |

## `docs_archive_rust_impl_2026_08_26/`（需求与设计全量）

| 目录 | 内容 |
|---|---|
| `requirements/` | 11 个文件 / 约 4,100 行：`00-requirements-definition.md`（55 节主文档）+ Phase 1–15 各阶段产出 |
| `design/basic-design/` | 20 个文件（README + 00–14 + 附录 A–D） |
| `design/detailed-design/` | 15 个文件（README + 00–13）+ `diagrams/`(5) + `engineering/`(3) |
| `architecture/` | `tech-selection.md` + `qa-checklist.md` + `decisions/`(21 个 ADR) |
| `process/` | `workflow.md`（150 任务模型）+ `role-matrix.md` + `templates/`（12 子目录 / 70 模板） |
| `specs/` | `test-specification.md` |
| `observability/` | 18 个文件（可观测性体系 v1.0） |

---

## `.github/`

| 路径 | 内容 |
|---|---|
| `CI.md` | 中文 CI 现状说明（⚠️ 自述「8 次 run 全红」） |
| `workflows/rust-backend.yml` | `fmt + clippy + test`，ubuntu-latest，20 min |
| `workflows/gm-console.yml` | `typecheck + lint + test + build`，ubuntu-latest，15 min |

⚠️ 两条 workflow 的 `paths` 过滤都**没有覆盖 `apps/gm-desktop/**`**，即桌面壳目前完全没有 CI 门禁。

---

返回 [Home](Home) ｜ 下一篇：[Architecture](Architecture)
