[仕様トップ](../../index.md) > [System.Security.Cryptography](../index.md) > X25519PublicKey ｜ [この型のコード例一覧へ](../../../examples/System.Security.Cryptography/types/X25519PublicKey.md)

# X25519PublicKey

RFC 7748 準拠の X25519 公開鍵（Montgomery 曲線 $u$ 座標の 32 バイト表現）を表す構造体です。生バイト列との相互変換および RFC 8410 準拠 SPKI DER/PEM 形式との相互変換を提供します。

* **名前空間：** `dotrs::System::Security::Cryptography`（`dotrs::prelude::X25519PublicKey` でも再公開）
* **対応する .NET 11 型：** なし（`dotrs` 独自拡張）
* **必要な Cargo Feature：** `crypto`

```rust
#[derive(Clone, Copy, Debug, PartialEq, Eq)]
pub struct X25519PublicKey { /* 内部フィールド非公開 */ }
```

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点**
> * **値渡しの `from_bytes([u8; 32])`：** `X25519PublicKey::from_bytes` は 32 バイト配列を値渡しで受け取ります。
> * **低位数点の検証タイミング：** RFC 7748 の設計に基づき、`X25519PublicKey` 自体の構築時は 32 バイト長の確認のみを行い、低位数点等によるオールゼロ共有秘密の拒否は [`X25519SecretKey::diffie_hellman`](../X25519SecretKey.md#diffie_hellman) / [`x25519_diffie_hellman`](../X25519SecretKey.md#x25519_diffie_hellman) 実行時に定数時間検査で実施します。

---

## 定数一覧

| 定数 | 型 | 値 | 説明 |
| :--- | :--- | :--- | :--- |
| `X25519PublicKey::KEY_SIZE` | `usize` | `32` | X25519 公開鍵のバイト長（32 バイト / 256 ビット） |

---

## 実装トレイト一覧

`X25519PublicKey` は以下のトレイトを実装しています。

* `Clone`, `Copy` — 32 バイトの公開鍵配列を値コピーします。
* `core::fmt::Debug` — 構造体内容をデバッグ出力します。
* `PartialEq`, `Eq` — 2 つの X25519 公開鍵が同一であるかを比較します。

---

## メソッド一覧

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `X25519PublicKey::from_bytes` | 独自拡張 | `Self` | 32 バイト配列から X25519 公開鍵を生成します | [例](../../../examples/System.Security.Cryptography/types/X25519PublicKey.md#from_bytes) |
| `X25519PublicKey::from_slice` | 独自拡張 | [`CryptoResult<Self>`](./CryptoError.md) | スライス長を検証して X25519 公開鍵を生成します | [例](../../../examples/System.Security.Cryptography/types/X25519PublicKey.md#from_slice) |
| `to_bytes` | 独自拡張 | `[u8; 32]` | 32 バイトの公開鍵表現を返します | [例](../../../examples/System.Security.Cryptography/types/X25519PublicKey.md#to_bytes) |
| `X25519PublicKey::from_spki_der` | `AsymmetricAlgorithm.ImportSubjectPublicKeyInfo` 相当 | [`CryptoResult<Self>`](./CryptoError.md) | SPKI DER バイト列から X25519 公開鍵を読み込みます | [例](../../../examples/System.Security.Cryptography/types/X25519PublicKey.md#from_spki_der) |
| `X25519PublicKey::from_spki_pem` | `AsymmetricAlgorithm.ImportFromPem` 相当 | [`CryptoResult<Self>`](./CryptoError.md) | SPKI PEM 文字列から X25519 公開鍵を読み込みます | [例](../../../examples/System.Security.Cryptography/types/X25519PublicKey.md#from_spki_pem) |
| `to_spki_der` | `AsymmetricAlgorithm.ExportSubjectPublicKeyInfo` 相当 | `Vec<u8>` | RFC 8410 準拠 SPKI DER バイト列へエンコードします | [例](../../../examples/System.Security.Cryptography/types/X25519PublicKey.md#to_spki_der) |
| `to_spki_pem` | `AsymmetricAlgorithm.ExportSubjectPublicKeyInfoPem` 相当 | `String` | SPKI PEM 文字列へエンコードします | [例](../../../examples/System.Security.Cryptography/types/X25519PublicKey.md#to_spki_pem) |

---

## メソッド詳細

### from_bytes

[コード例を見る](../../../examples/System.Security.Cryptography/types/X25519PublicKey.md#from_bytes)

```rust
pub fn from_bytes(bytes: [u8; 32]) -> Self
```

32 バイト配列 `bytes`（Montgomery $u$ 座標リトルエンディアン表現）から `X25519PublicKey` を生成します。

* **引数：**
  * `bytes: [u8; 32]` — 32 バイトの公開鍵データ
* **戻り値：** 構築された `X25519PublicKey`

### from_slice

[コード例を見る](../../../examples/System.Security.Cryptography/types/X25519PublicKey.md#from_slice)

```rust
pub fn from_slice(bytes: &[u8]) -> CryptoResult<Self>
```

任意長バイトスライス `bytes` の長さが `KEY_SIZE`（32 バイト）であるかを検証し、`X25519PublicKey` を生成します。

* **引数：**
  * `bytes: &[u8]` — 32 バイトの公開鍵スライス
* **戻り値：** `Ok(X25519PublicKey)`
* **エラー条件：** `bytes.len() != 32` の場合は [`CryptoErrorKind::InvalidPublicKey`](./CryptoError.md) を返します。

### to_bytes

[コード例を見る](../../../examples/System.Security.Cryptography/types/X25519PublicKey.md#to_bytes)

```rust
pub fn to_bytes(&self) -> [u8; 32]
```

32 バイトの公開鍵配列をコピーして返します。

* **引数：** `&self`
* **戻り値：** 32 バイトの公開鍵配列 `[u8; 32]`

### from_spki_der

[コード例を見る](../../../examples/System.Security.Cryptography/types/X25519PublicKey.md#from_spki_der)

```rust
pub fn from_spki_der(der: &[u8]) -> CryptoResult<Self>
```

ASN.1 DER エンコードされた SPKI（`SubjectPublicKeyInfo`）バイト列から X25519 公開鍵を読み込みます。内部で [`PublicKey::from_spki_der`](../PublicKey.md#from_spki_der) を呼び出し、アルゴリズムが `X25519`（`1.3.101.110`）であることを確認します。

* **引数：**
  * `der: &[u8]` — SPKI DER バイト列
* **戻り値：** `Ok(X25519PublicKey)`
* **エラー条件：**
  * DER 構造不正・`unused_bits != 0`・X25519 `AlgorithmIdentifier` への不要パラメータ付与時：[`CryptoErrorKind::InvalidAsn1Der`](./CryptoError.md)
  * 未対応のアルゴリズム OID 指定時：[`CryptoErrorKind::UnsupportedAlgorithm`](./CryptoError.md)
  * アルゴリズムが X25519 以外（P-256 / secp256k1 / Ed25519）または公開鍵長が 32 バイトでない場合：[`CryptoErrorKind::InvalidPublicKey`](./CryptoError.md)

### from_spki_pem

[コード例を見る](../../../examples/System.Security.Cryptography/types/X25519PublicKey.md#from_spki_pem)

```rust
pub fn from_spki_pem(pem: &str) -> CryptoResult<Self>
```

`-----BEGIN PUBLIC KEY-----` ラベルを持つ SPKI PEM 文字列をデコードし、[`from_spki_der`](#from_spki_der) により X25519 公開鍵を読み込みます。

* **引数：**
  * `pem: &str` — SPKI PEM テキスト
* **戻り値：** `Ok(X25519PublicKey)`
* **エラー条件：**
  * PEM 構文不正またはラベルが `"PUBLIC KEY"` でない場合：[`CryptoErrorKind::InvalidPem`](./CryptoError.md)
  * その他 DER 構造不正・未対応 OID・公開鍵不正については [`from_spki_der`](#from_spki_der) と同一のエラー種別を返します

### to_spki_der

[コード例を見る](../../../examples/System.Security.Cryptography/types/X25519PublicKey.md#to_spki_der)

```rust
pub fn to_spki_der(&self) -> Vec<u8>
```

この X25519 公開鍵を RFC 8410 準拠の SPKI DER バイト列（アルゴリズム OID `1.3.101.110`・パラメータなし・`BIT STRING` 格納 32 バイト鍵）へエンコードします。

* **引数：** `&self`
* **戻り値：** SPKI DER バイト列（`Vec<u8>`）

### to_spki_pem

[コード例を見る](../../../examples/System.Security.Cryptography/types/X25519PublicKey.md#to_spki_pem)

```rust
pub fn to_spki_pem(&self) -> String
```

[`to_spki_der`](#to_spki_der) の出力を `"PUBLIC KEY"` ラベル付きの 64 文字折り返し PEM 文字列へエンコードします。

* **引数：** `&self`
* **戻り値：** SPKI PEM 文字列（`String`）
