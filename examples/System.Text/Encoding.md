[サンプル集トップ](../index.md) > [System.Text](./index.md) > Encoding ｜ [仕様リファレンスへ戻る](../../docs/System.Text/Encoding.md)

# Encoding コード例

`Encoding` および `normalize_japanese_symbols` のコンパイル可能な Panic-Free コード例です（`feature = "encoding"`）。

## name
[仕様を見る](../../docs/System.Text/Encoding.md#name)

```rust
use dotrs::prelude::*;

fn list_encoding_names() -> [&'static str; 4] {
    [
        Encoding::Utf8.name(),      // "utf-8"
        Encoding::ShiftJis.name(),  // "shift_jis"
        Encoding::Cp930.name(),     // "IBM930"
        Encoding::Cp939.name(),     // "IBM939"
    ]
}
```

## from_name
[仕様を見る](../../docs/System.Text/Encoding.md#from_name)

```rust
use dotrs::prelude::*;

fn parse_encoding_label(label: &str) -> Encoding {
    Encoding::from_name(label).unwrap_or(Encoding::Utf8)
}

fn sample_labels() -> (Option<Encoding>, Option<Encoding>, Option<Encoding>) {
    (
        Encoding::from_name("  Windows-31J "), // Some(Encoding::ShiftJis)
        Encoding::from_name("IBM-939"),        // Some(Encoding::Cp939)
        Encoding::from_name("unknown"),        // None
    )
}
```

## code_page
[仕様を見る](../../docs/System.Text/Encoding.md#code_page)

```rust
use dotrs::prelude::*;

fn get_cp(enc: Encoding) -> u32 {
    enc.code_page().unwrap_or(0)
}
```

## from_code_page
[仕様を見る](../../docs/System.Text/Encoding.md#from_code_page)

```rust
use dotrs::prelude::*;

fn resolve_japanese_code_page(cp: u32) -> Option<Encoding> {
    Encoding::from_code_page(cp) // 932 -> ShiftJis, 51932 -> EucJp, 50930 -> Cp930
}
```

## bom_bytes
[仕様を見る](../../docs/System.Text/Encoding.md#bom_bytes)

```rust
use dotrs::prelude::*;

fn prepend_bom_if_needed(enc: Encoding, payload: &[u8]) -> Vec<u8> {
    let mut out = Vec::from(enc.bom_bytes());
    out.extend_from_slice(payload);
    out
}
```

## is_single_byte
[仕様を見る](../../docs/System.Text/Encoding.md#is_single_byte)

```rust
use dotrs::prelude::*;

fn fixed_char_byte_width(enc: Encoding) -> Option<usize> {
    if enc.is_single_byte() {
        Some(1)
    } else {
        None
    }
}
```

## is_ebcdic
[仕様を見る](../../docs/System.Text/Encoding.md#is_ebcdic)

```rust
use dotrs::prelude::*;

fn needs_so_si_framing(enc: Encoding) -> bool {
    enc.is_ebcdic() // Cp930 / Cp939 のみ true
}
```

## detect
[仕様を見る](../../docs/System.Text/Encoding.md#detect)

```rust
use dotrs::prelude::*;

fn auto_decode_best_effort(raw: &[u8]) -> Result<String, EncodingError> {
    let enc = Encoding::detect(raw);
    enc.decode(raw)
}
```

## detect_detailed
[仕様を見る](../../docs/System.Text/Encoding.md#detect_detailed)

```rust
use dotrs::prelude::*;
use dotrs::System::Text::DetectedEncoding;

fn inspect_detection(raw: &[u8]) -> (Encoding, u8, bool) {
    let det: DetectedEncoding = Encoding::detect_detailed(raw);
    (det.encoding, det.confidence, det.has_bom)
}
```

## decode
[仕様を見る](../../docs/System.Text/Encoding.md#decode)

```rust
use dotrs::prelude::*;

fn decode_cp932(bytes: &[u8]) -> Result<String, EncodingError> {
    Encoding::ShiftJis.decode(bytes)
}
```

## decode_strict
[仕様を見る](../../docs/System.Text/Encoding.md#decode_strict)

```rust
use dotrs::prelude::*;

fn decode_euc_strict(bytes: &[u8]) -> Result<String, EncodingError> {
    Encoding::EucJp.decode_strict(bytes)
}
```

## decode_with_options
[仕様を見る](../../docs/System.Text/Encoding.md#decode_with_options)

```rust
use dotrs::prelude::*;
use dotrs::System::Text::{EncodingOptions, GlyphStyle};

fn decode_keep_bom_and_jis_glyph(bytes: &[u8]) -> Result<String, EncodingError> {
    let opts = EncodingOptions::new()
        .with_strip_bom_on_decode(false)
        .with_decode_glyph_style(GlyphStyle::PreferJisStandard);
    Encoding::ShiftJis.decode_with_options(bytes, opts)
}
```

## decode_lossy
[仕様を見る](../../docs/System.Text/Encoding.md#decode_lossy)

```rust
use dotrs::prelude::*;

fn decode_untrusted_utf8(bytes: &[u8]) -> String {
    Encoding::Utf8.decode_lossy(bytes)
}
```

## decode_replace
[仕様を見る](../../docs/System.Text/Encoding.md#decode_replace)

```rust
use dotrs::prelude::*;

fn decode_with_question_mark(bytes: &[u8]) -> String {
    Encoding::Ascii.decode_replace(bytes, "?")
}
```

## decode_with_map
[仕様を見る](../../docs/System.Text/Encoding.md#decode_with_map)

```rust
use dotrs::prelude::*;
use dotrs::System::Text::DecodeMap;

fn decode_with_gaiji_map(sjis_bytes: &[u8]) -> Result<String, EncodingError> {
    static GAIJI: &[(&[u8], &str)] = &[(b"\xF0\x40", "㈱外字")];
    let map = DecodeMap::from_sorted_slice(GAIJI);
    Encoding::ShiftJis.decode_with_map(sjis_bytes, &map)
}
```

## decode_with_hook
[仕様を見る](../../docs/System.Text/Encoding.md#decode_with_hook)

```rust
use dotrs::prelude::*;

fn decode_escaping_bad_bytes(bytes: &[u8]) -> Result<String, EncodingError> {
    Encoding::Utf8.decode_with_hook(bytes, |info| {
        let mut out = String::new();
        for &b in info.bytes {
            out.push_str(&format!("\\x{:02X}", b));
        }
        Ok(out)
    })
}
```

## encode
[仕様を見る](../../docs/System.Text/Encoding.md#encode)

```rust
use dotrs::prelude::*;

fn encode_iso2022jp(text: &str) -> Result<Vec<u8>, EncodingError> {
    Encoding::Iso2022Jp.encode(text)
}
```

## encode_strict
[仕様を見る](../../docs/System.Text/Encoding.md#encode_strict)

```rust
use dotrs::prelude::*;

fn encode_cp930_strict(text: &str) -> Result<Vec<u8>, EncodingError> {
    Encoding::Cp930.encode_strict(text)
}
```

## encode_with_options
[仕様を見る](../../docs/System.Text/Encoding.md#encode_with_options)

```rust
use dotrs::prelude::*;
use dotrs::System::Text::EncodingOptions;

fn encode_rejecting_compat_variants(text: &str) -> Result<Vec<u8>, EncodingError> {
    let opts = EncodingOptions::new().with_accept_compat_variants_on_encode(false);
    Encoding::EucJp.encode_with_options(text, opts)
}
```

## encode_lossy
[仕様を見る](../../docs/System.Text/Encoding.md#encode_lossy)

```rust
use dotrs::prelude::*;

fn encode_ascii_lossy(text: &str) -> Vec<u8> {
    Encoding::Ascii.encode_lossy(text)
}
```

## encode_replace
[仕様を見る](../../docs/System.Text/Encoding.md#encode_replace)

```rust
use dotrs::prelude::*;

fn encode_latin1_with_tag(text: &str) -> Result<Vec<u8>, EncodingError> {
    Encoding::Latin1.encode_replace(text, "[?]")
}
```

## encode_with_map
[仕様を見る](../../docs/System.Text/Encoding.md#encode_with_map)

```rust
use dotrs::prelude::*;
use dotrs::System::Text::EncodeMap;

fn encode_euc_with_fallback_map(text: &str) -> Result<Vec<u8>, EncodingError> {
    static MAP: &[(char, &str)] = &[('髙', "高"), ('﨑', "崎")];
    let map = EncodeMap::from_sorted_slice(MAP);
    Encoding::EucJp.encode_with_map(text, &map)
}
```

## encode_with_hook
[仕様を見る](../../docs/System.Text/Encoding.md#encode_with_hook)

```rust
use dotrs::prelude::*;

fn encode_ebcdic_with_custom_gaiji(text: &str) -> Result<Vec<u8>, EncodingError> {
    Encoding::Cp939.encode_with_hook(text, |info, sink| {
        if info.ch == '😀' {
            sink.write_replacement_str("(*)")
        } else {
            sink.write_raw_dbcs_pair(0x40, 0x40)
        }
    })
}
```

## valid_truncate_len
[仕様を見る](../../docs/System.Text/Encoding.md#valid_truncate_len)

```rust
use dotrs::prelude::*;

fn prefix_len_within(sjis_bytes: &[u8], limit: usize) -> Result<usize, EncodingError> {
    Encoding::ShiftJis.valid_truncate_len(sjis_bytes, limit)
}
```

## truncate_encoded_bytes
[仕様を見る](../../docs/System.Text/Encoding.md#truncate_encoded_bytes)

```rust
use dotrs::prelude::*;

fn safe_truncate_cp939(bytes: &[u8], max_bytes: usize) -> Result<Vec<u8>, EncodingError> {
    // 途中で DBCS が切れても SI (0x0F) を付与して整合したバイト列を返す
    Encoding::Cp939.truncate_encoded_bytes(bytes, max_bytes)
}
```

## encode_fixed_field
[仕様を見る](../../docs/System.Text/Encoding.md#encode_fixed_field)

```rust
use dotrs::prelude::*;
use dotrs::System::Text::{FieldPad, PadDirection};

fn build_fixed_records() -> Result<(Vec<u8>, Vec<u8>), EncodingError> {
    let name_field =
        Encoding::Cp939.encode_fixed_field("田中太郎", 12, PadDirection::Right, FieldPad::Space)?;
    let num_field =
        Encoding::Cp939.encode_fixed_field("42", 6, PadDirection::Left, FieldPad::Zero)?;
    Ok((name_field, num_field))
}
```

## encode_fixed_field_lossy
[仕様を見る](../../docs/System.Text/Encoding.md#encode_fixed_field_lossy)

```rust
use dotrs::prelude::*;
use dotrs::System::Text::{FieldPad, PadDirection};

fn build_fixed_lossy(text: &str) -> Vec<u8> {
    Encoding::ShiftJis.encode_fixed_field_lossy(
        text,
        16,
        PadDirection::Right,
        FieldPad::FullwidthSpace,
    )
}
```

## normalize_japanese_symbols
[仕様を見る](../../docs/System.Text/Encoding.md#normalize_japanese_symbols)

```rust
use dotrs::System::Text::{GlyphStyle, normalize_japanese_symbols};

fn unify_wave_dash(input: &str) -> (String, String) {
    let win = normalize_japanese_symbols(input, GlyphStyle::PreferWindows31J);
    let jis = normalize_japanese_symbols(input, GlyphStyle::PreferJisStandard);
    (win, jis)
}
```
