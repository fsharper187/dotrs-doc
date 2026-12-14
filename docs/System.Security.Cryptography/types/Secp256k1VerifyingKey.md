[仕様トップ](../../index.md) > [System.Security.Cryptography](../index.md) > Secp256k1VerifyingKey ｜ [この型のコード例一覧へ](../../../examples/System.Security.Cryptography/types/Secp256k1VerifyingKey.md)

# Secp256k1VerifyingKey

`secp256k1` 楕円曲線暗号の公開鍵（署名検証・ECDH 相手公開鍵用）を表す構造体です。構築時に必ず曲線方程式 $y^2 \equiv x^3 + 7 \pmod p$・素体範囲（$0 \le x, y < p$）・非無限遠点であることを検証するため、不正曲線攻撃（Invalid-Curve Attack）を構造的に防止します。

* **名前空間：** `dotrs::System::Security::Cryptography::Secp256k1VerifyingKey`（`dotrs::prelude` には含まれないため `dotrs::System::Security::Cryptography` からインポートします）
* **対応する .NET 11 型：** `System.Security.Cryptography.ECDsa`（公開鍵側）/ `System.Security.Cryptography.ECDiffieHellmanPublicKey`（`secp256k1` 曲線指定相当）
* **必要な Cargo Feature：** `crypto`

```rust
#[derive(Clone, Copy, Debug, PartialEq, Eq)]
pub struct Secp256k1VerifyingKey { /* 内部フィールド非公開 */ }
```

