[仕様トップ](../../index.md) > [System.Security.Cryptography](../index.md) > P256VerifyingKey ｜ [この型のコード例一覧へ](../../../examples/System.Security.Cryptography/types/P256VerifyingKey.md)

# P256VerifyingKey

NIST P-256（`secp256r1` / `prime256v1`）楕円曲線暗号の公開鍵（署名検証・ECDH 相手公開鍵用）を表す構造体です。構築時に必ず曲線方程式・素体範囲（$0 \le x, y < p$）・非無限遠点であることを検証するため、不正曲線攻撃（Invalid-Curve Attack）を構造的に防止します。

* **名前空間：** `dotrs::System::Security::Cryptography`（`dotrs::prelude::P256VerifyingKey` でも再公開）
* **対応する .NET 11 型：** `System.Security.Cryptography.ECDsa`（公開鍵側）/ `System.Security.Cryptography.ECDiffieHellmanPublicKey`
* **必要な Cargo Feature：** `crypto`

```rust
#[derive(Clone, Copy, Debug, PartialEq, Eq)]
pub struct P256VerifyingKey { /* 内部フィールド非公開 */ }
```

> [!NOTE]
> **.NET 11 からの仕様変更・相違点**
> * **不変・検証済みの公開鍵値型（`Copy` 対応）：** インスタンス生成時に SEC1 / SPKI デコードと曲線妥当性検査を完了するため、有効な曲線上の点のみを保持する軽量な値型（`Copy` + `Eq`）として扱えます。
> * **High-S 署名を含む FIPS 186-5 / RFC 7518 相互運用：** [`P256SigningKey`](../P256SigningKey.md) の署名生成は常に Low-S 正規化を行いますが、`P256VerifyingKey` の検証メソッドは TLS・X.509・JWT (`ES256`)・OpenSSL・.NET 11 との相互運用性を確保するため、$1 \le r < n$ かつ $1 \le s < n$ の正規範囲にある有効署名（High-S を含む）を受理します。
> * **DER 署名の直接検証メソッド（`verify_der` / `verify_prehashed_der`）：** .NET 11 の `DSASignatureFormat.Rfc3279DerSequence` 指定に相当する機能として、ASN.1 DER 形式の署名バイト列を直接受け取って厳格デコード＋検証を行う専用メソッドを備えています。

---

## 実装トレイト一覧

* `Clone`, `Copy` — 公開鍵（アフィン座標）をスタック上でコピーします。
* `PartialEq`, `Eq` — 2 つの公開鍵が同一の曲線点を表すかを比較します。
* `core::fmt::Debug` — 内部構造を出力します（公開情報であり秘密データは含みません）。

---

