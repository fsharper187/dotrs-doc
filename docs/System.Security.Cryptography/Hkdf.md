[仕様トップ](../index.md) > [System.Security.Cryptography](./index.md) > Hkdf ｜ [このクラスのコード例一覧へ](../../examples/System.Security.Cryptography/Hkdf.md)

# HkdfSha256 / HkdfSha384 / HkdfSha512

RFC 5869 準拠の HKDF（HMAC-based Extract-and-Expand Key Derivation Function）鍵導出関数群です。入力鍵素材（IKM）と任意のソルト・コンテキスト情報（`info`）から暗号学的に安全な鍵素材（OKM）を導出します。Extract 出力や固定長導出配列は [`Zeroizing<T>`](./Zeroizing.md) でラップされ、エラー時の出力バッファも即座にゼロ消去されます。

* **名前空間：** `dotrs::System::Security::Cryptography`（`HkdfSha256` は `dotrs::prelude::HkdfSha256` でも再公開、`HkdfSha384` と `HkdfSha512` は `dotrs::System::Security::Cryptography` からインポート）
* **対応する .NET 11 型：** `System.Security.Cryptography.HKDF`（`SHA256` / `SHA384` / `SHA512` 指定の各メソッド）
* **必要な Cargo Feature：** `crypto`

```rust
pub struct HkdfSha256;
pub struct HkdfSha384;
pub struct HkdfSha512;
```

> [!NOTE]
> **.NET 11 からの仕様変更・相違点**
> * **アルゴリズム別静的型によるコンパイル時分離：** .NET では単一クラス `HKDF` の各メソッドに `HashAlgorithmName` を渡しますが、`dotrs` ではハッシュ関数ごとに `HkdfSha256` / `HkdfSha384` / `HkdfSha512` へ分離し、実行時のアルゴリズム未対応エラーを排除しています。
> * **`Zeroizing` による秘密保護とエラー時ゼロ化：** `extract` および `derive_array` は秘密データを `Zeroizing<[u8; N]>` として返却するためスコープ脱出時に自動ゼロ化されます。また `expand` / `derive_key` は PRK 長不足や出力長上限超過でエラーとなった場合、渡された `okm` スライスを全ゼロ消去してから `Err` を返します。
> * **`Option<&[u8]>` によるソルト指定：** `salt` 引数に `None` または空スライス `Some(&[])` を指定した場合、RFC 5869 §2.2 に従い `PRK_SIZE` バイトのゼロ列をソルトとして使用します。
> * **出力長検証の戻り値：** `okm.len() > 255 * PRK_SIZE`（`MAX_OUTPUT_SIZE` 超過）時は [`CryptoErrorKind::InvalidOutputLength`](./types/CryptoError.md)、`expand` において `prk.len() < PRK_SIZE` の場合は [`CryptoErrorKind::InvalidKeyLength`](./types/CryptoError.md) を返します（`okm` が空スライスかつ `prk` が有効長以上の場合は `Ok(())`）。

---

## 定数一覧

| 型 | 定数 | 型 | 値 | 説明 |
| :--- | :--- | :--- | :--- | :--- |
| `HkdfSha256` | `PRK_SIZE` | `usize` | `32` | Extract 段階で生成される疑似ランダム鍵（PRK）のサイズ（バイト単位） |
| `HkdfSha256` | `MAX_OUTPUT_SIZE` | `usize` | `8160` (`255 * 32`) | Expand 段階で生成可能な出力鍵長の上限（バイト単位） |
| `HkdfSha384` | `PRK_SIZE` | `usize` | `48` | Extract 段階で生成される疑似ランダム鍵（PRK）のサイズ（バイト単位） |
| `HkdfSha384` | `MAX_OUTPUT_SIZE` | `usize` | `12240` (`255 * 48`) | Expand 段階で生成可能な出力鍵長の上限（バイト単位） |
| `HkdfSha512` | `PRK_SIZE` | `usize` | `64` | Extract 段階で生成される疑似ランダム鍵（PRK）のサイズ（バイト単位） |
| `HkdfSha512` | `MAX_OUTPUT_SIZE` | `usize` | `16320` (`255 * 64`) | Expand 段階で生成可能な出力鍵長の上限（バイト単位） |

---

## メソッド一覧

