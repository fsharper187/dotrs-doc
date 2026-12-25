[仕様トップ](../../index.md) > [System.Security.Cryptography](../index.md) > Argon2Quota ｜ [この型のコード例一覧へ](../../../examples/System.Security.Cryptography/types/Argon2Quota.md)

# Argon2Quota

OOM および CPU 枯渇 DoS 攻撃を防ぐための [`Argon2id`](../Argon2id.md) リソース上限設定構造体です。すべての導出・PHC 検証 API でヒープ確保の**前**に検証されます。

* **名前空間：** `dotrs::System::Security::Cryptography`（`dotrs::prelude` 非収録のため明示 `use` が必要）
* **対応する .NET 11 型：** なし（`dotrs` 独自拡張）
* **必要な Cargo Feature：** `crypto`
* **導出・実装トレイト：** `Clone`, `Copy`, `Debug`, `PartialEq`, `Eq`, `Default`

## 構造体フィールド一覧

| フィールド | 型 | 既定値 | 説明 |
| :--- | :--- | :--- | :--- |
| `max_memory_kib` | `u32` | `262_144`（256 MiB） | 許容する最大メモリコスト（KiB 単位） |
| `max_time_cost` | `u32` | `16` | 許容する最大反復回数 |
| `max_parallelism` | `u32` | `16` | 許容する最大並列度（レーン数） |
| `max_output_len` | `usize` | `128` | 許容する最大出力タグ長（バイト単位） |

## メソッド一覧

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `new` | なし（独自拡張） | `Self` | 既定上限値で生成します（`const fn`） | [例](../../../examples/System.Security.Cryptography/types/Argon2Quota.md#new) |
| `with_max_memory_kib` | なし（独自拡張） | `Self` | 最大メモリコスト（KiB）を設定します（`const fn`） | [例](../../../examples/System.Security.Cryptography/types/Argon2Quota.md#with_max_memory_kib) |
| `with_max_time_cost` | なし（独自拡張） | `Self` | 最大反復回数を設定します（`const fn`） | [例](../../../examples/System.Security.Cryptography/types/Argon2Quota.md#with_max_time_cost) |
| `with_max_parallelism` | なし（独自拡張） | `Self` | 最大並列度を設定します（`const fn`） | [例](../../../examples/System.Security.Cryptography/types/Argon2Quota.md#with_max_parallelism) |
| `with_max_output_len` | なし（独自拡張） | `Self` | 最大出力タグ長（バイト）を設定します（`const fn`） | [例](../../../examples/System.Security.Cryptography/types/Argon2Quota.md#with_max_output_len) |
| `check` | なし（独自拡張） | [`CryptoResult<()>`](./CryptoError.md) | パラメータと出力長が上限以内かを事前検証します | [例](../../../examples/System.Security.Cryptography/types/Argon2Quota.md#check) |

## メソッド詳細

### new
[コード例を見る](../../../examples/System.Security.Cryptography/types/Argon2Quota.md#new)

```rust
pub const fn new() -> Self
```

既定の上限値（`max_memory_kib = 262_144`, `max_time_cost = 16`, `max_parallelism = 16`, `max_output_len = 128`）で生成します。

### with_max_memory_kib
[コード例を見る](../../../examples/System.Security.Cryptography/types/Argon2Quota.md#with_max_memory_kib)

```rust
pub const fn with_max_memory_kib(mut self, max_memory_kib: u32) -> Self
```

最大メモリコスト（KiB）を設定します。

### with_max_time_cost
[コード例を見る](../../../examples/System.Security.Cryptography/types/Argon2Quota.md#with_max_time_cost)

```rust
pub const fn with_max_time_cost(mut self, max_time_cost: u32) -> Self
```

最大反復回数を設定します。

### with_max_parallelism
[コード例を見る](../../../examples/System.Security.Cryptography/types/Argon2Quota.md#with_max_parallelism)

```rust
pub const fn with_max_parallelism(mut self, max_parallelism: u32) -> Self
```

最大並列度（レーン数）を設定します。

### with_max_output_len
[コード例を見る](../../../examples/System.Security.Cryptography/types/Argon2Quota.md#with_max_output_len)

```rust
pub const fn with_max_output_len(mut self, max_output_len: usize) -> Self
```

最大出力タグ長（バイト）を設定します。

### check
[コード例を見る](../../../examples/System.Security.Cryptography/types/Argon2Quota.md#check)

```rust
pub fn check(&self, params: &Argon2Params, output_len: usize) -> CryptoResult<()>
```

ヒープ確保前に `params` と `output_len` が上限以内かを検証します。

* **エラー条件：**
  * メモリコスト・反復回数・並列度超過：[`CryptoErrorKind::InvalidParameter`](./CryptoError.md)
  * 出力長超過：[`CryptoErrorKind::InvalidOutputLength`](./CryptoError.md)
