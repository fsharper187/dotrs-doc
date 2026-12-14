[仕様トップ](../../index.md) > [System](../index.md) > DecimalParseError ｜ [この型のコード例一覧へ](../../../examples/System/types/DecimalParseError.md)

# DecimalParseError

`Decimal::parse` および `<Decimal as core::str::FromStr>::from_str` による 10 進数文字列の構文解析に失敗した際のエラー種別を表す列挙型です。

* **名前空間：** `dotrs::System::DecimalParseError`
* **対応する .NET 11 型：** なし（.NET の `FormatException` / `OverflowException` / `ArgumentNullException` に相当する型安全エラー）
* **必要な Cargo Feature：** なし（常時有効）

> [!NOTE]
> **.NET 11 からの仕様変更・相違点**
> * .NET 11 の `decimal.Parse` は不正文字列や桁あふれ時に例外を送出しますが、`dotrs` では例外を廃止し、`Result<Decimal, DecimalParseError>` で失敗原因を呼び出し側へ返却します。
> * `DecimalParseError` は `Copy` と `Eq` を実装しているため、エラー種別のパターンマッチや比較をアロケーションなしで行えます。

## 定義

```rust
#[derive(Clone, Copy, Debug, PartialEq, Eq)]
pub enum DecimalParseError {
    Empty,
    InvalidFormat,
    Overflow,
}
```

## バリアント一覧

| バリアント | `Display` 出力メッセージ | 発生条件 |
| :--- | :--- | :--- |
| `Empty` | `数値文字列が空です` | 前後の空白を除去した結果、空文字列 `""` であった場合。 |
| `InvalidFormat` | `Decimal の数値形式が不正です` | 符号のみの入力、数字が 1 桁も存在しない入力、複数の小数点 `.`、指数部（`e` / `E`）の桁欠落、不正な文字の混入など、10 進数値の構文として解釈できない場合。 |
| `Overflow` | `Decimal の表現範囲を超えています` | 数値が `Decimal::MIN`（`-79_228_162_514_264_337_593_543_950_335`）未満または `Decimal::MAX`（`+79_228_162_514_264_337_593_543_950_335`）超過である場合（正の大きな指数による 96 bit 整数部超過を含む）。 |

## トレイト実装

* `Clone`, `Copy`, `Debug`, `PartialEq`, `Eq`
* `core::fmt::Display`：各バリアントに対応する日本語エラーメッセージを出力します。
* `core::error::Error`：`no_std` 環境の標準エラーとして `?` 演算子やエラーチェーンで利用できます。

## 関連 API

* [`Decimal::parse`](../Decimal.md#parse)
* [`Decimal::try_parse`](../Decimal.md#try_parse)
* [`Decimal` の `FromStr` 実装](../Decimal.md#trait_conversions)
