[サンプル集トップ](../../index.md) > [System.IO.Compression](../index.md) > GZipTypes ｜ [仕様リファレンスへ戻る](../../../docs/System.IO.Compression/types/GZipTypes.md)

# GZipTypes コード例

`GZipHeader`・`GZipEncoder`・`GZipDecoder` の `#![no_std]` + `alloc` 対応 Panic-Free コード例です。

## gzipheader_new

[仕様を見る](../../../docs/System.IO.Compression/types/GZipTypes.md#gzipheader_new)

```rust
use dotrs::System::IO::Compression::GZipHeader;

const DEFAULT_HEADER: GZipHeader = GZipHeader::new();

fn build_unix_header() -> GZipHeader {
    let mut header = DEFAULT_HEADER.clone();
    header.os = 3;
    header.extra_flags = 2;
    header
}
```

## gzipheader_with_file_name

[仕様を見る](../../../docs/System.IO.Compression/types/GZipTypes.md#gzipheader_with_file_name)

```rust
use dotrs::System::IO::Compression::GZipHeader;

fn header_with_name() -> GZipHeader {
    GZipHeader::new().with_file_name("report_日本語.txt")
}
```

## gzipheader_with_comment

[仕様を見る](../../../docs/System.IO.Compression/types/GZipTypes.md#gzipheader_with_comment)

```rust
use dotrs::System::IO::Compression::GZipHeader;

fn header_with_note() -> GZipHeader {
    GZipHeader::new().with_comment("RFC 1952 backup metadata")
}
```

## gzipheader_with_modified_time

[仕様を見る](../../../docs/System.IO.Compression/types/GZipTypes.md#gzipheader_with_modified_time)

```rust
use dotrs::System::IO::Compression::GZipHeader;
use dotrs::System::UtcDateTime;

const STAMPED_HEADER: GZipHeader =
    GZipHeader::new().with_modified_time(Some(UtcDateTime::from_unix_secs(1_735_689_600)));

fn timestamp_is_present() -> bool {
    STAMPED_HEADER.modified_time.is_some()
}
```

## gzipheader_with_extra

[仕様を見る](../../../docs/System.IO.Compression/types/GZipTypes.md#gzipheader_with_extra)

```rust
use alloc::vec;
use dotrs::System::IO::Compression::GZipHeader;

fn header_with_fextra() -> GZipHeader {
    GZipHeader::new().with_extra(vec![0x41, 0x42, 0x02, 0x00, 0xDE, 0xAD])
}
```

## gzipheader_with_header_crc

[仕様を見る](../../../docs/System.IO.Compression/types/GZipTypes.md#gzipheader_with_header_crc)

```rust
use dotrs::System::IO::Compression::GZipHeader;

const CRC_HEADER: GZipHeader = GZipHeader::new().with_header_crc(true);

fn is_fhcrc_enabled() -> bool {
    CRC_HEADER.has_header_crc
}
```

## gzipencoder_new

[仕様を見る](../../../docs/System.IO.Compression/types/GZipTypes.md#gzipencoder_new)

```rust
use alloc::vec::Vec;
use dotrs::System::IO::Compression::{
    CompressionLevel, CompressionResult, FlushMode, GZipEncoder,
};

fn encode_fast(input: &[u8]) -> CompressionResult<Vec<u8>> {
    let mut encoder = GZipEncoder::new(CompressionLevel::Fastest);
    let mut out = Vec::new();
    let _ = encoder.encode_step(input, &mut out, FlushMode::Finish)?;
    Ok(out)
}
```

## gzipencoder_with_header

[仕様を見る](../../../docs/System.IO.Compression/types/GZipTypes.md#gzipencoder_with_header)

```rust
use alloc::vec::Vec;
use dotrs::System::IO::Compression::{
    CompressionLevel, CompressionResult, FlushMode, GZipEncoder, GZipHeader,
};

fn encode_named(name: &str, input: &[u8]) -> CompressionResult<Vec<u8>> {
    let header = GZipHeader::new()
        .with_file_name(name)
        .with_header_crc(true);
    let mut encoder = GZipEncoder::with_header(CompressionLevel::Optimal, header);
    let mut out = Vec::new();
    let _ = encoder.encode_step(input, &mut out, FlushMode::Finish)?;
    Ok(out)
}
```

## gzipencoder_header

[仕様を見る](../../../docs/System.IO.Compression/types/GZipTypes.md#gzipencoder_header)

```rust
use alloc::string::String;
use dotrs::System::IO::Compression::{CompressionLevel, GZipEncoder, GZipHeader};

fn configured_extra_flags() -> (u8, Option<String>) {
    let encoder = GZipEncoder::new(CompressionLevel::SmallestSize);
    let xfl = encoder.header().extra_flags;
    let custom = GZipEncoder::with_header(CompressionLevel::Optimal, GZipHeader::new());
    let name = custom.header().file_name.clone();
    (xfl, name)
}
```

## gzipencoder_reset

[仕様を見る](../../../docs/System.IO.Compression/types/GZipTypes.md#gzipencoder_reset)

```rust
use alloc::vec::Vec;
use dotrs::System::IO::Compression::{
    CompressionLevel, CompressionResult, FlushMode, GZipEncoder,
};

fn encode_two_members(first: &[u8], second: &[u8]) -> CompressionResult<Vec<u8>> {
    let mut encoder = GZipEncoder::new(CompressionLevel::NoCompression);
    let mut out = Vec::new();
    let _ = encoder.encode_step(first, &mut out, FlushMode::Finish)?;
    encoder.reset();
    let _ = encoder.encode_step(second, &mut out, FlushMode::Finish)?;
    Ok(out)
}
```

## gzipencoder_is_finished

[仕様を見る](../../../docs/System.IO.Compression/types/GZipTypes.md#gzipencoder_is_finished)

```rust
use alloc::vec::Vec;
use dotrs::System::IO::Compression::{
    CompressionLevel, CompressionResult, FlushMode, GZipEncoder,
};

fn check_finish_flag(input: &[u8]) -> CompressionResult<(bool, bool)> {
    let mut encoder = GZipEncoder::new(CompressionLevel::Optimal);
    let mut out = Vec::new();
    let _ = encoder.encode_step(input, &mut out, FlushMode::Sync)?;
    let before = encoder.is_finished();
    let _ = encoder.encode_step(&[], &mut out, FlushMode::Finish)?;
    let after = encoder.is_finished();
    Ok((before, after))
}
```

## gzipencoder_encode_step

[仕様を見る](../../../docs/System.IO.Compression/types/GZipTypes.md#gzipencoder_encode_step)

```rust
use alloc::vec::Vec;
use dotrs::System::IO::Compression::{
    CompressionLevel, CompressionResult, FlushMode, GZipEncoder,
};

fn encode_in_two_chunks(part1: &[u8], part2: &[u8]) -> CompressionResult<Vec<u8>> {
    let mut encoder = GZipEncoder::new(CompressionLevel::Optimal);
    let mut out = Vec::new();
    let _ = encoder.encode_step(part1, &mut out, FlushMode::None)?;
    let _ = encoder.encode_step(part2, &mut out, FlushMode::Sync)?;
    let _ = encoder.encode_step(&[], &mut out, FlushMode::Finish)?;
    Ok(out)
}
```

## gzipdecoder_new

[仕様を見る](../../../docs/System.IO.Compression/types/GZipTypes.md#gzipdecoder_new)

```rust
use dotrs::System::IO::Compression::GZipDecoder;

fn create_decoder() -> GZipDecoder {
    GZipDecoder::new()
}
```

## gzipdecoder_reset

[仕様を見る](../../../docs/System.IO.Compression/types/GZipTypes.md#gzipdecoder_reset)

```rust
use alloc::vec::Vec;
use dotrs::System::IO::Compression::{CompressionResult, GZipDecoder};

fn decode_twice(first: &[u8], second: &[u8]) -> CompressionResult<(Vec<u8>, Vec<u8>)> {
    let mut decoder = GZipDecoder::new();
    let mut out1 = Vec::new();
    let _ = decoder.decode_step(first, &mut out1, true)?;
    decoder.reset();
    let mut out2 = Vec::new();
    let _ = decoder.decode_step(second, &mut out2, true)?;
    Ok((out1, out2))
}
```

## gzipdecoder_header

[仕様を見る](../../../docs/System.IO.Compression/types/GZipTypes.md#gzipdecoder_header)

```rust
use alloc::string::String;
use alloc::vec::Vec;
use dotrs::System::IO::Compression::{CompressionResult, GZipDecoder};

fn read_member_file_name(gzip_bytes: &[u8]) -> CompressionResult<Option<String>> {
    let mut decoder = GZipDecoder::new();
    let mut out = Vec::new();
    let _ = decoder.decode_step(gzip_bytes, &mut out, true)?;
    Ok(decoder.header().and_then(|h| h.file_name.clone()))
}
```

## gzipdecoder_member_count

[仕様を見る](../../../docs/System.IO.Compression/types/GZipTypes.md#gzipdecoder_member_count)

```rust
use alloc::vec::Vec;
use dotrs::System::IO::Compression::{CompressionResult, GZipDecoder};

fn count_members(gzip_bytes: &[u8]) -> CompressionResult<usize> {
    let mut decoder = GZipDecoder::new();
    let mut out = Vec::new();
    let _ = decoder.decode_step(gzip_bytes, &mut out, true)?;
    Ok(decoder.member_count())
}
```

## gzipdecoder_is_finished

[仕様を見る](../../../docs/System.IO.Compression/types/GZipTypes.md#gzipdecoder_is_finished)

```rust
use alloc::vec::Vec;
use dotrs::System::IO::Compression::{CompressionResult, GZipDecoder};

fn decode_until_finished(gzip_bytes: &[u8]) -> CompressionResult<(Vec<u8>, bool)> {
    let mut decoder = GZipDecoder::new();
    let mut out = Vec::new();
    let _ = decoder.decode_step(gzip_bytes, &mut out, false)?;
    let _ = decoder.decode_step(&[], &mut out, true)?;
    Ok((out, decoder.is_finished()))
}
```

## gzipdecoder_decode_step

[仕様を見る](../../../docs/System.IO.Compression/types/GZipTypes.md#gzipdecoder_decode_step)

```rust
use alloc::vec::Vec;
use dotrs::System::IO::Compression::{
    CompressionError, CompressionErrorKind, CompressionResult, GZipDecoder,
};

fn decode_one_byte_at_a_time(data: &[u8]) -> CompressionResult<(Vec<u8>, usize)> {
    let mut decoder = GZipDecoder::new();
    let mut out = Vec::new();
    for (idx, &byte) in data.iter().enumerate() {
        let eof = idx + 1 == data.len();
        let (_, finished) = decoder.decode_step(&[byte], &mut out, eof)?;
        if finished {
            return Ok((out, decoder.member_count()));
        }
    }
    let (_, finished) = decoder.decode_step(&[], &mut out, true)?;
    if !finished {
        return Err(CompressionError::new(
            CompressionErrorKind::UnexpectedEof,
            "1 バイト分割デコードが終端まで完了しませんでした",
        ));
    }
    Ok((out, decoder.member_count()))
}
```
