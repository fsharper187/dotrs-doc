[サンプル集トップ](../index.md) > [System.IO.Compression](./index.md) > GZipStream ｜ [仕様リファレンスへ戻る](../../docs/System.IO.Compression/GZipStream.md)

# GZipStream コード例

`GZipStream<S>` および自由関数 `gzip_compress` / `gzip_decompress` の `#![no_std]` + `alloc` 対応 Panic-Free コード例です。`dotrs::System::IO::Compression` は `dotrs::prelude` に含まれないため明示的に `use` します。

## new

[仕様を見る](../../docs/System.IO.Compression/GZipStream.md#new)

```rust
use alloc::vec::Vec;
use dotrs::System::IO::Compression::{
    CompressionMode, CompressionResult, GZipStream,
};
use dotrs::System::IO::{Cursor, Read, Write};

fn roundtrip_default(input: &[u8]) -> CompressionResult<Vec<u8>> {
    let mut encoder = GZipStream::new(Cursor::new(Vec::new()), CompressionMode::Compress);
    encoder.write_all(input)?;
    let compressed = encoder.finish()?.into_inner();

    let mut decoder = GZipStream::new(Cursor::new(compressed), CompressionMode::Decompress);
    let mut output = Vec::new();
    decoder.read_to_end(&mut output)?;
    Ok(output)
}
```

## with_level

[仕様を見る](../../docs/System.IO.Compression/GZipStream.md#with_level)

```rust
use alloc::vec::Vec;
use dotrs::System::IO::Compression::{CompressionLevel, CompressionResult, GZipStream};
use dotrs::System::IO::{Cursor, Write};

fn compress_smallest(input: &[u8]) -> CompressionResult<Vec<u8>> {
    let mut encoder = GZipStream::with_level(Cursor::new(Vec::new()), CompressionLevel::SmallestSize);
    encoder.write_all(input)?;
    Ok(encoder.finish()?.into_inner())
}
```

## with_header

[仕様を見る](../../docs/System.IO.Compression/GZipStream.md#with_header)

```rust
use alloc::vec::Vec;
use dotrs::System::IO::Compression::{
    CompressionLevel, CompressionResult, GZipHeader, GZipStream,
};
use dotrs::System::IO::{Cursor, Write};
use dotrs::System::UtcDateTime;

fn compress_with_metadata(input: &[u8]) -> CompressionResult<Vec<u8>> {
    let mut header = GZipHeader::new()
        .with_file_name("report.txt")
        .with_comment("monthly archive")
        .with_modified_time(Some(UtcDateTime::from_unix_secs(1_735_689_600)))
        .with_header_crc(true);
    header.os = 3;

    let mut encoder =
        GZipStream::with_header(Cursor::new(Vec::new()), CompressionLevel::Optimal, header);
    encoder.write_all(input)?;
    Ok(encoder.finish()?.into_inner())
}
```

## header

[仕様を見る](../../docs/System.IO.Compression/GZipStream.md#header)

```rust
use alloc::string::String;
use alloc::vec::Vec;
use dotrs::System::IO::Compression::{
    CompressionLevel, CompressionMode, CompressionResult, GZipHeader, GZipStream,
};
use dotrs::System::IO::{Cursor, Read, Write};

fn inspect_roundtrip_file_name(input: &[u8]) -> CompressionResult<Option<String>> {
    let header = GZipHeader::new().with_file_name("payload.bin");
    let mut encoder =
        GZipStream::with_header(Cursor::new(Vec::new()), CompressionLevel::Fastest, header);
    let _set_name = encoder.header().and_then(|h| h.file_name.as_deref());
    encoder.write_all(input)?;
    let encoded = encoder.finish()?.into_inner();

    let mut decoder = GZipStream::new(Cursor::new(encoded), CompressionMode::Decompress);
    let mut decoded = Vec::new();
    decoder.read_to_end(&mut decoded)?;
    Ok(decoder.header().and_then(|h| h.file_name.clone()))
}
```

## into_inner

[仕様を見る](../../docs/System.IO.Compression/GZipStream.md#into_inner)

```rust
use alloc::vec::Vec;
use dotrs::System::IO::Compression::{CompressionMode, CompressionResult, GZipStream};
use dotrs::System::IO::{Cursor, Read};

fn decompress_and_reclaim_cursor(gzip_bytes: Vec<u8>) -> CompressionResult<(Vec<u8>, u64)> {
    let mut decoder = GZipStream::new(Cursor::new(gzip_bytes), CompressionMode::Decompress);
    let mut out = Vec::new();
    decoder.read_to_end(&mut out)?;
    let cursor = decoder.into_inner();
    let end_pos = cursor.position();
    Ok((out, end_pos))
}
```

## get_ref

[仕様を見る](../../docs/System.IO.Compression/GZipStream.md#get_ref)

```rust
use alloc::vec::Vec;
use dotrs::System::IO::Compression::{CompressionMode, GZipStream};
use dotrs::System::IO::Cursor;

fn current_compressed_len(stream: &GZipStream<Cursor<Vec<u8>>>) -> usize {
    stream.get_ref().get_ref().len()
}

fn check_initial_len() -> usize {
    let stream = GZipStream::new(Cursor::new(Vec::new()), CompressionMode::Compress);
    current_compressed_len(&stream)
}
```

## get_mut

[仕様を見る](../../docs/System.IO.Compression/GZipStream.md#get_mut)

```rust
use alloc::vec::Vec;
use dotrs::System::IO::Compression::{CompressionMode, GZipStream};
use dotrs::System::IO::Cursor;

fn reserve_output_capacity(stream: &mut GZipStream<Cursor<Vec<u8>>>, extra: usize) {
    stream.get_mut().get_mut().reserve(extra);
}

fn prepare_stream() -> GZipStream<Cursor<Vec<u8>>> {
    let mut stream = GZipStream::new(Cursor::new(Vec::new()), CompressionMode::Compress);
    reserve_output_capacity(&mut stream, 4096);
    stream
}
```

## finish

[仕様を見る](../../docs/System.IO.Compression/GZipStream.md#finish)

```rust
use alloc::vec::Vec;
use dotrs::System::IO::Compression::{
    CompressionErrorKind, CompressionLevel, CompressionMode, CompressionResult, GZipStream,
};
use dotrs::System::IO::{Cursor, Write};

fn compress_and_finish(input: &[u8]) -> CompressionResult<Vec<u8>> {
    let mut stream = GZipStream::with_level(Cursor::new(Vec::new()), CompressionLevel::Optimal);
    stream.write_all(input)?;
    let cursor = stream.finish()?;
    Ok(cursor.into_inner())
}

fn finish_on_decompress_is_rejected() -> bool {
    let stream = GZipStream::new(Cursor::new(Vec::<u8>::new()), CompressionMode::Decompress);
    match stream.finish() {
        Err(err) => err.kind() == CompressionErrorKind::InvalidParameter,
        Ok(_) => false,
    }
}
```

## finish_async

[仕様を見る](../../docs/System.IO.Compression/GZipStream.md#finish_async)

```rust
use alloc::vec::Vec;
use dotrs::System::IO::Compression::{
    CompressionLevel, CompressionResult, GZipHeader, GZipStream,
};
use dotrs::System::IO::{AsyncWrite, Cursor};

async fn compress_async(input: &[u8]) -> CompressionResult<Vec<u8>> {
    let header = GZipHeader::new()
        .with_file_name("async.dat")
        .with_header_crc(true);
    let mut stream =
        GZipStream::with_header(Cursor::new(Vec::new()), CompressionLevel::Fastest, header);
    stream.write_all_async(input).await?;
    stream.flush_async().await?;
    let cursor = stream.finish_async().await?;
    Ok(cursor.into_inner())
}
```

## gzip_compress

[仕様を見る](../../docs/System.IO.Compression/GZipStream.md#gzip_compress)

```rust
use alloc::vec::Vec;
use dotrs::System::IO::Compression::{CompressionLevel, CompressionResult, gzip_compress};

fn compress_slice(data: &[u8]) -> CompressionResult<Vec<u8>> {
    gzip_compress(data, CompressionLevel::Optimal)
}
```

## gzip_decompress

[仕様を見る](../../docs/System.IO.Compression/GZipStream.md#gzip_decompress)

```rust
use alloc::vec::Vec;
use dotrs::System::IO::Compression::{
    CompressionErrorKind, CompressionLevel, CompressionResult, gzip_compress, gzip_decompress,
};

fn decompress_concatenated(a: &[u8], b: &[u8]) -> CompressionResult<Vec<u8>> {
    let m1 = gzip_compress(a, CompressionLevel::Fastest)?;
    let m2 = gzip_compress(b, CompressionLevel::Optimal)?;
    let mut joined = Vec::with_capacity(m1.len() + m2.len());
    joined.extend_from_slice(&m1);
    joined.extend_from_slice(&m2);
    gzip_decompress(&joined)
}

fn empty_input_returns_eof() -> bool {
    match gzip_decompress(&[]) {
        Err(err) => err.kind() == CompressionErrorKind::UnexpectedEof,
        Ok(_) => false,
    }
}
```

## sync_io

[仕様を見る](../../docs/System.IO.Compression/GZipStream.md#トレイト実装の詳細)

```rust
use alloc::vec::Vec;
use dotrs::System::IO::Compression::{CompressionLevel, CompressionMode, CompressionResult, GZipStream};
use dotrs::System::IO::{Cursor, Read, Write};

fn sync_stream_chunks(first: &[u8], second: &[u8]) -> CompressionResult<Vec<u8>> {
    let mut writer = GZipStream::with_level(Cursor::new(Vec::new()), CompressionLevel::Optimal);
    writer.write_all(first)?;
    writer.flush()?;
    writer.write_all(second)?;
    let compressed = writer.finish()?.into_inner();

    let mut reader = GZipStream::new(Cursor::new(compressed), CompressionMode::Decompress);
    let mut out = Vec::new();
    let mut buf = [0u8; 256];
    loop {
        let n = reader.read(&mut buf)?;
        if n == 0 {
            break;
        }
        if let Some(chunk) = buf.get(..n) {
            out.extend_from_slice(chunk);
        }
    }
    Ok(out)
}
```

## async_io

[仕様を見る](../../docs/System.IO.Compression/GZipStream.md#トレイト実装の詳細)

```rust
use alloc::vec::Vec;
use dotrs::System::IO::Compression::{CompressionLevel, CompressionMode, CompressionResult, GZipStream};
use dotrs::System::IO::{AsyncRead, AsyncWrite, Cursor};
use dotrs::System::Threading::block_on;

fn run_async_roundtrip(payload: &[u8]) -> CompressionResult<Vec<u8>> {
    block_on(async {
        let mut writer = GZipStream::with_level(Cursor::new(Vec::new()), CompressionLevel::Fastest);
        writer.write_all_async(payload).await?;
        writer.flush_async().await?;
        let compressed = writer.finish_async().await?.into_inner();

        let mut reader = GZipStream::new(Cursor::new(compressed), CompressionMode::Decompress);
        let mut restored = Vec::new();
        reader.read_to_end_async(&mut restored).await?;
        Ok(restored)
    })
}
```