> [!NOTE]
> **.NET 11 からの仕様変更・相違点**
> * **BIP-62 Low-S 厳格検証ポリシー：** .NET 11（や P-256 の [`P256VerifyingKey`](./P256VerifyingKey.md)）と異なり、`Secp256k1VerifyingKey` の `verify` / `verify_prehashed` は署名展性（Malleability）対策として **BIP-62 Low-S（$1 \le s \le \lfloor n / 2 \rfloor$）を必須** としています。High-S 署名（$s > \lfloor n / 2 \rfloor$）は [`CryptoErrorKind::SignatureVerificationFailed`](./CryptoError.md) で拒否されます（必要であれば事前に [`Secp256k1Signature::normalize_s`](./Secp256k1Signature.md#normalize_s) で正規化してください）。
> * **DER 署名の検証手順：** `P256VerifyingKey` と異なり `verify_der` 等のショートカットメソッドを持たないため、ASN.1 DER 形式の署名を検証する場合は先に [`Secp256k1Signature::from_der`](./Secp256k1Signature.md#from_der) でパースしてから `verify` または `verify_prehashed` へ渡します。
> * **OS 暗号プロバイダ非依存の値型：** `Clone`, `Copy`, `PartialEq`, `Eq` を実装した純粋なスタック値型であり、実行環境に依存せず常に同一の検証挙動を提供します。

---

## 実装トレイト一覧

* `Clone`, `Copy` — 公開鍵（アフィン座標）をスタック上でコピーします。
* `PartialEq`, `Eq` — 2 つの公開鍵が同一の曲線点を表すかを比較します。
* `core::fmt::Debug` — 内部構造を出力します（公開情報であり秘密データは含みません）。

---

## メソッド一覧

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `Secp256k1VerifyingKey::from_sec1_bytes` | `ECDsa.ImportParameters`（`Q` 点読み込み） | [`CryptoResult<Self>`](./CryptoError.md) | 圧縮 (33B) または非圧縮 (65B) SEC1 公開鍵を読み込みます | [例](../../../examples/System.Security.Cryptography/types/Secp256k1VerifyingKey.md#from_sec1_bytes) |
| `to_compressed_bytes` | 独自拡張（圧縮 SEC1 出力） | `[u8; 33]` | 33 バイトの圧縮 SEC1 形式で公開鍵を返します | [例](../../../examples/System.Security.Cryptography/types/Secp256k1VerifyingKey.md#to_compressed_bytes) |
| `to_uncompressed_bytes` | `ECDsa.ExportParameters(false).Q` | `[u8; 65]` | 65 バイトの非圧縮 SEC1 形式で公開鍵を返します | [例](../../../examples/System.Security.Cryptography/types/Secp256k1VerifyingKey.md#to_uncompressed_bytes) |
| `to_sec1_bytes` | 独自拡張（可変形式 SEC1 出力） | `Vec<u8>` | 圧縮または非圧縮の SEC1 形式バイト列を返します | [例](../../../examples/System.Security.Cryptography/types/Secp256k1VerifyingKey.md#to_sec1_bytes) |
| `verify` | `ECDsa.VerifyData(byte[], byte[], SHA256)` | [`CryptoResult<()>`](./CryptoError.md) | SHA-256 でハッシュ化し BIP-62 Low-S 準拠で検証します | [例](../../../examples/System.Security.Cryptography/types/Secp256k1VerifyingKey.md#verify) |
| `verify_prehashed` | `ECDsa.VerifyHash(byte[], byte[])` | [`CryptoResult<()>`](./CryptoError.md) | 事前計算済み 32 バイトダイジェストに対し BIP-62 準拠で検証します | [例](../../../examples/System.Security.Cryptography/types/Secp256k1VerifyingKey.md#verify_prehashed) |
| `Secp256k1VerifyingKey::from_spki_der` | `ECDsa.ImportSubjectPublicKeyInfo` | [`CryptoResult<Self>`](./CryptoError.md) | SPKI DER バイト列から公開鍵を読み込みます | [例](../../../examples/System.Security.Cryptography/types/Secp256k1VerifyingKey.md#from_spki_der) |
| `Secp256k1VerifyingKey::from_spki_pem` | `ECDsa.ImportFromPem`（SPKI） | [`CryptoResult<Self>`](./CryptoError.md) | SPKI PEM 文字列から公開鍵を読み込みます | [例](../../../examples/System.Security.Cryptography/types/Secp256k1VerifyingKey.md#from_spki_pem) |
| `to_spki_der` | `ECDsa.ExportSubjectPublicKeyInfo` | `Vec<u8>` | SPKI DER バイト列へエンコードします | [例](../../../examples/System.Security.Cryptography/types/Secp256k1VerifyingKey.md#to_spki_der) |
| `to_spki_pem` | `ECDsa.ExportSubjectPublicKeyInfoPem` | `String` | SPKI PEM 文字列へエンコードします | [例](../../../examples/System.Security.Cryptography/types/Secp256k1VerifyingKey.md#to_spki_pem) |

---

## メソッド詳細

### from_sec1_bytes

[コード例を見る](../../../examples/System.Security.Cryptography/types/Secp256k1VerifyingKey.md#from_sec1_bytes)

```rust
pub fn from_sec1_bytes(bytes: &[u8]) -> CryptoResult<Self>
```

SEC1 エンコードされた `secp256k1` 公開鍵を読み込みます。先頭プレフィックス `0x02` / `0x03` の圧縮形式（33 バイト）および `0x04` の非圧縮形式（65 バイト）の双方に対応しています。座標値が素体位数未満（$0 \le x, y < p$）であること、および曲線方程式 $y^2 \equiv x^3 + 7 \pmod p$ を満たすことを厳格に検証します。

* **引数：**
  * `bytes: &[u8]` — SEC1 エンコードされた公開鍵バイト列（33 バイトまたは 65 バイト）
* **戻り値：** 検証済みの `Ok(Secp256k1VerifyingKey)`
* **エラー条件：** 空スライス、無限遠点（`0x00`）、プレフィックス不正、バイト長不一致、素体位数超過、平方非残余（圧縮形式）、または曲線方程式不一致の場合は [`CryptoErrorKind::InvalidPublicKey`](./CryptoError.md) を返します。

### to_compressed_bytes

[コード例を見る](../../../examples/System.Security.Cryptography/types/Secp256k1VerifyingKey.md#to_compressed_bytes)

```rust
pub fn to_compressed_bytes(&self) -> [u8; 33]
```

公開鍵を 33 バイトの SEC1 圧縮形式（`0x02` または `0x03` プレフィックス＋X 座標 32 バイト）として返します。

* **引数：** `&self`
* **戻り値：** 33 バイトの圧縮 SEC1 公開鍵配列 `[u8; 33]`

### to_uncompressed_bytes

[コード例を見る](../../../examples/System.Security.Cryptography/types/Secp256k1VerifyingKey.md#to_uncompressed_bytes)

```rust
pub fn to_uncompressed_bytes(&self) -> [u8; 65]
```

公開鍵を 65 バイトの SEC1 非圧縮形式（`0x04` プレフィックス＋X 座標 32 バイト＋Y 座標 32 バイト）として返します。

* **引数：** `&self`
* **戻り値：** 65 バイトの非圧縮 SEC1 公開鍵配列 `[u8; 65]`

### to_sec1_bytes

[コード例を見る](../../../examples/System.Security.Cryptography/types/Secp256k1VerifyingKey.md#to_sec1_bytes)

```rust
pub fn to_sec1_bytes(&self, compressed: bool) -> Vec<u8>
```

`compressed` の指定に応じて、圧縮 SEC1 形式（33 バイト）または非圧縮 SEC1 形式（65 バイト）を `Vec<u8>` として返します。

* **引数：**
  * `compressed: bool` — `true` なら 33 バイト圧縮形式、`false` なら 65 バイト非圧縮形式を出力します
* **戻り値：** SEC1 エンコードされた公開鍵バイト列 `Vec<u8>`

### verify

[コード例を見る](../../../examples/System.Security.Cryptography/types/Secp256k1VerifyingKey.md#verify)

```rust
pub fn verify(&self, message: &[u8], signature: &Secp256k1Signature) -> CryptoResult<()>
```

メッセージ `message` を [`Sha256::hash`](../Sha256.md#hash) でハッシュ化し、[`verify_prehashed`](#verify_prehashed) によって BIP-62 Low-S 準拠で ECDSA 署名 [`Secp256k1Signature`](./Secp256k1Signature.md) を検証します。

* **引数：**
  * `message: &[u8]` — 検証対象の生メッセージバイト列
  * `signature: &Secp256k1Signature` — 検証する `secp256k1` ECDSA 署名
* **戻り値：** 署名が正当かつ Low-S ポリシーを満たしている場合は `Ok(())`
* **エラー条件：** 署名値の検証失敗、High-S 署名、または署名値域外の場合は [`CryptoErrorKind::SignatureVerificationFailed`](./CryptoError.md) を返します。

### verify_prehashed

[コード例を見る](../../../examples/System.Security.Cryptography/types/Secp256k1VerifyingKey.md#verify_prehashed)

```rust
pub fn verify_prehashed(
    &self,
    digest: &[u8; 32],
    signature: &Secp256k1Signature,
) -> CryptoResult<()>
```

事前計算済みの 32 バイトメッセージダイジェスト `digest` に対し、BIP-62 Low-S ポリシーを強制して ECDSA 署名を検証します。

* **引数：**
  * `digest: &[u8; 32]` — 事前計算された 32 バイトのハッシュダイジェスト
  * `signature: &Secp256k1Signature` — 検証する `secp256k1` ECDSA 署名
* **戻り値：** 署名が正当かつ Low-S である場合は `Ok(())`
* **エラー条件：**
  * `signature` の `r`・`s` 値が $1..n$ の範囲外である場合：[`CryptoErrorKind::SignatureVerificationFailed`](./CryptoError.md)
  * `s > \lfloor n / 2 \rfloor`（High-S）であり BIP-62 Low-S ポリシーを満たさない場合：[`CryptoErrorKind::SignatureVerificationFailed`](./CryptoError.md)
  * 検証計算点が無限遠点となった場合、または比較結果が一致しない場合：[`CryptoErrorKind::SignatureVerificationFailed`](./CryptoError.md)

### from_spki_der

[コード例を見る](../../../examples/System.Security.Cryptography/types/Secp256k1VerifyingKey.md#from_spki_der)

```rust
pub fn from_spki_der(der: &[u8]) -> CryptoResult<Self>
```

SPKI（`SubjectPublicKeyInfo`）ASN.1 DER バイト列を解析し、アルゴリズムが `secp256k1` であることを検証して `Secp256k1VerifyingKey` を読み込みます。

* **引数：**
  * `der: &[u8]` — SPKI DER エンコードされた公開鍵バイト列
* **戻り値：** `Ok(Secp256k1VerifyingKey)`
* **エラー条件：**
  * DER 構造不正時は [`CryptoErrorKind::InvalidAsn1Der`](./CryptoError.md)
  * 他アルゴリズム（P-256・Ed25519・X25519）の鍵または曲線上の不正点である場合は [`CryptoErrorKind::InvalidPublicKey`](./CryptoError.md)
  * 未対応アルゴリズム OID の場合は [`CryptoErrorKind::UnsupportedAlgorithm`](./CryptoError.md)

### from_spki_pem

[コード例を見る](../../../examples/System.Security.Cryptography/types/Secp256k1VerifyingKey.md#from_spki_pem)

```rust
pub fn from_spki_pem(pem: &str) -> CryptoResult<Self>
```

`-----BEGIN PUBLIC KEY-----` ラベルを持つ SPKI PEM 文字列をデコードし、内部の DER バイト列から `Secp256k1VerifyingKey` を読み込みます。

* **引数：**
  * `pem: &str` — SPKI PEM 形式の公開鍵文字列
* **戻り値：** `Ok(Secp256k1VerifyingKey)`
* **エラー条件：** PEM ヘッダ・フッタ・Base64 不正またはラベル不一致時は [`CryptoErrorKind::InvalidPem`](./CryptoError.md)、内部 DER 解析・曲線検証失敗時は `from_spki_der` と同一のエラーを返します。

### to_spki_der

[コード例を見る](../../../examples/System.Security.Cryptography/types/Secp256k1VerifyingKey.md#to_spki_der)

```rust
pub fn to_spki_der(&self) -> Vec<u8>
```

`secp256k1` 公開鍵（非圧縮 65 バイト表現）を SPKI（`SubjectPublicKeyInfo`）DER バイト列へエンコードして返します。

* **引数：** `&self`
* **戻り値：** SPKI DER バイト列 `Vec<u8>`

### to_spki_pem

[コード例を見る](../../../examples/System.Security.Cryptography/types/Secp256k1VerifyingKey.md#to_spki_pem)

```rust
pub fn to_spki_pem(&self) -> String
```

[`to_spki_der`](#to_spki_der) で生成した SPKI DER データを `-----BEGIN PUBLIC KEY-----` ラベル付きの 64 文字折り返し PEM 文字列へエンコードして返します。

* **引数：** `&self`
* **戻り値：** SPKI PEM 文字列 `String`
