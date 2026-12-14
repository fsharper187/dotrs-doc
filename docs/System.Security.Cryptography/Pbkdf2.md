[仕様トップ](../index.md) > [System.Security.Cryptography](./index.md) > Pbkdf2 ｜ [このクラスのコード例一覧へ](../../examples/System.Security.Cryptography/Pbkdf2.md)

# Pbkdf2

RFC 8018 §5.2 準拠の PBKDF2（Password-Based Key Derivation Function 2）を提供する型です。パスワードとソルト、反復回数（ストレッチング回数）を指定して暗号鍵を導出します。HMAC-SHA-256 / HMAC-SHA-384 / HMAC-SHA-512 およびレガシー互換用の HMAC-SHA-1 をサポートしています。

* **名前空間：** `dotrs::System::Security::Cryptography::Pbkdf2`（`dotrs::prelude` には含まれないため `dotrs::System::Security::Cryptography::Pbkdf2` からインポートします）
* **対応する .NET 11 型：** `System.Security.Cryptography.Rfc2898DeriveBytes.Pbkdf2`
* **必要な Cargo Feature：** `crypto`

```rust
pub struct Pbkdf2;
```

> [!NOTE]
> **.NET 11 からの仕様変更・相違点**
> * **アルゴリズム別関数による静的分岐：** .NET の `Rfc2898DeriveBytes.Pbkdf2` は `HashAlgorithmName` を引数で受け取りますが、`dotrs` では `pbkdf2_hmac_sha256` / `pbkdf2_hmac_sha384` / `pbkdf2_hmac_sha512` / `pbkdf2_hmac_sha1` の 4 つの独立メソッドとして提供し、未対応アルゴリズムの実行時エラーを排除しています。
> * **出力先バッファ指定とエラー時ゼロ消去：** 結果を新しく `Vec<u8>` で返すのではなく呼び出し元が用意した `output: &mut [u8]`（[`Zeroizing`](./Zeroizing.md) で包んだ配列等も可）へ直接書き込みます。`iterations == 0` または出力長不正時は `output` 全体をゼロクリアしたうえでエラーを返します。
> * **空出力の禁止：** 出力長が `0` バイト（`output.is_empty()`）の場合は成功せず [`CryptoErrorKind::InvalidOutputLength`](./types/CryptoError.md) を返します。
> * **`pbkdf2_hmac_sha1` の用途限定：** SHA-1 は暗号学的に脆弱であるため、新規システムやパスワードハッシュ用途には `pbkdf2_hmac_sha256` または `pbkdf2_hmac_sha512` を使用してください。

---

