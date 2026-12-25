[仕様トップ](../index.md) > [System.Security.Cryptography](./index.md) > PrivateKey ｜ [このクラスのコード例一覧へ](../../examples/System.Security.Cryptography/PrivateKey.md)

# PrivateKey

NIST P-256・`secp256k1`・Ed25519・X25519 の 4 種の楕円曲線秘密鍵を統一的に扱う列挙型です。PKCS#8（`PrivateKeyInfo` v1 / `OneAsymmetricKey` v2）および SEC1（`ECPrivateKey`）の ASN.1 DER / PEM 形式からの自動判別パース、対応する [`PublicKey`](./PublicKey.md) の導出、ならびに PKCS#8 DER / PEM 形式へのエクスポートを提供します。

すべてのバリアントはドロップ時に秘密スカラーやシードを自動ゼロ消去する具象鍵型を内包し、`PrivateKey` 自身の `Debug` 出力も常に秘匿されます。

* **名前空間：** `dotrs::System::Security::Cryptography`（`dotrs::prelude::PrivateKey` でも再公開）
* **対応する .NET 11 型：** `System.Security.Cryptography.AsymmetricAlgorithm` / `ECDiffieHellman` / `ECDsa`（PKCS#8・SEC1 鍵インポート/エクスポート機能に相当）
* **必要な Cargo Feature：** `crypto`

```rust
#[derive(Clone)]
pub enum PrivateKey {
    P256(P256SigningKey),
    Secp256k1(Secp256k1SigningKey),
    Ed25519(Ed25519SigningKey),
    X25519(X25519SecretKey),
}
```

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点**
> * **アルゴリズム横断の代数的列挙型（`enum`）：** .NET では `ECDsa.Create()` 等で抽象基底クラスやアルゴリズム名文字列を扱いますが、`dotrs` では対応する 4 アルゴリズム（`P256`・`Secp256k1`・`Ed25519`・`X25519`）を型安全な `enum PrivateKey` として表現し、`match` による網羅的なディスパッチが可能です。
> * **厳格な ASN.1 DER / RFC 7468 PEM バリデーション：** 不定長（`0x80`）・非最短長・冗長な先頭ゼロバイト・負の INTEGER・末尾の余剰バイト・Ed25519/X25519 への不要な `NULL` パラメータ付与などをすべて `CryptoErrorKind::InvalidAsn1Der` として厳格に拒否します。
> * **PKCS#8 v1 / v2（`OneAsymmetricKey`）両対応と公開鍵整合性検証：** PKCS#8 v2 の `[1] publicKey` フィールドが存在する場合、秘密鍵から導出した公開鍵と一致するかを必ず検証し、改ざん・不一致時は `CryptoErrorKind::InvalidPrivateKey`（または曲線点不正時 `InvalidPublicKey`）を返します。また EC PKCS#8 の外側曲線 OID と内側 SEC1 曲線 OID の矛盾も拒否します。
> * **暗号化 PKCS#8（`ENCRYPTED PRIVATE KEY`）および非対応 OID の明示拒否：** パスワード保護された `-----BEGIN ENCRYPTED PRIVATE KEY-----` や非対応アルゴリズム OID は `CryptoErrorKind::UnsupportedAlgorithm` を返します。なお、`PrivateKey` は楕円曲線 4 種専用であり、RSA および耐量子暗号の PKCS#8 / PKCS#1 / SPKI DER・PEM 入出力は [`Rsa`](./Rsa.md)（`rsa` Feature）・[`MLKem`](./MLKem.md) / [`MLDsa`](./MLDsa.md) / [`SlhDsa`](./SlhDsa.md)（`pqc` Feature）の専用メソッドを使用してください。
> * **秘密情報のゼロ化と `Debug` 秘匿：** パース中の一時 DER バッファや `to_pkcs8_der` / `to_pkcs8_pem` の戻り値は [`Zeroizing`](./Zeroizing.md) で保護され、`Debug` 出力は常に `"PrivateKey([REDACTED])"` となります。

---

## バリアント一覧

| バリアント | ペイロード型 | 説明 |
| :--- | :--- | :--- |
| `P256` | `P256SigningKey` | NIST P-256（`secp256r1` / `prime256v1`）秘密鍵 |
| `Secp256k1` | `Secp256k1SigningKey` | `secp256k1` 秘密鍵 |
| `Ed25519` | [`Ed25519SigningKey`](./Ed25519SigningKey.md) | Ed25519 署名用秘密鍵 |
| `X25519` | [`X25519SecretKey`](./X25519SecretKey.md) | X25519 鍵共有用秘密鍵 |