## メソッド一覧

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `P256VerifyingKey::from_sec1_bytes` | `ECDsa.ImportParameters`（`Q` 点読み込み） | [`CryptoResult<Self>`](./CryptoError.md) | 圧縮 (33B) または非圧縮 (65B) SEC1 公開鍵を読み込みます | [例](../../../examples/System.Security.Cryptography/types/P256VerifyingKey.md#from_sec1_bytes) |
| `to_compressed_bytes` | 独自拡張（圧縮 SEC1 出力） | `[u8; 33]` | 33 バイトの圧縮 SEC1 形式で公開鍵を返します | [例](../../../examples/System.Security.Cryptography/types/P256VerifyingKey.md#to_compressed_bytes) |
| `to_uncompressed_bytes` | `ECDsa.ExportParameters(false).Q` | `[u8; 65]` | 65 バイトの非圧縮 SEC1 形式で公開鍵を返します | [例](../../../examples/System.Security.Cryptography/types/P256VerifyingKey.md#to_uncompressed_bytes) |
| `to_sec1_bytes` | 独自拡張（可変形式 SEC1 出力） | `Vec<u8>` | 圧縮または非圧縮の SEC1 形式バイト列を返します | [例](../../../examples/System.Security.Cryptography/types/P256VerifyingKey.md#to_sec1_bytes) |
| `verify` | `ECDsa.VerifyData(byte[], byte[], SHA256)` | [`CryptoResult<()>`](./CryptoError.md) | SHA-256 でハッシュ化し ECDSA 署名を検証します | [例](../../../examples/System.Security.Cryptography/types/P256VerifyingKey.md#verify) |
| `verify_prehashed` | `ECDsa.VerifyHash(byte[], byte[])` | [`CryptoResult<()>`](./CryptoError.md) | 事前計算済み 32 バイトダイジェストに対し署名を検証します | [例](../../../examples/System.Security.Cryptography/types/P256VerifyingKey.md#verify_prehashed) |
| `verify_der` | `ECDsa.VerifyData(..., Rfc3279DerSequence)` | [`CryptoResult<()>`](./CryptoError.md) | SHA-256 でハッシュ化し ASN.1 DER 署名を検証します | [例](../../../examples/System.Security.Cryptography/types/P256VerifyingKey.md#verify_der) |
| `verify_prehashed_der` | `ECDsa.VerifyHash(..., Rfc3279DerSequence)` | [`CryptoResult<()>`](./CryptoError.md) | 事前計算済みダイジェストに対し ASN.1 DER 署名を検証します | [例](../../../examples/System.Security.Cryptography/types/P256VerifyingKey.md#verify_prehashed_der) |
| `P256VerifyingKey::from_spki_der` | `ECDsa.ImportSubjectPublicKeyInfo` | [`CryptoResult<Self>`](./CryptoError.md) | SPKI DER バイト列から公開鍵を読み込みます | [例](../../../examples/System.Security.Cryptography/types/P256VerifyingKey.md#from_spki_der) |
| `P256VerifyingKey::from_spki_pem` | `ECDsa.ImportFromPem`（SPKI） | [`CryptoResult<Self>`](./CryptoError.md) | SPKI PEM 文字列から公開鍵を読み込みます | [例](../../../examples/System.Security.Cryptography/types/P256VerifyingKey.md#from_spki_pem) |
| `to_spki_der` | `ECDsa.ExportSubjectPublicKeyInfo` | `Vec<u8>` | SPKI DER バイト列へエンコードします | [例](../../../examples/System.Security.Cryptography/types/P256VerifyingKey.md#to_spki_der) |
| `to_spki_pem` | `ECDsa.ExportSubjectPublicKeyInfoPem` | `String` | SPKI PEM 文字列へエンコードします | [例](../../../examples/System.Security.Cryptography/types/P256VerifyingKey.md#to_spki_pem) |

---

## メソッド詳細

### from_sec1_bytes

[コード例を見る](../../../examples/System.Security.Cryptography/types/P256VerifyingKey.md#from_sec1_bytes)

```rust
pub fn from_sec1_bytes(bytes: &[u8]) -> CryptoResult<Self>
```

SEC1 エンコードされた NIST P-256 公開鍵を読み込みます。先頭プレフィックス `0x02` / `0x03` の圧縮形式（33 バイト）および `0x04` の非圧縮形式（65 バイト）の双方に対応しています。座標値が素体位数未満（$0 \le x, y < p$）であること、および曲線方程式 $y^2 \equiv x^3 - 3x + b \pmod p$ を満たすことを厳格に検証します。

* **引数：**
  * `bytes: &[u8]` — SEC1 エンコードされた公開鍵バイト列（33 バイトまたは 65 バイト）
* **戻り値：** 検証済みの `Ok(P256VerifyingKey)`
* **エラー条件：** 空スライス、無限遠点（`0x00`）、プレフィックス不正、バイト長不一致、素体位数超過、平方非残余（圧縮形式）、または曲線方程式不一致の場合は [`CryptoErrorKind::InvalidPublicKey`](./CryptoError.md) を返します。

### to_compressed_bytes

[コード例を見る](../../../examples/System.Security.Cryptography/types/P256VerifyingKey.md#to_compressed_bytes)

```rust
pub fn to_compressed_bytes(&self) -> [u8; 33]
```

公開鍵を 33 バイトの SEC1 圧縮形式（`0x02` または `0x03` プレフィックス＋X 座標 32 バイト）として返します。

* **引数：** `&self`
* **戻り値：** 33 バイトの圧縮 SEC1 公開鍵配列 `[u8; 33]`

### to_uncompressed_bytes

[コード例を見る](../../../examples/System.Security.Cryptography/types/P256VerifyingKey.md#to_uncompressed_bytes)

```rust
pub fn to_uncompressed_bytes(&self) -> [u8; 65]
```

公開鍵を 65 バイトの SEC1 非圧縮形式（`0x04` プレフィックス＋X 座標 32 バイト＋Y 座標 32 バイト）として返します。

* **引数：** `&self`
* **戻り値：** 65 バイトの非圧縮 SEC1 公開鍵配列 `[u8; 65]`

### to_sec1_bytes

[コード例を見る](../../../examples/System.Security.Cryptography/types/P256VerifyingKey.md#to_sec1_bytes)

```rust
pub fn to_sec1_bytes(&self, compressed: bool) -> Vec<u8>
```

`compressed` の指定に応じて、圧縮 SEC1 形式（33 バイト）または非圧縮 SEC1 形式（65 バイト）を `Vec<u8>` として返します。

* **引数：**
  * `compressed: bool` — `true` なら 33 バイト圧縮形式、`false` なら 65 バイト非圧縮形式を出力します
* **戻り値：** SEC1 エンコードされた公開鍵バイト列 `Vec<u8>`

### verify

[コード例を見る](../../../examples/System.Security.Cryptography/types/P256VerifyingKey.md#verify)

```rust
pub fn verify(&self, message: &[u8], signature: &P256Signature) -> CryptoResult<()>
```

メッセージ `message` を [`Sha256::hash`](../Sha256.md#hash) でハッシュ化し、FIPS 186-5 / RFC 7518 準拠で ECDSA 署名 [`P256Signature`](./P256Signature.md) を検証します。他実装との相互運用のため、$1 \le r < n$ かつ $1 \le s < n$（High-S を含む正規範囲）の有効署名を受理します。

* **引数：**
  * `message: &[u8]` — 検証対象の生メッセージバイト列
  * `signature: &P256Signature` — 検証する P-256 ECDSA 署名
* **戻り値：** 署名が正当な場合は `Ok(())`
* **エラー条件：** 署名値の検証失敗または不正値の場合は [`CryptoErrorKind::SignatureVerificationFailed`](./CryptoError.md) を返します。

### verify_prehashed

[コード例を見る](../../../examples/System.Security.Cryptography/types/P256VerifyingKey.md#verify_prehashed)

```rust
pub fn verify_prehashed(&self, digest: &[u8; 32], signature: &P256Signature) -> CryptoResult<()>
```

事前計算済みの 32 バイトメッセージダイジェスト `digest` に対して、FIPS 186-5 準拠で ECDSA 署名を検証します。

* **引数：**
  * `digest: &[u8; 32]` — 事前計算された 32 バイトのハッシュダイジェスト
  * `signature: &P256Signature` — 検証する P-256 ECDSA 署名
* **戻り値：** 署名が正当な場合は `Ok(())`
* **エラー条件：** `signature` の `r`・`s` 値が $1..n$ の範囲外、検証計算点が無限遠点、または比較結果が一致しない場合は [`CryptoErrorKind::SignatureVerificationFailed`](./CryptoError.md) を返します。

### verify_der

[コード例を見る](../../../examples/System.Security.Cryptography/types/P256VerifyingKey.md#verify_der)

```rust
pub fn verify_der(&self, message: &[u8], der_signature: &[u8]) -> CryptoResult<()>
```

`message` を SHA-256 でハッシュ化し、ITU-T X.690 厳格 ASN.1 DER 形式でエンコードされた ECDSA 署名 `der_signature` をデコードしたうえで検証します。

* **引数：**
  * `message: &[u8]` — 検証対象の生メッセージバイト列
  * `der_signature: &[u8]` — ASN.1 DER エンコードされた ECDSA 署名バイト列
* **戻り値：** デコードおよび検証に成功した場合は `Ok(())`
* **エラー条件：**
  * `der_signature` の ASN.1 DER 構文または `r`・`s` 範囲が不正な場合：[`CryptoErrorKind::InvalidSignature`](./CryptoError.md)
  * デコードに成功したが署名がメッセージまたは公開鍵と一致しない場合：[`CryptoErrorKind::SignatureVerificationFailed`](./CryptoError.md)

### verify_prehashed_der

[コード例を見る](../../../examples/System.Security.Cryptography/types/P256VerifyingKey.md#verify_prehashed_der)

```rust
pub fn verify_prehashed_der(
    &self,
    digest: &[u8; 32],
    der_signature: &[u8],
) -> CryptoResult<()>
```

事前計算済みの 32 バイトダイジェスト `digest` に対して、ASN.1 DER エンコードされた署名 `der_signature` をデコードして検証します。

* **引数：**
  * `digest: &[u8; 32]` — 事前計算された 32 バイトのハッシュダイジェスト
  * `der_signature: &[u8]` — ASN.1 DER エンコードされた ECDSA 署名バイト列
* **戻り値：** デコードおよび検証に成功した場合は `Ok(())`
* **エラー条件：** DER 構文不正時は [`CryptoErrorKind::InvalidSignature`](./CryptoError.md)、署名検証失敗時は [`CryptoErrorKind::SignatureVerificationFailed`](./CryptoError.md) を返します。

### from_spki_der

[コード例を見る](../../../examples/System.Security.Cryptography/types/P256VerifyingKey.md#from_spki_der)

```rust
pub fn from_spki_der(der: &[u8]) -> CryptoResult<Self>
```

SPKI（`SubjectPublicKeyInfo`）ASN.1 DER バイト列を解析し、アルゴリズムが NIST P-256 であることを検証して `P256VerifyingKey` を読み込みます。

* **引数：**
  * `der: &[u8]` — SPKI DER エンコードされた公開鍵バイト列
* **戻り値：** `Ok(P256VerifyingKey)`
* **エラー条件：**
  * DER 構造不正時は [`CryptoErrorKind::InvalidAsn1Der`](./CryptoError.md)
  * 他アルゴリズム（`secp256k1`・Ed25519・X25519）の鍵または曲線上の不正点である場合は [`CryptoErrorKind::InvalidPublicKey`](./CryptoError.md)
  * 未対応アルゴリズム OID の場合は [`CryptoErrorKind::UnsupportedAlgorithm`](./CryptoError.md)

### from_spki_pem

[コード例を見る](../../../examples/System.Security.Cryptography/types/P256VerifyingKey.md#from_spki_pem)

```rust
pub fn from_spki_pem(pem: &str) -> CryptoResult<Self>
```

`-----BEGIN PUBLIC KEY-----` ラベルを持つ SPKI PEM 文字列をデコードし、内部の DER バイト列から `P256VerifyingKey` を読み込みます。

* **引数：**
  * `pem: &str` — SPKI PEM 形式の公開鍵文字列
* **戻り値：** `Ok(P256VerifyingKey)`
* **エラー条件：** PEM ヘッダ・フッタ・Base64 不正またはラベル不一致時は [`CryptoErrorKind::InvalidPem`](./CryptoError.md)、内部 DER 解析・曲線検証失敗時は `from_spki_der` と同一のエラーを返します。

### to_spki_der

[コード例を見る](../../../examples/System.Security.Cryptography/types/P256VerifyingKey.md#to_spki_der)

```rust
pub fn to_spki_der(&self) -> Vec<u8>
```

NIST P-256 公開鍵（非圧縮 65 バイト表現）を SPKI（`SubjectPublicKeyInfo`）DER バイト列へエンコードして返します。

* **引数：** `&self`
* **戻り値：** SPKI DER バイト列 `Vec<u8>`

### to_spki_pem

[コード例を見る](../../../examples/System.Security.Cryptography/types/P256VerifyingKey.md#to_spki_pem)

```rust
pub fn to_spki_pem(&self) -> String
```

[`to_spki_der`](#to_spki_der) で生成した SPKI DER データを `-----BEGIN PUBLIC KEY-----` ラベル付きの 64 文字折り返し PEM 文字列へエンコードして返します。

* **引数：** `&self`
* **戻り値：** SPKI PEM 文字列 `String`
