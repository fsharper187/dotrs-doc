[仕様トップ](../../index.md) > [System.Security.Cryptography](../index.md) > Argon2Params ｜ [この型のコード例一覧へ](../../../examples/System.Security.Cryptography/types/Argon2Params.md)

# Argon2Params

IETF RFC 9106 [`Argon2id`](../Argon2id.md) の計算パラメータ（メモリコスト・反復回数・並列度・出力タグ長・オプション秘密鍵 `K`・関連データ `X`）を保持する型です。

* **名前空間：** `dotrs::System::Security::Cryptography`（`dotrs::prelude` 非収録のため明示 `use` が必要）
* **対応する .NET 11 型：** なし（`dotrs` 独自拡張）
* **必要な Cargo Feature：** `crypto`
* **導出・実装トレイト：** `Clone`, `PartialEq`, `Eq`（`secret` は `fixed_time_eq` で定数時間比較）, `core::fmt::Debug`（`secret` は `"[REDACTED]"` 出力）

## メソッド一覧

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `create` | なし（独自拡張） | [`CryptoResult<Self>`](./CryptoError.md) | 値域を検証してパラメータを生成します | [例](../../../examples/System.Security.Cryptography/types/Argon2Params.md#create) |
| `owasp_recommended` | なし（独自拡張） | `Self` | OWASP 推奨プリセット（`m=19456, t=2, p=1, out=32`）を返します（`const fn`） | [例](../../../examples/System.Security.Cryptography/types/Argon2Params.md#owasp_recommended) |
| `rfc9106_second_recommended` | なし（独自拡張） | `Self` | RFC 9106 第 2 推奨プリセット（`m=65536, t=3, p=4, out=32`）を返します（`const fn`） | [例](../../../examples/System.Security.Cryptography/types/Argon2Params.md#rfc9106_second_recommended) |
| `with_secret` | なし（独自拡張） | `Self` | オプションの秘密鍵（ペッパー `K`）を設定します | [例](../../../examples/System.Security.Cryptography/types/Argon2Params.md#with_secret) |
| `with_associated_data` | なし（独自拡張） | `Self` | オプションの関連データ（`X`）を設定します | [例](../../../examples/System.Security.Cryptography/types/Argon2Params.md#with_associated_data) |
| `m_cost_kib` | なし（独自拡張） | `u32` | メモリコスト（KiB）を返します（`const fn`） | [例](../../../examples/System.Security.Cryptography/types/Argon2Params.md#m_cost_kib) |
| `t_cost` | なし（独自拡張） | `u32` | 反復回数を返します（`const fn`） | [例](../../../examples/System.Security.Cryptography/types/Argon2Params.md#t_cost) |
| `p_cost` | なし（独自拡張） | `u32` | 並列度（レーン数）を返します（`const fn`） | [例](../../../examples/System.Security.Cryptography/types/Argon2Params.md#p_cost) |
| `output_len` | なし（独自拡張） | `usize` | 出力タグ長（バイト）を返します（`const fn`） | [例](../../../examples/System.Security.Cryptography/types/Argon2Params.md#output_len) |
| `secret` | なし（独自拡張） | `&[u8]` | 設定された秘密鍵の参照を返します | [例](../../../examples/System.Security.Cryptography/types/Argon2Params.md#secret) |
| `associated_data` | なし（独自拡張） | `&[u8]` | 設定された関連データの参照を返します | [例](../../../examples/System.Security.Cryptography/types/Argon2Params.md#associated_data) |

## メソッド詳細

### create
[コード例を見る](../../../examples/System.Security.Cryptography/types/Argon2Params.md#create)

```rust
pub fn create(
    m_cost_kib: u32,
    t_cost: u32,
    p_cost: u32,
    output_len: usize,
) -> CryptoResult<Self>
```

値域を検証して `Argon2Params` を生成します。

* **制約条件：**
  * `1 <= p_cost <= 16_777_215`（`2^24 - 1`）
  * `t_cost >= 1`
  * `m_cost_kib >= 8 * p_cost`
  * `4 <= output_len <= u32::MAX`
* **エラー条件：** `p_cost` / `t_cost` / `m_cost_kib` 違反は [`CryptoErrorKind::InvalidParameter`](./CryptoError.md)、`output_len` 違反は `InvalidOutputLength` を返します。

### owasp_recommended
[コード例を見る](../../../examples/System.Security.Cryptography/types/Argon2Params.md#owasp_recommended)

```rust
pub const fn owasp_recommended() -> Self
```

OWASP 推奨プリセット（`m = 19_456` KiB, `t = 2`, `p = 1`, 出力 32 バイト）を返します。

### rfc9106_second_recommended
[コード例を見る](../../../examples/System.Security.Cryptography/types/Argon2Params.md#rfc9106_second_recommended)

```rust
pub const fn rfc9106_second_recommended() -> Self
```

RFC 9106 第 2 推奨プリセット（`m = 65_536` KiB, `t = 3`, `p = 4`, 出力 32 バイト）を返します。

### with_secret
[コード例を見る](../../../examples/System.Security.Cryptography/types/Argon2Params.md#with_secret)

```rust
pub fn with_secret(mut self, secret: &[u8]) -> Self
```

オプションの秘密鍵（ペッパー `K`）を設定します。内部では [`Zeroizing<Vec<u8>>`](../Zeroizing.md) で保持され、`Drop` 時に自動ゼロ化されます。

### with_associated_data
[コード例を見る](../../../examples/System.Security.Cryptography/types/Argon2Params.md#with_associated_data)

```rust
pub fn with_associated_data(mut self, associated_data: &[u8]) -> Self
```

オプションの関連データ（`X`）を設定します。

### m_cost_kib
[コード例を見る](../../../examples/System.Security.Cryptography/types/Argon2Params.md#m_cost_kib)

```rust
pub const fn m_cost_kib(&self) -> u32
```

設定されているメモリコスト（KiB 単位）を返します。

### t_cost
[コード例を見る](../../../examples/System.Security.Cryptography/types/Argon2Params.md#t_cost)

```rust
pub const fn t_cost(&self) -> u32
```

設定されている反復回数を返します。

### p_cost
[コード例を見る](../../../examples/System.Security.Cryptography/types/Argon2Params.md#p_cost)

```rust
pub const fn p_cost(&self) -> u32
```

設定されている並列度（レーン数）を返します。

### output_len
[コード例を見る](../../../examples/System.Security.Cryptography/types/Argon2Params.md#output_len)

```rust
pub const fn output_len(&self) -> usize
```

設定されている出力タグ長（バイト単位）を返します。

### secret
[コード例を見る](../../../examples/System.Security.Cryptography/types/Argon2Params.md#secret)

```rust
pub fn secret(&self) -> &[u8]
```

設定されているオプション秘密鍵（ペッパー `K`）の参照スライスを返します。

### associated_data
[コード例を見る](../../../examples/System.Security.Cryptography/types/Argon2Params.md#associated_data)

```rust
pub fn associated_data(&self) -> &[u8]
```

設定されているオプション関連データ（`X`）の参照スライスを返します。
