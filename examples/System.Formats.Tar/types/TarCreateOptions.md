[サンプル集トップ](../../index.md) > [System.Formats.Tar](../index.md) > TarCreateOptions ｜ [仕様リファレンスへ戻る](../../../docs/System.Formats.Tar/types/TarCreateOptions.md)

# TarCreateOptions / TarCompression / TarFormat コード例

すべてのサンプルは `#![no_std]` + `alloc`（`dotrs` の `features = ["compression"]`）環境を前提とし、パニック誘発や直接添字・範囲スライスを使用しません。

## tarcreateoptions_new

[仕様を見る](../../../docs/System.Formats.Tar/types/TarCreateOptions.md#tarcreateoptions_new)

```rust
use dotrs::System::Formats::Tar::{TarCompression, TarCreateOptions, TarFormat};
use dotrs::System::IO::Compression::CompressionLevel;

const DEFAULT_CREATE: TarCreateOptions = TarCreateOptions::new();

fn verify_defaults() -> bool {
    DEFAULT_CREATE == TarCreateOptions::default()
        && DEFAULT_CREATE.compression == TarCompression::Auto
        && DEFAULT_CREATE.level == CompressionLevel::Optimal
        && DEFAULT_CREATE.format == TarFormat::Pax
        && !DEFAULT_CREATE.include_base_dir
        && !DEFAULT_CREATE.follow_symlinks
}
```

## tarcreateoptions_with_compression

[仕様を見る](../../../docs/System.Formats.Tar/types/TarCreateOptions.md#tarcreateoptions_with_compression)

```rust
use dotrs::System::Formats::Tar::{TarCompression, TarCreateOptions, TarFile};
use dotrs::System::IO::Compression::CompressionResult;

fn archive_as_zstd_regardless_of_extension(src: &str, dst: &str) -> CompressionResult<()> {
    let opts = TarCreateOptions::new().with_compression(TarCompression::Zstandard);
    TarFile::create_from_directory_with_options(src, dst, opts)
}
```

## tarcreateoptions_with_level

[仕様を見る](../../../docs/System.Formats.Tar/types/TarCreateOptions.md#tarcreateoptions_with_level)

```rust
use dotrs::System::Formats::Tar::{TarCompression, TarCreateOptions, TarFile};
use dotrs::System::IO::Compression::{CompressionLevel, CompressionResult};

const FAST_GZIP: TarCreateOptions = TarCreateOptions::new()
    .with_compression(TarCompression::GZip)
    .with_level(CompressionLevel::Fastest);

fn archive_fast_gzip(src: &str, dst_tgz: &str) -> CompressionResult<()> {
    TarFile::create_from_directory_with_options(src, dst_tgz, FAST_GZIP)
}
```

## tarcreateoptions_with_format

[仕様を見る](../../../docs/System.Formats.Tar/types/TarCreateOptions.md#tarcreateoptions_with_format)

```rust
use dotrs::System::Formats::Tar::{TarCreateOptions, TarFile, TarFormat};
use dotrs::System::IO::Compression::CompressionResult;

fn archive_strict_ustar(src: &str, dst_tar: &str) -> CompressionResult<()> {
    let opts = TarCreateOptions::new().with_format(TarFormat::Ustar);
    TarFile::create_from_directory_with_options(src, dst_tar, opts)
}
```

## tarcreateoptions_with_include_base_dir

[仕様を見る](../../../docs/System.Formats.Tar/types/TarCreateOptions.md#tarcreateoptions_with_include_base_dir)

```rust
use dotrs::System::Formats::Tar::{TarCreateOptions, TarFile};
use dotrs::System::IO::Compression::CompressionResult;

fn archive_with_root_folder(src: &str, dst_tar_gz: &str) -> CompressionResult<()> {
    let opts = TarCreateOptions::new().with_include_base_dir(true);
    TarFile::create_from_directory_with_options(src, dst_tar_gz, opts)
}
```

## tarcreateoptions_with_follow_symlinks

[仕様を見る](../../../docs/System.Formats.Tar/types/TarCreateOptions.md#tarcreateoptions_with_follow_symlinks)

```rust
use dotrs::System::Formats::Tar::TarCreateOptions;

fn build_symlink_option(trusted_source: bool) -> TarCreateOptions {
    TarCreateOptions::new().with_follow_symlinks(trusted_source)
}
```

## tarcompression_usage

[仕様を見る](../../../docs/System.Formats.Tar/types/TarCreateOptions.md#tarcompression_usage)

```rust
use dotrs::System::Formats::Tar::TarCompression;

fn describe_compression(mode: TarCompression) -> &'static str {
    match mode {
        TarCompression::Auto => "拡張子から自動判定",
        TarCompression::None => "無圧縮 TAR",
        TarCompression::GZip => "GZip 圧縮 TAR (.tar.gz / .tgz)",
        TarCompression::Zstandard => "Zstandard 圧縮 TAR (.tar.zst / .tzst)",
    }
}

fn check_default_compression() -> bool {
    let mode = TarCompression::default();
    mode == TarCompression::Auto && describe_compression(mode) == "拡張子から自動判定"
}
```

## tarformat_usage

[仕様を見る](../../../docs/System.Formats.Tar/types/TarCreateOptions.md#tarformat_usage)

```rust
use dotrs::System::Formats::Tar::{TarFormat, TarWriter};
use dotrs::System::IO::Cursor;
use dotrs::prelude::Vec;

fn describe_format(format: TarFormat) -> &'static str {
    match format {
        TarFormat::Pax => "POSIX.1-2001 PAX (自動拡張ヘッダ昇格)",
        TarFormat::Ustar => "厳格 USTAR (ASCII / 8 GiB 未満制限)",
    }
}

fn make_writer_for(format: TarFormat) -> (TarWriter<Cursor<Vec<u8>>>, &'static str) {
    let writer = TarWriter::with_format(Cursor::new(Vec::new()), format);
    let label = describe_format(writer.format());
    (writer, label)
}
```
