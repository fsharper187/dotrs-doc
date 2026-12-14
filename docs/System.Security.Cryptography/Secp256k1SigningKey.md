[仕様トップ](../index.md) > [System.Security.Cryptography](./index.md) > Secp256k1SigningKey ｜ [このクラスのコード例一覧へ](../../examples/System.Security.Cryptography/Secp256k1SigningKey.md)

# Secp256k1SigningKey / secp256k1_ecdh

`secp256k1` 楕円曲線暗号の秘密鍵構造体 `Secp256k1SigningKey` と、ECDH 鍵共有関数 `secp256k1_ecdh` です。分岐や秘密依存の配列参照を行わないモンゴメリラダー定数時間スカラー倍算と完全射影加法公式（Renes–Costello–Batina）で実装されており、キャッシュタイミング攻撃に対して耐性を持ちます。

署名生成は RFC 6979（HMAC-SHA-256 DRBG）による決定論的ノンス `k` と BIP-62 Low-S 正規化（$1 \le s \le \lfloor n / 2 \rfloor$）を適用します。内部のスカラー値（`Scalar`）は破棄時に自動ゼロ消去され、`Debug` 出力も秘匿されます。関連型として公開鍵 [`Secp256k1VerifyingKey`](./types/Secp256k1VerifyingKey.md) および署名 [`Secp256k1Signature`](./types/Secp256k1Signature.md) を使用します。

* **名前空間：** `dotrs::System::Security::Cryptography`（`dotrs::prelude` には含まれないため `dotrs::System::Security::Cryptography` からインポートします）
* **対応する .NET 11 型：** `System.Security.Cryptography.ECDsa` / `System.Security.Cryptography.ECDiffieHellman`（`secp256k1` 曲線 OID 指定相当）
* **必要な Cargo Feature：** `crypto`

```rust
pub struct Secp256k1SigningKey { /* 内部フィールド非公開 */ }
```

> [!NOTE]
> **.NET 11 からの仕様変更・相違点**
> * **OS 非依存の Pure Safe Rust 実装：** .NET 11 では `secp256k1` の利用可否が OS の暗号プロバイダ（CNG / OpenSSL）に依存しますが、`dotrs` では 5 × 52-bit 素体演算と 129-bit 定数畳み込みスカラー縮約を Pure Safe Rust で内蔵しており、Windows / Linux（glibc・musl）のすべてで同一動作します。
> * **RFC 6979 決定論的署名と BIP-62 Low-S 統一：** `sign` / `sign_prehashed` は常に決定論的ノンスで Low-S 正規化済み署名を生成します。さらに検証側の [`Secp256k1VerifyingKey`](./types/Secp256k1VerifyingKey.md) でも BIP-62 に従い High-S 署名を拒否します。
> * **ECDSA と ECDH の統合：** 同一の `Secp256k1SigningKey` インスタンスから ECDSA 署名と ECDH 鍵共有（`diffie_hellman` / `secp256k1_ecdh`）の両方を実行できます。
> * **秘密保護と自動ゼロ消去：** `to_bytes`・`to_pkcs8_der`・`to_pkcs8_pem`・`to_sec1_der`・`to_sec1_pem`・`diffie_hellman` の戻り値は [`Zeroizing<T>`](./Zeroizing.md) でラップされ、スコープ終了時に自動消去されます。内部のスカラー型自体が `Drop` 実装を持つため `Secp256k1SigningKey` 破棄時にもゼロ消去され、`Debug` 出力は常に `"Secp256k1SigningKey([REDACTED])"` となります。

---

## 実装トレイト一覧

* `Clone` — 秘密スカラーを複製します。
* `core::fmt::Debug` — 常に `"Secp256k1SigningKey([REDACTED])"` を出力します。
* 自動ゼロ消去 — 内部フィールド `Scalar` の `Drop` 実装により、インスタンス破棄時に秘密スカラー値がゼロ消去されます。

---

## メソッド・関数一覧

