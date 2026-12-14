[サンプル集トップ](../../index.md) > [System.Text](../index.md) > EncodingError ｜ [仕様リファレンスへ戻る](../../../docs/System.Text/types/EncodingError.md)

# EncodingError コード例

`EncodingError` および `EncodingErrorKind` のコンパイル可能な Panic-Free コード例です（`feature = "encoding"`）。

## encodingerror_new
[仕様を見る](../../../docs/System.Text/types/EncodingError.md#encodingerror_new)

```rust
use dotrs::System::Text::{Encoding, EncodingError, EncodingErrorKind};

const SAMPLE_ERR: EncodingError = EncodingError::new(
    EncodingErrorKind::InvalidConfiguration,
    Encoding::Utf16Le,
    0,
    5,
    "固定長レコードは 2 バイト単位で指定してください",
);

fn build_custom_error() -> EncodingError {
    SAMPLE_ERR
}
```

## encodingerror_kind
[仕様を見る](../../../docs/System.Text/types/EncodingError.md#encodingerror_kind)

```rust
use dotrs::System::Text::{Encoding, EncodingErrorKind};

fn classify_decode_error(bytes: &[u8]) -> &'static str {
    match Encoding::ShiftJis.decode(bytes) {
        Ok(_) => "ok",
        Err(err) => match err.kind() {
            EncodingErrorKind::InvalidByteSequence => "invalid byte sequence",
            EncodingErrorKind::UnexpectedEof => "unexpected eof",
            EncodingErrorKind::UndefinedCode => "undefined code",
            EncodingErrorKind::UnmappableChar(_) => "unmappable char",
            EncodingErrorKind::InvalidConfiguration => "invalid configuration",
        },
    }
}
```

## encodingerror_encoding
[仕様を見る](../../../docs/System.Text/types/EncodingError.md#encodingerror_encoding)

```rust
use dotrs::System::Text::Encoding;

fn inspect_source_encoding(text: &str) -> Option<&'static str> {
    Encoding::Ascii.encode(text).err().map(|e| e.encoding().name())
}
```

## encodingerror_offset
[仕様を見る](../../../docs/System.Text/types/EncodingError.md#encodingerror_offset)

```rust
use dotrs::System::Text::Encoding;

fn find_unmappable_offset() -> Option<usize> {
    // 'あ' は先頭 "AB" (2 バイト) の後ろにあるため offset == 2
    Encoding::Ascii.encode("ABあ").err().map(|e| e.offset())
}
```

## encodingerror_length
[仕様を見る](../../../docs/System.Text/types/EncodingError.md#encodingerror_length)

```rust
use dotrs::System::Text::Encoding;

fn inspect_bad_sequence_len() -> Option<usize> {
    Encoding::Utf8
        .decode(&[b'A', 0xE3, 0x81])
        .err()
        .map(|e| e.length()) // Some(2)
}
```

## encodingerror_message
[仕様を見る](../../../docs/System.Text/types/EncodingError.md#encodingerror_message)

```rust
use dotrs::prelude::*;

fn convert_to_io_error(bytes: &[u8]) -> IoResult<String> {
    let s = Encoding::Utf8.decode(bytes)?;
    Ok(s)
}

fn read_reason(bytes: &[u8]) -> &'static str {
    match Encoding::ShiftJis.decode(bytes) {
        Ok(_) => "no error",
        Err(err) => err.message(),
    }
}
```
