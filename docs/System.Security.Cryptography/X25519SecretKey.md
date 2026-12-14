[仕様トップ](../index.md) > [System.Security.Cryptography](./index.md) > X25519SecretKey ｜ [このクラスのコード例一覧へ](../../examples/System.Security.Cryptography/X25519SecretKey.md)

# X25519SecretKey / x25519_diffie_hellman

RFC 7748 準拠の定数時間 X25519（Curve25519 Montgomery Ladder）鍵共有用秘密鍵 `X25519SecretKey` と、鍵共有関数 `x25519_diffie_hellman` です。秘密鍵の生成・公開鍵（[`X25519PublicKey`](./types/X25519PublicKey.md)）の導出・Diffie-Hellman 共有秘密の計算・RFC 8410 準拠 PKCS#8 DER/PEM 形式との相互変換を提供します。

保持している秘密鍵バイト列はドロップ時に自動ゼロ消去され、`Debug` 出力も秘匿されます。また、低位数点との演算により共有秘密がオールゼロになった場合は必ずメモリ消去のうえエラーとして拒否します。

* **名前空間：** `dotrs::System::Security::Cryptography`（`X25519SecretKey` は `dotrs::prelude::X25519SecretKey` でも再公開、`x25519_diffie_hellman` は `dotrs::System::Security::Cryptography` からインポート）
* **対応する .NET 11 型：** なし（`dotrs` 独自拡張。`ECDiffieHellman` の Curve25519 / X25519 鍵共有に相当）
* **必要な Cargo Feature：** `crypto`

```rust
#[derive(Clone)]
pub struct X25519SecretKey { /* 内部フィールド非公開 */ }
```

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点**
> * **X25519 の標準搭載と定数時間 Montgomery Ladder：** .NET 11 の `ECDiffieHellman` は NIST 曲線等を対象としますが、`dotrs` では外部依存ゼロで RFC 7748 §5 準拠の定数時間（秘密依存の分岐・メモリアクセスを排除した `ct_cswap_limbs` による）X25519 演算を標準提供します。
> * **低位数点（オールゼロ共有秘密）の自動拒否（RFC 7748 §6.1）：** 相手の公開鍵が低位数点であり計算結果が 32 バイトすべて `0x00` になった場合、共有秘密を直ちにゼロ消去し [`CryptoErrorKind::InvalidPublicKey`](./types/CryptoError.md) を返します。
> * **共有秘密・秘密鍵の `Zeroizing` 保護と `Debug` 秘匿：** 秘密鍵本体は `Drop` 時にゼロ消去され、`to_bytes` / `diffie_hellman` / `x25519_diffie_hellman` / `to_pkcs8_der` / `to_pkcs8_pem` の戻り値はすべて [`Zeroizing`](./Zeroizing.md) で包まれます。`Debug` 出力は常に `"X25519SecretKey([REDACTED])"` となります。
> * **値渡しの `from_bytes([u8; 32])`：** `X25519SecretKey::from_bytes` はスライス参照ではなく `[u8; 32]` を値渡しで受け取ります。クランプ処理は演算時に内部で行われるため、`to_bytes()` からは元の 32 バイト値がそのまま取得できます。

---

## 定数一覧

| 定数 | 型 | 値 | 説明 |
| :--- | :--- | :--- | :--- |
| `X25519SecretKey::KEY_SIZE` | `usize` | `32` | X25519 秘密鍵のバイト長（32 バイト / 256 ビット） |

---

## 実装トレイト一覧

`X25519SecretKey` は以下のトレイトを実装しています。

* `Clone` — 32 バイトの秘密鍵データを複製します。
* `Drop` — インスタンス破棄時に保持している秘密鍵バイト列を `zeroize_bytes` で自動ゼロ消去します。
* `core::fmt::Debug` — 秘密鍵データを露出せず、常に `"X25519SecretKey([REDACTED])"` を出力します。

---

## メソッド・関数一覧

