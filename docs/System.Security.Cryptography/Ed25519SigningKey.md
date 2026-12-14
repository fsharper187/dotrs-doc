[仕様トップ](../index.md) > [System.Security.Cryptography](./index.md) > Ed25519SigningKey ｜ [このクラスのコード例一覧へ](../../examples/System.Security.Cryptography/Ed25519SigningKey.md)

# Ed25519SigningKey

RFC 8032 準拠の決定論的 Ed25519 署名用秘密鍵（32 バイトシード）を表す構造体です。秘密鍵の構築・OS の暗号論的乱数生成器による生成・メッセージへの署名・対応する公開鍵（[`Ed25519VerifyingKey`](./types/Ed25519VerifyingKey.md)）の導出・RFC 8410 準拠 PKCS#8 DER/PEM 形式との相互変換を提供します。

保持している秘密シード・クランプ済み拡張秘密スカラー・ナンスプレフィックスはインスタンスのドロップ時に自動ゼロ消去され、`Debug` 出力も常に秘匿されます。

* **名前空間：** `dotrs::System::Security::Cryptography`（`dotrs::prelude::Ed25519SigningKey` でも再公開）
* **対応する .NET 11 型：** なし（`dotrs` 独自拡張。EdDSA / Ed25519 署名秘密鍵に相当）
* **必要な Cargo Feature：** `crypto`

```rust
#[derive(Clone)]
pub struct Ed25519SigningKey { /* 内部フィールド非公開 */ }
```

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点**
> * **標準ライブラリでの Ed25519 ネイティブ実装：** .NET 11 の標準暗号クラスには `ECDsa`（NIST P-256 等）はあるものの Ed25519 専用型は含まれませんが、`dotrs` では外部クレート非依存の純粋安全な Twisted Edwards 曲線演算により RFC 8032 準拠の Ed25519 を標準提供します。
> * **例外廃止と `CryptoResult<T>` 返却：** 不正な鍵長や PKCS#8 PEM/DER 解析エラー時は例外を送出せず、[`CryptoResult<T>`](./types/CryptoError.md) として返却します。
> * **秘密メモリの自動ゼロ化（`Drop`・[`Zeroizing`](./Zeroizing.md)）と `Debug` 秘匿：** インスタンス破棄時に秘密シード・拡張スカラー・プレフィックスを `zeroize_bytes` で消去し、`to_bytes` / `to_pkcs8_der` / `to_pkcs8_pem` の戻り値も `Zeroizing<T>` で保護します。`Debug` 出力は常に `"Ed25519SigningKey([REDACTED])"` となります。
> * **RFC 8410 準拠 PKCS#8 相互運用：** `Ed25519` OID（`1.3.101.112`、`AlgorithmIdentifier` のパラメータなし）および内側 `OCTET STRING` ラップ形式の PKCS#8 v1/v2 を厳格にパース・生成します。

---

## 定数一覧

| 定数 | 型 | 値 | 説明 |
| :--- | :--- | :--- | :--- |
| `Ed25519SigningKey::SEED_SIZE` | `usize` | `32` | Ed25519 秘密シードのバイト長（32 バイト / 256 ビット） |

---

## 実装トレイト一覧

`Ed25519SigningKey` は以下のトレイトを実装しています。

* `Clone` — 内部の秘密シード・拡張スカラー・プレフィックスおよび検証鍵を複製します。
* `Drop` — インスタンス破棄時に秘密シード・クランプ済みスカラー・ナンスプレフィックスを `zeroize_bytes` で自動ゼロ消去します。
* `core::fmt::Debug` — 秘密データを露出せず、常に `"Ed25519SigningKey([REDACTED])"` を出力します。

---

