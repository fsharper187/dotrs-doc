[仕様トップ](../../index.md) > [System.Security.Cryptography](../index.md) > CryptoError ｜ [この型のコード例一覧へ](../../../examples/System.Security.Cryptography/types/CryptoError.md)

# CryptoError (`CryptoError`, `CryptoErrorKind`, `CryptoResult<T>`)

`dotrs::System::Security::Cryptography` 全体で共通して使用される暗号処理エラー型群です。[`CryptoError`](#cryptoerror) がエラー種別と固定の静的メッセージを保持し、[`CryptoErrorKind`](#cryptoerrorkind) が原因分類、[`CryptoResult<T>`](#cryptoresultt) が `Result<T, CryptoError>` の型エイリアスを表します。

秘密鍵・平文断片・復号途中データ等の機密情報がエラー文字列を通じてログや画面へ漏洩するのを防ぐため、`CryptoError` は動的に生成された文字列（`String`）を持たず、静的ライフタイム文字列（`&'static str`）のみを保持する設計になっています。

* **名前空間：** `dotrs::System::Security::Cryptography`（`CryptoError`・`CryptoResult` は `dotrs::prelude` でも再公開、`CryptoErrorKind` は名前空間から直接参照）
* **対応する .NET 11 型：** `System.Security.Cryptography.CryptographicException`
* **必要な Cargo Feature：** `crypto`

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点**
> * **例外送出を廃止し `CryptoResult<T>` で返却：** `dotrs` は `panic = "abort"` 環境で動作するため、`CryptographicException` や `AuthenticationTagMismatchException` 等の例外を送出せず、すべての失敗を `CryptoResult<T>`（`Result<T, CryptoError>`）として返します。
> * **静的文字列のみ保持による情報漏洩防止とゼロヒープ確保：** メッセージは常に `&'static str` であり、ヒープ割り当てを行いません。また `new`・`kind`・`message` の全メソッドが `const fn` です。
> * **14 種の明示的なエラー種別（`CryptoErrorKind`）：** 認証タグ検証失敗・署名検証失敗・鍵長/ナンス長不正・PEM/ASN.1 DER 解析エラー・乱数生成失敗等を `CryptoErrorKind` の列挙値として網羅しており、原因に応じた安全な分岐が可能です。

---

## 型定義一覧

### `CryptoError`

```rust
#[derive(Clone, Debug, PartialEq, Eq)]
pub struct CryptoError { /* 内部フィールド非公開 */ }
```

暗号処理における失敗情報を表す構造体です。秘密鍵や平文断片がエラー文字列経由で漏洩するのを防ぐため、エラー種別（`CryptoErrorKind`）と固定の静的メッセージ（`&'static str`）のみを保持します。

* **導出トレイト：** `Clone`, `Debug`, `PartialEq`, `Eq`
* **トレイト実装：**
  * `impl core::fmt::Display for CryptoError` — `"暗号処理エラー: {}"` の形式で `message` を出力します
  * `impl core::error::Error for CryptoError`

### `CryptoErrorKind`

```rust
#[derive(Clone, Copy, Debug, PartialEq, Eq)]
pub enum CryptoErrorKind {
    AuthenticationFailed,
    SignatureVerificationFailed,
    InvalidKeyLength,
    InvalidNonceLength,
    InvalidTagLength,
    InvalidOutputLength,
    InvalidParameter,
    InvalidPrivateKey,
    InvalidPublicKey,
    InvalidSignature,
    InvalidPem,
    InvalidAsn1Der,
    UnsupportedAlgorithm,
    RandomGenerationFailed,
}
```

暗号処理で発生し得るエラーの原因種別を表す列挙型です。

* **導出トレイト：** `Clone`, `Copy`, `Debug`, `PartialEq`, `Eq`

#### バリアント一覧

| バリアント | ペイロード | 意味 / 発生条件 |
| :--- | :--- | :--- |
| `AuthenticationFailed` | なし | AEAD / HMAC / HMAC-SHA3 / BLAKE2b の認証タグ検証に失敗した（改ざん検出または鍵・AAD 不一致）、または [`Rsa::decrypt`](../Rsa.md#decrypt) における復号・定数時間パディング検証失敗（単一汎用エラー） |
| `SignatureVerificationFailed` | なし | デジタル署名の検証に失敗した |
| `InvalidKeyLength` | なし | 鍵・シード・RSA モジュラスのバイト長がアルゴリズム要件を満たしていない（[`AesCbc`](../AesCbc.md) 16/24/32B、[`Blake2b`](../Blake2b.md) `<= 64`B、[`Rsa`](../Rsa.md) 2048..=4096-bit、[`MLKem`](../MLKem.md) / [`MLDsa`](../MLDsa.md) / [`SlhDsa`](../SlhDsa.md) 規定長不一致等） |
| `InvalidNonceLength` | なし | ナンス（ノンス）または [`AesCbc`](../AesCbc.md) の IV（16 バイト）のバイト長が不正である |
| `InvalidTagLength` | なし | 認証タグのバイト長が不正である |
| `InvalidOutputLength` | なし | 出力バッファ長・要求出力長が不正である（[`Blake2b`](../Blake2b.md) `1..=64`B 範囲外、[`Argon2id`](../Argon2id.md) / [`Argon2Quota`](../types/Argon2Quota.md) の出力長不正・上限超過、[`AesCbc`](../AesCbc.md) サイズ上限超過等） |
| `InvalidParameter` | なし | アルゴリズムへ渡されたパラメータが不正である（[`Shake128`](../Shake128.md) / [`Shake256`](../Shake256.md) の `squeeze` 開始後 `try_update`、[`Argon2id`](../Argon2id.md) / [`Argon2Quota`](../types/Argon2Quota.md) / PHC 構文違反、[`AesCbc`](../AesCbc.md) PKCS#7 定数時間パディング検証失敗・非倍数長、[`Rsa`](../Rsa.md) ハッシュ長/平文長/PSS ソルト長不正、PQC コンテキスト長超過・`mu`/暗号文/`addrnd` 長不一致等） |
| `InvalidPrivateKey` | なし | 秘密鍵の形式・値域・整合性（CRT 整合性・ペアワイズ検証・[`MLKem`](../MLKem.md) §7.3 `Sha3_256(ek)`・[`MLDsa`](../MLDsa.md) `s1`/`s2`/`t0'`/`tr`・[`SlhDsa`](../SlhDsa.md) `PK.root`・PKCS#8 `both`/v2 公開鍵不一致）が不正である |
| `InvalidPublicKey` | なし | 公開鍵の形式・曲線上の妥当性・モジュラス検査（[`Rsa`](../Rsa.md) 偶数 `n` / 不正 `e`、[`MLKem`](../MLKem.md) §7.2 12-bit 係数 `>= 3329` 等）が不正である |
| `InvalidSignature` | なし | 署名データの形式・エンコードまたは値域が不正である |
| `InvalidPem` | なし | PEM 形式のヘッダ・フッタ・ラベル不一致・Base64 構造のエンコードまたはデコードが不正である |
| `InvalidAsn1Der` | なし | ASN.1 DER 形式のデータ構造・確定長・タグ長・最小整数規則・PQC `AlgorithmIdentifier.parameters` ABSENT 規則が不正である |
| `UnsupportedAlgorithm` | なし | 未対応またはサポート外の暗号アルゴリズム・OID・鍵種別・Argon2 バージョン/識別子（`argon2id` / `v=19` 以外）・[`PqcPreHashAlgorithm`](../types/PqcPreHashAlgorithm.md) 未対応 OID が指定された |
| `RandomGenerationFailed` | なし | OS の暗号論的乱数生成（CSPRNG）の呼び出しに失敗した |

### `CryptoResult<T>`

```rust
pub type CryptoResult<T> = Result<T, CryptoError>;
```

`dotrs::System::Security::Cryptography` 全体で返り値として使用される `Result<T, CryptoError>` の型エイリアスです。

---

## メソッド一覧

`CryptoError` が提供する公開メソッド一覧です（`CryptoErrorKind` および `CryptoResult<T>` に固有メソッドはありません）。

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `new` | `new CryptographicException(string)` | `Self` | 指定された種別と静的メッセージから `CryptoError` を生成します（`const fn`） | [例](../../../examples/System.Security.Cryptography/types/CryptoError.md#cryptoerror_new) |
| `kind` | 派生例外型判定に相当 | `CryptoErrorKind` | エラーの種別を返します（`const fn`） | [例](../../../examples/System.Security.Cryptography/types/CryptoError.md#cryptoerror_kind) |
| `message` | `Exception.Message` | `&'static str` | エラーの詳細メッセージ（静的文字列）を返します（`const fn`） | [例](../../../examples/System.Security.Cryptography/types/CryptoError.md#cryptoerror_message) |

---

## メソッド詳細

### cryptoerror_new
[コード例を見る](../../../examples/System.Security.Cryptography/types/CryptoError.md#cryptoerror_new)

```rust
pub const fn new(kind: CryptoErrorKind, message: &'static str) -> Self
```

指定されたエラー種別 `kind` と静的エラーメッセージ `message` から `CryptoError` を生成します。`const` コンテキストでも評価できます。

* **引数：**
  * `kind: CryptoErrorKind` — エラーの種別
  * `message: &'static str` — 静的ライフタイムを持つ固定エラーメッセージ（機密値を含めないこと）
* **戻り値：** 指定された種別とメッセージを保持する `CryptoError`

### cryptoerror_kind
[コード例を見る](../../../examples/System.Security.Cryptography/types/CryptoError.md#cryptoerror_kind)

```rust
pub const fn kind(&self) -> CryptoErrorKind
```

このエラーが示す原因種別（`CryptoErrorKind`）を返します。`match` 式で認証失敗・鍵長不正・乱数生成失敗などを安全に分岐処理する際に使用します。

* **引数：** なし
* **戻り値：** このエラーの `CryptoErrorKind`

### cryptoerror_message
[コード例を見る](../../../examples/System.Security.Cryptography/types/CryptoError.md#cryptoerror_message)

```rust
pub const fn message(&self) -> &'static str
```

このエラーに格納されている固定の詳細メッセージ（静的文字列スライス `&'static str`）を返します。なお、`Display` 実装では先頭に `"暗号処理エラー: "` を付加して出力します。

* **引数：** なし
* **戻り値：** エラーの詳細メッセージ（`&'static str`）
