[仕様トップ](../../index.md) > [System.Security.Cryptography](../index.md) > RsaEncryptionPadding ｜ [この型のコード例一覧へ](../../../examples/System.Security.Cryptography/types/RsaEncryptionPadding.md)

# RsaEncryptionPadding

[`Rsa::encrypt`](../Rsa.md#encrypt) / [`Rsa::decrypt`](../Rsa.md#decrypt) で使用する暗号化パディング方式列挙型です。

* **名前空間：** `dotrs::System::Security::Cryptography`（`dotrs::prelude` 非収録のため明示 `use` が必要）
* **対応する .NET 11 型：** `System.Security.Cryptography.RSAEncryptionPadding`
* **必要な Cargo Feature：** `rsa`（`crypto` 自動有効）
* **導出・実装トレイト：** `Clone`, `Debug`, `PartialEq`, `Eq`

## バリアント一覧

| バリアント | ペイロード | 説明 |
| :--- | :--- | :--- |
| `Pkcs1` | なし | PKCS#1 v1.5 暗号化パディング |
| `Oaep` | [`RsaHashAlgorithm`](./RsaHashAlgorithm.md) | RSA-OAEP（空ラベル） |
| `OaepWithLabel` | `{ hash: RsaHashAlgorithm, label: Vec<u8> }` | RSA-OAEP（任意ラベル指定） |

## メソッド一覧

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `pkcs1` | `RSAEncryptionPadding.Pkcs1` | `Self` | PKCS#1 v1.5 を返します（`const fn`） | [例](../../../examples/System.Security.Cryptography/types/RsaEncryptionPadding.md#pkcs1) |
| `oaep` | `CreateOaep(HashAlgorithmName)` | `Self` | 指定ハッシュの OAEP（空ラベル）を返します（`const fn`） | [例](../../../examples/System.Security.Cryptography/types/RsaEncryptionPadding.md#oaep) |
| `oaep_sha1` | `OaepSHA1` | `Self` | OAEP-SHA1 を返します（`const fn`） | [例](../../../examples/System.Security.Cryptography/types/RsaEncryptionPadding.md#oaep_sha1) |
| `oaep_sha256` | `OaepSHA256` | `Self` | OAEP-SHA256 を返します（`const fn`） | [例](../../../examples/System.Security.Cryptography/types/RsaEncryptionPadding.md#oaep_sha256) |
| `oaep_sha384` | `OaepSHA384` | `Self` | OAEP-SHA384 を返します（`const fn`） | [例](../../../examples/System.Security.Cryptography/types/RsaEncryptionPadding.md#oaep_sha384) |
| `oaep_sha512` | `OaepSHA512` | `Self` | OAEP-SHA512 を返します（`const fn`） | [例](../../../examples/System.Security.Cryptography/types/RsaEncryptionPadding.md#oaep_sha512) |
| `oaep_sha3_256` | `OaepSHA3_256` | `Self` | OAEP-SHA3-256 を返します（`const fn`） | [例](../../../examples/System.Security.Cryptography/types/RsaEncryptionPadding.md#oaep_sha3_256) |
| `oaep_sha3_384` | `OaepSHA3_384` | `Self` | OAEP-SHA3-384 を返します（`const fn`） | [例](../../../examples/System.Security.Cryptography/types/RsaEncryptionPadding.md#oaep_sha3_384) |
| `oaep_sha3_512` | `OaepSHA3_512` | `Self` | OAEP-SHA3-512 を返します（`const fn`） | [例](../../../examples/System.Security.Cryptography/types/RsaEncryptionPadding.md#oaep_sha3_512) |
| `oaep_with_label` | 独自拡張 | `Self` | ラベル付き OAEP を返します（空ラベル時は `Oaep` へ正規化） | [例](../../../examples/System.Security.Cryptography/types/RsaEncryptionPadding.md#oaep_with_label) |

## メソッド詳細

### pkcs1
[コード例を見る](../../../examples/System.Security.Cryptography/types/RsaEncryptionPadding.md#pkcs1)

```rust
pub const fn pkcs1() -> Self
```

### oaep
[コード例を見る](../../../examples/System.Security.Cryptography/types/RsaEncryptionPadding.md#oaep)

```rust
pub const fn oaep(hash: RsaHashAlgorithm) -> Self
```

### oaep_sha1
[コード例を見る](../../../examples/System.Security.Cryptography/types/RsaEncryptionPadding.md#oaep_sha1)

```rust
pub const fn oaep_sha1() -> Self
```

### oaep_sha256
[コード例を見る](../../../examples/System.Security.Cryptography/types/RsaEncryptionPadding.md#oaep_sha256)

```rust
pub const fn oaep_sha256() -> Self
```

### oaep_sha384
[コード例を見る](../../../examples/System.Security.Cryptography/types/RsaEncryptionPadding.md#oaep_sha384)

```rust
pub const fn oaep_sha384() -> Self
```

### oaep_sha512
[コード例を見る](../../../examples/System.Security.Cryptography/types/RsaEncryptionPadding.md#oaep_sha512)

```rust
pub const fn oaep_sha512() -> Self
```

### oaep_sha3_256
[コード例を見る](../../../examples/System.Security.Cryptography/types/RsaEncryptionPadding.md#oaep_sha3_256)

```rust
pub const fn oaep_sha3_256() -> Self
```

### oaep_sha3_384
[コード例を見る](../../../examples/System.Security.Cryptography/types/RsaEncryptionPadding.md#oaep_sha3_384)

```rust
pub const fn oaep_sha3_384() -> Self
```

### oaep_sha3_512
[コード例を見る](../../../examples/System.Security.Cryptography/types/RsaEncryptionPadding.md#oaep_sha3_512)

```rust
pub const fn oaep_sha3_512() -> Self
```

### oaep_with_label
[コード例を見る](../../../examples/System.Security.Cryptography/types/RsaEncryptionPadding.md#oaep_with_label)

```rust
pub fn oaep_with_label(hash: RsaHashAlgorithm, label: Vec<u8>) -> Self
```

`label` が空の場合は `Self::Oaep(hash)` を、非空の場合は `Self::OaepWithLabel { hash, label }` を返します。
