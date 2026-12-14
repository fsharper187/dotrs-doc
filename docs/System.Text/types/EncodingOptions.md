[仕様トップ](../../index.md) > [System.Text](../index.md) > EncodingOptions ｜ [この型のコード例一覧へ](../../../examples/System.Text/types/EncodingOptions.md)

# EncodingOptions

[`Encoding`](../Encoding.md)・[`EncodingReader`](../EncodingReader.md)・[`EncodingWriter`](../EncodingWriter.md) における文字コード変換の詳細ポリシー（先頭 BOM 自動除去、日本語互換異体字の受理、デコード時の記号統一スタイル）を指定する設定構造体です。全フィールドが公開されており、`const fn` ビルダーパターンで構築できます。

* **名前空間：** `dotrs::System::Text`
* **対応する .NET 11 型：** なし（dotrs 独自拡張；`UTF8Encoding(bool)` 等のコンストラクタ引数に相当）
* **必要な Cargo Feature：** `encoding`（既定で有効）
* **導出トレイト：** `Clone`, `Copy`, `Debug`, `PartialEq`, `Eq`（および `Default` 実装）

```rust
#[derive(Clone, Copy, Debug, PartialEq, Eq)]
pub struct EncodingOptions {
    pub strip_bom_on_decode: bool,
    pub accept_compat_variants_on_encode: bool,
    pub decode_glyph_style: GlyphStyle,
}
```

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点**
> * **単一設定構造体への統合：** .NET ではエンコーディングインスタンス生成時のフラグ（BOM 送出有無等）として個別に保持されますが、`dotrs` では `Encoding` 自体はステートレスな `Copy` 列挙型とし、必要なオプションを `EncodingOptions` に集約しています。
> * **日本語 7 組記号の異体字制御：** JIS X 0208 系の `EucJp` / `Iso2022Jp` と CP932 系の `ShiftJis`・EBCDIC 系 `Cp930` / `Cp939` 間で歴史的に揺れる 7 組の記号について、エンコード時の自動受理とデコード時のマッピング方針を独立して設定できます。
> * **既定値（`new()` / `default()`）：** `strip_bom_on_decode = true`、`accept_compat_variants_on_encode = true`、`decode_glyph_style = GlyphStyle::Standard`。

## フィールド一覧

| フィールド | 型 | 既定値 | 説明 |
| :--- | :--- | :--- | :--- |
| `strip_bom_on_decode` | `bool` | `true` | `true` の場合、デコード時に先頭 BOM（UTF-8/16/32 各エンディアン対応）を自動除去します |
| `accept_compat_variants_on_encode` | `bool` | `true` | `true` の場合、日本語 7 組互換記号（波ダッシュ `〜` / 全角チルダ `～` 等）を相互に自動受理してエンコードします |
| `decode_glyph_style` | [`GlyphStyle`](./GlyphStyle.md) | `GlyphStyle::Standard` | 日本語エンコーディングのデコード時に 7 組記号をどの文字コードへ寄せるかを指定します |

## メソッド一覧

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `new` | 独自拡張 | `Self` | 既定設定の `EncodingOptions` を返します（`const fn`） | [例](../../../examples/System.Text/types/EncodingOptions.md#new) |
| `with_strip_bom_on_decode` | 独自拡張 | `Self` | デコード時の先頭 BOM 自動除去を設定します（`const fn`） | [例](../../../examples/System.Text/types/EncodingOptions.md#with_strip_bom_on_decode) |
| `with_accept_compat_variants_on_encode` | 独自拡張 | `Self` | エンコード時の互換異体字自動受理を設定します（`const fn`） | [例](../../../examples/System.Text/types/EncodingOptions.md#with_accept_compat_variants_on_encode) |
| `with_decode_glyph_style` | 独自拡張 | `Self` | デコード時の記号統一スタイルを設定します（`const fn`） | [例](../../../examples/System.Text/types/EncodingOptions.md#with_decode_glyph_style) |

## メソッド詳細

### new
[コード例を見る](../../../examples/System.Text/types/EncodingOptions.md#new)

```rust
pub const fn new() -> Self
```

既定値（`strip_bom_on_decode: true`, `accept_compat_variants_on_encode: true`, `decode_glyph_style: GlyphStyle::Standard`）で `EncodingOptions` を構築します。`Default::default()` も同じ値を返します。

* **引数：** なし
* **戻り値：** 既定設定の `EncodingOptions`

### with_strip_bom_on_decode
[コード例を見る](../../../examples/System.Text/types/EncodingOptions.md#with_strip_bom_on_decode)

```rust
pub const fn with_strip_bom_on_decode(mut self, strip: bool) -> Self
```

デコード時の先頭 BOM 自動除去を有効または無効に設定します。`false` にすると、先頭の BOM は通常の `U+FEFF` 文字としてデコード結果に残ります。

* **引数：**
  * `strip: bool` — `true` で先頭 BOM を除去、`false` で保持
* **戻り値：** 更新された `EncodingOptions`

### with_accept_compat_variants_on_encode
[コード例を見る](../../../examples/System.Text/types/EncodingOptions.md#with_accept_compat_variants_on_encode)

```rust
pub const fn with_accept_compat_variants_on_encode(mut self, accept: bool) -> Self
```

日本語エンコーディングへのエンコード時に 7 組の互換異体字（`〜`/`～`, `−`/`－`, `‖`/`∥`, `¢`/`￠`, `£`/`￡`, `¬`/`￢`, `—`/`―`）を自動で受け入れるかを設定します。`false` にすると、たとえば `ShiftJis` で `〜`（`U+301C`）をエンコードした際に厳密な `UnmappableChar` エラーになります。

* **引数：**
  * `accept: bool` — `true` で互換異体字を受理、`false` で各コードページ固有の符号位置のみ受理
* **戻り値：** 更新された `EncodingOptions`

### with_decode_glyph_style
[コード例を見る](../../../examples/System.Text/types/EncodingOptions.md#with_decode_glyph_style)

```rust
pub const fn with_decode_glyph_style(mut self, style: GlyphStyle) -> Self
```

日本語エンコーディングのデコード時に 7 組記号をどの表記（規格標準 / Windows-31J / JIS 標準）へ変換するかを設定します。

* **引数：**
  * `style: GlyphStyle` — 適用する [`GlyphStyle`](./GlyphStyle.md)
* **戻り値：** 更新された `EncodingOptions`
