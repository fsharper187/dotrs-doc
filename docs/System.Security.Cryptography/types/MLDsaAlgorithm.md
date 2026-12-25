[仕様トップ](../../index.md) > [System.Security.Cryptography](../index.md) > MLDsaAlgorithm ｜ [この型のコード例一覧へ](../../../examples/System.Security.Cryptography/types/MLDsaAlgorithm.md)

# MLDsaAlgorithm

NIST FIPS 204 [`MLDsa`](../MLDsa.md) のパラメータセット識別列挙型です。

* **名前空間：** `dotrs::System::Security::Cryptography`（`dotrs::prelude` 非収録のため明示 `use` が必要）
* **対応する .NET 11 型：** `System.Security.Cryptography.MLDsaAlgorithm`
* **必要な Cargo Feature：** `pqc`（`crypto` 自動有効）
* **導出・実装トレイト：** `Clone`, `Copy`, `Debug`, `PartialEq`, `Eq`, `Hash`, `core::fmt::Display`

## 定数一覧

| 定数 | 型 | 値 / 説明 |
| :--- | :--- | :--- |
| `ALL` | `[Self; 3]` | `[Self::MLDsa44, Self::MLDsa65, Self::MLDsa87]` |

## バリアント・サイズ・OID 一覧

| バリアント | 名称 (`name()`) | OID (`oid_str()`) | 公開鍵 (B) | 秘密鍵 (B) | シード (B) | 署名 (B) | `mu` (B) |
| :--- | :--- | :--- | ---: | ---: | ---: | ---: | ---: |
| `MLDsa44` | `"ML-DSA-44"` | `2.16.840.1.101.3.4.3.17` | 1,312 | 2,560 | 32 | 2,420 | 64 |
| `MLDsa65` | `"ML-DSA-65"` | `2.16.840.1.101.3.4.3.18` | 1,952 | 4,032 | 32 | 3,309 | 64 |
| `MLDsa87` | `"ML-DSA-87"` | `2.16.840.1.101.3.4.3.19` | 2,592 | 4,896 | 32 | 4,627 | 64 |

## メソッド一覧

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `name` | `Name` | `&'static str` | 標準名称文字列を返します（`const fn`） | [例](../../../examples/System.Security.Cryptography/types/MLDsaAlgorithm.md#name) |
| `public_key_size_in_bytes` | `PublicKeySizeInBytes` | `usize` | 公開鍵バイト長（`const fn`） | [例](../../../examples/System.Security.Cryptography/types/MLDsaAlgorithm.md#public_key_size_in_bytes) |
| `secret_key_size_in_bytes` | `PrivateKeySizeInBytes` | `usize` | 拡張秘密鍵バイト長（`const fn`） | [例](../../../examples/System.Security.Cryptography/types/MLDsaAlgorithm.md#secret_key_size_in_bytes) |
| `private_key_size_in_bytes` | `PrivateKeySizeInBytes` | `usize` | `secret_key_size_in_bytes` エイリアス（`const fn`） | [例](../../../examples/System.Security.Cryptography/types/MLDsaAlgorithm.md#private_key_size_in_bytes) |
| `signature_size_in_bytes` | `SignatureSizeInBytes` | `usize` | 署名バイト長（`const fn`） | [例](../../../examples/System.Security.Cryptography/types/MLDsaAlgorithm.md#signature_size_in_bytes) |
| `private_seed_size_in_bytes` | `PrivateSeedSizeInBytes` | `usize` | 秘密シードバイト長（常に `32`、`const fn`） | [例](../../../examples/System.Security.Cryptography/types/MLDsaAlgorithm.md#private_seed_size_in_bytes) |
| `mu_size_in_bytes` | `MuSizeInBytes` | `usize` | 外部 `mu` バイト長（常に `64`、`const fn`） | [例](../../../examples/System.Security.Cryptography/types/MLDsaAlgorithm.md#mu_size_in_bytes) |
| `oid_str` | 独自拡張 | `&'static str` | NIST CSOR OID 文字列（`const fn`） | [例](../../../examples/System.Security.Cryptography/types/MLDsaAlgorithm.md#oid_str) |

## メソッド詳細

### name
[コード例を見る](../../../examples/System.Security.Cryptography/types/MLDsaAlgorithm.md#name)

```rust
pub const fn name(self) -> &'static str
```

### public_key_size_in_bytes
[コード例を見る](../../../examples/System.Security.Cryptography/types/MLDsaAlgorithm.md#public_key_size_in_bytes)

```rust
pub const fn public_key_size_in_bytes(self) -> usize
```

### secret_key_size_in_bytes
[コード例を見る](../../../examples/System.Security.Cryptography/types/MLDsaAlgorithm.md#secret_key_size_in_bytes)

```rust
pub const fn secret_key_size_in_bytes(self) -> usize
```

### private_key_size_in_bytes
[コード例を見る](../../../examples/System.Security.Cryptography/types/MLDsaAlgorithm.md#private_key_size_in_bytes)

```rust
pub const fn private_key_size_in_bytes(self) -> usize
```

### signature_size_in_bytes
[コード例を見る](../../../examples/System.Security.Cryptography/types/MLDsaAlgorithm.md#signature_size_in_bytes)

```rust
pub const fn signature_size_in_bytes(self) -> usize
```

### private_seed_size_in_bytes
[コード例を見る](../../../examples/System.Security.Cryptography/types/MLDsaAlgorithm.md#private_seed_size_in_bytes)

```rust
pub const fn private_seed_size_in_bytes(self) -> usize
```

### mu_size_in_bytes
[コード例を見る](../../../examples/System.Security.Cryptography/types/MLDsaAlgorithm.md#mu_size_in_bytes)

```rust
pub const fn mu_size_in_bytes(self) -> usize
```

### oid_str
[コード例を見る](../../../examples/System.Security.Cryptography/types/MLDsaAlgorithm.md#oid_str)

```rust
pub const fn oid_str(self) -> &'static str
```
