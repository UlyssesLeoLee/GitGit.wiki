# Testing and CI

---

## 1. 回归测试三层

```
scripts/regression.ps1（编排器）
├── regression-ut.ps1   单元测试层（cargo test）
├── regression-it.ps1   接口层（18 条 baseline endpoint）
└── regression-st.ps1   系统层（包 smoke.ps1）
```

### 编排器

| 参数 | 作用 |
|---|---|
| `-Tiers @('ut','it','st')` | 选层（默认三层全跑） |
| `-SkipBuild` | 跳过构建 |
| `-ContinueOnFail` | 失败继续（默认失败即中止） |
| `-Utc` | 时间戳用 UTC |

逐个 tier 以 `& pwsh.exe -NoProfile -File <script>` 调用，并把 `DEBUG_REGRESSION_UT` / `_IT` / `_ST` 显式转发为 `-Env:<K> <v>`。

产物：`target/regression-logs/<tier>-*.json`，汇总落 `regression-summary-<stamp>.json`，并打印彩色表。退出码 `0`/`1`/`2`。

### UT 层

设 `CARGO_TARGET_DIR = <repo>\target-regression`；要求 PATH 有 `cargo.exe` 与 `bash.exe`；生成临时 `.sh` 以 bash 执行：

```
cargo test --color=never --no-fail-fast --offline
```

stdout/stderr 落 `ut-stdout.log` / `ut-stderr.log`，退出码写 `ut-exitcode.txt`（用文件读码而非 `$proc.ExitCode`）。

正则解析 `test result: ok. N passed; M failed; K ignored` 与逐 test 行，按模块路径前两段分桶，断言 4 个总量 + 每模块 1 个 + `ut.cargo_exit_code.is_zero`。默认 `-TimeoutSec 600`。

### IT 层

默认 bind `127.0.0.1:18099`；seed `alpha` / `beta` 两个 bare 仓；起 server 后 `Wait-HttpReady -Url "$baseUrl/api/health"`。

逐条 endpoint 经 `cmd.exe` + `C:\Windows\System32\curl.exe --noproxy * --silent -o <body.json> -w %{http_code} --max-time 15` 执行，POST/PUT/DELETE 加 `-X <METHOD>`。

### ST 层

默认 bind `127.0.0.1:18098`、repo 名 `regression`、`-TimeoutSec 240`；包 `smoke.ps1`，做 12 条里程碑 `Assert-Match` + PASS marker + 退出码 + `milestone_count >= baseline.st.minAssertions`。

---

## 2. 基线契约

`scripts/regression-baseline.json` 的 `$comment` 逐字：

> "GitGit regression baseline — committed as the 'known-good' contract that scripts/regression-*.ps1 must satisfy. Updating any number here is a deliberate baseline change, not a silent drift; record the rationale in docs/reports/<date>-regression-test/REGRESSION-TEST-REPORT.md."

`schemaVersion: "1.0"` · `capturedAt: "2026-09-20"` · `origin/dev @ 151957d` · `cargo 1.98.1` · `Windows 11 (git-bash + PowerShell 5.1)`

| 段 | 值 |
|---|---|
| `ut.expectedTotal` | 76 |
| `ut.expectedPassed` / `Failed` / `Ignored` | 75 / 0 / 1 |
| ignored 用例 | `server::vault::tests::minio_vault_e2e_roundtrip (requires running minIO server)` |
| `ut.perModule` | `repo::refs` 7 · `repo::store` 6 · `server::api` 17 · `server::auth` 4 · `server::http` 7 · `server::smart` 4 · `server::subprocess` 5 · `server::vault` 12 · `server::vault_versioned` 14 |
| `it` | 18 个 endpoint，含负向用例 |
| `st.minAssertions` | 7 |
| `orchestrator.onFailure` | `abort (continue-on-fail only with -ContinueOnFail flag)` |

### 2026-09-21 回归报告结论

> UT + ST fully green; IT passes 47/47 standalone, flakier under orchestrator due to cross-workspace contention

编排器终态「**76 / 76 cases (UT 14, IT 47, ST 15)**」，暖缓存约 3 分钟。

---

## 3. 冒烟测试（真实 git 客户端）

`scripts/smoke.ps1` 完整序列：

| 步 | 动作 |
|---|---|
| 1 | `cargo build --quiet` → 定位 `target\debug\gitgit.exe` |
| 2 | 建 `repos` 目录 |
| 3 | `Start-Process gitgit serve --bind <Bind> --repos-dir <dir>` |
| 4 | `gitgit init-repo <RepoName>`，断言 `<reposDir>\<name>.git\HEAD` 存在 |
| 5 | 就绪探针：最多 50 次 × 200ms 轮询 `.../info/refs?service=git-upload-pack` 直到 200 |
| 6 | `git clone http://admin:admin@<bind>/repos/<name>.git` → 提交 `hello.txt` → push |
| 6c | `feature` 分支提交 `feature.txt` → push |
| 7 | 第二次 clone → `git fetch origin` → `git merge --no-ff origin/feature`，断言 `feature.txt` 内容与 `git log --oneline -n 5` 匹配 `merge feature` |
| 8 | **负向**：匿名 clone + push 必须失败；否则回查 server log 是否出现 `authentication required\|401\|Unauthorized` |
| 9 | teardown + 打印 `gitgit MVP smoke test: PASS` |

环境隔离已内置：`GIT_TERMINAL_PROMPT=0`、`GIT_ASKPASS=true`、`HOME` → 临时目录、`GIT_CONFIG_COUNT=0`。

---

## 4. GitHub Actions