## メソッド一覧

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `Pbkdf2::pbkdf2_hmac_sha256` | `Rfc2898DeriveBytes.Pbkdf2(..., SHA256, ...)` | [`CryptoResult<()>`](./types/CryptoError.md) | PBKDF2-HMAC-SHA-256 で鍵を導出します | [例](../../examples/System.Security.Cryptography/Pbkdf2.md#pbkdf2_hmac_sha256) |
| `Pbkdf2::pbkdf2_hmac_sha384` | `Rfc2898DeriveBytes.Pbkdf2(..., SHA384, ...)` | [`CryptoResult<()>`](./types/CryptoError.md) | PBKDF2-HMAC-SHA-384 で鍵を導出します | [例](../../examples/System.Security.Cryptography/Pbkdf2.md#pbkdf2_hmac_sha384) |
| `Pbkdf2::pbkdf2_hmac_sha512` | `Rfc2898DeriveBytes.Pbkdf2(..., SHA512, ...)` | [`CryptoResult<()>`](./types/CryptoError.md) | PBKDF2-HMAC-SHA-512 で鍵を導出します | [例](../../examples/System.Security.Cryptography/Pbkdf2.md#pbkdf2_hmac_sha512) |
| `Pbkdf2::pbkdf2_hmac_sha1` | `Rfc2898DeriveBytes.Pbkdf2(..., SHA1, ...)` | [`CryptoResult<()>`](./types/CryptoError.md) | PBKDF2-HMAC-SHA-1 で鍵を導出します（レガシー互換限定） | [例](../../examples/System.Security.Cryptography/Pbkdf2.md#pbkdf2_hmac_sha1) |

---

## メソッド詳細

### pbkdf2_hmac_sha256

[コード例を見る](../../examples/System.Security.Cryptography/Pbkdf2.md#pbkdf2_hmac_sha256)

```rust
pub fn pbkdf2_hmac_sha256(
    password: &[u8],
    salt: &[u8],
    iterations: u32,
    output: &mut [u8],
) -> CryptoResult<()>
```

PBKDF2-HMAC-SHA-256 により `password` と `salt` から `iterations` 回のストレッチングを行い、導出した鍵を `output` へ書き込みます。中間バッファ `u` / `acc` は各ブロック処理後にゼロ消去されます。

* **引数：**
  * `password: &[u8]` — パスワードまたはパスフレーズのバイト列
  * `salt: &[u8]` — 暗号学的に一意なソルト（実運用では 16 バイト以上の乱数を推奨）
  * `iterations: u32` — 反復回数（1 以上。NIST SP 800-132 等では十分な回数、例えば 600,000 回以上を推奨）
  * `output: &mut [u8]` — 導出鍵を格納する出力バッファ（1 バイト以上、`u32::MAX * 32` バイト以下）
* **戻り値：** 導出成功時は `Ok(())`
* **エラー条件：**
  * `iterations == 0` の場合：`output` をゼロ消去したうえで [`CryptoErrorKind::InvalidParameter`](./types/CryptoError.md) を返します。
  * `output.is_empty()` または出力長上限（`u32::MAX * 32`）超過の場合：`output` をゼロ消去したうえで [`CryptoErrorKind::InvalidOutputLength`](./types/CryptoError.md) を返します。

### pbkdf2_hmac_sha384

[コード例を見る](../../examples/System.Security.Cryptography/Pbkdf2.md#pbkdf2_hmac_sha384)

```rust
pub fn pbkdf2_hmac_sha384(
    password: &[u8],
    salt: &[u8],
    iterations: u32,
    output: &mut [u8],
) -> CryptoResult<()>
```

PBKDF2-HMAC-SHA-384 により `password` と `salt` から `iterations` 回のストレッチングを行い、導出した鍵を `output` へ書き込みます。

* **引数：**
  * `password: &[u8]` — パスワードのバイト列
  * `salt: &[u8]` — ソルトのバイト列
  * `iterations: u32` — 反復回数（1 以上）
  * `output: &mut [u8]` — 出力バッファ（1 バイト以上、`u32::MAX * 48` バイト以下）
* **戻り値：** 導出成功時は `Ok(())`
* **エラー条件：**
  * `iterations == 0` の場合：`output` をゼロ消去して [`CryptoErrorKind::InvalidParameter`](./types/CryptoError.md) を返します。
  * `output.is_empty()` または出力長上限（`u32::MAX * 48`）超過の場合：`output` をゼロ消去して [`CryptoErrorKind::InvalidOutputLength`](./types/CryptoError.md) を返します。

### pbkdf2_hmac_sha512

[コード例を見る](../../examples/System.Security.Cryptography/Pbkdf2.md#pbkdf2_hmac_sha512)

```rust
pub fn pbkdf2_hmac_sha512(
    password: &[u8],
    salt: &[u8],
    iterations: u32,
    output: &mut [u8],
) -> CryptoResult<()>
```

PBKDF2-HMAC-SHA-512 により `password` と `salt` から `iterations` 回のストレッチングを行い、導出した鍵を `output` へ書き込みます。

* **引数：**
  * `password: &[u8]` — パスワードのバイト列
  * `salt: &[u8]` — ソルトのバイト列
  * `iterations: u32` — 反復回数（1 以上）
  * `output: &mut [u8]` — 出力バッファ（1 バイト以上、`u32::MAX * 64` バイト以下）
* **戻り値：** 導出成功時は `Ok(())`
* **エラー条件：**
  * `iterations == 0` の場合：`output` をゼロ消去して [`CryptoErrorKind::InvalidParameter`](./types/CryptoError.md) を返します。
  * `output.is_empty()` または出力長上限（`u32::MAX * 64`）超過の場合：`output` をゼロ消去して [`CryptoErrorKind::InvalidOutputLength`](./types/CryptoError.md) を返します。

### pbkdf2_hmac_sha1

[コード例を見る](../../examples/System.Security.Cryptography/Pbkdf2.md#pbkdf2_hmac_sha1)

```rust
pub fn pbkdf2_hmac_sha1(
    password: &[u8],
    salt: &[u8],
    iterations: u32,
    output: &mut [u8],
) -> CryptoResult<()>
```

レガシープロトコル（WPA2 / 古い PKCS#12 等）との互換性維持のための PBKDF2-HMAC-SHA-1 です。新規用途には `pbkdf2_hmac_sha256` または `pbkdf2_hmac_sha512` を使用してください。

* **引数：**
  * `password: &[u8]` — パスワードのバイト列
  * `salt: &[u8]` — ソルトのバイト列
  * `iterations: u32` — 反復回数（1 以上）
  * `output: &mut [u8]` — 出力バッファ（1 バイト以上、`u32::MAX * 20` バイト以下）
* **戻り値：** 導出成功時は `Ok(())`
* **エラー条件：**
  * `iterations == 0` の場合：`output` をゼロ消去して [`CryptoErrorKind::InvalidParameter`](./types/CryptoError.md) を返します。
  * `output.is_empty()` または出力長上限（`u32::MAX * 20`）超過の場合：`output` をゼロ消去して [`CryptoErrorKind::InvalidOutputLength`](./types/CryptoError.md) を返します。
