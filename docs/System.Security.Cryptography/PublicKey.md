[仕様トップ](../index.md) > [System.Security.Cryptography](./index.md) > PublicKey ｜ [このクラスのコード例一覧へ](../../examples/System.Security.Cryptography/PublicKey.md)

# PublicKey / PEM ユーティリティ関数群

NIST P-256・`secp256k1`・Ed25519・X25519 の 4 種の公開鍵を統一表現で扱う列挙型 `PublicKey` と、RFC 7468 準拠の汎用 PEM エンコード・デコード関数群（`encode_pem`, `decode_pem`, `encode_pem_secret`, `decode_pem_secret`）です。

* **名前空間：** `dotrs::System::Security::Cryptography`（`PublicKey` は `dotrs::prelude::PublicKey` でも再公開、`encode_pem` / `decode_pem` / `encode_pem_secret` / `decode_pem_secret` は `dotrs::System::Security::Cryptography` からインポート）
* **対応する .NET 11 型：** `System.Security.Cryptography.AsymmetricAlgorithm`（SPKI インポート/エクスポート）および `System.Security.Cryptography.PemEncoding`
* **必要な Cargo Feature：** `crypto`

```rust
#[derive(Clone, Debug, PartialEq, Eq)]
pub enum PublicKey {
    P256(P256VerifyingKey),
    Secp256k1(Secp256k1VerifyingKey),
    Ed25519(Ed25519VerifyingKey),
    X25519(X25519PublicKey),
}
```

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点**
> * **アルゴリズム横断の代数的列挙型（`enum`）：** 4 種の楕円曲線公開鍵を `enum PublicKey` として統合しており、SPKI（`SubjectPublicKeyInfo`）DER / PEM からアルゴリズム種別を自動判定して安全に分岐できます。RSA および耐量子暗号（ML-KEM / ML-DSA / SLH-DSA）の SPKI DER・PEM 入出力は [`Rsa`](./Rsa.md)・[`MLKem`](./MLKem.md)・[`MLDsa`](./MLDsa.md)・[`SlhDsa`](./SlhDsa.md) の専用メソッドを使用してください。
> * **圧縮 / 非圧縮 SPKI 公開鍵の相互運用：** `P256` および `secp256k1` の SPKI デコード時は、非圧縮（65 バイト）と圧縮（33 バイト）の双方を透過的に受理し、エクスポート時は標準の非圧縮（65 バイト）形式で出力します。
> * **RFC 7468 厳格 PEM パーサー：** `decode_pem` / `decode_pem_secret` は、LF / CRLF 改行、ヘッダ前後の水平空白を許容しつつ、ラベル構文違反・BEGIN/END ラベル不一致・不正 Base64 文字・非ゼロ余りビット・パディング後データ・余剰行をすべて `CryptoErrorKind::InvalidPem` で厳格に拒否します。
> * **秘密鍵向け自動ゼロ化 PEM ヘルパー：** `encode_pem_secret` と `decode_pem_secret` は、PEM 文字列や DER バイト列を [`Zeroizing`](./Zeroizing.md) でラップし、内部の中間 Base64 クォンタムバッファも適時ゼロクリアします。

---

## バリアント一覧

| バリアント | ペイロード型 | 説明 |
| :--- | :--- | :--- |
| `P256` | `P256VerifyingKey` | NIST P-256（`secp256r1` / `prime256v1`）公開鍵 |
| `Secp256k1` | `Secp256k1VerifyingKey` | `secp256k1` 公開鍵 |
| `Ed25519` | [`Ed25519VerifyingKey`](./types/Ed25519VerifyingKey.md) | Ed25519 検証用公開鍵 |
| `X25519` | [`X25519PublicKey`](./types/X25519PublicKey.md) | X25519 鍵共有用公開鍵 |

---

## 実装トレイト一覧

`PublicKey` は以下のトレイトを実装しています。

