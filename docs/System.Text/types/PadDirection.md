[仕様トップ](../../index.md) > [System.Text](../index.md) > PadDirection ｜ [この型のコード例一覧へ](../../../examples/System.Text/types/PadDirection.md)

# PadDirection

[`Encoding::encode_fixed_field`](../Encoding.md#encode_fixed_field) および [`Encoding::encode_fixed_field_lossy`](../Encoding.md#encode_fixed_field_lossy) において、固定長フィールドのバイト長に満たない場合にパディングバイトを挿入する方向を指定する列挙型です。

* **名前空間：** `dotrs::System::Text`
* **対応する .NET 11 型：** なし（dotrs 独自拡張；`string.PadRight` / `string.PadLeft` のバイト指向版）
* **必要な Cargo Feature：** `encoding`（既定で有効）
* **導出トレイト：** `Clone`, `Copy`, `Debug`, `Default`, `PartialEq`, `Eq`, `Hash`

```rust
#[derive(Clone, Copy, Debug, Default, PartialEq, Eq, Hash)]
pub enum PadDirection {
    #[default]
    Right,
    Left,
}
```

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点**
> * **文字数ではなくバイト長ベースの固定長レイアウト：** .NET の `PadLeft` / `PadRight` は UTF-16 コード単位（文字数）で動作するため Shift_JIS や EBCDIC の固定長電文には使えませんが、`PadDirection` はエンコード済みバイト列に対する左右パディング方向を指定します。
> * **`Utf8Bom` における `Left` の BOM 保護：** `Encoding::Utf8Bom` で `PadDirection::Left` を指定した場合、パディングは先頭 BOM（`EF BB BF`）の後ろに挿入され、ファイル・電文先頭の BOM 位置が維持されます。

## バリアント一覧

| バリアント | 説明 |
| :--- | :--- |
| `Right`（既定） | データを左詰めし、右側（末尾）にパディングを付与します（文字列・名称項目向け） |
| `Left` | データを右詰めし、左側（先頭）にパディングを付与します（数値・コード項目向け） |
