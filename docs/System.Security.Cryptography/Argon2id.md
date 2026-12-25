[仕様トップ](../index.md) > [System.Security.Cryptography](./index.md) > Argon2id ｜ [このクラスのコード例一覧へ](../../examples/System.Security.Cryptography/Argon2id.md)

# Argon2id

IETF RFC 9106 準拠の Argon2id（`y = 2`, `v = 0x13 = 19`）メモリハード・パスワードハッシュおよび鍵導出関数です。Pass 0 の Slice 0 / 1 はデータ非依存インデックス（Argon2i）、それ以降はデータ依存インデックス（Argon2d）で計算を行います。

計算パラメータは [`Argon2Params`](./types/Argon2Params.md)、ヒープ確保前の DoS 防御上限は [`Argon2Quota`](./types/Argon2Quota.md) で指定します。生鍵導出に加え、PHC 文字列形式（`$argon2id$v=19$m=...,t=...,p=...$<salt_b64>$<hash_b64>`）の生成および定数時間照合をサポートします。

* **名前空間：** `dotrs::System::Security::Cryptography`（`dotrs::prelude` 非収録のため明示 `use` が必要）
* **対応する .NET 11 型：** なし（`dotrs` 独自拡張 — `.NET 11` 標準 BCL 非搭載）
* **必要な Cargo Feature：** `crypto`

```rust
pub struct Argon2id;
```

