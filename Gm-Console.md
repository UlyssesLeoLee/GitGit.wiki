# Gm-Console

Web 形态的管理控制台。**React 18 + TypeScript + Vite**（不是 Svelte——`docs/plan/v0-tasks.md` T3 写「Svelte 5 基础」指的是桌面壳一侧）。

- 包名：`@gitgit/gm-console`
- 描述（逐字）：`gm-console v0.1 — RGS web admin UI for repos and credential vault.`
- Node：`engines.node >= 18.17`（CI 用 22）

---

## 1. 依赖栈

| 层 | 选型 |
|---|---|
| 视图 | `react ^18.3.1` + `react-dom ^18.3.1` |
| 路由 | `react-router-dom ^6.27.0` |
| 服务端状态 | `@tanstack/react-query ^5.59.0` |
| 客户端状态 | `zustand ^4.5.5` |
| 表单 | `react-hook-form ^7.53.0` + `@hookform/resolvers ^3.9.0` + `zod ^3.23.8` |
| HTTP | `axios ^1.7.7` |
| 构建 | `vite ^5.4.8` + `typescript ^5.6.2` + `tailwindcss ^3.4.13` |
| 测试 | `vitest ^2.1.2` + `@vitest/coverage-v8` + `jsdom` + `msw ^2.4.9` + `@testing-library/*` |
| Lint | `eslint ^8.57.1` + `@typescript-eslint/* ^8.8.1` |

---

## 2. 路由

全部组件经 `React.lazy` 代码分割，`Suspense` fallback 为 `<Loading />`，每条 route 各自包一层 `<ErrorBoundary scope="route:*">`。

| path | 组件 |
|---|---|
| `/` | `Home` |
| `/repos/:name` | `RepoDetail` |
| `/vault` | `Vault` |
| `/vault/:key` | `VaultKeyDetail` |
| `/vault/:key/diff` | `VaultDiff` |
| `/vault/:key/restore` | `VaultRestore` |
| `/settings` | `Settings` |
| `/404` | `NotFound` |
| `*` | `<Navigate to="/404" replace />` |

Topbar 内另有一套同名 `<Routes>` 专供标题渲染，**无 `*` 兜底**。

---

## 3. 组件（11 + barrel）

`AppShell` · `CopyButton` · `EmptyState` · `ErrorBoundary` · `ErrorState` · `Loading` · `LocaleSwitcher` · `Sidebar` · `StatusDot` · `ThemeToggle` · `Toast`（barrel 另导出 `Toasts`）

---

## 4. 状态与 i18n

**zustand store（3 个）**：

| store | 内容 |
|---|---|
| `theme.ts` | `Theme = 'light' \| 'dark' \| 'system'` |
| `locale.ts` | locale 选择 |
| `toasts.ts` | `ToastKind = 'success' \| 'error' \| 'info' \| 'warning'` |

`main.tsx` 在首次 render 前 hydrate 前两者。

**i18n 策略**：
- `Locale = 'zh-CN' | 'en'`，`DEFAULT_LOCALE = 'zh-CN'`
- `Messages` 是**强类型键树**，6 个命名空间：`app` / `home` / `repo` / `vault` / `settings` / `errors`
- 支持函数型值（如 `repoCount: (n: number) => string`）
- 缺 key 时返回 `` `__${key}__` `` 标记，**从不 throw、从不返回 undefined**
- 缺 key 会触发 `t()` 的 runtime warning

---

## 5. API 层

| 文件 | 导出 |
|---|---|
| `client.ts` | `resolveApiBaseUrl()` `toApiError()` `getClient()` `configureClient()` `__resetClientForTests()` |
| `errors.ts` | `ApiError` `NetworkError` |
| `health.ts` | `getHealth()` |
| `repos.ts` | `health()` `listRepos()` `getRepo(name)` `getRepoRefs(name)` `getRepoLog(name)` |
| `vault.ts` | `listKeys()` `getKey(key)` `getVersions(key)` `setVersion(key, body)` `diffVersions(...)` `restoreVersion(key, body)` `deleteKey(key)` |
| `types.ts` | 15 个 interface |

axios 客户端参数：`timeout: 15000`、`validateStatus: () => true`（不自动 throw，统一走 `toApiError`）。

`resolveApiBaseUrl()`：`VITE_API_BASE_URL` 非空则去尾斜杠，否则回退 `'/api'`。

---

## 6. Mock 策略（MSW v2）

`src/mocks/handlers.ts` 有 **11 条 handler**，与后端 `/api/*` 一一对应（health / repos×4 / vault×6）。这保证了前端可完全离线开发与测试。

- 开关：`main.tsx` 判 `__ENABLE_MOCKS__`，来自 `VITE_ENABLE_MOCKS ?? 'true'`
- `onUnhandledRequest: 'bypass'`、`serviceWorker: { url: '/mockServiceWorker.js' }`
- 启动失败降级真实网络并 `console.warn`

⚠️ 默认值是 `true`，即**默认跑 mock**。接真后端要显式 `VITE_ENABLE_MOCKS=false`。

dev proxy：`'/api' → VITE_API_PROXY_TARGET ?? 'http://127.0.0.1:8080'`，`changeOrigin: true`，`secure: false`。

---

## 7. 测试与覆盖率门槛

`tests/unit/` 14 个文件（`it/test` 粗计 ≈ 169）：

`api-client` 17 · `api-endpoints` 14 · `api-errors` 14 · `app-routing` 7 · `clipboard` 9 · `components-basic` 25 · `components-chrome` 24 · `format` 15 · `mocks` 3 · `routes-detail` 11 · `routes-list` 11 · `theme-store` 13 · `toasts` 3 · `translate` 3

覆盖率门槛（`vite.config.ts` 逐字）：

```ts
thresholds: { lines: 70, statements: 70, branches: 60, functions: 70 }
```

`include: ['src/**/*.{ts,tsx}']`；`exclude`：`main.tsx` / `index.css` / `*.d.ts` / `src/mocks/**` / `src/i18n/**`。

⚠️ 上面的 it/test 数是正则粗计（含 helper 内匹配），**不等于** vitest 报告口径。

---

返回 [Home](Home) ｜ 上一篇：[Credential-Vault](Credential-Vault) ｜ 下一篇：[Gm-Desktop](Gm-Desktop)
