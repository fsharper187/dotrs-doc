[仕様トップ](../../index.md) > [System.Text](../index.md) > GlyphStyle ｜ [この型のコード例一覧へ](../../../examples/System.Text/types/GlyphStyle.md)

# GlyphStyle

日本語文字コード変換および [`normalize_japanese_symbols`](../Encoding.md#normalize_japanese_symbols) において、歴史的に変換先が分かれる 7 組の互換記号をデコード・正規化する際の統一スタイル方針を表す列挙型です。

* **名前空間：** `dotrs::System::Text`
* **対応する .NET 11 型：** なし（dotrs 独自拡張）
* **必要な Cargo Feature：** `encoding`（既定で有効）
* **導出トレイト：** `Clone`, `Copy`, `Debug`, `Default`, `PartialEq`, `Eq`, `Hash`

```rust
#[derive(Clone, Copy, Debug, Default, PartialEq, Eq, Hash)]
pub enum GlyphStyle {
    #[default]
    Standard,
    PreferWindows31J,
    PreferJisStandard,
}
```

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点**
> * **7 組記号の明示的統一ポリシー：** .NET では CP932 と JIS 系で暗黙に文字コードが固定されますが、`dotrs` では [`EncodingOptions::with_decode_glyph_style`](./EncodingOptions.md#with_decode_glyph_style) または [`normalize_japanese_symbols`](../Encoding.md#normalize_japanese_symbols) を通じて、既存のデコード済み文字列や他エンコーディングの出力を統一スタイルへ揃えることができます。
> * **対象となる 7 組の記号ペア：**
>   1. `U+2014`（`—` EM DASH）⇔ `U+2015`（`―` HORIZONTAL BAR）
>   2. `U+301C`（`〜` WAVE DASH）⇔ `U+FF5E`（`～` FULLWIDTH TILDE）
>   3. `U+2016`（`‖` DOUBLE VERTICAL LINE）⇔ `U+2225`（`∥` PARALLEL TO）
>   4. `U+2212`（`−` MINUS SIGN）⇔ `U+FF0D`（`－` FULLWIDTH HYPHEN-MINUS）
>   5. `U+00A2`（`¢` CENT SIGN）⇔ `U+FFE0`（`￠` FULLWIDTH CENT SIGN）
>   6. `U+00A3`（`£` POUND SIGN）⇔ `U+FFE1`（`￡` FULLWIDTH POUND SIGN）
>   7. `U+00AC`（`¬` NOT SIGN）⇔ `U+FFE2`（`￢` FULLWIDTH NOT SIGN）

## バリアント一覧

| バリアント | 説明 |
| :--- | :--- |
| `Standard`（既定） | エンコーディング固有の標準マッピングに従います（`ShiftJis` は Windows-31J 側、`EucJp` / `Iso2022Jp` は JIS 標準側、EBCDIC `Cp930` / `Cp939` は元のテーブル値を維持）。`normalize_japanese_symbols` では無変換となります |
| `PreferWindows31J` | 7 組すべてを Windows-31J (CP932) 側（`―`, `～`, `∥`, `－`, `￠`, `￡`, `￢`）へ統一します |
| `PreferJisStandard` | 7 組すべてを JIS X 0208 標準側（`—`, `〜`, `‖`, `−`, `¢`, `£`, `¬`）へ統一します |