### `HkdfSha256` メソッド一覧

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `HkdfSha256::extract` | `HKDF.Extract(HashAlgorithmName.SHA256, ...)` | [`Zeroizing<[u8; 32]>`](./Zeroizing.md) | 入力鍵素材と任意ソルトから 32 バイト PRK を抽出します | [例](../../examples/System.Security.Cryptography/Hkdf.md#hkdfsha256_extract) |
| `HkdfSha256::expand` | `HKDF.Expand(HashAlgorithmName.SHA256, ...)` | [`CryptoResult<()>`](./types/CryptoError.md) | PRK と `info` から任意長 `okm` スライスへ鍵を拡張します | [例](../../examples/System.Security.Cryptography/Hkdf.md#hkdfsha256_expand) |
| `HkdfSha256::derive_key` | `HKDF.DeriveKey(HashAlgorithmName.SHA256, ...)` | [`CryptoResult<()>`](./types/CryptoError.md) | Extract と Expand を一括実行し `okm` へ書き込みます | [例](../../examples/System.Security.Cryptography/Hkdf.md#hkdfsha256_derive_key) |
| `HkdfSha256::derive_array` | `HKDF.DeriveKey`（固定長配列版） | [`CryptoResult<Zeroizing<[u8; N]>>`](./Zeroizing.md) | Extract と Expand を一括実行し固定長 `Zeroizing<[u8; N]>` を返します | [例](../../examples/System.Security.Cryptography/Hkdf.md#hkdfsha256_derive_array) |

### `HkdfSha384` メソッド一覧

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `HkdfSha384::extract` | `HKDF.Extract(HashAlgorithmName.SHA384, ...)` | [`Zeroizing<[u8; 48]>`](./Zeroizing.md) | 入力鍵素材と任意ソルトから 48 バイト PRK を抽出します | [例](../../examples/System.Security.Cryptography/Hkdf.md#hkdfsha384_extract) |
| `HkdfSha384::expand` | `HKDF.Expand(HashAlgorithmName.SHA384, ...)` | [`CryptoResult<()>`](./types/CryptoError.md) | PRK と `info` から任意長 `okm` スライスへ鍵を拡張します | [例](../../examples/System.Security.Cryptography/Hkdf.md#hkdfsha384_expand) |
| `HkdfSha384::derive_key` | `HKDF.DeriveKey(HashAlgorithmName.SHA384, ...)` | [`CryptoResult<()>`](./types/CryptoError.md) | Extract と Expand を一括実行し `okm` へ書き込みます | [例](../../examples/System.Security.Cryptography/Hkdf.md#hkdfsha384_derive_key) |
| `HkdfSha384::derive_array` | `HKDF.DeriveKey`（固定長配列版） | [`CryptoResult<Zeroizing<[u8; N]>>`](./Zeroizing.md) | Extract と Expand を一括実行し固定長 `Zeroizing<[u8; N]>` を返します | [例](../../examples/System.Security.Cryptography/Hkdf.md#hkdfsha384_derive_array) |

### `HkdfSha512` メソッド一覧

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `HkdfSha512::extract` | `HKDF.Extract(HashAlgorithmName.SHA512, ...)` | [`Zeroizing<[u8; 64]>`](./Zeroizing.md) | 入力鍵素材と任意ソルトから 64 バイト PRK を抽出します | [例](../../examples/System.Security.Cryptography/Hkdf.md#hkdfsha512_extract) |
| `HkdfSha512::expand` | `HKDF.Expand(HashAlgorithmName.SHA512, ...)` | [`CryptoResult<()>`](./types/CryptoError.md) | PRK と `info` から任意長 `okm` スライスへ鍵を拡張します | [例](../../examples/System.Security.Cryptography/Hkdf.md#hkdfsha512_expand) |
| `HkdfSha512::derive_key` | `HKDF.DeriveKey(HashAlgorithmName.SHA512, ...)` | [`CryptoResult<()>`](./types/CryptoError.md) | Extract と Expand を一括実行し `okm` へ書き込みます | [例](../../examples/System.Security.Cryptography/Hkdf.md#hkdfsha512_derive_key) |
| `HkdfSha512::derive_array` | `HKDF.DeriveKey`（固定長配列版） | [`CryptoResult<Zeroizing<[u8; N]>>`](./Zeroizing.md) | Extract と Expand を一括実行し固定長 `Zeroizing<[u8; N]>` を返します | [例](../../examples/System.Security.Cryptography/Hkdf.md#hkdfsha512_derive_array) |

---

## メソッド詳細

### hkdfsha256_extract

[コード例を見る](../../examples/System.Security.Cryptography/Hkdf.md#hkdfsha256_extract)

```rust
pub fn extract(salt: Option<&[u8]>, ikm: &[u8]) -> Zeroizing<[u8; 32]>
```

HKDF-Extract 段階（`HMAC-SHA256(salt, ikm)`）を実行し、32 バイトの疑似ランダム鍵（PRK）を [`Zeroizing<[u8; 32]>`](./Zeroizing.md) として返します。

* **引数：**
  * `salt: Option<&[u8]>` — 任意のソルト値。`None` または空スライス `Some(&[])` が渡された場合は 32 バイトのゼロ列 `[0u8; 32]` が使用されます。
  * `ikm: &[u8]` — 入力鍵素材（Input Keying Material。ECDH 共有秘密など）
* **戻り値：** 抽出された 32 バイトの PRK を包む [`Zeroizing<[u8; 32]>`](./Zeroizing.md)

### hkdfsha256_expand

[コード例を見る](../../examples/System.Security.Cryptography/Hkdf.md#hkdfsha256_expand)

```rust
pub fn expand(prk: &[u8], info: &[u8], okm: &mut [u8]) -> CryptoResult<()>
```

HKDF-Expand 段階を実行し、疑似ランダム鍵 `prk` とドメイン分離用コンテキスト `info` から、出力バッファ `okm` の長さ分だけ鍵素材を導出して書き込みます。

* **引数：**
  * `prk: &[u8]` — 疑似ランダム鍵（32 バイト以上）
  * `info: &[u8]` — アプリケーション固有のコンテキスト情報（空スライス可）
  * `okm: &mut [u8]` — 導出鍵を書き込む出力バッファ（0 〜 8160 バイト）
* **戻り値：** 成功時は `Ok(())`
* **境界挙動：** `prk.len() >= 32` かつ `okm` が空スライス（長さ `0`）の場合は何も書き込まず即座に `Ok(())` を返します。
* **エラー条件：**
  * `prk.len() < 32` の場合：`okm` をゼロ消去したうえで [`CryptoErrorKind::InvalidKeyLength`](./types/CryptoError.md) を返します。
  * `okm.len() > 8160`（`HkdfSha256::MAX_OUTPUT_SIZE` 超過）の場合：`okm` をゼロ消去したうえで [`CryptoErrorKind::InvalidOutputLength`](./types/CryptoError.md) を返します。

### hkdfsha256_derive_key

[コード例を見る](../../examples/System.Security.Cryptography/Hkdf.md#hkdfsha256_derive_key)

```rust
pub fn derive_key(
    salt: Option<&[u8]>,
    ikm: &[u8],
    info: &[u8],
    okm: &mut [u8],
) -> CryptoResult<()>
```

`extract(salt, ikm)` と `expand(prk, info, okm)` を連続実行し、導出鍵を `okm` へ書き込みます。一時生成された PRK は [`Zeroizing`](./Zeroizing.md) により関数終了時に自動ゼロ消去されます。

* **引数：**
  * `salt: Option<&[u8]>` — 任意のソルト値（`None` または空スライス時は 32 バイトのゼロ列）
  * `ikm: &[u8]` — 入力鍵素材
  * `info: &[u8]` — コンテキスト情報
  * `okm: &mut [u8]` — 導出鍵を書き込む出力バッファ（0 〜 8160 バイト）
* **戻り値：** 成功時は `Ok(())`
* **エラー条件：** `okm.len() > 8160` の場合は `okm` をゼロ消去して [`CryptoErrorKind::InvalidOutputLength`](./types/CryptoError.md) を返します。

### hkdfsha256_derive_array

[コード例を見る](../../examples/System.Security.Cryptography/Hkdf.md#hkdfsha256_derive_array)

```rust
pub fn derive_array<const N: usize>(
    salt: Option<&[u8]>,
    ikm: &[u8],
    info: &[u8],
) -> CryptoResult<Zeroizing<[u8; N]>>
```

Extract と Expand を一括実行し、固定長 `N` バイトの導出鍵を [`Zeroizing<[u8; N]>`](./Zeroizing.md) として返却します。AES-256 鍵（`N = 32`）や ChaCha20 鍵・ナンスなどの固定長鍵をヒープ割り当てなしで導出する際に適しています。

* **引数：**
  * `salt: Option<&[u8]>` — 任意のソルト値
  * `ikm: &[u8]` — 入力鍵素材
  * `info: &[u8]` — コンテキスト情報
* **戻り値：** 導出鍵を包む `Ok(Zeroizing<[u8; N]>)`
* **エラー条件：** `N > 8160` の場合は [`CryptoErrorKind::InvalidOutputLength`](./types/CryptoError.md) を返します。

---

### hkdfsha384_extract

[コード例を見る](../../examples/System.Security.Cryptography/Hkdf.md#hkdfsha384_extract)

```rust
pub fn extract(salt: Option<&[u8]>, ikm: &[u8]) -> Zeroizing<[u8; 48]>
```

HKDF-Extract 段階（`HMAC-SHA384(salt, ikm)`）を実行し、48 バイトの疑似ランダム鍵（PRK）を [`Zeroizing<[u8; 48]>`](./Zeroizing.md) として返します。

* **引数：**
  * `salt: Option<&[u8]>` — 任意のソルト値（`None` または空スライス時は 48 バイトのゼロ列）
  * `ikm: &[u8]` — 入力鍵素材
* **戻り値：** 48 バイトの PRK を包む [`Zeroizing<[u8; 48]>`](./Zeroizing.md)

### hkdfsha384_expand

[コード例を見る](../../examples/System.Security.Cryptography/Hkdf.md#hkdfsha384_expand)

```rust
pub fn expand(prk: &[u8], info: &[u8], okm: &mut [u8]) -> CryptoResult<()>
```

疑似ランダム鍵 `prk` とコンテキスト `info` から、出力バッファ `okm` へ鍵素材を導出します。

* **引数：**
  * `prk: &[u8]` — 疑似ランダム鍵（48 バイト以上）
  * `info: &[u8]` — コンテキスト情報
  * `okm: &mut [u8]` — 出力バッファ（0 〜 12240 バイト）
* **戻り値：** 成功時は `Ok(())`
* **エラー条件：**
  * `prk.len() < 48` の場合：`okm` をゼロ消去して [`CryptoErrorKind::InvalidKeyLength`](./types/CryptoError.md) を返します。
  * `okm.len() > 12240`（`HkdfSha384::MAX_OUTPUT_SIZE` 超過）の場合：`okm` をゼロ消去して [`CryptoErrorKind::InvalidOutputLength`](./types/CryptoError.md) を返します。

### hkdfsha384_derive_key

[コード例を見る](../../examples/System.Security.Cryptography/Hkdf.md#hkdfsha384_derive_key)

```rust
pub fn derive_key(
    salt: Option<&[u8]>,
    ikm: &[u8],
    info: &[u8],
    okm: &mut [u8],
) -> CryptoResult<()>
```

HKDF-SHA-384 の Extract と Expand を一括実行し、導出鍵を `okm` へ書き込みます。

* **引数：**
  * `salt: Option<&[u8]>` — 任意のソルト値（`None` または空スライス時は 48 バイトのゼロ列）
  * `ikm: &[u8]` — 入力鍵素材
  * `info: &[u8]` — コンテキスト情報
  * `okm: &mut [u8]` — 出力バッファ（0 〜 12240 バイト）
* **戻り値：** 成功時は `Ok(())`
* **エラー条件：** `okm.len() > 12240` の場合は `okm` をゼロ消去して [`CryptoErrorKind::InvalidOutputLength`](./types/CryptoError.md) を返します。

### hkdfsha384_derive_array

[コード例を見る](../../examples/System.Security.Cryptography/Hkdf.md#hkdfsha384_derive_array)

```rust
pub fn derive_array<const N: usize>(
    salt: Option<&[u8]>,
    ikm: &[u8],
    info: &[u8],
) -> CryptoResult<Zeroizing<[u8; N]>>
```

HKDF-SHA-384 の Extract と Expand を一括実行し、固定長 `N` バイトの導出鍵を [`Zeroizing<[u8; N]>`](./Zeroizing.md) として返します。

* **引数：**
  * `salt: Option<&[u8]>` — 任意のソルト値
  * `ikm: &[u8]` — 入力鍵素材
  * `info: &[u8]` — コンテキスト情報
* **戻り値：** 導出鍵を包む `Ok(Zeroizing<[u8; N]>)`
* **エラー条件：** `N > 12240` の場合は [`CryptoErrorKind::InvalidOutputLength`](./types/CryptoError.md) を返します。

---

### hkdfsha512_extract

[コード例を見る](../../examples/System.Security.Cryptography/Hkdf.md#hkdfsha512_extract)

```rust
pub fn extract(salt: Option<&[u8]>, ikm: &[u8]) -> Zeroizing<[u8; 64]>
```

HKDF-Extract 段階（`HMAC-SHA512(salt, ikm)`）を実行し、64 バイトの疑似ランダム鍵（PRK）を [`Zeroizing<[u8; 64]>`](./Zeroizing.md) として返します。

* **引数：**
  * `salt: Option<&[u8]>` — 任意のソルト値（`None` または空スライス時は 64 バイトのゼロ列）
  * `ikm: &[u8]` — 入力鍵素材
* **戻り値：** 64 バイトの PRK を包む [`Zeroizing<[u8; 64]>`](./Zeroizing.md)

### hkdfsha512_expand

[コード例を見る](../../examples/System.Security.Cryptography/Hkdf.md#hkdfsha512_expand)

```rust
pub fn expand(prk: &[u8], info: &[u8], okm: &mut [u8]) -> CryptoResult<()>
```

疑似ランダム鍵 `prk` とコンテキスト `info` から、出力バッファ `okm` へ鍵素材を導出します。

* **引数：**
  * `prk: &[u8]` — 疑似ランダム鍵（64 バイト以上）
  * `info: &[u8]` — コンテキスト情報
  * `okm: &mut [u8]` — 出力バッファ（0 〜 16320 バイト）
* **戻り値：** 成功時は `Ok(())`
* **エラー条件：**
  * `prk.len() < 64` の場合：`okm` をゼロ消去して [`CryptoErrorKind::InvalidKeyLength`](./types/CryptoError.md) を返します。
  * `okm.len() > 16320`（`HkdfSha512::MAX_OUTPUT_SIZE` 超過）の場合：`okm` をゼロ消去して [`CryptoErrorKind::InvalidOutputLength`](./types/CryptoError.md) を返します。

### hkdfsha512_derive_key

[コード例を見る](../../examples/System.Security.Cryptography/Hkdf.md#hkdfsha512_derive_key)

```rust
pub fn derive_key(
    salt: Option<&[u8]>,
    ikm: &[u8],
    info: &[u8],
    okm: &mut [u8],
) -> CryptoResult<()>
```

HKDF-SHA-512 の Extract と Expand を一括実行し、導出鍵を `okm` へ書き込みます。

* **引数：**
  * `salt: Option<&[u8]>` — 任意のソルト値（`None` または空スライス時は 64 バイトのゼロ列）
  * `ikm: &[u8]` — 入力鍵素材
  * `info: &[u8]` — コンテキスト情報
  * `okm: &mut [u8]` — 出力バッファ（0 〜 16320 バイト）
* **戻り値：** 成功時は `Ok(())`
* **エラー条件：** `okm.len() > 16320` の場合は `okm` をゼロ消去して [`CryptoErrorKind::InvalidOutputLength`](./types/CryptoError.md) を返します。

### hkdfsha512_derive_array

[コード例を見る](../../examples/System.Security.Cryptography/Hkdf.md#hkdfsha512_derive_array)

```rust
pub fn derive_array<const N: usize>(
    salt: Option<&[u8]>,
    ikm: &[u8],
    info: &[u8],
) -> CryptoResult<Zeroizing<[u8; N]>>
```

HKDF-SHA-512 の Extract と Expand を一括実行し、固定長 `N` バイトの導出鍵を [`Zeroizing<[u8; N]>`](./Zeroizing.md) として返します。

* **引数：**
  * `salt: Option<&[u8]>` — 任意のソルト値
  * `ikm: &[u8]` — 入力鍵素材
  * `info: &[u8]` — コンテキスト情報
* **戻り値：** 導出鍵を包む `Ok(Zeroizing<[u8; N]>)`
* **エラー条件：** `N > 16320` の場合は [`CryptoErrorKind::InvalidOutputLength`](./types/CryptoError.md) を返します。