### `rust-backend.yml`

触发：`push` 到 `[dev, main, feature/gm-console-v0.1, feature/gm-desktop-v0.1]` + `paths: ['src/**','Cargo.toml','Cargo.lock',本文件]`；`pull_request` target `[dev, main]` + 同 paths。
`concurrency: rust-backend-${{ github.ref }}` + `cancel-in-progress: true`。
job `test` = `fmt + clippy + test`，`ubuntu-latest`，`timeout-minutes: 20`。

| step | 命令 |
|---|---|
| Install Rust toolchain | `dtolnay/rust-toolchain@1.98.1`（components: rustfmt, clippy） |
| Cache cargo registry & target | `Swatinem/rust-cache@v2`，`cache-on-failure: true` |
| Check formatting | `cargo fmt --all -- --check` |
| Clippy (deny warnings) | `cargo clippy --all-targets --locked -- -D warnings` |
| Run unit tests | `cargo test --bins` |
| Run doc tests | `cargo test --doc` |
| Build release | `cargo build --release` |

### `gm-console.yml`

触发：`push` 到 `[dev, main, feature/gm-console-v0.1]` + `paths: ['apps/gm-console/**','src/server/api.rs',本文件]`。
job `build` = `typecheck + lint + test + build`，`ubuntu-latest`，`timeout-minutes: 15`。

| step | 命令 |
|---|---|
| Install pnpm | `pnpm/action-setup@v4` version 9（**必须在 setup-node 之前**） |
| Set up Node.js | `setup-node@v4` `node-version: '22'` `cache: 'pnpm'` |
| Install dependencies | `pnpm install --frozen-lockfile` |
| Typecheck | `pnpm typecheck` |
| Lint | `pnpm lint` |
| Unit tests | `pnpm test --reporter=verbose` |
| Coverage gate | `pnpm test:coverage` |
| Format check | `pnpm format:check` |
| Build | `pnpm build`（`VITE_ENABLE_MOCKS: 'false'`） |
| Upload artifacts | coverage（`if: always()`）+ dist（`if: success()`），保留 14 天 |

---

## 5. CI 现状（必读）

[`.github/CI.md`](https://github.com/UlyssesLeoLee/GitGit/blob/dev/.github/CI.md) 自述逐字：

> 落地的是 YAML 定义；实际门禁一次都没跑通（**8 次 run 全红**）

| workflow | run 数 | 首个失败 step |
|---|---|---|
| `rust-backend` | 4（2026-09-20 → 09-25） | `Check formatting` |
| `gm-console` | 4（2026-09-20 → 09-26） | `Set up Node.js` |

根因 1：`cargo fmt --all -- --check` 报仓库级 diff（判为「首次执行暴露的存量问题」）。
根因 2：`setup-node@v4` 的 `cache: 'pnpm'` 在 pnpm 安装之前声明。

结论句逐字：「本仓当前没有任何一道实质 CI 门禁真正跑通过」。

### 4 条已知限制

1. minIO e2e（`#[ignore]`）不在 gate
2. **Tauri 跨平台 build 不在 CI**——两条 workflow 的 `paths` 过滤都没覆盖 `apps/gm-desktop/**`
3. 不跑 component / e2e
4. 实质 gate 零验证

### Secrets

当前两个 workflow 都**不需要** secret；未来 Tauri 签名需 `TAURI_SIGNING_PRIVATE_KEY` / `TAURI_SIGNING_PRIVATE_KEY_PASSWORD` / GH_PAT。

⚠️ `CI.md` 声称 `apps/gm-console/` 下「没有任何 lock 文件」，但 `git ls-files` 核验显示 `apps/gm-console/pnpm-lock.yaml` 与 `apps/gm-desktop/pnpm-lock.yaml` **均已 tracked**。

---

## 6. 单元测试覆盖基线（两份，勿混用）

| 来源 | 日期 | 版本 | 总数 | 通过 | 失败 | 忽略 |
|---|---|---|---|---|---|---|
| `GITGIT-UT-COVERAGE-REPORT.md` | 2026-08-28 | `feature/ide-boundary @ 062c193` | 33 | 33 | 0 | 0 |
| `regression-baseline.json` | 2026-09-20 | `origin/dev @ 151957d` | **76** | 75 | 0 | 1 |

后者 rationale 逐字：「Per ULYS-123 baseline (33 tests) plus 43 tests added by V0 Credential Vault work」。

### 前端测试

| 应用 | 测试文件 | 覆盖率门槛 |
|---|---|---|
| gm-console | `tests/unit/` 14 个 | lines 70 / statements 70 / branches 60 / functions 70 |
| gm-desktop | `tests/unit/` 5 个 | lines 70 / statements 70 / branches 55 / functions 60（CI 中是 soft warning） |

### 已知未覆盖项（`GITGIT-UT-COVERAGE-REPORT.md` §3）

- 无 `tests/` 顶层目录（integration test）→ Phase 2 计划
- `src/cli.rs` / `src/main.rs` / `src/config.rs` / `src/error.rs` **0 个 test**（当时 brief 要求「不动」）
- `src/repo/refs.rs` 的 `read_head` / `read_ref` / `write_ref` 标 `#[allow(dead_code)]`
- HTTP receive-pack 成功路径（POST + 正确 auth）**0 test**
- `http.rs` 的 `not_found` / `bad_request` / `internal_error` / `unauthorized` 4 个 helper 无直接 test

---

返回 [Home](Home) ｜ 上一篇：[Engineering-Process](Engineering-Process) ｜ 下一篇：[Fact-Marking](Fact-Marking)
