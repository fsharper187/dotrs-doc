[サンプル集トップ](../../index.md) > [System.IO.Compression](../index.md) > ExtractOptions ｜ [仕様リファレンスへ戻る](../../../docs/System.IO.Compression/types/ExtractOptions.md)

# ExtractOptions コード例

`ExtractOptions`・`FilenameEncoding`・`UnicodeNameNormalization`・`SymlinkPolicy` の `#![no_std]` + `alloc` 対応 Panic-Free コード例です。

## extractoptions_new

[仕様を見る](../../../docs/System.IO.Compression/types/ExtractOptions.md#extractoptions_new)

```rust
use dotrs::System::IO::Compression::{
    ArchiveQuota, CompressionResult, ExtractOptions, FilenameEncoding, SymlinkPolicy,
    UnicodeNameNormalization, ZipFile,
};

const SAFE_DEFAULT: ExtractOptions = ExtractOptions::new();

fn extract_safely(zip_path: &str, dest_dir: &str) -> CompressionResult<()> {
    let opts = ExtractOptions::default();
    let _matches_const = opts == SAFE_DEFAULT
        && !opts.overwrite
        && opts.unicode_normalization == UnicodeNameNormalization::Auto
        && opts.filename_encoding == FilenameEncoding::Auto
        && opts.symlink_policy == SymlinkPolicy::Reject
        && opts.preserve_modified_time
        && !opts.preserve_readonly
        && opts.quota == ArchiveQuota::new();

    ZipFile::extract_to_directory_with_options(zip_path, dest_dir, opts)
}
```

## extractoptions_with_overwrite

[仕様を見る](../../../docs/System.IO.Compression/types/ExtractOptions.md#extractoptions_with_overwrite)

```rust
use dotrs::System::IO::Compression::{CompressionResult, ExtractOptions, ZipFile};

fn extract_allowing_overwrite(zip_path: &str, dest_dir: &str) -> CompressionResult<()> {
    let opts = ExtractOptions::new().with_overwrite(true);
    ZipFile::extract_to_directory_with_options(zip_path, dest_dir, opts)
}
```

## extractoptions_with_unicode_normalization

[仕様を見る](../../../docs/System.IO.Compression/types/ExtractOptions.md#extractoptions_with_unicode_normalization)

```rust
use dotrs::System::IO::Compression::{
    CompressionResult, ExtractOptions, UnicodeNameNormalization, ZipFile,
};

fn extract_composing_voiced_marks(zip_path: &str, dest_dir: &str) -> CompressionResult<()> {
    let opts = ExtractOptions::new()
        .with_unicode_normalization(UnicodeNameNormalization::ComposeVoicedMarks);
    ZipFile::extract_to_directory_with_options(zip_path, dest_dir, opts)
}
```

## extractoptions_with_filename_encoding

[仕様を見る](../../../docs/System.IO.Compression/types/ExtractOptions.md#extractoptions_with_filename_encoding)

```rust
use dotrs::System::IO::Compression::{
    CompressionResult, ExtractOptions, FilenameEncoding, ZipFile,
};

fn extract_legacy_sjis_zip(zip_path: &str, dest_dir: &str) -> CompressionResult<()> {
    let opts = ExtractOptions::new().with_filename_encoding(FilenameEncoding::ShiftJis);
    ZipFile::extract_to_directory_with_options(zip_path, dest_dir, opts)
}
```

## extractoptions_with_glyph_style

[仕様を見る](../../../docs/System.IO.Compression/types/ExtractOptions.md#extractoptions_with_glyph_style)

```rust
use dotrs::System::IO::Compression::{
    CompressionResult, ExtractOptions, FilenameEncoding, ZipFile,
};
use dotrs::System::Text::GlyphStyle;

fn extract_with_windows31j_glyphs(zip_path: &str, dest_dir: &str) -> CompressionResult<()> {
    let opts = ExtractOptions::new()
        .with_filename_encoding(FilenameEncoding::ShiftJis)
        .with_glyph_style(GlyphStyle::PreferWindows31J);
    ZipFile::extract_to_directory_with_options(zip_path, dest_dir, opts)
}
```

## extractoptions_with_symlink_policy

[仕様を見る](../../../docs/System.IO.Compression/types/ExtractOptions.md#extractoptions_with_symlink_policy)

```rust
use dotrs::System::IO::Compression::{
    CompressionResult, ExtractOptions, SymlinkPolicy, ZipFile,
};

fn extract_ignoring_symlinks(zip_path: &str, dest_dir: &str) -> CompressionResult<()> {
    let opts = ExtractOptions::new().with_symlink_policy(SymlinkPolicy::Ignore);
    ZipFile::extract_to_directory_with_options(zip_path, dest_dir, opts)
}
```

## extractoptions_with_preserve_modified_time

[仕様を見る](../../../docs/System.IO.Compression/types/ExtractOptions.md#extractoptions_with_preserve_modified_time)

```rust
use dotrs::System::IO::Compression::{CompressionResult, ExtractOptions, ZipFile};

fn extract_without_mtime_restore(zip_path: &str, dest_dir: &str) -> CompressionResult<()> {
    let opts = ExtractOptions::new().with_preserve_modified_time(false);
    ZipFile::extract_to_directory_with_options(zip_path, dest_dir, opts)
}
```

## extractoptions_with_preserve_readonly

[仕様を見る](../../../docs/System.IO.Compression/types/ExtractOptions.md#extractoptions_with_preserve_readonly)

```rust
use dotrs::System::IO::Compression::{CompressionResult, ExtractOptions, ZipFile};

fn extract_preserving_readonly(zip_path: &str, dest_dir: &str) -> CompressionResult<()> {
    let opts = ExtractOptions::new().with_preserve_readonly(true);
    ZipFile::extract_to_directory_with_options(zip_path, dest_dir, opts)
}
```

## extractoptions_with_quota

[仕様を見る](../../../docs/System.IO.Compression/types/ExtractOptions.md#extractoptions_with_quota)

```rust
use dotrs::System::IO::Compression::{ArchiveQuota, CompressionResult, ExtractOptions, ZipFile};

const STRICT_OPTIONS: ExtractOptions = ExtractOptions::new().with_quota(
    ArchiveQuota::new()
        .with_max_entries(Some(500))
        .with_max_entry_size(Some(16 * 1024 * 1024))
        .with_max_total_size(Some(64 * 1024 * 1024))
        .with_max_compression_ratio(Some(100)),
);

fn extract_with_strict_quota(zip_path: &str, dest_dir: &str) -> CompressionResult<()> {
    ZipFile::extract_to_directory_with_options(zip_path, dest_dir, STRICT_OPTIONS)
}
```

## filenameencoding_usage

[仕様を見る](../../../docs/System.IO.Compression/types/ExtractOptions.md#filenameencoding_usage)

```rust
use dotrs::System::IO::Compression::FilenameEncoding;

fn describe_encoding(enc: FilenameEncoding) -> &'static str {
    match enc {
        FilenameEncoding::Auto => "5 段階自動判別",
        FilenameEncoding::Utf8 => "UTF-8 固定",
        FilenameEncoding::ShiftJis => "Shift_JIS (CP932) 固定",
        FilenameEncoding::EucJp => "EUC-JP 固定",
        FilenameEncoding::Cp437 => "IBM CP437 固定",
    }
}

fn default_encoding_label() -> &'static str {
    describe_encoding(FilenameEncoding::default())
}
```

## unicodenamenormalization_usage

[仕様を見る](../../../docs/System.IO.Compression/types/ExtractOptions.md#unicodenamenormalization_usage)

```rust
use dotrs::System::IO::Compression::UnicodeNameNormalization;

fn describe_normalization(mode: UnicodeNameNormalization) -> &'static str {
    match mode {
        UnicodeNameNormalization::Auto => "Windows または macOS 由来時のみ結合濁点を NFC 合成",
        UnicodeNameNormalization::ComposeVoicedMarks => "結合濁点・半濁点を常に NFC 合成",
        UnicodeNameNormalization::Preserve => "無変換で保持",
    }
}

fn default_normalization_label() -> &'static str {
    describe_normalization(UnicodeNameNormalization::default())
}
```

## symlinkpolicy_usage

[仕様を見る](../../../docs/System.IO.Compression/types/ExtractOptions.md#symlinkpolicy_usage)

```rust
use dotrs::System::IO::Compression::SymlinkPolicy;

fn describe_symlink_policy(policy: SymlinkPolicy) -> &'static str {
    match policy {
        SymlinkPolicy::Reject => "UnsafePath エラーで拒否",
        SymlinkPolicy::Ignore => "作成せずスキップ",
    }
}

fn default_symlink_policy_label() -> &'static str {
    describe_symlink_policy(SymlinkPolicy::default())
}
```
