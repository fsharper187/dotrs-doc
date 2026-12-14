[サンプル集トップ](../../index.md) > [System.Text](../index.md) > GlyphStyle ｜ [仕様リファレンスへ戻る](../../../docs/System.Text/types/GlyphStyle.md)

# GlyphStyle コード例

`GlyphStyle` のコンパイル可能な Panic-Free コード例です（`feature = "encoding"`）。

## basic_usage
[仕様を見る](../../../docs/System.Text/types/GlyphStyle.md)

```rust
use dotrs::System::Text::{
    Encoding, EncodingError, EncodingOptions, GlyphStyle, normalize_japanese_symbols,
};

fn normalize_text_styles(input: &str) -> (String, String) {
    let win_style = normalize_japanese_symbols(input, GlyphStyle::PreferWindows31J);
    let jis_style = normalize_japanese_symbols(input, GlyphStyle::PreferJisStandard);
    (win_style, jis_style)
}

fn decode_euc_as_cp932_glyphs(euc_bytes: &[u8]) -> Result<String, EncodingError> {
    let opts = EncodingOptions::new().with_decode_glyph_style(GlyphStyle::PreferWindows31J);
    Encoding::EucJp.decode_with_options(euc_bytes, opts)
}
```
