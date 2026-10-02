# Credential Vault

V0 阶段唯一「做到工业可用」的子系统。有 6 份实施报告、2 条 ADR、14 个单元测试。

---

## 1. 决策沿革

| 时间 | 决策 | ADR |
|---|---|---|
| 2026-08-26 | Vault 默认实现 = 文件系统（`FileVault`），走 Tauri GUI | [ADR-0020](https://github.com/UlyssesLeoLee/GitGit/blob/dev/docs/adr/0020-v0-gui-tauri-svelte.md) |
| 2026-08-30 | **默认实现改为 `MinioVault`**（minIO S3 兼容对象存储，bucket `gitgit-vault`）；`FileVault` 降级为 fallback；`WindowsVault` 暂不实现 | ADR-0021 |
| 2026-09-16 | 新增子 trait `VersionedVault` + JSON sidecar 元数据层 | ADR-0022 |
| 2026-09-20 | V0.2 修订：因 `rust-s3 0.37` 不暴露 `versionId`，改为 presigned URL + attachment slot fallback | ADR-0022 v0.2 |

⚠️ 注意：`tech-selection.md` 在 2026-08-19 **明确拒绝**了 MinIO（「拒绝（暂缓到 V1+）。理由：MVP 本地文件系统足够」），11 天后被 ADR-0021 反转。

---

## 2. 两层 trait

```rust
// src/server/vault.rs —— 基础层
pub trait Vault: Send + Sync {
    // get / set / delete / list ...
}

// src/server/vault_versioned.rs —— 版本层
#[async_trait]
pub trait VersionedVault: Vault + Send + Sync {
    async fn list_versions(&self, key: &str) -> Result<Vec<VaultVersionSummary>>;
    async fn set_with_version(&self, key: &str, value: &str) -> Result<i32>;
    async fn get_at_version(&self, key: &str, version: i32) -> Result<Option<String>>;
    async fn restore_to_version(&self, key: &str, target_version: i32) -> Result<i32>;
    async fn diff_versions(&self, key: &str, base_version: i32, head_version: i32) -> Result<VaultVersionDiff>;
    async fn compare_signatures(&self, key: &str, base_version: i32, head_version: i32) -> Result<bool>;
}
```

ADR-0022 明确「新 trait 平行，不改 `Vault` 接口」，因此 `Vault` 原有 9 个 unit test 不退化。

---

## 3. 版本元数据：JSON sidecar，不是 SQL 表

```rust
pub struct VaultVersionSummary {
    version: i32,
    bytes_sha256: String,          // sha2 + hex，64 位小写
    byte_len: usize,
    created_at_unix_ms: i64,
    change_note: Option<String>,
    version_id: Option<String>,    // #[serde(default, skip_serializing_if = "Option::is_none")]
}
```

`version_id` 带 `default` + `skip_serializing_if`，是为了兼容 2026-09-16 之前写的旧 sidecar 文件。

sidecar 落盘位置：

| 后端 | 路径 |
|---|---|
| `FileVault` | `<root>/_versions/<key>.versions.json`（key 内 `/`、`\` 替换为 `__`） |
| `MinioVault` | 同 bucket 内 `<key_prefix><key>.versions.json` |

附件（attachment）fallback 落 `<root>/_attachments/<encoded>/v<N>.bin`，写入一律 **temp + rename 原子写**，tmp 名 `.tmp.{uuid v4 simple}`。

`_versions` 与 `_attachments` 是 file-vault 后端的私有目录，`list_vault_keys` 显式过滤 `_` 前缀，注释写明「不得出现在 UI key 列表」。

---

## 4. 追加语义

`append_version_with_id()`：若新 bytes 的 sha256 与**最后一条**相同则跳过不追加（返回 `false`），否则 `next_version = versions.len() + 1`。

**FileVault 写附件的时序**（`vault_versioned.rs:470-491`）：`set(key,value)` → `append_version` → `store_timeline` → 条件写附件（`if last.version == tl.versions.len() as i32`，即真追加才写）。

**restore 语义**：不改写历史，append-only。`MinioVault` 实现会先 `bump_timeline` 记一条 `"Pre-restore snapshot before going back to v{target_version}"`，再 `set`，再记 `"Restored from version {target_version} (MinioVault, byte-level)"`。

**非 UTF-8 防御**：`bytes_to_string_or_marker()` 返回 `[non-utf8 attachment for v{version}, N bytes]` 而不是崩溃。

---

## 5. versionId 之路（ADR-0022 V0.2）

问题：`rust-s3 0.37.2`（最新版）的 `Bucket::get_object` **不暴露 `versionId`**——`Command::GetObject` 没有该字段。

解法（`Cargo.toml:64-74` 注释逐字记录）：

1. `put_object` 后从响应头取 `x-amz-version-id` / `X-Amz-Version-Id` 存进 sidecar
2. 读历史版本时，构造 `custom_queries = {"versionId": vid}`
3. 用 `bucket.presign_get(object_key, 60, Some(custom_queries))` 生成签名 URL（SigV4 canonical string 覆盖自定义 query，所以签名包含 versionId）
4. 用 `reqwest` 打这个 URL，**不加 `Authorization` 头**——加了会 `SignatureDoesNotMatch`
5. `404` → `Ok(None)`；其他非 2xx → `S3Error::HttpFailWithBody`

因此 `reqwest` 是直接依赖而非仅传递依赖。

**fallback**：versionId 路径失败或 `version_id` 为 `None` 时，回落到 attachment slot。

**为什么没换 `aws-sdk-s3`**：调研报告逐字给出成本——「~30-50 transitive deps」「80-200K tokens」。

另一个绕行点：`is_not_found(&S3Error)` 因 0.37 的变体是 `pub(crate)` 无法直接 match，改为 `err.to_string()` 后匹配 `404` / `NoSuchKey` / `NotFound` / `not found`。

---

## 6. CLI 与 HTTP 表面

CLI：`gitgit key set|get|delete|rotate|versions|diff|restore|list-keys`（详见 [Getting-Started](Getting-Started)）。

HTTP：7 条 `/api/vault/*` 路由（详见 [Current-Implementation](Current-Implementation)）。

桌面壳 IPC（8 个）：`vault_list` `vault_get` `vault_set` `vault_rotate` `vault_versions` `vault_diff` `vault_restore` `vault_delete`。

---

## 7. 测试

`server::vault` 12 个 + `server::vault_versioned` 14 个单元测试，计入 `regression-baseline.json` 的 76 条 UT 基线。

另有 1 个 `#[ignore]` 的端到端集成测试：`server::vault::tests::minio_vault_e2e_roundtrip (requires running minIO server)`——这是基线里那唯一 1 条 ignored 的用例，**不在 CI 门禁内**。

---

## 8. 已知落差

| # | 落差 | 证据 |
|---|---|---|
| 1 | `POST /api/vault/keys/:key/versions` 收到 `change_note` 后调 `set_with_version(&key, &body.value)`，但 trait 签名**没有 note 参数** → note 被静默丢弃，仅 `tracing::debug!` 记录 | `src/server/api.rs:407-419`，逐字消息 `"change_note received but not yet threaded into set_with_version"` |
| 2 | ADR-0022 V0.2 称 minIO 服务端 versioning「真接」，同期调研报告称「不真接、保留 attachment slot」 | 两份文档表述层差异；代码层两套路径都在 |
| 3 | 无 `docker-compose` / `compose.yml`，minIO 部署前置（T11）无仓内落点 | `docs/plan/v0-tasks.md` T11 标注 `[TBD]` |
| 4 | 桌面壳 admin 密码写入 vault key `gitgit.password`，但 HTTP Basic 仍用硬编码 `admin`/`admin` | `src-tauri/src/commands/auth.rs` |

---

返回 [Home](Home) ｜ 上一篇：[Current-Implementation](Current-Implementation) ｜ 下一篇：[Gm-Console](Gm-Console)