---

## 実装トレイト一覧

`PrivateKey` は以下のトレイトを実装しています。

* `Clone` — 内包する具象秘密鍵を複製します。
* `core::fmt::Debug` — 内包する秘密鍵の内容を露出せず、常に `"PrivateKey([REDACTED])"` を出力します。

---

## メソッド一覧

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `algorithm` | `SignatureAlgorithm` / `KeyExchangeAlgorithm` 相当 | [`KeyAlgorithm`](./types/KeyAlgorithm.md) | この秘密鍵の暗号アルゴリズム種別を返します | [例](../../examples/System.Security.Cryptography/PrivateKey.md#algorithm) |
| `public_key` | 公開パラメータ抽出に相当 | [`PublicKey`](./PublicKey.md) | この秘密鍵に対応する公開鍵を導出します | [例](../../examples/System.Security.Cryptography/PrivateKey.md#public_key) |
| `PrivateKey::from_pkcs8_der` | `AsymmetricAlgorithm.ImportPkcs8PrivateKey` | [`CryptoResult<Self>`](./types/CryptoError.md) | PKCS#8 DER バイト列から秘密鍵を読み込みます | [例](../../examples/System.Security.Cryptography/PrivateKey.md#from_pkcs8_der) |
| `PrivateKey::from_pkcs8_pem` | `AsymmetricAlgorithm.ImportFromPem` | [`CryptoResult<Self>`](./types/CryptoError.md) | PKCS#8 PEM 文字列から秘密鍵を読み込みます | [例](../../examples/System.Security.Cryptography/PrivateKey.md#from_pkcs8_pem) |
| `PrivateKey::from_sec1_der` | `ECDsa.ImportECPrivateKey` | [`CryptoResult<Self>`](./types/CryptoError.md) | SEC1 DER バイト列から秘密鍵を読み込みます | [例](../../examples/System.Security.Cryptography/PrivateKey.md#from_sec1_der) |
| `PrivateKey::from_sec1_pem` | `ECDsa.ImportFromPem` | [`CryptoResult<Self>`](./types/CryptoError.md) | SEC1 PEM 文字列から秘密鍵を読み込みます | [例](../../examples/System.Security.Cryptography/PrivateKey.md#from_sec1_pem) |
| `PrivateKey::from_pem` | `AsymmetricAlgorithm.ImportFromPem` | [`CryptoResult<Self>`](./types/CryptoError.md) | PEM ラベルを自動判別して秘密鍵を読み込みます | [例](../../examples/System.Security.Cryptography/PrivateKey.md#from_pem) |
| `to_pkcs8_der` | `AsymmetricAlgorithm.ExportPkcs8PrivateKey` | [`Zeroizing<Vec<u8>>`](./Zeroizing.md) | 秘密鍵を PKCS#8 DER バイト列へエンコードします | [例](../../examples/System.Security.Cryptography/PrivateKey.md#to_pkcs8_der) |
| `to_pkcs8_pem` | `AsymmetricAlgorithm.ExportPkcs8PrivateKeyPem` | [`Zeroizing<String>`](./Zeroizing.md) | 秘密鍵を PKCS#8 PEM 文字列へエンコードします | [例](../../examples/System.Security.Cryptography/PrivateKey.md#to_pkcs8_pem) |

---

## メソッド詳細

### algorithm

[コード例を見る](../../examples/System.Security.Cryptography/PrivateKey.md#algorithm)

```rust
pub const fn algorithm(&self) -> KeyAlgorithm
```

この秘密鍵が属する暗号アルゴリズム種別（[`KeyAlgorithm`](./types/KeyAlgorithm.md)）を返します。`const` コンテキストでも評価可能です。

* **引数：** `&self`
* **戻り値：** 対応する `KeyAlgorithm`（`P256` / `Secp256k1` / `Ed25519` / `X25519`）

### public_key

[コード例を見る](../../examples/System.Security.Cryptography/PrivateKey.md#public_key)

```rust
pub fn public_key(&self) -> PublicKey
```

この秘密鍵に対応する公開鍵を導出し、統一表現の [`PublicKey`](./PublicKey.md) として返します。

* **引数：** `&self`
* **戻り値：** 秘密鍵と同じアルゴリズム種別を持つ `PublicKey`

### from_pkcs8_der

[コード例を見る](../../examples/System.Security.Cryptography/PrivateKey.md#from_pkcs8_der)

```rust
pub fn from_pkcs8_der(der: &[u8]) -> CryptoResult<Self>
```

PKCS#8（`PrivateKeyInfo` v1 / `OneAsymmetricKey` v2）形式の ASN.1 DER バイト列を厳格に解析し、秘密鍵を読み込みます。

* **引数：**
  * `der: &[u8]` — PKCS#8 DER バイト列
* **戻り値：** 解析された秘密鍵 `Ok(PrivateKey)`
* **境界挙動：**
  * `version` は `0`（v1）または `1`（v2）のみ受理します。属性フィールド `[0]` がある場合は TLV 構造を検証して読み飛ばし、`version == 1` の公開鍵フィールド `[1]` がある場合は秘密鍵から導出した公開鍵との一致を検証します。
  * Ed25519 / X25519 の場合は内側 `privateKey` がさらに `OCTET STRING`（32 バイト）を包んでいることを要求します（RFC 8410 準拠）。
  * P-256 / `secp256k1` の場合は内側 `privateKey` に SEC1 `ECPrivateKey` を格納する形式を受理し、内側 SEC1 の曲線 OID `[0]` が指定されていない場合も外側 OID から補完します。
* **エラー条件：**
  * DER 構文不正・`version > 1`・v1 への `[1] publicKey` 付与・Curve25519 内側 `OCTET STRING` 欠落時：[`CryptoErrorKind::InvalidAsn1Der`](./types/CryptoError.md)
  * 未対応のアルゴリズム OID または曲線 OID（RSA・P-384 等）指定時：[`CryptoErrorKind::UnsupportedAlgorithm`](./types/CryptoError.md)
  * 秘密鍵値域不正・外側/内側曲線 OID 矛盾・公開鍵不一致時：[`CryptoErrorKind::InvalidPrivateKey`](./types/CryptoError.md)（または埋め込み SEC1 公開鍵形式不正時は [`CryptoErrorKind::InvalidPublicKey`](./types/CryptoError.md)）

### from_pkcs8_pem

[コード例を見る](../../examples/System.Security.Cryptography/PrivateKey.md#from_pkcs8_pem)

```rust
pub fn from_pkcs8_pem(pem: &str) -> CryptoResult<Self>
```

`-----BEGIN PRIVATE KEY-----` ラベルを持つ PKCS#8 PEM 文字列をデコードし、[`from_pkcs8_der`](#from_pkcs8_der) により秘密鍵を読み込みます。

* **引数：**
  * `pem: &str` — PKCS#8 PEM テキスト（LF / CRLF 改行対応）
* **戻り値：** 解析された秘密鍵 `Ok(PrivateKey)`
* **エラー条件：**
  * PEM 形式不正・Base64 不正・ラベルが `"PRIVATE KEY"` でない場合：[`CryptoErrorKind::InvalidPem`](./types/CryptoError.md)
  * ラベルが `"ENCRYPTED PRIVATE KEY"` または未対応 OID の場合：[`CryptoErrorKind::UnsupportedAlgorithm`](./types/CryptoError.md)
  * その他 DER 構造不正・鍵不正時は [`from_pkcs8_der`](#from_pkcs8_der) と同一のエラー種別を返します

### from_sec1_der

[コード例を見る](../../examples/System.Security.Cryptography/PrivateKey.md#from_sec1_der)

```rust
pub fn from_sec1_der(der: &[u8]) -> CryptoResult<Self>
```

SEC1（RFC 5915 `ECPrivateKey`）形式の ASN.1 DER バイト列から秘密鍵を読み込みます。`PrivateKey::from_sec1_der` は鍵型を事前指定しない汎用パーサーであるため、**曲線識別 OID パラメータ `[0]` の存在が必須** です。

* **引数：**
  * `der: &[u8]` — SEC1 `ECPrivateKey` DER バイト列
* **戻り値：** 解析された `PrivateKey::P256` または `PrivateKey::Secp256k1`
* **境界挙動：**
  * `privateKey` の `OCTET STRING` は `1..=32` バイトを受理し、32 バイト未満の場合は上位側をゼロパディングして 32 バイトビッグエンディアンスカラーとして解釈します。
  * オプションの `[1] publicKey` BIT STRING が存在する場合は、秘密鍵から導出した公開鍵との一致を検証します。
* **エラー条件：**
  * `version != 1`、曲線 OID `[0]` 欠落、DER 構文不正、または Curve25519 OID 指定時：[`CryptoErrorKind::InvalidAsn1Der`](./types/CryptoError.md)
  * 未対応曲線 OID 指定時：[`CryptoErrorKind::UnsupportedAlgorithm`](./types/CryptoError.md)
  * 秘密鍵長が `0` または `> 32` バイト・スカラー範囲外・公開鍵不一致時：[`CryptoErrorKind::InvalidPrivateKey`](./types/CryptoError.md)（公開鍵バイト不正時は [`CryptoErrorKind::InvalidPublicKey`](./types/CryptoError.md)）

### from_sec1_pem

[コード例を見る](../../examples/System.Security.Cryptography/PrivateKey.md#from_sec1_pem)

```rust
pub fn from_sec1_pem(pem: &str) -> CryptoResult<Self>
```

`-----BEGIN EC PRIVATE KEY-----` ラベルを持つ SEC1 PEM 文字列をデコードし、[`from_sec1_der`](#from_sec1_der) により秘密鍵を読み込みます。

* **引数：**
  * `pem: &str` — SEC1 PEM テキスト
* **戻り値：** 解析された `PrivateKey::P256` または `PrivateKey::Secp256k1`
* **エラー条件：**
  * PEM 形式不正またはラベルが `"EC PRIVATE KEY"` でない場合：[`CryptoErrorKind::InvalidPem`](./types/CryptoError.md)
  * `"ENCRYPTED PRIVATE KEY"` または未対応曲線 OID の場合：[`CryptoErrorKind::UnsupportedAlgorithm`](./types/CryptoError.md)
  * その他 DER 構造不正・鍵不正時は [`from_sec1_der`](#from_sec1_der) と同一のエラー種別を返します

### from_pem

[コード例を見る](../../examples/System.Security.Cryptography/PrivateKey.md#from_pem)

```rust
pub fn from_pem(pem: &str) -> CryptoResult<Self>
```

PEM ヘッダのラベルを自動判別して秘密鍵を読み込みます。`"PRIVATE KEY"` の場合は [`from_pkcs8_der`](#from_pkcs8_der)、`"EC PRIVATE KEY"` の場合は [`from_sec1_der`](#from_sec1_der) を自動的に選択します。

* **引数：**
  * `pem: &str` — PKCS#8 または SEC1 の秘密鍵 PEM テキスト
* **戻り値：** 解析された秘密鍵 `Ok(PrivateKey)`
* **エラー条件：**
  * ラベルが `"ENCRYPTED PRIVATE KEY"` の場合：[`CryptoErrorKind::UnsupportedAlgorithm`](./types/CryptoError.md)
  * ラベルが `"PRIVATE KEY"` でも `"EC PRIVATE KEY"` でもない場合、または PEM 構文不正時：[`CryptoErrorKind::InvalidPem`](./types/CryptoError.md)
  * 内部 DER / 鍵検証エラー時は対応する [`CryptoErrorKind`](./types/CryptoError.md) を返します

### to_pkcs8_der

[コード例を見る](../../examples/System.Security.Cryptography/PrivateKey.md#to_pkcs8_der)

```rust
pub fn to_pkcs8_der(&self) -> Zeroizing<Vec<u8>>
```

保持している秘密鍵を標準的な PKCS#8 v1 DER バイト列へエンコードし、ドロップ時自動ゼロ化ラッパー [`Zeroizing<Vec<u8>>`](./Zeroizing.md) で包んで返します。

* **引数：** `&self`
* **戻り値：** PKCS#8 DER バイト列を格納した `Zeroizing<Vec<u8>>`

### to_pkcs8_pem

[コード例を見る](../../examples/System.Security.Cryptography/PrivateKey.md#to_pkcs8_pem)

```rust
pub fn to_pkcs8_pem(&self) -> Zeroizing<String>
```

[`to_pkcs8_der`](#to_pkcs8_der) の出力を `"PRIVATE KEY"` ラベル付きの 64 文字折り返し PEM 文字列へエンコードし、[`Zeroizing<String>`](./Zeroizing.md) として返します。

* **引数：** `&self`
* **戻り値：** PKCS#8 PEM 文字列を格納した `Zeroizing<String>`