> [!NOTE]
> **セキュリティ・仕様上の特徴**
> * **ヒープ確保前クォータ検証：** すべての導出・検証 API はメモリブロックを確保する**前**に [`Argon2Quota::check`](./types/Argon2Quota.md#check) を実行し、悪意ある PHC 文字列による OOM・CPU 枯渇攻撃を遮断します。
> * **厳格なパディングなし Base64 PHC 形式：** PHC 文字列内のソルトとハッシュは末尾 `=` なし標準 Base64 のみを受理し、空白・`=`・非正規余剰ビット・パラメータ先頭ゼロ・未対応バージョンはすべて `Err` で拒否します。
> * **定数時間照合と自動ゼロ化：** `verify_phc` / `verify_phc_with_quota` は内部で [`fixed_time_eq`](./Zeroizing.md#fixed_time_eq) を使用し、正規 PHC 文字列に対するパスワード一致/不一致のみ `Ok(true)` / `Ok(false)` を返します。計算用メモリブロックは `Drop` 時にゼロ消去されます。

## 定数一覧

| 定数 | 型 | 値 / 説明 |
| :--- | :--- | :--- |
| `VERSION` | `u32` | `19`（`0x13`）— RFC 9106 §3.2 Argon2id バージョン番号 |

## メソッド一覧

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `derive_key` | なし（独自拡張） | [`CryptoResult<Zeroizing<Vec<u8>>>`](./Zeroizing.md) | 既定クォータで鍵を導出します | [例](../../examples/System.Security.Cryptography/Argon2id.md#derive_key) |
| `derive_key_with_quota` | なし（独自拡張） | [`CryptoResult<Zeroizing<Vec<u8>>>`](./Zeroizing.md) | 指定クォータを適用して鍵を導出します | [例](../../examples/System.Security.Cryptography/Argon2id.md#derive_key_with_quota) |
| `derive_key_into` | なし（独自拡張） | [`CryptoResult<()>`](./types/CryptoError.md) | 既定クォータで導出鍵を `out` へ書き込みます | [例](../../examples/System.Security.Cryptography/Argon2id.md#derive_key_into) |
| `derive_key_into_with_quota` | なし（独自拡張） | [`CryptoResult<()>`](./types/CryptoError.md) | 指定クォータで導出鍵を `out` へ書き込みます | [例](../../examples/System.Security.Cryptography/Argon2id.md#derive_key_into_with_quota) |
| `hash_password_phc` | なし（独自拡張） | [`CryptoResult<String>`](./types/CryptoError.md) | CSPRNG で 16B ソルトを生成して PHC 文字列を返します | [例](../../examples/System.Security.Cryptography/Argon2id.md#hash_password_phc) |
| `hash_password_phc_with_salt` | なし（独自拡張） | [`CryptoResult<String>`](./types/CryptoError.md) | 明示ソルトと既定クォータで PHC 文字列を返します | [例](../../examples/System.Security.Cryptography/Argon2id.md#hash_password_phc_with_salt) |
| `hash_password_phc_with_salt_and_quota` | なし（独自拡張） | [`CryptoResult<String>`](./types/CryptoError.md) | 明示ソルトと指定クォータで PHC 文字列を返します | [例](../../examples/System.Security.Cryptography/Argon2id.md#hash_password_phc_with_salt_and_quota) |
| `verify_phc` | なし（独自拡張） | [`CryptoResult<bool>`](./types/CryptoError.md) | 既定クォータで PHC 文字列とパスワードを定数時間照合します | [例](../../examples/System.Security.Cryptography/Argon2id.md#verify_phc) |
| `verify_phc_with_quota` | なし（独自拡張） | [`CryptoResult<bool>`](./types/CryptoError.md) | 指定クォータで PHC 文字列とパスワードを定数時間照合します | [例](../../examples/System.Security.Cryptography/Argon2id.md#verify_phc_with_quota) |

## メソッド詳細

### derive_key
[コード例を見る](../../examples/System.Security.Cryptography/Argon2id.md#derive_key)

```rust
pub fn derive_key(
    password: &[u8],
    salt: &[u8],
    params: &Argon2Params,
) -> CryptoResult<Zeroizing<Vec<u8>>>
```

既定の [`Argon2Quota`](./types/Argon2Quota.md)（メモリ 256 MiB / 反復 16 / 並列度 16 / 出力長 128 B）を適用し、導出鍵を [`Zeroizing<Vec<u8>>`](./Zeroizing.md) として返します。

* **エラー条件：** ソルト 8 バイト未満・クォータ超過・出力長不正時は [`CryptoError`](./types/CryptoError.md) を返します。

### derive_key_with_quota
[コード例を見る](../../examples/System.Security.Cryptography/Argon2id.md#derive_key_with_quota)

```rust
pub fn derive_key_with_quota(
    password: &[u8],
    salt: &[u8],
    params: &Argon2Params,
    quota: &Argon2Quota,
) -> CryptoResult<Zeroizing<Vec<u8>>>
```

指定された `quota` をヒープ確保前に適用して鍵を導出します。

### derive_key_into
[コード例を見る](../../examples/System.Security.Cryptography/Argon2id.md#derive_key_into)

```rust
pub fn derive_key_into(
    password: &[u8],
    salt: &[u8],
    params: &Argon2Params,
    out: &mut [u8],
) -> CryptoResult<()>
```

既定クォータを適用し、導出鍵を `out` へ書き込みます（エラー時は `out` をゼロ消去します）。

### derive_key_into_with_quota
[コード例を見る](../../examples/System.Security.Cryptography/Argon2id.md#derive_key_into_with_quota)

```rust
pub fn derive_key_into_with_quota(
    password: &[u8],
    salt: &[u8],
    params: &Argon2Params,
    quota: &Argon2Quota,
    out: &mut [u8],
) -> CryptoResult<()>
```

指定クォータをヒープ確保前に適用し、導出鍵を `out` へ書き込みます。`out.len()` は `4` バイト以上かつ `quota.max_output_len` 以下、`salt.len()` は `8` バイト以上である必要があります。失敗時は `out` 全体をゼロ消去します。

### hash_password_phc
[コード例を見る](../../examples/System.Security.Cryptography/Argon2id.md#hash_password_phc)

```rust
pub fn hash_password_phc(password: &[u8], params: &Argon2Params) -> CryptoResult<String>
```

OS CSPRNG で 16 バイトのソルトを自動生成し、`$argon2id$v=19$m=...,t=...,p=...$<salt_b64>$<hash_b64>` 形式の PHC 文字列を返します。

### hash_password_phc_with_salt
[コード例を見る](../../examples/System.Security.Cryptography/Argon2id.md#hash_password_phc_with_salt)

```rust
pub fn hash_password_phc_with_salt(
    password: &[u8],
    salt: &[u8],
    params: &Argon2Params,
) -> CryptoResult<String>
```

明示ソルトと既定クォータを用いて PHC 文字列を生成します。

### hash_password_phc_with_salt_and_quota
[コード例を見る](../../examples/System.Security.Cryptography/Argon2id.md#hash_password_phc_with_salt_and_quota)

```rust
pub fn hash_password_phc_with_salt_and_quota(
    password: &[u8],
    salt: &[u8],
    params: &Argon2Params,
    quota: &Argon2Quota,
) -> CryptoResult<String>
```

明示ソルトおよびカスタム `Argon2Quota` を用いて PHC 文字列を生成します。

### verify_phc
[コード例を見る](../../examples/System.Security.Cryptography/Argon2id.md#verify_phc)

```rust
pub fn verify_phc(password: &[u8], phc: &str) -> CryptoResult<bool>
```

既定クォータを適用して PHC 文字列とパスワードを定数時間で照合します。

* **戻り値：** 正規 PHC 文字列に対して一致した場合は `Ok(true)`、不一致の場合は `Ok(false)`
* **エラー条件：** PHC 構文不正・Base64 パディング `=` 混入・クォータ超過時は [`CryptoErrorKind::InvalidParameter`](./types/CryptoError.md) / `InvalidOutputLength`、未対応アルゴリズム/バージョン時は `UnsupportedAlgorithm` を返します。

### verify_phc_with_quota
[コード例を見る](../../examples/System.Security.Cryptography/Argon2id.md#verify_phc_with_quota)

```rust
pub fn verify_phc_with_quota(
    password: &[u8],
    phc: &str,
    quota: &Argon2Quota,
) -> CryptoResult<bool>
```

指定した `quota` をヒープ確保前に適用して PHC 文字列とパスワードを定数時間で照合します。
