[サンプル集トップ](../../index.md) > [System.IO.Compression](../index.md) > CompressionOptions ｜ [仕様リファレンスへ戻る](../../../docs/System.IO.Compression/types/CompressionOptions.md)

# CompressionOptions コード例

`CompressionMode`・`CompressionLevel`・`FlushMode` の `#![no_std]` + `alloc` 対応 Panic-Free コード例です。

## compressionmode_usage

[仕様を見る](../../../docs/System.IO.Compression/types/CompressionOptions.md#compressionmode)

```rust
use alloc::vec::Vec;
use dotrs::System::IO::Compression::{CompressionMode, GZipStream};
use dotrs::System::IO::Cursor;

fn describe_mode(mode: CompressionMode) -> &'static str {
    match mode {
        CompressionMode::Decompress => "展開モード",
        CompressionMode::Compress => "圧縮モード",
    }
}

fn open_default_mode() -> (GZipStream<Cursor<Vec<u8>>>, &'static str) {
    let mode = CompressionMode::default();
    let stream = GZipStream::new(Cursor::new(Vec::new()), mode);
    (stream, describe_mode(mode))
}
```

## compressionlevel_to_deflate_level

[仕様を見る](../../../docs/System.IO.Compression/types/CompressionOptions.md#compressionlevel_to_deflate_level)

```rust
use dotrs::System::IO::Compression::CompressionLevel;

const NO_COMP: u8 = CompressionLevel::NoCompression.to_deflate_level();
const FAST: u8 = CompressionLevel::Fastest.to_deflate_level();
const OPTIMAL: u8 = CompressionLevel::Optimal.to_deflate_level();
const SMALLEST: u8 = CompressionLevel::SmallestSize.to_deflate_level();
const CLAMPED_LOW: u8 = CompressionLevel::Level(-10).to_deflate_level();
const CLAMPED_HIGH: u8 = CompressionLevel::Level(100).to_deflate_level();

fn deflate_level_table() -> [u8; 6] {
    [NO_COMP, FAST, OPTIMAL, SMALLEST, CLAMPED_LOW, CLAMPED_HIGH]
}
```

## compressionlevel_to_zstd_level

[仕様を見る](../../../docs/System.IO.Compression/types/CompressionOptions.md#compressionlevel_to_zstd_level)

```rust
use dotrs::System::IO::Compression::CompressionLevel;

const FAST_ZSTD: i32 = CompressionLevel::Fastest.to_zstd_level();
const OPTIMAL_ZSTD: i32 = CompressionLevel::Optimal.to_zstd_level();
const SMALLEST_ZSTD: i32 = CompressionLevel::SmallestSize.to_zstd_level();
const CUSTOM_ZSTD: i32 = CompressionLevel::Level(11).to_zstd_level();
const CLAMPED_LOW: i32 = CompressionLevel::Level(0).to_zstd_level();
const CLAMPED_HIGH: i32 = CompressionLevel::Level(100).to_zstd_level();

fn zstd_level_table() -> [i32; 6] {
    [
        FAST_ZSTD,
        OPTIMAL_ZSTD,
        SMALLEST_ZSTD,
        CUSTOM_ZSTD,
        CLAMPED_LOW,
        CLAMPED_HIGH,
    ]
}
```

## flushmode_usage

[仕様を見る](../../../docs/System.IO.Compression/types/CompressionOptions.md#flushmode)

```rust
use alloc::vec::Vec;
use dotrs::System::IO::Compression::{
    CompressionLevel, CompressionResult, FlushMode, GZipEncoder,
};

fn encode_streamed_parts(parts: &[&[u8]]) -> CompressionResult<Vec<u8>> {
    let mut encoder = GZipEncoder::new(CompressionLevel::Optimal);
    let mut out = Vec::new();
    for &part in parts {
        let _ = encoder.encode_step(part, &mut out, FlushMode::None)?;
    }
    let _ = encoder.encode_step(&[], &mut out, FlushMode::Sync)?;
    let _ = encoder.encode_step(&[], &mut out, FlushMode::Finish)?;
    Ok(out)
}
```
