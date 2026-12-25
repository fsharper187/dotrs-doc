[仕様トップ](../../index.md) > [System.Security.Cryptography](../index.md) > SlhDsaAlgorithm ｜ [この型のコード例一覧へ](../../../examples/System.Security.Cryptography/types/SlhDsaAlgorithm.md)

# SlhDsaAlgorithm

NIST FIPS 205 [`SlhDsa`](../SlhDsa.md) の全 12 パラメータセット識別列挙型です（SHA2 系 6 種 ＋ SHAKE 系 6 種）。

* **名前空間：** `dotrs::System::Security::Cryptography`（`dotrs::prelude` 非収録のため明示 `use` が必要）
* **対応する .NET 11 型：** `System.Security.Cryptography.SlhDsaAlgorithm`
* **必要な Cargo Feature：** `pqc`（`crypto` 自動有効）
* **導出・実装トレイト：** `Clone`, `Copy`, `Debug`, `PartialEq`, `Eq`, `Hash`, `core::fmt::Display`

## 定数一覧

| 定数 | 型 | 値 / 説明 |
| :--- | :--- | :--- |
| `ALL` | `[Self; 12]` | SHA2 系 6 種 → SHAKE 系 6 種の全 12 セット一覧 |

## バリアント・サイズ・OID 一覧

| バリアント | 名称 (`name()`) | OID (`oid_str()`) | `n` (B) | 公開鍵 `2n` | 秘密鍵 `4n` | シード `3n` | 署名 (B) |
| :--- | :--- | :--- | ---: | ---: | ---: | ---: | ---: |
| `SlhDsaSha2_128s` | `"SLH-DSA-SHA2-128s"` | `2.16.840.1.101.3.4.3.20` | 16 | 32 | 64 | 48 | 7,856 |
| `SlhDsaSha2_128f` | `"SLH-DSA-SHA2-128f"` | `2.16.840.1.101.3.4.3.21` | 16 | 32 | 64 | 48 | 17,088 |
| `SlhDsaSha2_192s` | `"SLH-DSA-SHA2-192s"` | `2.16.840.1.101.3.4.3.22` | 24 | 48 | 96 | 72 | 16,224 |
| `SlhDsaSha2_192f` | `"SLH-DSA-SHA2-192f"` | `2.16.840.1.101.3.4.3.23` | 24 | 48 | 96 | 72 | 35,664 |
| `SlhDsaSha2_256s` | `"SLH-DSA-SHA2-256s"` | `2.16.840.1.101.3.4.3.24` | 32 | 64 | 128 | 96 | 29,792 |
| `SlhDsaSha2_256f` | `"SLH-DSA-SHA2-256f"` | `2.16.840.1.101.3.4.3.25` | 32 | 64 | 128 | 96 | 49,856 |
| `SlhDsaShake128s` | `"SLH-DSA-SHAKE-128s"` | `2.16.840.1.101.3.4.3.26` | 16 | 32 | 64 | 48 | 7,856 |
| `SlhDsaShake128f` | `"SLH-DSA-SHAKE-128f"` | `2.16.840.1.101.3.4.3.27` | 16 | 32 | 64 | 48 | 17,088 |
| `SlhDsaShake192s` | `"SLH-DSA-SHAKE-192s"` | `2.16.840.1.101.3.4.3.28` | 24 | 48 | 96 | 72 | 16,224 |
| `SlhDsaShake192f` | `"SLH-DSA-SHAKE-192f"` | `2.16.840.1.101.3.4.3.29` | 24 | 48 | 96 | 72 | 35,664 |
| `SlhDsaShake256s` | `"SLH-DSA-SHAKE-256s"` | `2.16.840.1.101.3.4.3.30` | 32 | 64 | 128 | 96 | 29,792 |
| `SlhDsaShake256f` | `"SLH-DSA-SHAKE-256f"` | `2.16.840.1.101.3.4.3.31` | 32 | 64 | 128 | 96 | 49,856 |