### `X25519SecretKey` メソッド一覧

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `X25519SecretKey::create_random` | 独自拡張（鍵生成） | [`CryptoResult<Self>`](./types/CryptoError.md) | OS 乱数から新しい X25519 秘密鍵を生成します | [例](../../examples/System.Security.Cryptography/X25519SecretKey.md#create_random) |
| `X25519SecretKey::from_bytes` | 独自拡張 | `Self` | 32 バイト配列から X25519 秘密鍵を生成します | [例](../../examples/System.Security.Cryptography/X25519SecretKey.md#from_bytes) |
| `X25519SecretKey::from_slice` | 独自拡張 | [`CryptoResult<Self>`](./types/CryptoError.md) | スライス長を検証して X25519 秘密鍵を生成します | [例](../../examples/System.Security.Cryptography/X25519SecretKey.md#from_slice) |
| `to_bytes` | 独自拡張 | [`Zeroizing<[u8; 32]>`](./Zeroizing.md) | 32 バイトの秘密鍵データを自動ゼロ化ラッパー付きで返します | [例](../../examples/System.Security.Cryptography/X25519SecretKey.md#to_bytes) |
| `public_key` | 独自拡張 | [`X25519PublicKey`](./types/X25519PublicKey.md) | RFC 7748 §6.1 に従って対応する公開鍵を導出します | [例](../../examples/System.Security.Cryptography/X25519SecretKey.md#public_key) |
| `diffie_hellman` | `ECDiffieHellman.DeriveRawSecretAgreement` 相当 | [`CryptoResult<Zeroizing<[u8; 32]>>`](./Zeroizing.md) | 相手公開鍵との定数時間 Diffie-Hellman 共有秘密を計算します | [例](../../examples/System.Security.Cryptography/X25519SecretKey.md#diffie_hellman) |
| `X25519SecretKey::from_pkcs8_der` | `AsymmetricAlgorithm.ImportPkcs8PrivateKey` 相当 | [`CryptoResult<Self>`](./types/CryptoError.md) | PKCS#8 DER バイト列から X25519 秘密鍵を読み込みます | [例](../../examples/System.Security.Cryptography/X25519SecretKey.md#from_pkcs8_der) |
| `X25519SecretKey::from_pkcs8_pem` | `AsymmetricAlgorithm.ImportFromPem` 相当 | [`CryptoResult<Self>`](./types/CryptoError.md) | PKCS#8 PEM 文字列から X25519 秘密鍵を読み込みます | [例](../../examples/System.Security.Cryptography/X25519SecretKey.md#from_pkcs8_pem) |
| `to_pkcs8_der` | `AsymmetricAlgorithm.ExportPkcs8PrivateKey` 相当 | [`Zeroizing<Vec<u8>>`](./Zeroizing.md) | RFC 8410 準拠 PKCS#8 DER バイト列へエンコードします | [例](../../examples/System.Security.Cryptography/X25519SecretKey.md#to_pkcs8_der) |
| `to_pkcs8_pem` | `AsymmetricAlgorithm.ExportPkcs8PrivateKeyPem` 相当 | [`Zeroizing<String>`](./Zeroizing.md) | PKCS#8 PEM 文字列へエンコードします | [例](../../examples/System.Security.Cryptography/X25519SecretKey.md#to_pkcs8_pem) |

### モジュール公開関数一覧

| 関数 | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `x25519_diffie_hellman` | `ECDiffieHellman.DeriveRawSecretAgreement` 相当 | [`CryptoResult<Zeroizing<[u8; 32]>>`](./Zeroizing.md) | `X25519SecretKey` と `X25519PublicKey` から 32 バイト共有秘密を計算します | [例](../../examples/System.Security.Cryptography/X25519SecretKey.md#x25519_diffie_hellman) |

---

## メソッド・関数詳細

### create_random

[コード例を見る](../../examples/System.Security.Cryptography/X25519SecretKey.md#create_random)

```rust
pub fn create_random() -> CryptoResult<Self>
```

OS の暗号論的乱数生成器（CSPRNG）で 32 バイトの秘密鍵を生成し、新しい `X25519SecretKey` を返します。

* **引数：** なし
* **戻り値：** 生成された秘密鍵 `Ok(X25519SecretKey)`
* **エラー条件：** OS からの乱数取得に失敗した場合は [`CryptoErrorKind::RandomGenerationFailed`](./types/CryptoError.md) を返します。

### from_bytes

[コード例を見る](../../examples/System.Security.Cryptography/X25519SecretKey.md#from_bytes)

```rust
pub fn from_bytes(bytes: [u8; 32]) -> Self
```

32 バイト固定長配列 `bytes` から `X25519SecretKey` を生成します。

* **引数：**
  * `bytes: [u8; 32]` — 32 バイトの X25519 秘密スカラーデータ
* **戻り値：** 生成された `X25519SecretKey`
* **境界挙動：** RFC 7748 に従うスカラークランプ（先頭バイト `& 248`・末尾バイト `& 127 | 64`）は公開鍵導出や鍵共有計算の一時コピー上でのみ適用されるため、元配列の内容がそのまま保持されます。

### from_slice

[コード例を見る](../../examples/System.Security.Cryptography/X25519SecretKey.md#from_slice)

```rust
pub fn from_slice(bytes: &[u8]) -> CryptoResult<Self>
```

任意長バイトスライス `bytes` の長さが `KEY_SIZE`（32 バイト）であるかを検証し、`X25519SecretKey` を生成します。

* **引数：**
  * `bytes: &[u8]` — 32 バイトの秘密鍵スライス
* **戻り値：** `Ok(X25519SecretKey)`
* **エラー条件：** `bytes.len() != 32` の場合は [`CryptoErrorKind::InvalidPrivateKey`](./types/CryptoError.md) を返します。

### to_bytes

[コード例を見る](../../examples/System.Security.Cryptography/X25519SecretKey.md#to_bytes)

```rust
pub fn to_bytes(&self) -> Zeroizing<[u8; 32]>
```

保持している 32 バイトの秘密鍵データをコピーし、[`Zeroizing<[u8; 32]>`](./Zeroizing.md) で保護して返します。

* **引数：** `&self`
* **戻り値：** 32 バイトの秘密鍵を格納した `Zeroizing<[u8; 32]>`

### public_key

[コード例を見る](../../examples/System.Security.Cryptography/X25519SecretKey.md#public_key)

```rust
pub fn public_key(&self) -> X25519PublicKey
```

RFC 7748 §6.1 に従ってベースポイント $u = 9$ との定数時間スカラー倍算を実行し、対応する 32 バイトの公開鍵 [`X25519PublicKey`](./types/X25519PublicKey.md) を導出します。演算中に使用した一時スカラーおよび体要素はすべてゼロ消去されます。

* **引数：** `&self`
* **戻り値：** 導出された `X25519PublicKey`

### diffie_hellman

[コード例を見る](../../examples/System.Security.Cryptography/X25519SecretKey.md#diffie_hellman)

```rust
pub fn diffie_hellman(&self, peer_public: &X25519PublicKey) -> CryptoResult<Zeroizing<[u8; 32]>>
```

自身の秘密鍵と相手方の公開鍵 `peer_public` との定数時間 X25519 Montgomery Ladder 演算を実行し、32 バイトの生共有秘密を [`Zeroizing<[u8; 32]>`](./Zeroizing.md) に格納して返します。実際の鍵導出時は、出力された共有秘密をそのまま暗号鍵とせず [`HkdfSha256`](./Hkdf.md) 等に通してセッション鍵を導出してください。

* **引数：**
  * `peer_public: &X25519PublicKey` — 相手方の 32 バイト X25519 公開鍵
* **戻り値：** 32 バイトの共有秘密 `Ok(Zeroizing<[u8; 32]>)`
* **境界挙動：** RFC 7748 §5 に従い、相手公開鍵 `u` 座標の最上位ビット（第 255 ビット）は演算時にマスクされます。
* **エラー条件：** `peer_public` が低位数点（`0`、`1`、位数 8 点、$p$ 等）であり共有秘密が全バイト `0x00` となった場合、定数時間比較（[`fixed_time_eq`](./Zeroizing.md#fixed_time_eq)）で検出して中間結果をゼロ消去したうえで [`CryptoErrorKind::InvalidPublicKey`](./types/CryptoError.md) を返します。

### from_pkcs8_der

[コード例を見る](../../examples/System.Security.Cryptography/X25519SecretKey.md#from_pkcs8_der)

```rust
pub fn from_pkcs8_der(der: &[u8]) -> CryptoResult<Self>
```

ASN.1 DER エンコードされた PKCS#8（`PrivateKeyInfo` v1 / `OneAsymmetricKey` v2）バイト列から X25519 秘密鍵を読み込みます。内部で [`PrivateKey::from_pkcs8_der`](./PrivateKey.md#from_pkcs8_der) を呼び出し、アルゴリズムが `X25519`（`1.3.101.110`）であることを確認します。

* **引数：**
  * `der: &[u8]` — PKCS#8 DER バイト列
* **戻り値：** `Ok(X25519SecretKey)`
* **エラー条件：**
  * DER 構造不正または内側 `OCTET STRING` 欠落時：[`CryptoErrorKind::InvalidAsn1Der`](./types/CryptoError.md)
  * 未対応のアルゴリズム OID 指定時：[`CryptoErrorKind::UnsupportedAlgorithm`](./types/CryptoError.md)
  * アルゴリズムが X25519 以外、鍵長が 32 バイト以外、または PKCS#8 v2 の埋め込み公開鍵不一致時：[`CryptoErrorKind::InvalidPrivateKey`](./types/CryptoError.md)

### from_pkcs8_pem

[コード例を見る](../../examples/System.Security.Cryptography/X25519SecretKey.md#from_pkcs8_pem)

```rust
pub fn from_pkcs8_pem(pem: &str) -> CryptoResult<Self>
```

`-----BEGIN PRIVATE KEY-----` ラベルを持つ PKCS#8 PEM 文字列をデコードし、[`from_pkcs8_der`](#from_pkcs8_der) により X25519 秘密鍵を読み込みます。

* **引数：**
  * `pem: &str` — PKCS#8 PEM テキスト
* **戻り値：** `Ok(X25519SecretKey)`
* **エラー条件：**
  * PEM 構文不正またはラベルが `"PRIVATE KEY"` でない場合：[`CryptoErrorKind::InvalidPem`](./types/CryptoError.md)
  * `"ENCRYPTED PRIVATE KEY"` または未対応 OID の場合：[`CryptoErrorKind::UnsupportedAlgorithm`](./types/CryptoError.md)
  * その他 DER 構造不正・鍵不正については [`from_pkcs8_der`](#from_pkcs8_der) と同一のエラー種別を返します

### to_pkcs8_der

[コード例を見る](../../examples/System.Security.Cryptography/X25519SecretKey.md#to_pkcs8_der)

```rust
pub fn to_pkcs8_der(&self) -> Zeroizing<Vec<u8>>
```

この X25519 秘密鍵を RFC 8410 準拠の PKCS#8 v1 DER バイト列（アルゴリズム OID `1.3.101.110`・パラメータなし・内側 `OCTET STRING` 包み 32 バイト鍵）へエンコードし、[`Zeroizing<Vec<u8>>`](./Zeroizing.md) として返します。

* **引数：** `&self`
* **戻り値：** PKCS#8 DER バイト列を格納した `Zeroizing<Vec<u8>>`

### to_pkcs8_pem

[コード例を見る](../../examples/System.Security.Cryptography/X25519SecretKey.md#to_pkcs8_pem)

```rust
pub fn to_pkcs8_pem(&self) -> Zeroizing<String>
```

[`to_pkcs8_der`](#to_pkcs8_der) の出力を `"PRIVATE KEY"` ラベル付きの 64 文字折り返し PEM 文字列へエンコードし、[`Zeroizing<String>`](./Zeroizing.md) として返します。

* **引数：** `&self`
* **戻り値：** PKCS#8 PEM 文字列を格納した `Zeroizing<String>`

### x25519_diffie_hellman

[コード例を見る](../../examples/System.Security.Cryptography/X25519SecretKey.md#x25519_diffie_hellman)

```rust
pub fn x25519_diffie_hellman(
    secret: &X25519SecretKey,
    peer_public: &X25519PublicKey,
) -> CryptoResult<Zeroizing<[u8; 32]>>
```

自由関数として呼び出せる X25519 鍵共有関数です。内部では `secret.diffie_hellman(peer_public)` をそのまま実行します。

* **引数：**
  * `secret: &X25519SecretKey` — 自身の X25519 秘密鍵
  * `peer_public: &X25519PublicKey` — 相手方の X25519 公開鍵
* **戻り値：** 32 バイトの共有秘密 `Ok(Zeroizing<[u8; 32]>)`
* **エラー条件：** 共有秘密がオールゼロとなった場合は [`CryptoErrorKind::InvalidPublicKey`](./types/CryptoError.md) を返します。
