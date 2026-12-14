[サンプル集トップ](../../index.md) > [System.Text](../index.md) > EncodingOptions ｜ [仕様リファレンスへ戻る](../../../docs/System.Text/types/EncodingOptions.md)

# EncodingOptions コード例

`EncodingOptions` のコンパイル可能な Panic-Free コード例です（`feature = "encoding"`）。

## new
[仕様を見る](../../../docs/System.Text/types/EncodingOptions.md#new)

```rust
use dotrs::System::Text::{Encoding, EncodingError, EncodingOptions};

const DEFAULT_OPTS: EncodingOptions = EncodingOptions::new();

fn decode_default(bytes: &[u8]) -> Result<String, EncodingError> {
    Encoding::Utf8Bom.decode_with_options(bytes, DEFAULT_OPTS)
}
```

## with_strip_bom_on_decode
[仕様を見る](../../../docs/System.Text/types/EncodingOptions.md#with_strip_bom_on_decode)

```rust
use dotrs::System::Text::{Encoding, EncodingError, EncodingOptions};

fn decode_preserving_bom(utf8_bom_bytes: &[u8]) -> Result<String, EncodingError> {
    let opts = EncodingOptions::new().with_strip_bom_on_decode(false);
    Encoding::Utf8Bom.decode_with_options(utf8_bom_bytes, opts)
}
```

## with_accept_compat_variants_on_encode
[仕様を見る](../../../docs/System.Text/types/EncodingOptions.md#with_accept_compat_variants_on_encode)

```rust
use dotrs::System::Text::{Encoding, EncodingError, EncodingOptions};

fn encode_strict_jis_only(text: &str) -> Result<Vec<u8>, EncodingError> {
    let opts = EncodingOptions::new().with_accept_compat_variants_on_encode(false);
    Encoding::EucJp.encode_with_options(text, opts)
}
```

## with_decode_glyph_style
[仕様を見る](../../../docs/System.Text/types/EncodingOptions.md#with_decode_glyph_style)

```rust
use dotrs::System::Text::{Encoding, EncodingError, EncodingOptions, GlyphStyle};

fn decode_sjis_as_jis_standard(sjis_bytes: &[u8]) -> Result<String, EncodingError> {
    let opts = EncodingOptions::new().with_decode_glyph_style(GlyphStyle::PreferJisStandard);
    Encoding::ShiftJis.decode_with_options(sjis_bytes, opts)
}
```