## メソッド一覧

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `name` | `Name` | `&'static str` | 標準名称文字列（`const fn`） | [例](../../../examples/System.Security.Cryptography/types/SlhDsaAlgorithm.md#name) |
| `security_bytes` | 独自拡張 | `usize` | セキュリティパラメータ `n` バイト長（`const fn`） | [例](../../../examples/System.Security.Cryptography/types/SlhDsaAlgorithm.md#security_bytes) |
| `public_key_size_in_bytes` | `PublicKeySizeInBytes` | `usize` | 公開鍵 `2n` バイト長（`const fn`） | [例](../../../examples/System.Security.Cryptography/types/SlhDsaAlgorithm.md#public_key_size_in_bytes) |
| `secret_key_size_in_bytes` | `PrivateKeySizeInBytes` | `usize` | 秘密鍵 `4n` バイト長（`const fn`） | [例](../../../examples/System.Security.Cryptography/types/SlhDsaAlgorithm.md#secret_key_size_in_bytes) |
| `private_key_size_in_bytes` | `PrivateKeySizeInBytes` | `usize` | `secret_key_size_in_bytes` エイリアス（`const fn`） | [例](../../../examples/System.Security.Cryptography/types/SlhDsaAlgorithm.md#private_key_size_in_bytes) |
| `private_seed_size_in_bytes` | 独自拡張 | `usize` | 秘密シード `3n` バイト長（`const fn`） | [例](../../../examples/System.Security.Cryptography/types/SlhDsaAlgorithm.md#private_seed_size_in_bytes) |
| `signature_size_in_bytes` | `SignatureSizeInBytes` | `usize` | 署名バイト長（`const fn`） | [例](../../../examples/System.Security.Cryptography/types/SlhDsaAlgorithm.md#signature_size_in_bytes) |
| `oid_str` | 独自拡張 | `&'static str` | NIST CSOR OID 文字列（`const fn`） | [例](../../../examples/System.Security.Cryptography/types/SlhDsaAlgorithm.md#oid_str) |

## メソッド詳細

### name
[コード例を見る](../../../examples/System.Security.Cryptography/types/SlhDsaAlgorithm.md#name)

```rust
pub const fn name(self) -> &'static str
```

### security_bytes
[コード例を見る](../../../examples/System.Security.Cryptography/types/SlhDsaAlgorithm.md#security_bytes)

```rust
pub const fn security_bytes(self) -> usize
```

### public_key_size_in_bytes
[コード例を見る](../../../examples/System.Security.Cryptography/types/SlhDsaAlgorithm.md#public_key_size_in_bytes)

```rust
pub const fn public_key_size_in_bytes(self) -> usize
```

### secret_key_size_in_bytes
[コード例を見る](../../../examples/System.Security.Cryptography/types/SlhDsaAlgorithm.md#secret_key_size_in_bytes)

```rust
pub const fn secret_key_size_in_bytes(self) -> usize
```

### private_key_size_in_bytes
[コード例を見る](../../../examples/System.Security.Cryptography/types/SlhDsaAlgorithm.md#private_key_size_in_bytes)

```rust
pub const fn private_key_size_in_bytes(self) -> usize
```

### private_seed_size_in_bytes
[コード例を見る](../../../examples/System.Security.Cryptography/types/SlhDsaAlgorithm.md#private_seed_size_in_bytes)

```rust
pub const fn private_seed_size_in_bytes(self) -> usize
```

### signature_size_in_bytes
[コード例を見る](../../../examples/System.Security.Cryptography/types/SlhDsaAlgorithm.md#signature_size_in_bytes)

```rust
pub const fn signature_size_in_bytes(self) -> usize
```

### oid_str
[コード例を見る](../../../examples/System.Security.Cryptography/types/SlhDsaAlgorithm.md#oid_str)

```rust
pub const fn oid_str(self) -> &'static str
```
