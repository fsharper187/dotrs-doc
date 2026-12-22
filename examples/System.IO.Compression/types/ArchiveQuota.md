[サンプル集トップ](../../index.md) > [System.IO.Compression](../index.md) > ArchiveQuota ｜ [仕様リファレンスへ戻る](../../../docs/System.IO.Compression/types/ArchiveQuota.md)

# ArchiveQuota コード例

`ArchiveQuota` の `#![no_std]` + `alloc` 対応 Panic-Free コード例です。

## new

[仕様を見る](../../../docs/System.IO.Compression/types/ArchiveQuota.md#new)

```rust
use dotrs::System::IO::Compression::ArchiveQuota;

const DEFAULT_QUOTA: ArchiveQuota = ArchiveQuota::new();

fn verify_default_values() -> (Option<usize>, Option<u64>, Option<u64>, Option<u32>) {
    let q = ArchiveQuota::default();
    let _same = q == DEFAULT_QUOTA;
    (
        q.max_entries,
        q.max_entry_size,
        q.max_total_size,
        q.max_compression_ratio,
    )
}
```

## unlimited

[仕様を見る](../../../docs/System.IO.Compression/types/ArchiveQuota.md#unlimited)

```rust
use dotrs::System::IO::Compression::{ArchiveQuota, CompressionResult, ExtractOptions, ZipFile};

const UNLIMITED_QUOTA: ArchiveQuota = ArchiveQuota::unlimited();

fn extract_trusted_archive(zip_path: &str, dest_dir: &str) -> CompressionResult<()> {
    // 信頼できる内部生成アーカイブに対してのみ使用すること
    let opts = ExtractOptions::new().with_quota(UNLIMITED_QUOTA);
    ZipFile::extract_to_directory_with_options(zip_path, dest_dir, opts)
}
```

## with_max_entries

[仕様を見る](../../../docs/System.IO.Compression/types/ArchiveQuota.md#with_max_entries)

```rust
use dotrs::System::IO::Compression::ArchiveQuota;

const ENTRY_LIMITED: ArchiveQuota = ArchiveQuota::new().with_max_entries(Some(256));

fn max_entries_setting() -> Option<usize> {
    ENTRY_LIMITED.max_entries
}
```

## with_max_entry_size

[仕様を見る](../../../docs/System.IO.Compression/types/ArchiveQuota.md#with_max_entry_size)

```rust
use dotrs::System::IO::Compression::ArchiveQuota;

const SINGLE_FILE_LIMITED: ArchiveQuota =
    ArchiveQuota::new().with_max_entry_size(Some(8 * 1024 * 1024));

fn max_entry_bytes_setting() -> Option<u64> {
    SINGLE_FILE_LIMITED.max_entry_size
}
```

## with_max_total_size

[仕様を見る](../../../docs/System.IO.Compression/types/ArchiveQuota.md#with_max_total_size)

```rust
use dotrs::System::IO::Compression::ArchiveQuota;

const TOTAL_SIZE_LIMITED: ArchiveQuota =
    ArchiveQuota::new().with_max_total_size(Some(64 * 1024 * 1024));

fn max_total_bytes_setting() -> Option<u64> {
    TOTAL_SIZE_LIMITED.max_total_size
}
```

## with_max_compression_ratio

[仕様を見る](../../../docs/System.IO.Compression/types/ArchiveQuota.md#with_max_compression_ratio)

```rust
use dotrs::System::IO::Compression::{
    ArchiveQuota, CompressionErrorKind, CompressionResult, ExtractOptions, ZipFile,
};

const RATIO_LIMITED: ArchiveQuota = ArchiveQuota::new()
    .with_max_entries(Some(1000))
    .with_max_entry_size(Some(32 * 1024 * 1024))
    .with_max_total_size(Some(128 * 1024 * 1024))
    .with_max_compression_ratio(Some(100));

fn extract_with_ratio_guard(zip_path: &str, dest_dir: &str) -> CompressionResult<bool> {
    let opts = ExtractOptions::new().with_quota(RATIO_LIMITED);
    match ZipFile::extract_to_directory_with_options(zip_path, dest_dir, opts) {
        Ok(()) => Ok(true),
        Err(err) if err.kind() == CompressionErrorKind::QuotaExceeded => Ok(false),
        Err(err) => Err(err),
    }
}
```
