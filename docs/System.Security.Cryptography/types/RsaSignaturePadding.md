[仕様トップ](../../index.md) > [System.Security.Cryptography](../index.md) > RsaSignaturePadding ｜ [この型のコード例一覧へ](../../../examples/System.Security.Cryptography/types/RsaSignaturePadding.md)

# RsaSignaturePadding

[`Rsa::sign_data`](../Rsa.md#sign_data) / [`Rsa::verify_data`](../Rsa.md#verify_data) 等の署名・検証メソッドで使用するパディング方式列挙型です。

* **名前空間：** `dotrs::System::Security::Cryptography`（`dotrs::prelude` 非収録のため明示 `use` が必要）
* **対応する .NET 11 型：** `System.Security.Cryptography.RSASignaturePadding`
* **必要な Cargo Feature：** `rsa`（`crypto` 自動有効）
* **導出・実装トレイト：** `Clone`, `Copy`, `Debug`, `PartialEq`, `Eq`, `Hash`

## バリアント一覧

| バリアント | ペイロード | 説明 |
| :--- | :--- | :--- |
| `Pkcs1` | なし | RSASSA-PKCS1-v1_5 |
| `Pss` | なし | RSASSA-PSS（既定ソルト長＝ハッシュ出力長） |
| `PssWithSaltLen` | `usize` | RSASSA-PSS（明示ソルト長指定） |

## メソッド一覧

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `pkcs1` | `RSASignaturePadding.Pkcs1` | `Self` | RSASSA-PKCS1-v1_5 を返します（`const fn`） | [例](../../../examples/System.Security.Cryptography/types/RsaSignaturePadding.md#pkcs1) |
| `pss` | `RSASignaturePadding.Pss` | `Self` | 既定ソルト長の RSASSA-PSS を返します（`const fn`） | [例](../../../examples/System.Security.Cryptography/types/RsaSignaturePadding.md#pss) |
| `pss_with_salt_len` | 独自拡張 | `Self` | 明示ソルト長指定の RSASSA-PSS を返します（`const fn`） | [例](../../../examples/System.Security.Cryptography/types/RsaSignaturePadding.md#pss_with_salt_len) |

## メソッド詳細

### pkcs1
[コード例を見る](../../../examples/System.Security.Cryptography/types/RsaSignaturePadding.md#pkcs1)

```rust
pub const fn pkcs1() -> Self
```

### pss
[コード例を見る](../../../examples/System.Security.Cryptography/types/RsaSignaturePadding.md#pss)

```rust
pub const fn pss() -> Self
```

### pss_with_salt_len
[コード例を見る](../../../examples/System.Security.Cryptography/types/RsaSignaturePadding.md#pss_with_salt_len)

```rust
pub const fn pss_with_salt_len(salt_len: usize) -> Self
```
