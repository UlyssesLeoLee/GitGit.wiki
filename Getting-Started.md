# Getting Started

本页所有命令均逐字来自仓库内的 CI 定义、`scripts/*.ps1`、`package.json`，未做任何自创。

---

## 1. 工具链

| 组件 | 版本 | 出处 |
|---|---|---|
| Rust | `1.98.1`（pinned） | [`rust-toolchain.toml`](https://github.com/UlyssesLeoLee/GitGit/blob/dev/rust-toolchain.toml) |
| Rust MSRV | `1.75` | [`Cargo.toml`](https://github.com/UlyssesLeoLee/GitGit/blob/dev/Cargo.toml) `rust-version` |
| Node.js | CI 用 `22`；`engines.node >= 18.17` | `.github/workflows/gm-console.yml`、`apps/gm-console/package.json` |
| 包管理器 | pnpm `9` | `pnpm/action-setup@v4` |
| PowerShell | `#requires -Version 5`（脚本实测环境为 5.1） | `scripts/smoke.ps1` |
| git | 需要（回归测试全程调用真实 git 客户端） | `scripts/smoke.ps1` |
| git-bash | 回归测试层经 `bash.exe` 执行 cargo | `scripts/regression-ut.ps1` |
| curl.exe | IT 层必需（`C:\Windows\System32\curl.exe`）；`jq.exe` 可选 | `scripts/regression-it.ps1` |

`rust-toolchain.toml` 的 pin 理由（逐字）：让本地 `cargo fmt` / `cargo clippy` 产出与 CI 字节一致，「Must be kept in sync with the `dtolnay/rust-toolchain` version in `.github/workflows/rust-backend.yml`」——CI 侧确为 `1.98.1`。

---

## 2. 构建与静态检查

```bash
# CI rust-backend.yml 逐步（逐字）
cargo fmt --all -- --check
cargo clippy --all-targets --locked -- -D warnings
cargo test --bins
cargo test --doc
cargo build --release
```

Lint 规则在 `Cargo.toml` 里是硬约束：

```toml
[lints.rust]
unsafe_code = "forbid"
unused_must_use = "deny"

[lints.clippy]
unwrap_used = "deny"
expect_used = "deny"
panic = "deny"
todo = "warn"
```

测试模块统一在 `#[cfg(test)] mod tests` 顶部加 `#[allow(clippy::unwrap_used, clippy::expect_used, clippy::panic)]` 放行。

---

## 3. 运行 server

```bash
cargo run -- serve --bind 127.0.0.1:8088 --repos-dir ./repos
cargo run -- init-repo demo --repos-dir ./repos
cargo run -- list --repos-dir ./repos
```

### 全部全局 flag 与子命令

| flag | 默认值 |
|---|---|
| `--bind` | `0.0.0.0:8080` |
| `--repos-dir` | `repos` |
| `--vault-file-root` | `.gitgit/vault` |

| 子命令 | 参数 |
|---|---|
| `serve` | 无 |
| `init-repo` | `<name>` |
| `list` | 无 |
| `key` | 嵌套子命令（见下） |

`key` 的 8 个子命令：

| 子命令 | 参数 |
|---|---|
| `set` | `<key> <value>` |
| `get` | `<key>` |
| `delete` | `<key>` |
| `rotate` | `<key> <value>` |
| `versions` | `<key>` |
| `diff` | `<key> --base <i32> --head <i32>` |
| `restore` | `<key> --target-version <i32>` |
| `list-keys` | 无 |

Git smart HTTP 走 `http://admin:admin@host/repos/<name>.git`（V0 硬编码 Basic 账号，见 [Known-Inconsistencies](Known-Inconsistencies)）。

---

## 4. gm-console（Web 控制台，React 18）

```sh
cd apps/gm-console
pnpm install --frozen-lockfile
pnpm dev            # vite，dev 端口 5173，proxy /api → http://127.0.0.1:8080
```

接真实后端（不再走 MSW mock）：

```sh
VITE_ENABLE_MOCKS=false \
VITE_API_PROXY_TARGET=http://127.0.0.1:8080 \
  pnpm dev
```

| script | 命令 |
|---|---|
| `dev` | `vite` |
| `build` | `tsc -b && vite build` |
| `preview` | `vite preview --host`（4173） |
| `lint` | `eslint . --ext .ts,.tsx --report-unused-disable-directives --max-warnings 0` |
| `format` / `format:check` | `prettier --write` / `--check "src/**/*.{ts,tsx,css,md,json}"` |
| `test` / `test:watch` / `test:coverage` | `vitest run` / `vitest` / `vitest run --coverage` |
| `typecheck` | `tsc --noEmit` |

env 变量（`.env.example`）：`VITE_API_BASE_URL`（留空则回退 `/api`）、`VITE_API_PROXY_TARGET`、`VITE_ENABLE_MOCKS`（默认 `true`）。

详见 [Gm-Console](Gm-Console)。

---

## 5. gm-desktop（Tauri 2 + Svelte 5 桌面壳）

```sh
cd apps/gm-desktop
pnpm install
pnpm tauri:dev      # = tauri dev
pnpm tauri:build    # = tauri build
```

| script | 命令 |
|---|---|
| `dev` | `vite` |
| `build` | `svelte-check --tsconfig ./tsconfig.json && vite build` |
| `check` | `svelte-check --tsconfig ./tsconfig.json` |
| `test` / `test:coverage` | `vitest run` / `vitest run --coverage` |
| `lint` | `eslint "src/**/*.{ts,svelte}" "tests/**/*.{ts}"` |
| `tauri:dev` / `tauri:build` | `tauri dev` / `tauri build` |

内嵌 axum server 端口 `127.0.0.1:38080`（`src-tauri/src/state.rs` 的 `DEFAULT_BIND`），vite dev 端口 `5173`（`strictPort: true`）。

`docs/plan/v0-tasks.md` 记录了一项待办：安装 `tauri-cli@^2.0`。

详见 [Gm-Desktop](Gm-Desktop)。

---

## 6. 测试

### 冒烟（真实 git 客户端端到端）

```powershell
pwsh scripts/smoke.ps1                                  # 默认 -Bind 127.0.0.1:8088 -RepoName demo
pwsh scripts/smoke.ps1 -Bind '127.0.0.1:8088' -RepoName 'demo' -SkipBuild
```

它会真的做一遍：build → 起 server → `init-repo` → 等 `/info/refs` 就绪 → `git clone`（带 Basic 账号）→ 提交 → push → feature 分支 → 第二次 clone 并 `git merge --no-ff` → **匿名 push 必须被拒**（否则查 server log 是否出现 `authentication required|401|Unauthorized`）→ teardown → 打印 `gitgit MVP smoke test: PASS`。

环境隔离已内置：`GIT_TERMINAL_PROMPT=0`、`GIT_ASKPASS=true`、`HOME` 指向临时目录、`GIT_CONFIG_COUNT=0`。

### 回归测试三层

```powershell
pwsh scripts/regression.ps1                 # 编排器，默认 tiers = ut,it,st
pwsh scripts/regression.ps1 -Tiers ut,it
pwsh scripts/regression.ps1 -SkipBuild
pwsh scripts/regression.ps1 -ContinueOnFail  # 默认失败即中止
pwsh scripts/regression.ps1 -Utc

pwsh scripts/regression-ut.ps1               # 单元测试层
pwsh scripts/regression-it.ps1               # 接口层（默认 bind 127.0.0.1:18099）
pwsh scripts/regression-st.ps1               # 系统层（包 smoke.ps1）
```

编排器读各 tier 最新日志汇总成彩色表，落 `regression-summary-<stamp>.json`；日志目录 `target/regression-logs/`。退出码 `0`/`1`/`2`。

调试开关会显式转发：环境变量 `DEBUG_REGRESSION_UT` / `_IT` / `_ST` → 对应 tier 的 `-Env:<K> <v>`。

### 推送助手

```powershell
pwsh scripts/ci-push.ps1                 # 推 dev（先断言工作区干净 + 无未推 commit）
pwsh scripts/ci-push.ps1 -Branch feat-x
pwsh scripts/ci-push.ps1 -DryRun
```

它会按改动路径预估命中哪条 workflow 并打印 Actions URL。脚本头部有硬约束注释：「永远不打印 env 内容」。

---

## 7. 文档锚点自检

```powershell
pwsh scripts/check-anchors.ps1
```

扫描 `docs/` 下所有 Markdown 的标题与 `*.md#anchor` 链接，按 GitHub slug 规则校验，输出 `TARGET_FILE_MISSING` / `ANCHOR_MISSING`。⚠️ 该脚本硬编码 `$dir = "D:\GitGit\docs"`，换机器需先改路径。

---

## 8. 上手常见卡点

| 现象 | 原因 |
|---|---|
| `cargo fmt --check` 报大量 diff | CI 首次执行暴露的存量格式问题（见 `.github/CI.md`） |
| IT 层起不来 | 缺 `curl.exe`，或 `cargo.exe` / `bash.exe` 不在 PATH |
| `cargo test` 有 1 个 ignored | `server::vault::tests::minio_vault_e2e_roundtrip`，需真跑 minIO server |
| gm-console 页面数据是假的 | `VITE_ENABLE_MOCKS` 默认 `true`，走 MSW handler |
| Tauri 编译不过 | `docs/plan/v0-tasks.md` 记录该 crate 曾有 7+ 编译错误（见 [Known-Inconsistencies](Known-Inconsistencies)） |