* `Clone` — 内包する公開鍵を複製します。
* `core::fmt::Debug` — 内包する公開鍵バリアントと内容をデバッグ出力します。
* `PartialEq`, `Eq` — アルゴリズムと公開鍵の内容が一致するかを比較します。

---

## メソッド・関数一覧

### `PublicKey` メソッド一覧

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `algorithm` | `SignatureAlgorithm` / `KeyExchangeAlgorithm` 相当 | [`KeyAlgorithm`](./types/KeyAlgorithm.md) | この公開鍵の暗号アルゴリズム種別を返します | [例](../../examples/System.Security.Cryptography/PublicKey.md#algorithm) |
| `PublicKey::from_spki_der` | `AsymmetricAlgorithm.ImportSubjectPublicKeyInfo` | [`CryptoResult<Self>`](./types/CryptoError.md) | SPKI DER バイト列から公開鍵を読み込みます | [例](../../examples/System.Security.Cryptography/PublicKey.md#from_spki_der) |
| `PublicKey::from_spki_pem` | `AsymmetricAlgorithm.ImportFromPem` | [`CryptoResult<Self>`](./types/CryptoError.md) | SPKI PEM 文字列から公開鍵を読み込みます | [例](../../examples/System.Security.Cryptography/PublicKey.md#from_spki_pem) |
| `to_spki_der` | `AsymmetricAlgorithm.ExportSubjectPublicKeyInfo` | `Vec<u8>` | 公開鍵を SPKI DER バイト列へエンコードします | [例](../../examples/System.Security.Cryptography/PublicKey.md#to_spki_der) |
| `to_spki_pem` | `AsymmetricAlgorithm.ExportSubjectPublicKeyInfoPem` | `String` | 公開鍵を SPKI PEM 文字列へエンコードします | [例](../../examples/System.Security.Cryptography/PublicKey.md#to_spki_pem) |

### モジュール公開 PEM 関数一覧

| 関数 | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `encode_pem` | `PemEncoding.WriteString` | `String` | ラベルと DER バイト列を 64 文字折り返し PEM へエンコードします | [例](../../examples/System.Security.Cryptography/PublicKey.md#encode_pem) |
| `decode_pem` | `PemEncoding.Find` 相当 | [`CryptoResult<(String, Vec<u8>)>`](./types/CryptoError.md) | PEM テキストを検証・デコードし `(ラベル, DER)` を返します | [例](../../examples/System.Security.Cryptography/PublicKey.md#decode_pem) |
| `encode_pem_secret` | `PemEncoding.WriteString`（自動ゼロ化版） | [`Zeroizing<String>`](./Zeroizing.md) | 秘密データ向けに `Zeroizing<String>` として PEM エンコードします | [例](../../examples/System.Security.Cryptography/PublicKey.md#encode_pem_secret) |
| `decode_pem_secret` | `PemEncoding.Find`（自動ゼロ化版） | [`CryptoResult<(String, Zeroizing<Vec<u8>>)>`](./Zeroizing.md) | 秘密データ向けに `Zeroizing<Vec<u8>>` として PEM デコードします | [例](../../examples/System.Security.Cryptography/PublicKey.md#decode_pem_secret) |

---

## メソッド・関数詳細

### algorithm

[コード例を見る](../../examples/System.Security.Cryptography/PublicKey.md#algorithm)

```rust
pub const fn algorithm(&self) -> KeyAlgorithm
```

この公開鍵の暗号アルゴリズム種別（[`KeyAlgorithm`](./types/KeyAlgorithm.md)）を返します。`const` コンテキストでも評価可能です。

* **引数：** `&self`
* **戻り値：** 対応する `KeyAlgorithm`（`P256` / `Secp256k1` / `Ed25519` / `X25519`）

### from_spki_der

[コード例を見る](../../examples/System.Security.Cryptography/PublicKey.md#from_spki_der)

```rust
pub fn from_spki_der(der: &[u8]) -> CryptoResult<Self>
```

SPKI（`SubjectPublicKeyInfo`）形式の ASN.1 DER バイト列を解析し、アルゴリズム識別子に応じた公開鍵を構築します。

* **引数：**
  * `der: &[u8]` — SPKI DER バイト列
* **戻り値：** 解析された公開鍵 `Ok(PublicKey)`
* **境界挙動：**
  * `Ed25519` / `X25519` では `AlgorithmIdentifier` に `NULL` 等の余分なパラメータが存在しないことを要求します。
  * `P256` / `Secp256k1` では `id-ecPublicKey`（`1.2.840.10045.2.1`）に続く曲線 OID を識別し、非圧縮（65 バイト）および圧縮（33 バイト）SEC1 点表現の双方を受理します。
* **エラー条件：**
  * DER 構造不正・`BIT STRING` の `unused_bits != 0`・末尾余剰バイト・Ed25519/X25519 への不要パラメータ付与時：[`CryptoErrorKind::InvalidAsn1Der`](./types/CryptoError.md)
  * 未対応アルゴリズム OID または未対応曲線 OID 指定時：[`CryptoErrorKind::UnsupportedAlgorithm`](./types/CryptoError.md)
  * 曲線点デコード失敗・長さ不正・低位数点拒否時：[`CryptoErrorKind::InvalidPublicKey`](./types/CryptoError.md)

### from_spki_pem

[コード例を見る](../../examples/System.Security.Cryptography/PublicKey.md#from_spki_pem)

```rust
pub fn from_spki_pem(pem: &str) -> CryptoResult<Self>
```

`-----BEGIN PUBLIC KEY-----` ラベルを持つ SPKI PEM 文字列をデコードし、[`from_spki_der`](#from_spki_der) により公開鍵を読み込みます。

* **引数：**
  * `pem: &str` — SPKI PEM テキスト（LF / CRLF 改行対応）
* **戻り値：** 解析された公開鍵 `Ok(PublicKey)`
* **エラー条件：**
  * PEM 構文不正またはラベルが `"PUBLIC KEY"` でない場合：[`CryptoErrorKind::InvalidPem`](./types/CryptoError.md)
  * その他 DER 構造不正・未対応 OID・公開鍵不正時は [`from_spki_der`](#from_spki_der) と同一のエラー種別を返します

### to_spki_der

[コード例を見る](../../examples/System.Security.Cryptography/PublicKey.md#to_spki_der)

```rust
pub fn to_spki_der(&self) -> Vec<u8>
```

保持している公開鍵を標準的な SPKI DER バイト列へエンコードして返します。

* **引数：** `&self`
* **戻り値：** SPKI DER バイト列（`Vec<u8>`）

### to_spki_pem

[コード例を見る](../../examples/System.Security.Cryptography/PublicKey.md#to_spki_pem)

```rust
pub fn to_spki_pem(&self) -> String
```

[`to_spki_der`](#to_spki_der) の出力を `"PUBLIC KEY"` ラベル付きの 64 文字折り返し PEM 文字列へエンコードします。

* **引数：** `&self`
* **戻り値：** SPKI PEM 文字列（`String`）

### encode_pem

[コード例を見る](../../examples/System.Security.Cryptography/PublicKey.md#encode_pem)

```rust
pub fn encode_pem(label: &str, der: &[u8]) -> String
```

指定されたヘッダ/フッタラベル `label` とバイナリデータ `der` を、64 文字ごとに LF（`\n`）で折り返した PEM 文字列へエンコードします。内部で [`encode_pem_secret`](#encode_pem_secret) を呼び出し、`String` を取り出して返却します。

* **引数：**
  * `label: &str` — PEM ラベル文字列（例：`"PUBLIC KEY"`, `"CERTIFICATE"`）
  * `der: &[u8]` — エンコード対象の DER バイト列
* **戻り値：** `-----BEGIN <label>-----\n...` 形式の PEM `String`

### decode_pem

[コード例を見る](../../examples/System.Security.Cryptography/PublicKey.md#decode_pem)

```rust
pub fn decode_pem(pem: &str) -> CryptoResult<(String, Vec<u8>)>
```

PEM テキストを厳格に検証・デコードし、`(ラベル, DER バイト列)` のタプルを返します。内部で [`decode_pem_secret`](#decode_pem_secret) を呼び出します。

* **引数：**
  * `pem: &str` — デコード対象の PEM テキスト
* **戻り値：** `Ok((String, Vec<u8>))`
* **エラー条件：** 詳細は [`decode_pem_secret`](#decode_pem_secret) と同一（[`CryptoErrorKind::InvalidPem`](./types/CryptoError.md)）。

### encode_pem_secret

[コード例を見る](../../examples/System.Security.Cryptography/PublicKey.md#encode_pem_secret)

```rust
pub fn encode_pem_secret(label: &str, der: &[u8]) -> Zeroizing<String>
```

秘密鍵等の機密 DER バイト列 `der` を、64 文字折り返しの標準 Base64 PEM 文字列へエンコードし、ドロップ時自動ゼロ化ラッパー [`Zeroizing<String>`](./Zeroizing.md) に格納して返します。エンコード時に使用した 4 バイト一時配列も直後に `zeroize_bytes` で消去されます。

* **引数：**
  * `label: &str` — PEM ラベル文字列（例：`"PRIVATE KEY"`, `"EC PRIVATE KEY"`）
  * `der: &[u8]` — エンコード対象の秘密 DER バイト列
* **戻り値：** `-----BEGIN <label>-----\n...` 形式の `Zeroizing<String>`
* **境界挙動：** `der` が空スライスの場合はボディ行を出力せず、ヘッダ行直後にフッタ行を出力します。

### decode_pem_secret

[コード例を見る](../../examples/System.Security.Cryptography/PublicKey.md#decode_pem_secret)

```rust
pub fn decode_pem_secret(pem: &str) -> CryptoResult<(String, Zeroizing<Vec<u8>>)>
```

秘密鍵等の PEM テキストを RFC 7468 規則に基づき厳格に検証・デコードし、`(ラベル, Zeroizing<Vec<u8>>)` を返します。Base64 デコード用の一時 4 バイトクォンタムバッファおよび出力ベクタはいずれも [`Zeroizing`](./Zeroizing.md) で保護されます。

* **引数：**
  * `pem: &str` — デコード対象の PEM テキスト
* **戻り値：** `Ok((label, Zeroizing<Vec<u8>>))`
* **境界挙動：**
  * 行末は `\n` および `\r\n` の双方を受理します（行途中の孤立 `\r` は拒否します）。
  * `-----BEGIN ...-----` の前および `-----END ...-----` の後には水平空白（`' '` / `'\t'`）のみを含む行を許容します。
* **エラー条件：** 以下の場合はすべて [`CryptoErrorKind::InvalidPem`](./types/CryptoError.md) を返します。
  * 入力が空、BEGIN ヘッダ / END フッタが見つからない、または終端の `"-----"` が欠けている場合
  * ラベルが空、先頭/末尾が `' '` または `'-'`、連続空白を含む、または印字可能 ASCII（`0x21..=0x7E` と単一空白）以外を含む場合
  * BEGIN ラベルと END ラベルが一致しない場合
  * BEGIN 前または END 後に水平空白以外の余剰データが存在する場合
  * Base64 ボディ内に空行や `"-----"` 開始行が含まれる場合
  * Base64 文字集合（`A-Z`, `a-z`, `0-9`, `+`, `/`, `=`）以外の文字が含まれる、文字数が 4 の倍数でない、パディング位置不正・非ゼロ余りビット・パディング後続文字が存在する、またはボディが空の場合