### `Secp256k1SigningKey` メソッド一覧

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `Secp256k1SigningKey::create_random` | `ECDsa.Create(secp256k1)` | [`CryptoResult<Self>`](./types/CryptoError.md) | OS の CSPRNG で新しい秘密鍵を生成します | [例](../../examples/System.Security.Cryptography/Secp256k1SigningKey.md#create_random) |
| `Secp256k1SigningKey::from_bytes` | `ECDsa.ImportParameters`（秘密鍵 $d$ 指定） | [`CryptoResult<Self>`](./types/CryptoError.md) | 32 バイト固定長ビッグエンディアン配列から秘密鍵を生成します | [例](../../examples/System.Security.Cryptography/Secp256k1SigningKey.md#from_bytes) |
| `Secp256k1SigningKey::from_slice` | `ECDsa.ImportParameters`（スライス版） | [`CryptoResult<Self>`](./types/CryptoError.md) | 任意長スライスから長さと値域を検証して生成します | [例](../../examples/System.Security.Cryptography/Secp256k1SigningKey.md#from_slice) |
| `to_bytes` | `ECDsa.ExportParameters(true).D` | [`Zeroizing<[u8; 32]>`](./Zeroizing.md) | 秘密鍵を 32 バイトビッグエンディアン配列で返します | [例](../../examples/System.Security.Cryptography/Secp256k1SigningKey.md#to_bytes) |
| `verifying_key` | `ECDsa.ExportParameters(false).Q` | [`Secp256k1VerifyingKey`](./types/Secp256k1VerifyingKey.md) | 対応する公開鍵（検証鍵）を導出します | [例](../../examples/System.Security.Cryptography/Secp256k1SigningKey.md#verifying_key) |
| `sign` | `ECDsa.SignData(byte[], HashAlgorithmName.SHA256)` | [`Secp256k1Signature`](./types/Secp256k1Signature.md) | SHA-256 でハッシュ化し RFC 6979 + BIP-62 Low-S で署名します | [例](../../examples/System.Security.Cryptography/Secp256k1SigningKey.md#sign) |
| `sign_prehashed` | `ECDsa.SignHash(byte[])` | [`Secp256k1Signature`](./types/Secp256k1Signature.md) | 事前計算済み 32 バイトダイジェストに署名します | [例](../../examples/System.Security.Cryptography/Secp256k1SigningKey.md#sign_prehashed) |
| `diffie_hellman` | `ECDiffieHellman.DeriveRawSecretAgreement` | [`CryptoResult<Zeroizing<[u8; 32]>>`](./Zeroizing.md) | 相手公開鍵と ECDH 共有秘密（X 座標 32B）を計算します | [例](../../examples/System.Security.Cryptography/Secp256k1SigningKey.md#diffie_hellman) |
| `Secp256k1SigningKey::from_pkcs8_der` | `ECDsa.ImportPkcs8PrivateKey` | [`CryptoResult<Self>`](./types/CryptoError.md) | PKCS#8 DER バイト列から秘密鍵を読み込みます | [例](../../examples/System.Security.Cryptography/Secp256k1SigningKey.md#from_pkcs8_der) |
| `Secp256k1SigningKey::from_pkcs8_pem` | `ECDsa.ImportFromPem`（PKCS#8） | [`CryptoResult<Self>`](./types/CryptoError.md) | PKCS#8 PEM 文字列から秘密鍵を読み込みます | [例](../../examples/System.Security.Cryptography/Secp256k1SigningKey.md#from_pkcs8_pem) |
| `to_pkcs8_der` | `ECDsa.ExportPkcs8PrivateKey` | [`Zeroizing<Vec<u8>>`](./Zeroizing.md) | PKCS#8 DER バイト列へエンコードします | [例](../../examples/System.Security.Cryptography/Secp256k1SigningKey.md#to_pkcs8_der) |
| `to_pkcs8_pem` | `ECDsa.ExportPkcs8PrivateKeyPem` | [`Zeroizing<String>`](./Zeroizing.md) | PKCS#8 PEM 文字列へエンコードします | [例](../../examples/System.Security.Cryptography/Secp256k1SigningKey.md#to_pkcs8_pem) |
| `Secp256k1SigningKey::from_sec1_der` | `ECDsa.ImportECPrivateKey` | [`CryptoResult<Self>`](./types/CryptoError.md) | SEC1 (`ECPrivateKey`) DER バイト列から読み込みます | [例](../../examples/System.Security.Cryptography/Secp256k1SigningKey.md#from_sec1_der) |
| `Secp256k1SigningKey::from_sec1_pem` | `ECDsa.ImportFromPem`（SEC1） | [`CryptoResult<Self>`](./types/CryptoError.md) | SEC1 PEM (`EC PRIVATE KEY`) 文字列から読み込みます | [例](../../examples/System.Security.Cryptography/Secp256k1SigningKey.md#from_sec1_pem) |
| `to_sec1_der` | `ECDsa.ExportECPrivateKey` | [`Zeroizing<Vec<u8>>`](./Zeroizing.md) | SEC1 (`ECPrivateKey`) DER バイト列へエンコードします | [例](../../examples/System.Security.Cryptography/Secp256k1SigningKey.md#to_sec1_der) |
| `to_sec1_pem` | `ECDsa.ExportECPrivateKeyPem` | [`Zeroizing<String>`](./Zeroizing.md) | SEC1 PEM (`EC PRIVATE KEY`) 文字列へエンコードします | [例](../../examples/System.Security.Cryptography/Secp256k1SigningKey.md#to_sec1_pem) |

### モジュール公開関数

| 関数 | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `secp256k1_ecdh` | `ECDiffieHellman.DeriveRawSecretAgreement` | [`CryptoResult<Zeroizing<[u8; 32]>>`](./Zeroizing.md) | 秘密鍵と相手公開鍵から ECDH 共有秘密を計算します | [例](../../examples/System.Security.Cryptography/Secp256k1SigningKey.md#secp256k1_ecdh) |

---

## メソッド・関数詳細

### create_random

[コード例を見る](../../examples/System.Security.Cryptography/Secp256k1SigningKey.md#create_random)

```rust
pub fn create_random() -> CryptoResult<Self>
```

OS の暗号論的擬似乱数生成器（[`RandomNumberGenerator`](./RandomNumberGenerator.md)）から 32 バイトの乱数候補を生成し、`secp256k1` 群位数 $n$ に対して $1 \le d < n$ を満たす有効な秘密スカラーが得られるまでリジェクトサンプリングして新しい `Secp256k1SigningKey` を生成します。

* **引数：** なし
* **戻り値：** 新規生成された `Ok(Secp256k1SigningKey)`
* **エラー条件：** OS からの乱数取得に失敗した場合は [`CryptoErrorKind::RandomGenerationFailed`](./types/CryptoError.md) を返します。

### from_bytes

[コード例を見る](../../examples/System.Security.Cryptography/Secp256k1SigningKey.md#from_bytes)

```rust
pub fn from_bytes(bytes: &[u8; 32]) -> CryptoResult<Self>
```

32 バイトのビッグエンディアン整数表現から `Secp256k1SigningKey` を生成します。値が $1 \le d < n$ の有効範囲に収まっているかを定数時間で検証します。

* **引数：**
  * `bytes: &[u8; 32]` — 32 バイトビッグエンディアンの秘密鍵スカラー
* **戻り値：** `Ok(Secp256k1SigningKey)`
* **エラー条件：** 値が全ゼロ（$d = 0$）または `secp256k1` 群位数 $n$ 以上（$d \ge n$）の場合は [`CryptoErrorKind::InvalidPrivateKey`](./types/CryptoError.md) を返します。

### from_slice

[コード例を見る](../../examples/System.Security.Cryptography/Secp256k1SigningKey.md#from_slice)

```rust
pub fn from_slice(bytes: &[u8]) -> CryptoResult<Self>
```

任意長バイトスライスの長さが正確に 32 バイトであるか、および値が $1 \le d < n$ であるかを検証して `Secp256k1SigningKey` を生成します。

* **引数：**
  * `bytes: &[u8]` — 秘密鍵のバイトスライス（32 バイト必須）
* **戻り値：** `Ok(Secp256k1SigningKey)`
* **エラー条件：** `bytes.len() != 32` の場合、または値が $1 \le d < n$ の範囲外の場合は [`CryptoErrorKind::InvalidPrivateKey`](./types/CryptoError.md) を返します。

### to_bytes

[コード例を見る](../../examples/System.Security.Cryptography/Secp256k1SigningKey.md#to_bytes)

```rust
pub fn to_bytes(&self) -> Zeroizing<[u8; 32]>
```

秘密鍵のスカラー値を 32 バイトのビッグエンディアン配列として取り出し、ドロップ時自動ゼロ化ラッパー [`Zeroizing<[u8; 32]>`](./Zeroizing.md) で包んで返します。

* **引数：** `&self`
* **戻り値：** 32 バイトの秘密鍵を保持する [`Zeroizing<[u8; 32]>`](./Zeroizing.md)

### verifying_key

[コード例を見る](../../examples/System.Security.Cryptography/Secp256k1SigningKey.md#verifying_key)

```rust
pub fn verifying_key(&self) -> Secp256k1VerifyingKey
```

ベースポイント $G$ に対する定数時間スカラー倍算 $[d]G$ を実行し、この秘密鍵に対応する公開鍵（検証鍵）[`Secp256k1VerifyingKey`](./types/Secp256k1VerifyingKey.md) を導出します。計算に使用した射影座標の中間値は返却前にゼロ消去されます。

* **引数：** `&self`
* **戻り値：** 導出された [`Secp256k1VerifyingKey`](./types/Secp256k1VerifyingKey.md)

### sign

[コード例を見る](../../examples/System.Security.Cryptography/Secp256k1SigningKey.md#sign)

```rust
pub fn sign(&self, message: &[u8]) -> Secp256k1Signature
```

任意長のメッセージ `message` を [`Sha256::hash`](./Sha256.md#hash) で 32 バイトダイジェストへ変換したうえで [`sign_prehashed`](#sign_prehashed) を実行し、RFC 6979 決定論的ノンスおよび BIP-62 Low-S 正規化を適用した ECDSA 署名 [`Secp256k1Signature`](./types/Secp256k1Signature.md) を返します。一時計算されたダイジェストは返却前にゼロ消去されます。

* **引数：**
  * `message: &[u8]` — 署名対象の生メッセージバイト列（空スライス可）
* **戻り値：** Low-S 正規化済みの [`Secp256k1Signature`](./types/Secp256k1Signature.md)

### sign_prehashed

[コード例を見る](../../examples/System.Security.Cryptography/Secp256k1SigningKey.md#sign_prehashed)

```rust
pub fn sign_prehashed(&self, digest: &[u8; 32]) -> Secp256k1Signature
```

事前計算済みの 32 バイトハッシュダイジェスト `digest` に対し、RFC 6979 §3.2（HMAC-SHA-256 DRBG）による決定論的ノンス $k$ を用いて ECDSA 署名を生成します。算出された $s$ が $\lfloor n / 2 \rfloor$ を超える場合は自動的に $n - s$ へ正規化し、常に BIP-62 Low-S を満たす署名を返します。

* **引数：**
  * `digest: &[u8; 32]` — 事前計算された 32 バイトのメッセージダイジェスト
* **戻り値：** Low-S 正規化済みの [`Secp256k1Signature`](./types/Secp256k1Signature.md)
* **境界挙動：** 署名計算の途中で $r \equiv 0 \pmod n$ または $s \equiv 0 \pmod n$ が発生した場合は、RFC 6979 §3.2 Step h.3 の再シード手順を経て次の有効な $k$ を再生成します。

### diffie_hellman

[コード例を見る](../../examples/System.Security.Cryptography/Secp256k1SigningKey.md#diffie_hellman)

```rust
pub fn diffie_hellman(
    &self,
    peer_public: &Secp256k1VerifyingKey,
) -> CryptoResult<Zeroizing<[u8; 32]>>
```

自身の秘密鍵と相手の公開鍵 `peer_public` を用いて定数時間スカラー倍算 $[d]Q_{\text{peer}}$ を実行し、得られた共有点の X 座標（32 バイトビッグエンディアン）を [`Zeroizing<[u8; 32]>`](./Zeroizing.md) として返します。実運用で対称鍵として利用する場合は、この出力を [`HkdfSha256`](./Hkdf.md) 等の鍵導出関数に通して使用してください。

* **引数：**
  * `peer_public: &Secp256k1VerifyingKey` — 通信相手の `secp256k1` 公開鍵
* **戻り値：** 32 バイトの ECDH 共有秘密を包む `Ok(Zeroizing<[u8; 32]>)`
* **エラー条件：** スカラー倍算の結果として共有点が無限遠点になった場合は [`CryptoErrorKind::InvalidPublicKey`](./types/CryptoError.md) を返します。

### from_pkcs8_der

[コード例を見る](../../examples/System.Security.Cryptography/Secp256k1SigningKey.md#from_pkcs8_der)

```rust
pub fn from_pkcs8_der(der: &[u8]) -> CryptoResult<Self>
```

PKCS#8（`PrivateKeyInfo` v1 / `OneAsymmetricKey` v2）ASN.1 DER バイト列を解析し、アルゴリズムが `secp256k1` であることを確認したうえで `Secp256k1SigningKey` を構築します。

* **引数：**
  * `der: &[u8]` — PKCS#8 DER エンコードされた秘密鍵バイト列
* **戻り値：** `Ok(Secp256k1SigningKey)`
* **エラー条件：**
  * DER 構造が不正な場合：[`CryptoErrorKind::InvalidAsn1Der`](./types/CryptoError.md)
  * 他のサポート対象鍵（P-256・Ed25519・X25519）であった場合、秘密鍵値域や内蔵公開鍵の整合性が不正な場合：[`CryptoErrorKind::InvalidPrivateKey`](./types/CryptoError.md)
  * 暗号アルゴリズム OID が未対応の場合：[`CryptoErrorKind::UnsupportedAlgorithm`](./types/CryptoError.md)

### from_pkcs8_pem

[コード例を見る](../../examples/System.Security.Cryptography/Secp256k1SigningKey.md#from_pkcs8_pem)

```rust
pub fn from_pkcs8_pem(pem: &str) -> CryptoResult<Self>
```

`-----BEGIN PRIVATE KEY-----` ヘッダを持つ PKCS#8 PEM 文字列をデコードし、内部の DER バイト列から `Secp256k1SigningKey` を読み込みます。デコード中の一時 DER バッファは自動ゼロ消去されます。

* **引数：**
  * `pem: &str` — PKCS#8 PEM 形式の秘密鍵文字列
* **戻り値：** `Ok(Secp256k1SigningKey)`
* **エラー条件：**
  * PEM のヘッダ・フッタ・Base64 が不正、またはラベルが `PRIVATE KEY` でない場合：[`CryptoErrorKind::InvalidPem`](./types/CryptoError.md)
  * 暗号化 PKCS#8（`ENCRYPTED PRIVATE KEY`）や未対応 OID の場合：[`CryptoErrorKind::UnsupportedAlgorithm`](./types/CryptoError.md)
  * 内部 DER や秘密鍵値が不正な場合：`from_pkcs8_der` と同一のエラーを返します。

### to_pkcs8_der

[コード例を見る](../../examples/System.Security.Cryptography/Secp256k1SigningKey.md#to_pkcs8_der)

```rust
pub fn to_pkcs8_der(&self) -> Zeroizing<Vec<u8>>
```

秘密鍵・`secp256k1` 曲線 OID・非圧縮公開鍵を含む PKCS#8 `PrivateKeyInfo` DER バイト列を生成し、自動ゼロ化ラッパー [`Zeroizing<Vec<u8>>`](./Zeroizing.md) として返します。

* **引数：** `&self`
* **戻り値：** PKCS#8 DER バイト列を包む [`Zeroizing<Vec<u8>>`](./Zeroizing.md)

### to_pkcs8_pem

[コード例を見る](../../examples/System.Security.Cryptography/Secp256k1SigningKey.md#to_pkcs8_pem)

```rust
pub fn to_pkcs8_pem(&self) -> Zeroizing<String>
```

[`to_pkcs8_der`](#to_pkcs8_der) で生成した PKCS#8 DER データを `-----BEGIN PRIVATE KEY-----` ラベル付きの 64 文字折り返し PEM 文字列へエンコードし、[`Zeroizing<String>`](./Zeroizing.md) として返します。

* **引数：** `&self`
* **戻り値：** PKCS#8 PEM 文字列を包む [`Zeroizing<String>`](./Zeroizing.md)

### from_sec1_der

[コード例を見る](../../examples/System.Security.Cryptography/Secp256k1SigningKey.md#from_sec1_der)

```rust
pub fn from_sec1_der(der: &[u8]) -> CryptoResult<Self>
```

SEC1（RFC 5915 `ECPrivateKey`）ASN.1 DER バイト列から `Secp256k1SigningKey` を読み込みます。`[0]` 曲線 OID フィールドが存在する場合は `secp256k1` との一致を検証し、`[0]` 曲線 OID フィールドが存在しない場合は `secp256k1` として解釈します。`[1]` 公開鍵フィールドが存在する場合は導出した公開鍵との一致も検証します。

* **引数：**
  * `der: &[u8]` — SEC1 DER エンコードされた秘密鍵バイト列
* **戻り値：** `Ok(Secp256k1SigningKey)`
* **エラー条件：**
  * DER 構造やバージョンが不正な場合：[`CryptoErrorKind::InvalidAsn1Der`](./types/CryptoError.md)
  * `[0]` 曲線 OID が別曲線である場合、秘密鍵値域不正、または `[1]` 公開鍵不一致の場合：[`CryptoErrorKind::InvalidPrivateKey`](./types/CryptoError.md)
  * 未知の曲線 OID の場合：[`CryptoErrorKind::UnsupportedAlgorithm`](./types/CryptoError.md)

### from_sec1_pem

[コード例を見る](../../examples/System.Security.Cryptography/Secp256k1SigningKey.md#from_sec1_pem)

```rust
pub fn from_sec1_pem(pem: &str) -> CryptoResult<Self>
```

`-----BEGIN EC PRIVATE KEY-----` ヘッダを持つ SEC1 PEM 文字列をデコードし、内部の `ECPrivateKey` DER から `Secp256k1SigningKey` を読み込みます。

* **引数：**
  * `pem: &str` — SEC1 PEM 形式の秘密鍵文字列
* **戻り値：** `Ok(Secp256k1SigningKey)`
* **エラー条件：** PEM ラベル不一致（`EC PRIVATE KEY` 以外）や Base64 構文エラー時は [`CryptoErrorKind::InvalidPem`](./types/CryptoError.md)、暗号化鍵指定時は [`CryptoErrorKind::UnsupportedAlgorithm`](./types/CryptoError.md)、DER や鍵値不正時は `from_sec1_der` と同一のエラーを返します。

### to_sec1_der

[コード例を見る](../../examples/System.Security.Cryptography/Secp256k1SigningKey.md#to_sec1_der)

```rust
pub fn to_sec1_der(&self) -> Zeroizing<Vec<u8>>
```

`secp256k1` 曲線 OID `[0]` および非圧縮公開鍵 `[1]` を含む SEC1 `ECPrivateKey` DER バイト列を生成し、[`Zeroizing<Vec<u8>>`](./Zeroizing.md) として返します。

* **引数：** `&self`
* **戻り値：** SEC1 DER バイト列を包む [`Zeroizing<Vec<u8>>`](./Zeroizing.md)

### to_sec1_pem

[コード例を見る](../../examples/System.Security.Cryptography/Secp256k1SigningKey.md#to_sec1_pem)

```rust
pub fn to_sec1_pem(&self) -> Zeroizing<String>
```

[`to_sec1_der`](#to_sec1_der) で生成した SEC1 DER データを `-----BEGIN EC PRIVATE KEY-----` ラベル付きの 64 文字折り返し PEM 文字列へエンコードし、[`Zeroizing<String>`](./Zeroizing.md) として返します。

* **引数：** `&self`
* **戻り値：** SEC1 PEM 文字列を包む [`Zeroizing<String>`](./Zeroizing.md)

---

### secp256k1_ecdh

[コード例を見る](../../examples/System.Security.Cryptography/Secp256k1SigningKey.md#secp256k1_ecdh)

```rust
pub fn secp256k1_ecdh(
    secret: &Secp256k1SigningKey,
    peer_public: &Secp256k1VerifyingKey,
) -> CryptoResult<Zeroizing<[u8; 32]>>
```

`secp256k1` の秘密鍵 `secret` と相手の公開鍵 `peer_public` を受け取り、ECDH 鍵共有（共有点の X 座標 32 バイト）を計算して返却するモジュール公開ヘルパー関数です。内部では [`Secp256k1SigningKey::diffie_hellman`](#diffie_hellman) を呼び出します。

* **引数：**
  * `secret: &Secp256k1SigningKey` — 自身の `secp256k1` 秘密鍵
  * `peer_public: &Secp256k1VerifyingKey` — 相手の `secp256k1` 公開鍵
* **戻り値：** 32 バイトの共有秘密を包む `Ok(Zeroizing<[u8; 32]>)`
* **エラー条件：** 共有点が無限遠点となった場合は [`CryptoErrorKind::InvalidPublicKey`](./types/CryptoError.md) を返します。
