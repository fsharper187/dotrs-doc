[仕様トップ](../../index.md) > [System.Security.Cryptography](../index.md) > RsaParameters ｜ [この型のコード例一覧へ](../../../examples/System.Security.Cryptography/types/RsaParameters.md)

# RsaParameters

`.NET 11` `RSAParameters` に対応する [`Rsa`](../Rsa.md) 鍵パラメータ構造体です（ビッグエンディアンバイト列）。秘密鍵 6 成分（`d`, `p`, `q`, `dp`, `dq`, `inverse_q`）は `Drop` 時に自動ゼロ消去され、`Debug` 出力には公開・秘密バイト列を含めません。

* **名前空間：** `dotrs::System::Security::Cryptography`（`dotrs::prelude` 非収録のため明示 `use` が必要）
* **対応する .NET 11 型：** `System.Security.Cryptography.RSAParameters`
* **必要な Cargo Feature：** `rsa`（`crypto` 自動有効）
* **導出・実装トレイト：** `Clone`, `PartialEq`, `Eq`, [`Zeroize`](./Zeroize.md), `Drop`, `core::fmt::Debug`

## 構造体フィールド一覧

| フィールド | 型 | 説明 |
| :--- | :--- | :--- |
| `modulus` | `Vec<u8>` | 公開モジュラス `n`（ビッグエンディアン・先頭 `0x00` 不可） |
| `exponent` | `Vec<u8>` | 公開指数 `e`（ビッグエンディアン・先頭 `0x00` 不可） |
| `d` | `Option<Vec<u8>>` | 秘密指数 `d`（`Drop` ゼロ化対象） |
| `p` | `Option<Vec<u8>>` | CRT 第 1 素因数 `p`（`Drop` ゼロ化対象） |
| `q` | `Option<Vec<u8>>` | CRT 第 2 素因数 `q`（`Drop` ゼロ化対象） |
| `dp` | `Option<Vec<u8>>` | CRT 指数 `d mod (p - 1)`（`Drop` ゼロ化対象） |
| `dq` | `Option<Vec<u8>>` | CRT 指数 `d mod (q - 1)`（`Drop` ゼロ化対象） |
| `inverse_q` | `Option<Vec<u8>>` | CRT 逆数 `q^-1 mod p`（`Drop` ゼロ化対象） |

## メソッド一覧

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `from_public` | なし（独自拡張） | `Self` | 公開成分のみを持つ `RsaParameters` を生成します | [例](../../../examples/System.Security.Cryptography/types/RsaParameters.md#from_public) |
| `has_private_key` | 独自拡張 | `bool` | いずれかの秘密鍵成分を保持しているかを返します（`const fn`） | [例](../../../examples/System.Security.Cryptography/types/RsaParameters.md#has_private_key) |

## メソッド詳細

### from_public
[コード例を見る](../../../examples/System.Security.Cryptography/types/RsaParameters.md#from_public)

```rust
pub fn from_public(modulus: Vec<u8>, exponent: Vec<u8>) -> Self
```

秘密鍵成分をすべて `None` にした公開鍵パラメータを生成します。

### has_private_key
[コード例を見る](../../../examples/System.Security.Cryptography/types/RsaParameters.md#has_private_key)

```rust
pub const fn has_private_key(&self) -> bool
```

`d` / `p` / `q` / `dp` / `dq` / `inverse_q` のうちいずれかが `Some` の場合に `true` を返します。
