[サンプル集トップ](../index.md) > [System.Text](./index.md) > EncodingReader ｜ [仕様リファレンスへ戻る](../../docs/System.Text/EncodingReader.md)

# EncodingReader コード例

`EncodingReader<R>` のコンパイル可能な Panic-Free コード例です（`feature = "encoding"`）。

## new
[仕様を見る](../../docs/System.Text/EncodingReader.md#new)

```rust
use dotrs::prelude::*;

fn decode_shift_jis_stream(bytes: &[u8]) -> IoResult<String> {
    let cursor = Cursor::new(bytes);
    let mut reader = EncodingReader::new(cursor, Encoding::ShiftJis);
    let mut out = String::new();
    reader.read_to_string(&mut out)?;
    Ok(out)
}
```

## new_lossy
[仕様を見る](../../docs/System.Text/EncodingReader.md#new_lossy)

```rust
use dotrs::prelude::*;

fn decode_lossy_stream() -> IoResult<String> {
    // 孤立上位サロゲート (D83D) を含む不正な UTF-16LE バイト列
    let raw: &[u8] = &[0x41, 0x00, 0x3D, 0xD8];
    let mut reader = EncodingReader::new_lossy(raw, Encoding::Utf16Le);
    let mut out = String::new();
    reader.read_to_string(&mut out)?;
    Ok(out) // "A\u{FFFD}"
}
```

## with_options
[仕様を見る](../../docs/System.Text/EncodingReader.md#with_options)

```rust
use dotrs::prelude::*;
use dotrs::System::Text::{EncodingOptions, GlyphStyle};

fn decode_with_jis_glyph_style(euc_bytes: &[u8]) -> IoResult<String> {
    let options = EncodingOptions::new()
        .with_strip_bom_on_decode(true)
        .with_decode_glyph_style(GlyphStyle::PreferWindows31J);
    let mut reader = EncodingReader::with_options(euc_bytes, Encoding::EucJp, options, false);
    let mut out = String::new();
    reader.read_to_string(&mut out)?;
    Ok(out)
}
```

## encoding
[仕様を見る](../../docs/System.Text/EncodingReader.md#encoding)

```rust
use dotrs::prelude::*;

fn check_reader_encoding(data: &[u8]) -> &'static str {
    let reader = EncodingReader::new(data, Encoding::Cp939);
    reader.encoding().name() // "IBM939"
}
```

## into_inner
[仕様を見る](../../docs/System.Text/EncodingReader.md#into_inner)

```rust
use dotrs::prelude::*;

fn take_underlying_cursor(bytes: &[u8]) -> IoResult<(String, u64)> {
    let mut reader = EncodingReader::new(Cursor::new(bytes), Encoding::Utf8Bom);
    let mut out = String::new();
    reader.read_to_string(&mut out)?;
    let cursor = reader.into_inner();
    Ok((out, cursor.position()))
}
```

## read_to_string
[仕様を見る](../../docs/System.Text/EncodingReader.md#read_to_string)

```rust
use dotrs::prelude::*;

struct OneByteReader<'a> {
    data: &'a [u8],
}

impl Read for OneByteReader<'_> {
    fn read(&mut self, buf: &mut [u8]) -> IoResult<usize> {
        let Some(&first) = self.data.first() else {
            return Ok(0);
        };
        let Some(dst) = buf.first_mut() else {
            return Ok(0);
        };
        *dst = first;
        self.data = self.data.get(1..).unwrap_or(&[]);
        Ok(1)
    }
}

fn read_chunked_iso2022jp() -> IoResult<String> {
    let encoded = b"\x1B$B$3$s$K$A$O\x1B(B";
    let mut reader = EncodingReader::new(OneByteReader { data: encoded }, Encoding::Iso2022Jp);
    let mut text = String::new();
    let byte_len = reader.read_to_string(&mut text)?;
    let _ = byte_len;
    Ok(text) // "こんにちは"
}
```

## read
[仕様を見る](../../docs/System.Text/EncodingReader.md#read)

```rust
use dotrs::prelude::*;

fn read_in_small_buffers(sjis_bytes: &[u8]) -> IoResult<Vec<u8>> {
    let mut reader = EncodingReader::new(sjis_bytes, Encoding::ShiftJis);
    let mut utf8_bytes = Vec::new();
    let mut chunk = [0u8; 3];
    loop {
        let n = reader.read(&mut chunk)?;
        if n == 0 {
            break;
        }
        if let Some(slice) = chunk.get(..n) {
            utf8_bytes.extend_from_slice(slice);
        }
    }
    Ok(utf8_bytes)
}
```
