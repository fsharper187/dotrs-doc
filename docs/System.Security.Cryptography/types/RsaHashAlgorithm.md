[仕様トップ](../../index.md) > [System.Security.Cryptography](../index.md) > RsaHashAlgorithm ｜ [この型のコード例一覧へ](../../../examples/System.Security.Cryptography/types/RsaHashAlgorithm.md)

# RsaHashAlgorithm

[`Rsa`](../Rsa.md) の OAEP パディングおよび PKCS#1 v1.5 / PSS 署名で利用するハッシュアルゴリズム列挙型です。

* **名前空間：** `dotrs::System::Security::Cryptography`（`dotrs::prelude` 非収録のため明示 `use` が必要）
* **対応する .NET 11 型：** `System.Security.Cryptography.HashAlgorithmName`（RSA 対応部分）
* **必要な Cargo Feature：** `rsa`（`crypto` 自動有効）
* **導出・実装トレイト：** `Clone`, `Copy`, `Debug`, `PartialEq`, `Eq`, `Hash`

## バリアント一覧

| バリアント | 出力長 (B) | `name()` | 備考 |
| :--- | :---: | :--- | :--- |
| `Sha1` | `20` | `"SHA1"` | レガシー互換用途限定 |
| `Sha256` | `32` | `"SHA256"` | 標準推奨 |
| `Sha384` | `48` | `"SHA384"` | 標準推奨 |
| `Sha512` | `64` | `"SHA512"` | 標準推奨 |
| `Sha3_256` | `32` | `"SHA3-256"` | FIPS 202（PKCS#1 v1.5 署名は RFC 9688 ABSENT 出力） |
| `Sha3_384` | `48` | `"SHA3-384"` | FIPS 202 |
| `Sha3_512` | `64` | `"SHA3-512"` | FIPS 202 |

## メソッド一覧

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `output_size` | 独自拡張 | `usize` | 出力ダイジェストのバイト長を返します（`const fn`） | [例](../../../examples/System.Security.Cryptography/types/RsaHashAlgorithm.md#output_size) |
| `name` | `HashAlgorithmName.Name` | `&'static str` | アルゴリズム名文字列を返します（`const fn`） | [例](../../../examples/System.Security.Cryptography/types/RsaHashAlgorithm.md#name) |
| `hash` | 独自拡張 | `Vec<u8>` | 入力バイト列のハッシュダイジェストを算出します | [例](../../../examples/System.Security.Cryptography/types/RsaHashAlgorithm.md#hash) |

## メソッド詳細

### output_size
[コード例を見る](../../../examples/System.Security.Cryptography/types/RsaHashAlgorithm.md#output_size)

```rust
pub const fn output_size(self) -> usize
```

出力ダイジェストのバイト長を返します。

### name
[コード例を見る](../../../examples/System.Security.Cryptography/types/RsaHashAlgorithm.md#name)

```rust
pub const fn name(self) -> &'static str
```

アルゴリズム名称文字列を返します。

### hash
[コード例を見る](../../../examples/System.Security.Cryptography/types/RsaHashAlgorithm.md#hash)

```rust
pub fn hash(self, data: &[u8]) -> Vec<u8>
```

入力バイト列 `data` をこのアルゴリズムでハッシュ化して返します。
