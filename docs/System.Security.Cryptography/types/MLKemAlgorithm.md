[仕様トップ](../../index.md) > [System.Security.Cryptography](../index.md) > MLKemAlgorithm ｜ [この型のコード例一覧へ](../../../examples/System.Security.Cryptography/types/MLKemAlgorithm.md)

# MLKemAlgorithm

NIST FIPS 203 [`MLKem`](../MLKem.md) のパラメータセット識別列挙型です。

* **名前空間：** `dotrs::System::Security::Cryptography`（`dotrs::prelude` 非収録のため明示 `use` が必要）
* **対応する .NET 11 型：** `System.Security.Cryptography.MLKemAlgorithm`
* **必要な Cargo Feature：** `pqc`（`crypto` 自動有効）
* **導出・実装トレイト：** `Clone`, `Copy`, `Debug`, `PartialEq`, `Eq`, `Hash`, `core::fmt::Display`

## 定数一覧

| 定数 | 型 | 値 / 説明 |
| :--- | :--- | :--- |
| `ALL` | `[Self; 3]` | `[Self::MLKem512, Self::MLKem768, Self::MLKem1024]` |

## バリアント・サイズ・OID 一覧

| バリアント | 名称 (`name()`) | OID (`oid_str()`) | 公開鍵 `ek` (B) | 秘密鍵 `dk` (B) | シード (B) | 暗号文 (B) | 共有秘密 (B) |
| :--- | :--- | :--- | ---: | ---: | ---: | ---: | ---: |
| `MLKem512` | `"ML-KEM-512"` | `2.16.840.1.101.3.4.4.1` | 800 | 1,632 | 64 | 768 | 32 |
| `MLKem768` | `"ML-KEM-768"` | `2.16.840.1.101.3.4.4.2` | 1,184 | 2,400 | 64 | 1,088 | 32 |
| `MLKem1024` | `"ML-KEM-1024"` | `2.16.840.1.101.3.4.4.3` | 1,568 | 3,168 | 64 | 1,568 | 32 |

## メソッド一覧

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `name` | `Name` | `&'static str` | 標準名称文字列を返します（`const fn`） | [例](../../../examples/System.Security.Cryptography/types/MLKemAlgorithm.md#name) |
| `encapsulation_key_size_in_bytes` | `EncapsulationKeySizeInBytes` | `usize` | 公開鍵 `ek` バイト長（`const fn`） | [例](../../../examples/System.Security.Cryptography/types/MLKemAlgorithm.md#encapsulation_key_size_in_bytes) |
| `decapsulation_key_size_in_bytes` | `DecapsulationKeySizeInBytes` | `usize` | 秘密鍵 `dk` バイト長（`const fn`） | [例](../../../examples/System.Security.Cryptography/types/MLKemAlgorithm.md#decapsulation_key_size_in_bytes) |
| `ciphertext_size_in_bytes` | `CiphertextSizeInBytes` | `usize` | 暗号文バイト長（`const fn`） | [例](../../../examples/System.Security.Cryptography/types/MLKemAlgorithm.md#ciphertext_size_in_bytes) |
| `shared_secret_size_in_bytes` | `SharedSecretSizeInBytes` | `usize` | 共有秘密バイト長（常に `32`、`const fn`） | [例](../../../examples/System.Security.Cryptography/types/MLKemAlgorithm.md#shared_secret_size_in_bytes) |
| `private_seed_size_in_bytes` | `PrivateSeedSizeInBytes` | `usize` | 秘密シードバイト長（常に `64`、`const fn`） | [例](../../../examples/System.Security.Cryptography/types/MLKemAlgorithm.md#private_seed_size_in_bytes) |
| `oid_str` | 独自拡張 | `&'static str` | NIST CSOR OID 文字列（`const fn`） | [例](../../../examples/System.Security.Cryptography/types/MLKemAlgorithm.md#oid_str) |

## メソッド詳細

### name
[コード例を見る](../../../examples/System.Security.Cryptography/types/MLKemAlgorithm.md#name)

```rust
pub const fn name(self) -> &'static str
```

### encapsulation_key_size_in_bytes
[コード例を見る](../../../examples/System.Security.Cryptography/types/MLKemAlgorithm.md#encapsulation_key_size_in_bytes)

```rust
pub const fn encapsulation_key_size_in_bytes(self) -> usize
```

### decapsulation_key_size_in_bytes
[コード例を見る](../../../examples/System.Security.Cryptography/types/MLKemAlgorithm.md#decapsulation_key_size_in_bytes)

```rust
pub const fn decapsulation_key_size_in_bytes(self) -> usize
```

### ciphertext_size_in_bytes
[コード例を見る](../../../examples/System.Security.Cryptography/types/MLKemAlgorithm.md#ciphertext_size_in_bytes)

```rust
pub const fn ciphertext_size_in_bytes(self) -> usize
```

### shared_secret_size_in_bytes
[コード例を見る](../../../examples/System.Security.Cryptography/types/MLKemAlgorithm.md#shared_secret_size_in_bytes)

```rust
pub const fn shared_secret_size_in_bytes(self) -> usize
```

### private_seed_size_in_bytes
[コード例を見る](../../../examples/System.Security.Cryptography/types/MLKemAlgorithm.md#private_seed_size_in_bytes)

```rust
pub const fn private_seed_size_in_bytes(self) -> usize
```

### oid_str
[コード例を見る](../../../examples/System.Security.Cryptography/types/MLKemAlgorithm.md#oid_str)

```rust
pub const fn oid_str(self) -> &'static str
```
