[サンプル集トップ](../../index.md) > [System.Formats.Tar](../index.md) > TarReadOptions ｜ [仕様リファレンスへ戻る](../../../docs/System.Formats.Tar/types/TarReadOptions.md)

# TarReadOptions コード例

すべてのサンプルは `#![no_std]` + `alloc`（`dotrs` の `features = ["compression"]`）環境を前提とし、パニック誘発や直接添字・範囲スライスを使用しません。

## new

[仕様を見る](../../../docs/System.Formats.Tar/types/TarReadOptions.md#new)

```rust
use dotrs::System::Formats::Tar::{TarReadOptions, TarReader};
use dotrs::System::IO::Cursor;

const DEFAULT_OPTS: TarReadOptions = TarReadOptions::new();

fn create_default_reader(bytes: &[u8]) -> TarReader<Cursor<&[u8]>> {
    let _same_as_default = DEFAULT_OPTS == TarReadOptions::default();
    let _max = DEFAULT_OPTS.max_entry_bytes; // None
    let _leave = DEFAULT_OPTS.leave_open; // false
    TarReader::with_options(Cursor::new(bytes), DEFAULT_OPTS)
}
```

## with_filename_encoding

[仕様を見る](../../../docs/System.Formats.Tar/types/TarReadOptions.md#with_filename_encoding)

```rust
use dotrs::System::Formats::Tar::{TarReadOptions, TarReader};
use dotrs::System::IO::Compression::FilenameEncoding;
use dotrs::System::IO::Cursor;

fn reader_for_shift_jis_tar(bytes: &[u8]) -> TarReader<Cursor<&[u8]>> {
    let opts = TarReadOptions::new().with_filename_encoding(FilenameEncoding::ShiftJis);
    let _enc = opts.filename_encoding; // FilenameEncoding::ShiftJis
    TarReader::with_options(Cursor::new(bytes), opts)
}
```

## with_glyph_style

[仕様を見る](../../../docs/System.Formats.Tar/types/TarReadOptions.md#with_glyph_style)

```rust
use dotrs::System::Formats::Tar::{TarReadOptions, TarReader};
use dotrs::System::IO::Compression::FilenameEncoding;
use dotrs::System::IO::Cursor;
use dotrs::System::Text::GlyphStyle;

fn reader_with_jis_glyph_style(bytes: &[u8]) -> TarReader<Cursor<&[u8]>> {
    let opts = TarReadOptions::new()
        .with_filename_encoding(FilenameEncoding::ShiftJis)
        .with_glyph_style(GlyphStyle::PreferJisStandard);
    let _style = opts.glyph_style; // GlyphStyle::PreferJisStandard
    TarReader::with_options(Cursor::new(bytes), opts)
}
```

## with_max_entry_bytes

[仕様を見る](../../../docs/System.Formats.Tar/types/TarReadOptions.md#with_max_entry_bytes)

```rust
use dotrs::System::Formats::Tar::{TarReadOptions, TarReader};
use dotrs::System::IO::Compression::{CompressionErrorKind, CompressionResult};
use dotrs::System::IO::Cursor;

const STRICT_16_BYTES: TarReadOptions = TarReadOptions::new().with_max_entry_bytes(Some(16));

fn check_entry_quota(tar_bytes: &[u8]) -> CompressionResult<bool> {
    let mut reader = TarReader::with_options(Cursor::new(tar_bytes), STRICT_16_BYTES);
    match reader.get_next_entry() {
        Ok(Some(_entry)) => Ok(true),
        Ok(None) => Ok(false),
        Err(err) => Ok(err.kind() == CompressionErrorKind::QuotaExceeded),
    }
}
```

## with_leave_open

[仕様を見る](../../../docs/System.Formats.Tar/types/TarReadOptions.md#with_leave_open)

```rust
use dotrs::System::Formats::Tar::{TarReadOptions, TarReader};
use dotrs::System::IO::Cursor;

fn reader_keeping_stream_flag(bytes: &[u8]) -> Cursor<&[u8]> {
    let opts = TarReadOptions::new().with_leave_open(true);
    let _flag = opts.leave_open; // true
    let reader = TarReader::with_options(Cursor::new(bytes), opts);
    reader.into_inner()
}
```
