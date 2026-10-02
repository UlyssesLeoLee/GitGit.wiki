# Current Implementation

当前 `dev` 分支上的真实实现面。以下路由、命令、常量均逐字取自源码。

---

## 1. 总装

```rust
// src/server/http.rs
pub fn build_router(state: AppState) -> Router {
    let api = crate::server::api::build_api_router();
    Router::new()
        .route("/repos/*key", get(handle_repo_any).post(handle_repo_any))
        .nest("/api", api)
        .with_state(state)
}
```

两个命名空间：`/repos/*key` 是 Git smart HTTP（给 git 客户端），`/api/*` 是 gm-console 用的 REST。

---

## 2. Git smart HTTP

单一通配路由，按 `key.split_once('/')` 拆出 tail 后分派：

| 方法 | 路径 | 处理函数 | 说明 |
|---|---|---|---|
| GET | `/repos/<name>.git/info/refs?service=git-upload-pack` | `serve_info_refs` | 读侧 refs 广播，`application/x-git-upload-pack-advertisement` |
| GET | `/repos/<name>.git/info/refs?service=git-receive-pack` | `serve_info_refs` | 写侧 refs 广播，`application/x-git-receive-pack-result` 对应的 advertisement 类型 |
| POST | `/repos/<name>.git/git-upload-pack` | `serve_rpc` | fetch / clone 请求体 |
| POST | `/repos/<name>.git/git-receive-pack` | `serve_rpc` | push 请求体，**先 `require_basic`** |

三者统一带 `Cache-Control: no-cache`；401 固定带 `WWW-Authenticate: Basic realm="gitgit"`。

**Git 操作一律 shell out** 到系统 `git`（`src/server/subprocess.rs`），不在 Rust 内实现 pack / negotiation——这正是技术选型里那条硬约束的落地。

---

## 3. REST API（`/api`，gm-console 消费）

| 方法 | 路径 | 处理函数 | 说明 |
|---|---|---|---|
| GET | `/health` | `health` | `status` / `version` / `backend:"versioned"` / `vault_online` |
| GET | `/repos` | `list_repos` | 全部 bare repo 摘要；单个失败只 warn 跳过 |
| GET | `/repos/:name` | `get_repo` | refs + log(20) + head |
| GET | `/repos/:name/refs` | `get_repo_refs` | `git show-ref` |
| GET | `/repos/:name/log` | `get_repo_log` | `git log --pretty=format:%H%x00%s -n 20` |
| GET | `/vault/keys` | `list_vault_keys` | key 列表 + 版本数，过滤 `_` 前缀内部目录 |
| GET | `/vault/keys/:key` | `get_vault_key` | 明文 value + 当前版本元数据 |
| DELETE | `/vault/keys/:key` | `delete_vault_key` | 成功返回 204 |
| GET | `/vault/keys/:key/versions` | `get_vault_versions` | 完整版本时间线 |
| POST | `/vault/keys/:key/versions` | `post_vault_version` | 体 `{value, change_note?}`；空 value → 400 |
| GET | `/vault/keys/:key/diff` | `get_vault_diff` | query `?base=&head=` |
| POST | `/vault/keys/:key/restore` | `post_vault_restore` | 体 `{target_version}`；`< 1` → 400 |

⚠️ **V0 不对 `/api/*` 做鉴权**：`auth_optional(_headers)` 是预留 no-op（标注 `#[allow(dead_code)]`）。真正的鉴权只在 Git smart HTTP 的 push 路径上（HTTP Basic）。

---

## 4. 错误信封

响应体形状：`{ "error": String, "code": Option<&'static str> }`（`code` 为 `None` 时不序列化）。

| `GitGitError` 变体 | HTTP | `code` |
|---|---|---|
| `InvalidRepoName` | 400 | `invalid_repo_name` |
| `InvalidReposDir` | 404 | `repos_dir_missing` |
| `Unauthenticated` | 401 | `unauthenticated` |
| `Http(msg)` 含 `must` / `invalid` | 400 | `bad_request` |
| `Http(_)` 其他 | 500 | — |
| `Vault(_)` | 502 | `vault_error` |
| 其他 | 500 | — |

