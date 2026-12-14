[仕様トップ](../../index.md) > [System.Security.Cryptography](../index.md) > Ed25519VerifyingKey ｜ [この型のコード例一覧へ](../../../examples/System.Security.Cryptography/types/Ed25519VerifyingKey.md)

# Ed25519VerifyingKey

RFC 8032 準拠の Ed25519 公開鍵（検証鍵、32 バイト圧縮 Edwards 点表現）を表す構造体です。構築時に点のカノニカル性・曲線上の妥当性・低位数部分群非該当を厳格に検証し、署名検証および RFC 8410 準拠 SPKI DER/PEM 形式との相互変換を提供します。

* **名前空間：** `dotrs::System::Security::Cryptography`（`dotrs::prelude::Ed25519VerifyingKey` でも再公開）
* **対応する .NET 11 型：** なし（`dotrs` 独自拡張。EdDSA / Ed25519 署名検証用公開鍵に相当）
* **必要な Cargo Feature：** `crypto`

```rust
#[derive(Clone, Copy, Debug, PartialEq, Eq)]
pub struct Ed25519VerifyingKey { /* 内部フィールド非公開 */ }
```

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点**
> * **構築時の厳格な曲線点・低位数部分群検証：** `from_bytes` / `from_slice` の段階で、非正規 $y$ 座標（$y \ge p$）・負のゼロ（$-0$）・非曲線点・低位数部分群点（単位元や位数 $2, 4, 8$ の点）をすべて `CryptoErrorKind::InvalidPublicKey` として拒否します。
> * **RFC 8032 §5.1.7 厳格カノニカル署名検証（展性攻撃対策）：** `verify` は署名中のスカラー $S$ が群位数 $L$ 未満であること（$S < L$）および点 $R$ が正規な曲線上の点であることを厳格にチェックし、非カノニカルな署名や署名展性による別表現を即座に `CryptoErrorKind::SignatureVerificationFailed` で拒否します。
> * **定数時間比較による最終等価判定：** 検証式 $[S]B = R + [k]A$ の圧縮座標比較に [`fixed_time_eq`](../Zeroizing.md#fixed_time_eq) を使用します。

---

## 定数一覧

| 定数 | 型 | 値 | 説明 |
| :--- | :--- | :--- | :--- |
| `Ed25519VerifyingKey::PUBLIC_KEY_SIZE` | `usize` | `32` | Ed25519 公開鍵のバイト長（32 バイト / 256 ビット） |

---

## 実装トレイト一覧

`Ed25519VerifyingKey` は以下のトレイトを実装しています。

* `Clone`, `Copy` — 公開鍵バイト列および内部展開済みの曲線点を値コピーします。
* `core::fmt::Debug` — 構造体内容をデバッグ出力します。
* `PartialEq`, `Eq` — 2 つの Ed25519 公開鍵が同一であるかを比較します。

---

## メソッド一覧

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `Ed25519VerifyingKey::from_bytes` | 独自拡張 | [`CryptoResult<Self>`](./CryptoError.md) | 32 バイト配列を検証して公開鍵を生成します | [例](../../../examples/System.Security.Cryptography/types/Ed25519VerifyingKey.md#from_bytes) |
| `Ed25519VerifyingKey::from_slice` | 独自拡張 | [`CryptoResult<Self>`](./CryptoError.md) | スライス長と曲線妥当性を検証して公開鍵を生成します | [例](../../../examples/System.Security.Cryptography/types/Ed25519VerifyingKey.md#from_slice) |
| `to_bytes` | 独自拡張 | `[u8; 32]` | 32 バイトの圧縮公開鍵表現を返します | [例](../../../examples/System.Security.Cryptography/types/Ed25519VerifyingKey.md#to_bytes) |
| `verify` | `ECDsa.VerifyData` 相当 | [`CryptoResult<()>`](./CryptoError.md) | RFC 8032 §5.1.7 厳格規則で Ed25519 署名を検証します | [例](../../../examples/System.Security.Cryptography/types/Ed25519VerifyingKey.md#verify) |
| `Ed25519VerifyingKey::from_spki_der` | `AsymmetricAlgorithm.ImportSubjectPublicKeyInfo` 相当 | [`CryptoResult<Self>`](./CryptoError.md) | SPKI DER バイト列から Ed25519 公開鍵を読み込みます | [例](../../../examples/System.Security.Cryptography/types/Ed25519VerifyingKey.md#from_spki_der) |
| `Ed25519VerifyingKey::from_spki_pem` | `AsymmetricAlgorithm.ImportFromPem` 相当 | [`CryptoResult<Self>`](./CryptoError.md) | SPKI PEM 文字列から Ed25519 公開鍵を読み込みます | [例](../../../examples/System.Security.Cryptography/types/Ed25519VerifyingKey.md#from_spki_pem) |
| `to_spki_der` | `AsymmetricAlgorithm.ExportSubjectPublicKeyInfo` 相当 | `Vec<u8>` | RFC 8410 準拠 SPKI DER バイト列へエンコードします | [例](../../../examples/System.Security.Cryptography/types/Ed25519VerifyingKey.md#to_spki_der) |
| `to_spki_pem` | `AsymmetricAlgorithm.ExportSubjectPublicKeyInfoPem` 相当 | `String` | SPKI PEM 文字列へエンコードします | [例](../../../examples/System.Security.Cryptography/types/Ed25519VerifyingKey.md#to_spki_pem) |

---

## メソッド詳細

### from_bytes

[コード例を見る](../../../examples/System.Security.Cryptography/types/Ed25519VerifyingKey.md#from_bytes)

```rust
pub fn from_bytes(bytes: &[u8; 32]) -> CryptoResult<Self>
```

32 バイト配列 `bytes` を Twisted Edwards 曲線上の点としてデコードし、座標のカノニカル性（$y < p$ かつ $x = 0$ の場合に符号ビットが `0`）・曲線方程式の成立・低位数部分群でないことを検証して `Ed25519VerifyingKey` を生成します。

* **引数：**
  * `bytes: &[u8; 32]` — 32 バイトの圧縮 Ed25519 公開鍵
* **戻り値：** 検証済みの公開鍵 `Ok(Ed25519VerifyingKey)`
* **エラー条件：** 非カノニカル座標・曲線外の点・低位数部分群の点が指定された場合は [`CryptoErrorKind::InvalidPublicKey`](./CryptoError.md) を返します。

### from_slice

[コード例を見る](../../../examples/System.Security.Cryptography/types/Ed25519VerifyingKey.md#from_slice)

```rust
pub fn from_slice(bytes: &[u8]) -> CryptoResult<Self>
```

任意長バイトスライス `bytes` の長さが `PUBLIC_KEY_SIZE`（32 バイト）であるかを検証したうえで [`from_bytes`](#from_bytes) を呼び出します。

* **引数：**
  * `bytes: &[u8]` — 32 バイトの公開鍵スライス
* **戻り値：** 検証済みの公開鍵 `Ok(Ed25519VerifyingKey)`
* **エラー条件：** 長さが 32 バイトでない場合、または [`from_bytes`](#from_bytes) の点検証に失敗した場合は [`CryptoErrorKind::InvalidPublicKey`](./CryptoError.md) を返します。

### to_bytes

[コード例を見る](../../../examples/System.Security.Cryptography/types/Ed25519VerifyingKey.md#to_bytes)

```rust
pub fn to_bytes(&self) -> [u8; 32]
```

32 バイトの圧縮 Edwards 座標表現を返します。

* **引数：** `&self`
* **戻り値：** 32 バイトの公開鍵配列 `[u8; 32]`

### verify

[コード例を見る](../../../examples/System.Security.Cryptography/types/Ed25519VerifyingKey.md#verify)

```rust
pub fn verify(&self, message: &[u8], signature: &Ed25519Signature) -> CryptoResult<()>
```

RFC 8032 §5.1.7 の厳格カノニカル規則に従って、メッセージ `message` に対する [`Ed25519Signature`](./Ed25519Signature.md) を検証します。

* **引数：**
  * `message: &[u8]` — 検証対象のメッセージバイト列
  * `signature: &Ed25519Signature` — 検証対象の 64 バイト Ed25519 署名
* **戻り値：** 署名が正当な場合は `Ok(())`
* **エラー条件：** 以下のいずれかに該当する場合はすべて [`CryptoErrorKind::SignatureVerificationFailed`](./CryptoError.md) を返します。
  * 署名中の $S$ 値が群位数 $L$ 以上（$S \ge L$）の非正規表現である場合
  * 署名中の $R$ 点が非カノニカル（$y \ge p$・$-0$）または曲線外の点である場合
  * 検証式 $[S]B = R + [k]A$ の圧縮座標が一致しない場合（メッセージ改ざん・署名改ざん・別鍵）

### from_spki_der

[コード例を見る](../../../examples/System.Security.Cryptography/types/Ed25519VerifyingKey.md#from_spki_der)

```rust
pub fn from_spki_der(der: &[u8]) -> CryptoResult<Self>
```

ASN.1 DER エンコードされた SPKI（`SubjectPublicKeyInfo`）バイト列から Ed25519 公開鍵を読み込みます。内部で [`PublicKey::from_spki_der`](../PublicKey.md#from_spki_der) を呼び出し、アルゴリズムが `Ed25519`（`1.3.101.112`）であるかを検証します。

* **引数：**
  * `der: &[u8]` — SPKI DER バイト列
* **戻り値：** `Ok(Ed25519VerifyingKey)`
* **エラー条件：**
  * DER 構造不正・`unused_bits != 0`・Ed25519 `AlgorithmIdentifier` への不要パラメータ付与時：[`CryptoErrorKind::InvalidAsn1Der`](./CryptoError.md)
  * 未対応のアルゴリズム OID 指定時：[`CryptoErrorKind::UnsupportedAlgorithm`](./CryptoError.md)
  * アルゴリズムが Ed25519 以外（P-256 / secp256k1 / X25519）または 32 バイト公開鍵の曲線妥当性検証に失敗した場合：[`CryptoErrorKind::InvalidPublicKey`](./CryptoError.md)

### from_spki_pem

[コード例を見る](../../../examples/System.Security.Cryptography/types/Ed25519VerifyingKey.md#from_spki_pem)

```rust
pub fn from_spki_pem(pem: &str) -> CryptoResult<Self>
```

`-----BEGIN PUBLIC KEY-----` ラベルを持つ SPKI PEM 文字列をデコードし、[`from_spki_der`](#from_spki_der) により Ed25519 公開鍵を読み込みます。

* **引数：**
  * `pem: &str` — SPKI PEM テキスト
* **戻り値：** `Ok(Ed25519VerifyingKey)`
* **エラー条件：**
  * PEM 構文不正またはラベルが `"PUBLIC KEY"` でない場合：[`CryptoErrorKind::InvalidPem`](./CryptoError.md)
  * その他 DER 構造不正・未対応 OID・公開鍵不正については [`from_spki_der`](#from_spki_der) と同一のエラー種別を返します

### to_spki_der

[コード例を見る](../../../examples/System.Security.Cryptography/types/Ed25519VerifyingKey.md#to_spki_der)

```rust
pub fn to_spki_der(&self) -> Vec<u8>
```

この Ed25519 公開鍵を RFC 8410 準拠の SPKI DER バイト列（アルゴリズム OID `1.3.101.112`・パラメータなし・`BIT STRING` 格納 32 バイト鍵）へエンコードします。

* **引数：** `&self`
* **戻り値：** SPKI DER バイト列（`Vec<u8>`）

### to_spki_pem

[コード例を見る](../../../examples/System.Security.Cryptography/types/Ed25519VerifyingKey.md#to_spki_pem)

```rust
pub fn to_spki_pem(&self) -> String
```

[`to_spki_der`](#to_spki_der) の出力を `"PUBLIC KEY"` ラベル付きの 64 文字折り返し PEM 文字列へエンコードします。

* **引数：** `&self`
* **戻り値：** SPKI PEM 文字列（`String`）
