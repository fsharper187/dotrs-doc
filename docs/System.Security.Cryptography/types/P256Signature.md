[仕様トップ](../../index.md) > [System.Security.Cryptography](../index.md) > P256Signature ｜ [この型のコード例一覧へ](../../../examples/System.Security.Cryptography/types/P256Signature.md)

# P256Signature

NIST P-256 ECDSA 署名 `(r, s)` を保持する構造体です。各成分 $r, s$ はそれぞれ 32 バイトのビッグエンディアン整数（$1 \le r < n$ かつ $1 \le s < n$）として検証・保持され、固定長 64 バイト表現（`r || s`、IEEE P1363 / JWT `ES256` 互換）と厳格な ASN.1 DER 表現（`Ecdsa-Sig-Value`、X.509 / TLS 互換）の相互変換、および Low-S 判定・正規化をサポートします。

* **名前空間：** `dotrs::System::Security::Cryptography::P256Signature`（`dotrs::prelude` には含まれないため `dotrs::System::Security::Cryptography` からインポートします）
* **対応する .NET 11 型：** なし（.NET 11 の `ECDsa` は署名バイト配列と `DSASignatureFormat` で表現）
* **必要な Cargo Feature：** `crypto`

```rust
#[derive(Clone, Copy, Debug, PartialEq, Eq)]
pub struct P256Signature { /* 内部フィールド非公開 */ }
```

> [!NOTE]
> **.NET 11 からの仕様変更・相違点**
> * **型安全な署名オブジェクト：** .NET 11 では署名を単なる `byte[]` として受け渡しますが、`dotrs` では構築時に $1 \le r, s < n$ の値域と DER 構文を検証する専用の値型 `P256Signature` として表現します。
> * **固定長 64B と厳格 ASN.1 DER の相互変換：** `to_bytes` / `from_bytes` / `from_slice`（IEEE P1363 形式 `r || s`）と `to_der` / `from_der`（ITU-T X.690 厳格 DER 形式）の双方を備えており、規格間の変換が容易です。
> * **厳格な DER デコード規則：** `from_der` は余剰バイト・不定長表現・非最短長エンコード・負の整数（最上位ビット `1` で `0x00` パディングなし）・冗長な先頭ゼロ・32 バイト超過をすべて [`CryptoErrorKind::InvalidSignature`](./CryptoError.md) として拒否します。
> * **Low-S 判定と正規化（`is_low_s` / `normalize_s`）：** 署名展性（Malleability）対策として $1 \le s \le \lfloor n / 2 \rfloor$ を検査・正規化するメソッドを備えています。なお [`P256SigningKey`](../P256SigningKey.md) が生成する署名は最初から常に Low-S です。

---

## 実装トレイト一覧

* `Clone`, `Copy` — 64 バイトの署名値をコピーします。
* `PartialEq`, `Eq` — 2 つの署名の `r` および `s` 成分が一致するかを比較します。
* `core::fmt::Debug` — 署名のデバッグ表現を出力します。

---