## メソッド一覧

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `Ed25519SigningKey::create_random` | 独自拡張（鍵生成） | [`CryptoResult<Self>`](./types/CryptoError.md) | OS 乱数から新しい Ed25519 秘密鍵を生成します | [例](../../examples/System.Security.Cryptography/Ed25519SigningKey.md#create_random) |
| `Ed25519SigningKey::from_bytes` | 独自拡張 | `Self` | 32 バイト配列の秘密シードから秘密鍵を構築します | [例](../../examples/System.Security.Cryptography/Ed25519SigningKey.md#from_bytes) |
| `Ed25519SigningKey::from_slice` | 独自拡張 | [`CryptoResult<Self>`](./types/CryptoError.md) | スライス長を検証して秘密シードから秘密鍵を生成します | [例](../../examples/System.Security.Cryptography/Ed25519SigningKey.md#from_slice) |
| `to_bytes` | 独自拡張 | [`Zeroizing<[u8; 32]>`](./Zeroizing.md) | 32 バイトの秘密シードを自動ゼロ化ラッパー付きで返します | [例](../../examples/System.Security.Cryptography/Ed25519SigningKey.md#to_bytes) |
| `verifying_key` | 独自拡張 | [`Ed25519VerifyingKey`](./types/Ed25519VerifyingKey.md) | この秘密鍵に対応する公開鍵（検証鍵）を返します | [例](../../examples/System.Security.Cryptography/Ed25519SigningKey.md#verifying_key) |
| `sign` | `ECDsa.SignData` 相当 | [`Ed25519Signature`](./types/Ed25519Signature.md) | RFC 8032 §5.1.6 に従って決定論的 Ed25519 署名を生成します | [例](../../examples/System.Security.Cryptography/Ed25519SigningKey.md#sign) |
| `Ed25519SigningKey::from_pkcs8_der` | `AsymmetricAlgorithm.ImportPkcs8PrivateKey` 相当 | [`CryptoResult<Self>`](./types/CryptoError.md) | PKCS#8 DER バイト列から Ed25519 秘密鍵を読み込みます | [例](../../examples/System.Security.Cryptography/Ed25519SigningKey.md#from_pkcs8_der) |
| `Ed25519SigningKey::from_pkcs8_pem` | `AsymmetricAlgorithm.ImportFromPem` 相当 | [`CryptoResult<Self>`](./types/CryptoError.md) | PKCS#8 PEM 文字列から Ed25519 秘密鍵を読み込みます | [例](../../examples/System.Security.Cryptography/Ed25519SigningKey.md#from_pkcs8_pem) |
| `to_pkcs8_der` | `AsymmetricAlgorithm.ExportPkcs8PrivateKey` 相当 | [`Zeroizing<Vec<u8>>`](./Zeroizing.md) | RFC 8410 準拠 PKCS#8 DER バイト列へエンコードします | [例](../../examples/System.Security.Cryptography/Ed25519SigningKey.md#to_pkcs8_der) |
| `to_pkcs8_pem` | `AsymmetricAlgorithm.ExportPkcs8PrivateKeyPem` 相当 | [`Zeroizing<String>`](./Zeroizing.md) | PKCS#8 PEM 文字列へエンコードします | [例](../../examples/System.Security.Cryptography/Ed25519SigningKey.md#to_pkcs8_pem) |

---

## メソッド詳細

### create_random

[コード例を見る](../../examples/System.Security.Cryptography/Ed25519SigningKey.md#create_random)

```rust
pub fn create_random() -> CryptoResult<Self>
```

OS の暗号論的乱数生成器（CSPRNG）を用いて 32 バイトの秘密シードを生成し、新しい `Ed25519SigningKey` を構築します。一時シードバッファは生成後に自動ゼロ消去されます。

* **引数：** なし
* **戻り値：** 生成された秘密鍵 `Ok(Ed25519SigningKey)`
* **エラー条件：** OS からの乱数取得に失敗した場合は [`CryptoErrorKind::RandomGenerationFailed`](./types/CryptoError.md) を返します。

### from_bytes

[コード例を見る](../../examples/System.Security.Cryptography/Ed25519SigningKey.md#from_bytes)

```rust
pub fn from_bytes(seed: &[u8; 32]) -> Self
```

32 バイトの秘密シード `seed` を SHA-512 で展開し、RFC 8032 に従って下位 32 バイトのビットクランプ（先頭バイトの下位 3 ビットをクリア、末尾バイトの最上位ビットをクリアし第 6 ビットをセット）と上位 32 バイトのナンスプレフィックス分離、およびベースポイント乗算による公開鍵導出を実行します。

* **引数：**
  * `seed: &[u8; 32]` — 32 バイトの秘密シード
* **戻り値：** 構築された `Ed25519SigningKey`
* **境界挙動：** すべての 32 バイト配列が有効なシードとして受理されるためエラーにはなりません。展開に用いた一時 SHA-512 ダイジェストと射影座標点は初期化完了時にゼロ消去されます。

### from_slice

[コード例を見る](../../examples/System.Security.Cryptography/Ed25519SigningKey.md#from_slice)

```rust
pub fn from_slice(seed: &[u8]) -> CryptoResult<Self>
```

任意長バイトスライス `seed` の長さが `SEED_SIZE`（32 バイト）であることを検証したうえで [`from_bytes`](#from_bytes) により `Ed25519SigningKey` を構築します。

* **引数：**
  * `seed: &[u8]` — 32 バイトの秘密シードスライス
* **戻り値：** `Ok(Ed25519SigningKey)`
* **エラー条件：** `seed.len() != 32` の場合は [`CryptoErrorKind::InvalidPrivateKey`](./types/CryptoError.md) を返します。

### to_bytes

[コード例を見る](../../examples/System.Security.Cryptography/Ed25519SigningKey.md#to_bytes)

```rust
pub fn to_bytes(&self) -> Zeroizing<[u8; 32]>
```

保持している 32 バイトの秘密シードをコピーし、ドロップ時に自動ゼロ消去される [`Zeroizing<[u8; 32]>`](./Zeroizing.md) で包んで返します。

* **引数：** `&self`
* **戻り値：** 32 バイトの秘密シードを格納した `Zeroizing<[u8; 32]>`

### verifying_key

[コード例を見る](../../examples/System.Security.Cryptography/Ed25519SigningKey.md#verifying_key)

```rust
pub fn verifying_key(&self) -> Ed25519VerifyingKey
```

この秘密鍵に対応する 32 バイトの公開鍵（検証鍵 [`Ed25519VerifyingKey`](./types/Ed25519VerifyingKey.md)）を返します。鍵構築時に導出・正規化済みの値を返すため、追加の楕円曲線演算は発生しません。

* **引数：** `&self`
* **戻り値：** 対応する `Ed25519VerifyingKey`

### sign

[コード例を見る](../../examples/System.Security.Cryptography/Ed25519SigningKey.md#sign)

```rust
pub fn sign(&self, message: &[u8]) -> Ed25519Signature
```

RFC 8032 §5.1.6（Pure Ed25519）に従い、メッセージ `message` に対する 64 バイトの決定論的デジタル署名（[`Ed25519Signature`](./types/Ed25519Signature.md)）を生成します。同一の秘密鍵とメッセージからは常に同一の署名が生成され、外部乱数源に依存しません。

* **引数：**
  * `message: &[u8]` — 署名対象の任意長バイト列（空スライス可）
* **戻り値：** 64 バイトの署名表現 `R || S` を保持する `Ed25519Signature`
* **境界挙動：** 署名計算中に生成された一時ハッシュ値（`r_digest`, `k_digest`）およびスカラー（`r_scalar`, `k_scalar`）は計算完了直後にゼロ消去されます。

### from_pkcs8_der

[コード例を見る](../../examples/System.Security.Cryptography/Ed25519SigningKey.md#from_pkcs8_der)

```rust
pub fn from_pkcs8_der(der: &[u8]) -> CryptoResult<Self>
```

ASN.1 DER エンコードされた PKCS#8（`PrivateKeyInfo` v1 または `OneAsymmetricKey` v2）バイト列から Ed25519 秘密鍵を読み込みます。内部では [`PrivateKey::from_pkcs8_der`](./PrivateKey.md#from_pkcs8_der) を呼び出し、アルゴリズムが `Ed25519` であることを検証します。

* **引数：**
  * `der: &[u8]` — PKCS#8 DER バイト列
* **戻り値：** 読み込まれた秘密鍵 `Ok(Ed25519SigningKey)`
* **エラー条件：**
  * DER 構造が不正、不定長・非最短長、または Curve25519 内側 `OCTET STRING` が欠落している場合：[`CryptoErrorKind::InvalidAsn1Der`](./types/CryptoError.md)
  * アルゴリズム OID が未対応（RSA や P-384 等）の場合：[`CryptoErrorKind::UnsupportedAlgorithm`](./types/CryptoError.md)
  * アルゴリズムが Ed25519 以外（P-256 / secp256k1 / X25519）である、秘密鍵長が 32 バイトでない、または PKCS#8 v2 に埋め込まれた公開鍵が一致しない場合：[`CryptoErrorKind::InvalidPrivateKey`](./types/CryptoError.md)

### from_pkcs8_pem

[コード例を見る](../../examples/System.Security.Cryptography/Ed25519SigningKey.md#from_pkcs8_pem)

```rust
pub fn from_pkcs8_pem(pem: &str) -> CryptoResult<Self>
```

`-----BEGIN PRIVATE KEY-----` ラベルを持つ PKCS#8 PEM 文字列をデコードし、[`from_pkcs8_der`](#from_pkcs8_der) により Ed25519 秘密鍵を読み込みます。デコードした一時 DER バイト列は `Zeroizing` で保護され、スコープ終了時にゼロ消去されます。

* **引数：**
  * `pem: &str` — PKCS#8 PEM テキスト（LF / CRLF 改行対応）
* **戻り値：** 読み込まれた秘密鍵 `Ok(Ed25519SigningKey)`
* **エラー条件：**
  * PEM ヘッダ・フッタ・Base64 が不正、またはラベルが `"PRIVATE KEY"` でない場合：[`CryptoErrorKind::InvalidPem`](./types/CryptoError.md)
  * ラベルが `"ENCRYPTED PRIVATE KEY"` または内部 OID が未対応の場合：[`CryptoErrorKind::UnsupportedAlgorithm`](./types/CryptoError.md)
  * DER 構造不正時は [`CryptoErrorKind::InvalidAsn1Der`](./types/CryptoError.md)、鍵アルゴリズム不一致・不正時は [`CryptoErrorKind::InvalidPrivateKey`](./types/CryptoError.md)

### to_pkcs8_der

[コード例を見る](../../examples/System.Security.Cryptography/Ed25519SigningKey.md#to_pkcs8_der)

```rust
pub fn to_pkcs8_der(&self) -> Zeroizing<Vec<u8>>
```

この Ed25519 秘密鍵を RFC 8410 準拠の PKCS#8 v1 DER バイト列（アルゴリズム OID `1.3.101.112`・パラメータなし・内側 `OCTET STRING` 包み 32 バイトシード）へエンコードし、[`Zeroizing<Vec<u8>>`](./Zeroizing.md) として返します。

* **引数：** `&self`
* **戻り値：** PKCS#8 DER バイト列を格納した `Zeroizing<Vec<u8>>`

### to_pkcs8_pem

[コード例を見る](../../examples/System.Security.Cryptography/Ed25519SigningKey.md#to_pkcs8_pem)

```rust
pub fn to_pkcs8_pem(&self) -> Zeroizing<String>
```

[`to_pkcs8_der`](#to_pkcs8_der) の出力を `"PRIVATE KEY"` ラベル付きの 64 文字折り返し PEM 文字列へエンコードし、[`Zeroizing<String>`](./Zeroizing.md) として返します。

* **引数：** `&self`
* **戻り値：** PKCS#8 PEM 文字列を格納した `Zeroizing<String>`