`GitGitError` 共 9 变体：`InitRepo` / `InvalidReposDir` / `InvalidRepoName` / `GitSubprocess` / `GitExit` / `Http` / `Unauthenticated` / `Io` / `Vault`。
`VaultError` 4 变体，`VersionedVaultError` 6 变体（`InvalidVersion` / `VersionNotFound` / `NoHistory` / `Io` / `Serde` / `Vault`）。

---

## 5. 认证现状

V0 的 HTTP Basic 是**硬编码** `admin` / `admin`（`src/server/auth.rs` + `src/config.rs` 的 `ADMIN_USER` / `ADMIN_PASS` 常量）。

桌面壳侧提供了「设置 admin 密码」的 IPC（`get_admin_password_status` / `set_admin_password` / `clear_admin_password`），UI 镜像到 vault key `gitgit.password`，但**服务端 Basic 校验仍走硬编码常量**——这是已记录的落差，见 [Known-Inconsistencies](Known-Inconsistencies)。

---

## 6. 数据库

`migrations/` 下仅一个文件 `20260826120000_v0_gui_keychain.sql`（92 行，⚠️ **未 git tracked**），文件头逐字：

```sql
-- V0 migration: GUI + keychain + AI/remote registry
-- Per ADR-0020 §2.6. Reversible by `sqlx migrate revert`.
```

| 表 | 用途 | 关键约束 |
|---|---|---|
| `ai_call_cache` | AI 调用缓存 | `diff_hash`/`prompt_hash` CHAR(64)，索引 `(diff_hash, provider, model)` |
| `ai_review_runs` | AI 评审运行 | 索引 `(repo_path, started_at DESC)` |
| `remote_configs` | remote provider 注册 | `UNIQUE (repo_path, name)` |
| `remote_sync_log` | 同步日志 | 索引 `(repo_path, started_at DESC)` |
| `user_prefs` | 用户偏好 | `key` 为 PK，`value_json` JSONB |

⚠️ 关键事实：`Cargo.toml` 无 `sqlx`、无 PostgreSQL driver，`src/` 内无任何 SQL 执行代码——**这 5 张表当前无运行时消费者**。对应的 V0 工作块 T5（PG 18.6 + sqlx）与 T7/T8（AI / remote provider 注册表）在 `docs/plan/v0-tasks.md` 中标注为 `[FACT] 未落地`。

---

## 7. 单元测试基线

`scripts/regression-baseline.json`（`capturedAt: 2026-09-20`，`origin/dev @ 151957d`，`cargo 1.98.1`）：

| 段 | 基线 |
|---|---|
| `ut.expectedTotal` | **76** |
| `ut.expectedPassed` / `Failed` / `Ignored` | **75 / 0 / 1** |
| ignored 用例 | `server::vault::tests::minio_vault_e2e_roundtrip (requires running minIO server)` |
| `ut.perModule` | `repo::refs 7`、`repo::store 6`、`server::api 17`、`server::auth 4`、`server::http 7`、`server::smart 4`、`server::subprocess 5`、`server::vault 12`、`server::vault_versioned 14` |
| `it` | 18 个 endpoint 条目，各带期望状态码与响应断言（含负向用例） |
| `st.minAssertions` | 7 |

另有较早的 `GITGIT-UT-COVERAGE-REPORT.md`（2026-08-28，`feature/ide-boundary @ 062c193`）：`33 passed / 0 failed / 0 ignored`，合计新增 27 个 unit test，覆盖 5 个核心模块。两份数字口径不同，**不可混用**。

详见 [Testing-and-CI](Testing-and-CI)。

---

返回 [Home](Home) ｜ 上一篇：[Architecture](Architecture) ｜ 下一篇：[Credential-Vault](Credential-Vault)
