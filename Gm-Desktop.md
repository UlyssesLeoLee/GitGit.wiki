# Gm-Desktop

本地桌面壳：**Tauri 2 + Svelte 5**。包描述逐字：`Local desktop shell for gitgit MVP (per ADR-0020)`。

---

## 1. 架构要点

[ADR-0020](https://github.com/UlyssesLeoLee/GitGit/blob/dev/docs/adr/0020-v0-gui-tauri-svelte.md) 决策逐字：「采用 Tauri 2 + Svelte 5 单窗口 + axum 同进程 embed + sqlx + PG 18.6 落库的架构」，axum 端口 **38080**。

§3.1 列出的正面后果：

- 「1 个 Rust 进程同时跑 server + GUI 后端，省 1-2 秒启动」
- 「单一 HTTP 边界，前端 / CLI / 调试工具共用」
- 「注册表模式加 provider 不动核心」

`src-tauri/Cargo.toml` 通过 `gitgit = { path = "../../.." }` 依赖父 crate，注释逐字：「does *not* duplicate any vault / config / repo logic」。

---

## 2. 前端

| 项 | 值 |
|---|---|
| 框架 | `svelte ^5.1.0` + `@sveltejs/vite-plugin-svelte ^4.0.0` + `svelte-spa-router ^4.0.1` |
| 表单 / 校验 | `felte ^1.0.18` + `zod ^3.23.8` |
| Tauri JS | `@tauri-apps/api ^2.1.1` + 7 个 plugin（clipboard-manager / dialog / fs / log / notification / opener / shell） |
| dev | vite `5173`（`strictPort: true`），`envPrefix: ['VITE_', 'TAURI_']` |
| build | `target: 'esnext'`、`sourcemap: true` |

### 路由

| path | 组件 |
|---|---|
| `/` | `Home` |
| `/repos` | `Repos` |
| `/repos/:name` | `RepoDetail` |
| `/vault` | `Vault` |
| `/graph` | `Graph`（ADR-0023 从 `apps/desktop` 吸收） |
| `/settings` | `Settings` |
| `*` | `NotFound` |

`onMount` 顺序：`initTheme()` → `await initLocale()` → `Promise.allSettled([refreshServerStatus(), refreshRepos(), refreshVault()])`。

### 组件（6） / store（7） / api（4） / utils（3）

- 组件：`ErrorBoundary` `LocaleSwitcher` `ServerStatusBar` `Sidebar` `ThemeToggle` `ToastHost`
- store：`graph` `locale` `repos` `server` `theme` `toasts` `vault`
- api：`graph.ts`（7 导出）/ `http.ts`（`fetchJson<T>` + `ApiError`）/ `tauri.ts`（25 个 invoke 包装）/ `types.ts`
- utils：`clipboard.ts` `debounce.ts` `format.ts`

i18n 回退链 **active → `'en'` → key**；`t(key)` 是非响应式一次性读取，模板应使用 `{$catalog['key']}`。

---

## 3. Tauri 配置

| 项 | 值 |
|---|---|
| `productName` | `gitgit Desktop` |
| `identifier` | `com.gitgit.desktop` |
| 窗口 | `1280×800`，`minWidth/minHeight 960/600`，`center: true`，`dragDropEnabled: false` |
| 托盘 | `icons/tray.png`，`menuOnLeftClick: true` |
| bundle targets | `msi` / `dmg` / `appimage` / `deb` |
| macOS 最低 | `10.15` |
| `plugins.updater` | `active: false` |
| `plugins.log` | `level: "info"`，Stdout + LogDir（`maxFileSize: 1048576`） |

CSP 逐字节选关键行：

```
default-src 'self'; img-src 'self' data: blob: https://*.tauri.app;
style-src 'self' 'unsafe-inline'; script-src 'self';
connect-src 'self' ipc: http://ipc.localhost http://127.0.0.1:8080 http://127.0.0.1:38080 ws://localhost:5173;
```

---

## 4. 权限模型（capabilities）

`src-tauri/capabilities/default.json`：`identifier: "default"`，`windows: ["main"]`，共 **35 个 core 权限项 + 1 个 fs scope 对象**。

覆盖能力：window（minimize / hide / show / close / set-focus）、app、event、tray、menu、path、log、notification、clipboard-manager（write-text / read-text）、dialog（open / message / ask / confirm）、shell（open）、opener（open-path / open-url / reveal-item-in-dir）、fs（read-text-file / write-text-file / read-dir / exists）。

fs scope 允许 6 个路径：`$APPCONFIG/**`、`$APPDATA/**`、`$APPLOCALDATA/**`、`$DOCUMENT/**`、`$DOWNLOAD/**`、`$HOME/**`。

---

## 5. Tauri commands（30 个）

| 分组 | commands |
|---|---|
| server（5） | `server_status` `start_server` `stop_server` `server_logs` `clear_logs` |
| repos（4） | `list_repos` `repo_detail` `clone_url` `open_repo_in_shell` |
| vault（8） | `vault_list` `vault_get` `vault_set` `vault_rotate` `vault_versions` `vault_diff` `vault_restore` `vault_delete` |
| auth（3） | `get_admin_password_status` `set_admin_password` `clear_admin_password` |
| system（3） | `app_info` `set_clipboard_text` `vault_diagnostics` |
| graph / docs（7） | `graph_load` `graph_list_nodes` `graph_list_edges` `graph_get_node` `graph_stats` `docs_list` `docs_read` |

全部返回 `Result<T, AppError>`，Svelte 侧看到 `{ kind, message, source }`。

### 三个关键模块

| 文件 | 职责 |
|---|---|
| `state.rs` | `ServerManager`（内嵌 axum，ADR-0020 §2.2）/ `VaultHandle`（`Arc<dyn VersionedVault>` → `FileVault`，根在 per-user app config dir）/ `LogBuffer`（`push` / `snapshot(limit)` / `clear`） |
| `graph.rs` | 本地图构建——遍历仓内 `docs/requirements/` 抽取工程图谱原语（ADR-0023 吸收） |
| `commands/repos.rs` | git 操作 shell out 到系统 `git`（**不用 libgit2 / gix**，与 ADR-0002 一致） |

---

## 6. ADR-0023：桌面壳合并

[ADR-0023](https://github.com/UlyssesLeoLee/GitGit/blob/dev/docs/adr/0023-v0-desktop-consolidation.md)（`Accepted (2026-09-26 JST)`）逐字：以 `apps/gm-desktop` 为主干，吸收 `apps/desktop` 的 knowledge-graph 能力作为第 6 个路由 `/graph`，合并完成后 `git rm -r apps/desktop`。

规模记录：`apps/desktop` 1,834 行 / `apps/gm-desktop` 2,529 行。

映射表：

| 原文件 | 落到 |
|---|---|
| `apps/desktop/src-tauri/src/graph.rs`（378 行 + 4 单测） | `src/graph.rs` |
| `commands.rs` 中 7 个 IPC | `src/commands/graph.rs` |
| `src/lib/parser.ts`（234 行） | `src/lib/graph/parser.ts` |
| `api.ts`（152 行） | `api/graph.ts` |
| `store.ts`（159 行） | `stores/graph.ts` |
| `smoke.mjs`（152 行） | `tests/unit/graph-parser.test.ts` |

✅ 全部 4 个前端落点在磁盘上均可验证存在；commit `03bdd7b` 已执行 `git rm -r apps/desktop`。

---

## 7. 测试

`tests/unit/` 5 个文件：`debounce.test.ts`（2 it）· `format.test.ts`（10）· `graph-parser.test.ts`（20）· `i18n.test.ts`（4）· `service.test.ts`（4）。

覆盖率门槛（`vite.config.ts` 逐字）：`lines 70 / functions 60 / statements 70 / branches 55`，注释逐字说明「we surface this in CI logs as a soft warning, not a hard failure」。

⚠️ **桌面壳目前没有任何 CI workflow 覆盖**——两条 workflow 的 `paths` 过滤都不含 `apps/gm-desktop/**`。见 [Testing-and-CI](Testing-and-CI)。

---

返回 [Home](Home) ｜ 上一篇：[Gm-Console](Gm-Console) ｜ 下一篇：[ADR](ADR)
