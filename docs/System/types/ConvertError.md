[仕様トップ](../../index.md) > [System](../index.md) > ConvertError ｜ [この型のコード例一覧へ](../../../examples/System/types/ConvertError.md)

# ConvertError

[`Convert`](../Convert.md) の Base64 / Base64Url / 16 進デコード処理で発生するエラーを表す列挙型です。

* **名前空間：** `dotrs::System::ConvertError`
* **対応する .NET 11 型：** `System.FormatException`（Base64 / Hex デコード失敗時の専用エラー型）
* **必要な Cargo Feature：** なし（常時有効）

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点**
> * **例外スローから列挙型エラーへの置換：** `.NET` では入力不正時に `FormatException` をスローしますが、`dotrs` では長さ不正・文字種不正・パディング不正の 3 種に明確分類した `ConvertError` を `Result<Vec<u8>, ConvertError>` の `Err` 値として返却します。
> * **`core::error::Error` 実装：** `Display` および `core::error::Error` を実装しているため、`?` 演算子や汎用エラー型への変換と組み合わせて利用できます。

---

## バリアント一覧

| バリアント | `Display` メッセージ | 発生条件 |
| :--- | :--- | :--- |
| `InvalidLength` | `"変換元データの長さが不正です"` | 空白除去後の標準 Base64 が 4 の倍数長でない場合、Base64Url で `len % 4 == 1` の場合、または Hex 文字列長が奇数の場合 |
| `InvalidCharacter` | `"変換元に許可されていない文字が含まれています"` | 各形式（Base64 / Base64Url / Hex）で許可されていない文字が含まれる場合 |
| `InvalidPadding` | `"Base64 パディングの形式が不正です"` | `=` が 3 個以上連続する、途中に出現する、Base64Url で `=` ありにもかかわらず 4 の倍数長でない、または最終量子の未使用ビットが非ゼロの場合 |

---

## トレイト実装

| トレイト | 振る舞い |
| :--- | :--- |
| `Clone`, `Copy` | 値コピーとして軽量に複製 |
| `PartialEq`, `Eq` | エラー種別の一致比較 |
| `core::fmt::Debug` | バリアント名を出力 |
| `core::fmt::Display` | 日本語のエラー説明メッセージを出力 |
| `core::error::Error` | 標準エラートレイトを実装 |
