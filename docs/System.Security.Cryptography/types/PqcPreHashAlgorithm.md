[仕様トップ](../../index.md) > [System.Security.Cryptography](../index.md) > PqcPreHashAlgorithm ｜ [この型のコード例一覧へ](../../../examples/System.Security.Cryptography/types/PqcPreHashAlgorithm.md)

# PqcPreHashAlgorithm

`HashML-DSA`（FIPS 204 §5.4）および `HashSLH-DSA`（FIPS 205 §10.2.1）用のプリハッシュ識別列挙型です。[`MLDsa`](../MLDsa.md) / [`SlhDsa`](../SlhDsa.md) の PreHash 系署名・検証メソッドで使用します。

* **名前空間：** `dotrs::System::Security::Cryptography`（`dotrs::prelude` 非収録のため明示 `use` が必要）
* **対応する .NET 11 型：** `System.Security.Cryptography.HashAlgorithmName`（PQC PreHash 対応部分）
* **必要な Cargo Feature：** `pqc`（`crypto` 自動有効）
* **導出・実装トレイト：** `Clone`, `Copy`, `Debug`, `PartialEq`, `Eq`, `Hash`, `core::fmt::Display`

## 定数一覧

| 定数 | 型 | 値 / 説明 |
| :--- | :--- | :--- |
| `ALL` | `[Self; 8]` | 全 8 プリハッシュアルゴリズム一覧 |

## バリアント・出力長・OID 一覧

| バリアント | 名称 (`name()`) | 出力長 (B) | OID (`oid_str()`) |
| :--- | :--- | :---: | :--- |
| `Sha256` | `"SHA256"` | `32` | `2.16.840.1.101.3.4.2.1` |
| `Sha384` | `"SHA384"` | `48` | `2.16.840.1.101.3.4.2.2` |
| `Sha512` | `"SHA512"` | `64` | `2.16.840.1.101.3.4.2.3` |
| `Sha3_256` | `"SHA3-256"` | `32` | `2.16.840.1.101.3.4.2.8` |
| `Sha3_384` | `"SHA3-384"` | `48` | `2.16.840.1.101.3.4.2.9` |
| `Sha3_512` | `"SHA3-512"` | `64` | `2.16.840.1.101.3.4.2.10` |
| `Shake128` | `"SHAKE128"` | `32` | `2.16.840.1.101.3.4.2.11` |
| `Shake256` | `"SHAKE256"` | `64` | `2.16.840.1.101.3.4.2.12` |

## メソッド一覧

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `name` | `HashAlgorithmName.Name` | `&'static str` | 標準名称文字列を返します（`const fn`） | [例](../../../examples/System.Security.Cryptography/types/PqcPreHashAlgorithm.md#name) |
| `output_size_in_bytes` | 独自拡張 | `usize` | ダイジェスト出力長（バイト）を返します（`const fn`） | [例](../../../examples/System.Security.Cryptography/types/PqcPreHashAlgorithm.md#output_size_in_bytes) |
| `oid_str` | 独自拡張 | `&'static str` | NIST CSOR OID ドット表記文字列を返します（`const fn`） | [例](../../../examples/System.Security.Cryptography/types/PqcPreHashAlgorithm.md#oid_str) |
| `der_oid_tlv` | 独自拡張 | `&'static [u8; 11]` | DER エンコード済み OID TLV（11B）を返します（`const fn`） | [例](../../../examples/System.Security.Cryptography/types/PqcPreHashAlgorithm.md#der_oid_tlv) |
| `from_oid_str` | 独自拡張 | [`CryptoResult<Self>`](./CryptoError.md) | OID 文字列から解決します（未対応は `UnsupportedAlgorithm`） | [例](../../../examples/System.Security.Cryptography/types/PqcPreHashAlgorithm.md#from_oid_str) |
| `hash_message` | 独自拡張 | [`Zeroizing<Vec<u8>>`](../Zeroizing.md) | メッセージを規定長でハッシュ化して返します | [例](../../../examples/System.Security.Cryptography/types/PqcPreHashAlgorithm.md#hash_message) |

## メソッド詳細

### name
[コード例を見る](../../../examples/System.Security.Cryptography/types/PqcPreHashAlgorithm.md#name)

```rust
pub const fn name(self) -> &'static str
```

### output_size_in_bytes
[コード例を見る](../../../examples/System.Security.Cryptography/types/PqcPreHashAlgorithm.md#output_size_in_bytes)

```rust
pub const fn output_size_in_bytes(self) -> usize
```

### oid_str
[コード例を見る](../../../examples/System.Security.Cryptography/types/PqcPreHashAlgorithm.md#oid_str)

```rust
pub const fn oid_str(self) -> &'static str
```

### der_oid_tlv
[コード例を見る](../../../examples/System.Security.Cryptography/types/PqcPreHashAlgorithm.md#der_oid_tlv)

```rust
pub const fn der_oid_tlv(self) -> &'static [u8; 11]
```

### from_oid_str
[コード例を見る](../../../examples/System.Security.Cryptography/types/PqcPreHashAlgorithm.md#from_oid_str)

```rust
pub fn from_oid_str(oid: &str) -> CryptoResult<Self>
```

### hash_message
[コード例を見る](../../../examples/System.Security.Cryptography/types/PqcPreHashAlgorithm.md#hash_message)

```rust
pub fn hash_message(self, data: &[u8]) -> Zeroizing<Vec<u8>>
```