## メソッド一覧

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `P256Signature::from_bytes` | `DSASignatureFormat.IeeeP1363FixedFieldConcatenation` 相当 | [`CryptoResult<Self>`](./CryptoError.md) | 64 バイト配列（`r \|\| s`）から署名を生成します | [例](../../../examples/System.Security.Cryptography/types/P256Signature.md#from_bytes) |
| `P256Signature::from_slice` | 同上（任意長スライス版） | [`CryptoResult<Self>`](./CryptoError.md) | バイトスライスから長さと値域を検証して生成します | [例](../../../examples/System.Security.Cryptography/types/P256Signature.md#from_slice) |
| `to_bytes` | 固定長 64B 署名出力 | `[u8; 64]` | 64 バイトの固定長表現（`r \|\| s`）を返します | [例](../../../examples/System.Security.Cryptography/types/P256Signature.md#to_bytes) |
| `P256Signature::from_der` | `DSASignatureFormat.Rfc3279DerSequence` 相当 | [`CryptoResult<Self>`](./CryptoError.md) | ITU-T X.690 厳格 ASN.1 DER 形式から署名を読み込みます | [例](../../../examples/System.Security.Cryptography/types/P256Signature.md#from_der) |
| `to_der` | ASN.1 DER 署名出力 | `Vec<u8>` | 厳格 ASN.1 DER 形式へエンコードしたバイト列を返します | [例](../../../examples/System.Security.Cryptography/types/P256Signature.md#to_der) |
| `r_bytes` | 独自拡張 | `[u8; 32]` | `r` 成分の 32 バイトビッグエンディアン配列を返します | [例](../../../examples/System.Security.Cryptography/types/P256Signature.md#r_bytes) |
| `s_bytes` | 独自拡張 | `[u8; 32]` | `s` 成分の 32 バイトビッグエンディアン配列を返します | [例](../../../examples/System.Security.Cryptography/types/P256Signature.md#s_bytes) |
| `is_low_s` | 独自拡張 | `bool` | `s` 成分が Low-S（$1 \le s \le \lfloor n / 2 \rfloor$）かを返します | [例](../../../examples/System.Security.Cryptography/types/P256Signature.md#is_low_s) |
| `normalize_s` | 独自拡張 | `Self` | `s` 成分を Low-S（必要なら `n - s`）へ正規化して返します | [例](../../../examples/System.Security.Cryptography/types/P256Signature.md#normalize_s) |

---

## メソッド詳細

### from_bytes

[コード例を見る](../../../examples/System.Security.Cryptography/types/P256Signature.md#from_bytes)

```rust
pub fn from_bytes(bytes: &[u8; 64]) -> CryptoResult<Self>
```

64 バイトの固定長表現（前半 32 バイトが `r`、後半 32 バイトが `s`、各ビッグエンディアン）から `P256Signature` を構築します。双方の成分が $1 \le r, s < n$ を満たしているかを検証します。

* **引数：**
  * `bytes: &[u8; 64]` — `r || s` 形式の 64 バイト配列
* **戻り値：** `Ok(P256Signature)`
* **エラー条件：** `r` または `s` が `0` または群位数 `n` 以上の場合は [`CryptoErrorKind::InvalidSignature`](./CryptoError.md) を返します。

### from_slice

[コード例を見る](../../../examples/System.Security.Cryptography/types/P256Signature.md#from_slice)

```rust
pub fn from_slice(bytes: &[u8]) -> CryptoResult<Self>
```

任意長バイトスライスの長さが正確に 64 バイトであることを確認したうえで [`from_bytes`](#from_bytes) と同様に値域を検証して `P256Signature` を生成します。

* **引数：**
  * `bytes: &[u8]` — 64 バイトの署名バイトスライス
* **戻り値：** `Ok(P256Signature)`
* **エラー条件：** `bytes.len() != 64` の場合、または `r`・`s` が有効範囲 $1..n$ 外の場合は [`CryptoErrorKind::InvalidSignature`](./CryptoError.md) を返します。

### to_bytes

[コード例を見る](../../../examples/System.Security.Cryptography/types/P256Signature.md#to_bytes)

```rust
pub fn to_bytes(&self) -> [u8; 64]
```

署名を 64 バイトの固定長表現（`r || s`、各 32 バイトビッグエンディアン）として返します。

* **引数：** `&self`
* **戻り値：** 64 バイト配列 `[u8; 64]`

### from_der

[コード例を見る](../../../examples/System.Security.Cryptography/types/P256Signature.md#from_der)

```rust
pub fn from_der(der: &[u8]) -> CryptoResult<Self>
```

ITU-T X.690 / BIP-66 の厳格な ASN.1 DER 規則に従って `SEQUENCE { r INTEGER, s INTEGER }` 形式の署名をデコードし、$1 \le r, s < n$ を検証したうえで `P256Signature` を構築します。

* **引数：**
  * `der: &[u8]` — ASN.1 DER エンコードされた ECDSA 署名バイト列
* **戻り値：** `Ok(P256Signature)`
* **エラー条件：** 空入力、タグ不正、`SEQUENCE` 長と実データ長の不一致（途切れ・余剰バイト）、非最短長または不定長エンコード、負数表現、冗長な先頭ゼロバイト、32 バイト超過、または $r, s$ が $1..n$ の範囲外の場合はすべて [`CryptoErrorKind::InvalidSignature`](./CryptoError.md) を返します。

### to_der

[コード例を見る](../../../examples/System.Security.Cryptography/types/P256Signature.md#to_der)

```rust
pub fn to_der(&self) -> Vec<u8>
```

保持している `(r, s)` 成分を厳格な ASN.1 DER `Ecdsa-Sig-Value` 形式（最短長・正整数表現、先頭ビットが `1` の場合のみ `0x00` パディング付与）へエンコードして返します。

* **引数：** `&self`
* **戻り値：** ASN.1 DER エンコードされたバイト列 `Vec<u8>`（典型長 70〜72 バイト）

### r_bytes

[コード例を見る](../../../examples/System.Security.Cryptography/types/P256Signature.md#r_bytes)

```rust
pub fn r_bytes(&self) -> [u8; 32]
```

署名の `r` 成分を 32 バイトのビッグエンディアン配列として返します。

* **引数：** `&self`
* **戻り値：** `r` 成分の 32 バイト配列 `[u8; 32]`

### s_bytes

[コード例を見る](../../../examples/System.Security.Cryptography/types/P256Signature.md#s_bytes)

```rust
pub fn s_bytes(&self) -> [u8; 32]
```

署名の `s` 成分を 32 バイトのビッグエンディアン配列として返します。

* **引数：** `&self`
* **戻り値：** `s` 成分の 32 バイト配列 `[u8; 32]`

### is_low_s

[コード例を見る](../../../examples/System.Security.Cryptography/types/P256Signature.md#is_low_s)

```rust
pub fn is_low_s(&self) -> bool
```

署名の `s` 成分が Low-S（$1 \le s \le \lfloor n / 2 \rfloor$）を満たしているかを定数時間で判定します。

* **引数：** `&self`
* **戻り値：** Low-S の場合は `true`、High-S（$s > \lfloor n / 2 \rfloor$）の場合は `false`

### normalize_s

[コード例を見る](../../../examples/System.Security.Cryptography/types/P256Signature.md#normalize_s)

```rust
pub fn normalize_s(&self) -> Self
```

`s` 成分が High-S（$s > \lfloor n / 2 \rfloor$）である場合に `n - s` へ変換し、Low-S に正規化した新しい `P256Signature` を返します。すでに Low-S である場合は同じ `(r, s)` 値を持つ署名をそのまま返します。

* **引数：** `&self`
* **戻り値：** Low-S 正規化済みの `P256Signature`
