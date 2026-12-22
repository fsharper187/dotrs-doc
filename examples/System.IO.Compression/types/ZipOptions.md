[サンプル集トップ](../../index.md) > [System.IO.Compression](../index.md) > ZipOptions ｜ [仕様リファレンスへ戻る](../../../docs/System.IO.Compression/types/ZipOptions.md)

# ZipOptions コード例

`ZipArchiveMode`・`ZipCompressionMethod`・`ZipOpenOptions`・`ZipEntryOptions`・`ZipTextEncoding` の全公開 API・利用例の Panic-Free なコード例です。

## ziparchivemode_usage
[仕様を見る](../../../docs/System.IO.Compression/types/ZipOptions.md#ziparchivemode_usage)

```rust
use dotrs::System::IO::Compression::{
    CompressionResult, ZipArchive, ZipArchiveMode, ZipOpenOptions,
};
use dotrs::prelude::*;

fn ziparchivemode_usage_example() -> CompressionResult<&'static str> {
    let archive = ZipArchive::open_mode(
        Cursor::new(Vec::new()),
        ZipArchiveMode::Update,
        ZipOpenOptions::new(),
    )?;
    let label = match archive.mode() {
        ZipArchiveMode::Read => "read",
        ZipArchiveMode::Create => "create",
        ZipArchiveMode::Update => "update",
    };
    Ok(label) // "update"
}
```

## zipcompressionmethod_as_u16
[仕様を見る](../../../docs/System.IO.Compression/types/ZipOptions.md#zipcompressionmethod_as_u16)

```rust
use dotrs::System::IO::Compression::ZipCompressionMethod;

fn zipcompressionmethod_as_u16_example() -> (u16, u16, u16) {
    const STORED_CODE: u16 = ZipCompressionMethod::Stored.as_u16();
    const DEFLATE_CODE: u16 = ZipCompressionMethod::Deflate.as_u16();
    const ZSTD_CODE: u16 = ZipCompressionMethod::Zstandard.as_u16();
    (STORED_CODE, DEFLATE_CODE, ZSTD_CODE) // (0, 8, 93)
}
```

## zipopenoptions_new
[仕様を見る](../../../docs/System.IO.Compression/types/ZipOptions.md#zipopenoptions_new)

```rust
use dotrs::System::IO::Compression::{FilenameEncoding, ZipOpenOptions, ZipTextEncoding};

fn zipopenoptions_new_example() -> bool {
    const OPTS: ZipOpenOptions = ZipOpenOptions::new();
    OPTS.filename_encoding == FilenameEncoding::Auto
        && OPTS.text_encoding == ZipTextEncoding::ModernUtf8
        && !OPTS.leave_open
}
```

## zipopenoptions_with_filename_encoding
[仕様を見る](../../../docs/System.IO.Compression/types/ZipOptions.md#zipopenoptions_with_filename_encoding)

```rust
use dotrs::System::IO::Compression::{FilenameEncoding, ZipOpenOptions};

fn zipopenoptions_with_filename_encoding_example() -> FilenameEncoding {
    let opts = ZipOpenOptions::new().with_filename_encoding(FilenameEncoding::ShiftJis);
    opts.filename_encoding
}
```

## zipopenoptions_with_glyph_style
[仕様を見る](../../../docs/System.IO.Compression/types/ZipOptions.md#zipopenoptions_with_glyph_style)

```rust
use dotrs::System::IO::Compression::ZipOpenOptions;
use dotrs::System::Text::GlyphStyle;

fn zipopenoptions_with_glyph_style_example() -> GlyphStyle {
    let opts = ZipOpenOptions::new().with_glyph_style(GlyphStyle::PreferJisStandard);
    opts.glyph_style
}
```

## zipopenoptions_with_text_encoding
[仕様を見る](../../../docs/System.IO.Compression/types/ZipOptions.md#zipopenoptions_with_text_encoding)

```rust
use dotrs::System::IO::Compression::{ZipOpenOptions, ZipTextEncoding};

fn zipopenoptions_with_text_encoding_example() -> ZipTextEncoding {
    let opts = ZipOpenOptions::new().with_text_encoding(ZipTextEncoding::LegacyJapaneseDual);
    opts.text_encoding
}
```

## zipopenoptions_with_leave_open
[仕様を見る](../../../docs/System.IO.Compression/types/ZipOptions.md#zipopenoptions_with_leave_open)

```rust
use dotrs::System::IO::Compression::ZipOpenOptions;

fn zipopenoptions_with_leave_open_example() -> bool {
    let opts = ZipOpenOptions::new().with_leave_open(true);
    opts.leave_open
}
```

## zipentryoptions_new
[仕様を見る](../../../docs/System.IO.Compression/types/ZipOptions.md#zipentryoptions_new)

```rust
use dotrs::System::IO::Compression::{CompressionLevel, ZipCompressionMethod, ZipEntryOptions};

fn zipentryoptions_new_example() -> bool {
    const OPTS: ZipEntryOptions = ZipEntryOptions::new();
    OPTS.method == ZipCompressionMethod::Deflate
        && OPTS.level == CompressionLevel::Optimal
        && OPTS.modified_time.is_none()
        && OPTS.external_attributes == 0
}
```

## zipentryoptions_with_method
[仕様を見る](../../../docs/System.IO.Compression/types/ZipOptions.md#zipentryoptions_with_method)

```rust
use dotrs::System::IO::Compression::{ZipCompressionMethod, ZipEntryOptions};

fn zipentryoptions_with_method_example() -> ZipCompressionMethod {
    let opts = ZipEntryOptions::new().with_method(ZipCompressionMethod::Zstandard);
    opts.method
}
```

## zipentryoptions_with_level
[仕様を見る](../../../docs/System.IO.Compression/types/ZipOptions.md#zipentryoptions_with_level)

```rust
use dotrs::System::IO::Compression::{CompressionLevel, ZipEntryOptions};

fn zipentryoptions_with_level_example() -> CompressionLevel {
    let opts = ZipEntryOptions::new().with_level(CompressionLevel::SmallestSize);
    opts.level
}
```

## zipentryoptions_with_modified_time
[仕様を見る](../../../docs/System.IO.Compression/types/ZipOptions.md#zipentryoptions_with_modified_time)

```rust
use dotrs::System::IO::Compression::ZipEntryOptions;
use dotrs::prelude::*;

fn zipentryoptions_with_modified_time_example() -> Option<UtcDateTime> {
    let ts = UtcDateTime::from_ymd_hms(2026, 6, 1, 9, 0, 0);
    let opts = ZipEntryOptions::new().with_modified_time(ts);
    opts.modified_time
}
```

## zipentryoptions_with_external_attributes
[仕様を見る](../../../docs/System.IO.Compression/types/ZipOptions.md#zipentryoptions_with_external_attributes)

```rust
use dotrs::System::IO::Compression::ZipEntryOptions;

fn zipentryoptions_with_external_attributes_example() -> u32 {
    let opts = ZipEntryOptions::new().with_external_attributes((0o100644u32 << 16) | 0x20);
    opts.external_attributes
}
```

## ziptextencoding_usage
[仕様を見る](../../../docs/System.IO.Compression/types/ZipOptions.md#ziptextencoding_usage)

```rust
use dotrs::System::IO::Compression::{ZipOpenOptions, ZipTextEncoding};

fn ziptextencoding_usage_example(use_legacy: bool) -> ZipOpenOptions {
    let encoding = if use_legacy {
        ZipTextEncoding::LegacyJapaneseDual
    } else {
        ZipTextEncoding::ModernUtf8
    };
    ZipOpenOptions::new().with_text_encoding(encoding)
}
```
