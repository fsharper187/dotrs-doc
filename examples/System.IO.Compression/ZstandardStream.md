[サンプル集トップ](../index.md) > [System.IO.Compression](./index.md) > ZstandardStream ｜ [仕様リファレンスへ戻る](../../docs/System.IO.Compression/ZstandardStream.md)

# ZstandardStream コード例

## new

[仕様を見る](../../docs/System.IO.Compression/ZstandardStream.md#new)

```rust
use alloc::vec::Vec;
use dotrs::System::IO::Compression::{CompressionMode, CompressionResult, ZstandardStream};
use dotrs::System::IO::{Cursor, Read, Write};

fn roundtrip_default(input: &[u8]) -> CompressionResult<Vec<u8>> {
    let mut enc = ZstandardStream::new(Cursor::new(Vec::new()), CompressionMode::Compress);
    enc.write_all(input)?;
    let compressed = enc.finish()?.into_inner();

    let mut dec = ZstandardStream::new(Cursor::new(compressed), CompressionMode::Decompress);
    let mut output = Vec::new();
    dec.read_to_end(&mut output)?;
    Ok(output)
}
```

## with_level

[仕様を見る](../../docs/System.IO.Compression/ZstandardStream.md#with_level)

```rust
use alloc::vec::Vec;
use dotrs::System::IO::Compression::{CompressionLevel, CompressionResult, ZstandardStream};
use dotrs::System::IO::{Cursor, Write};

fn compress_chunked_level5(payload: &[u8]) -> CompressionResult<Vec<u8>> {
    let mut enc = ZstandardStream::with_level(Cursor::new(Vec::new()), CompressionLevel::Level(5));
    for chunk in payload.chunks(137) {
        enc.write_all(chunk)?;
    }
    enc.flush()?;
    Ok(enc.finish()?.into_inner())
}
```

## with_encoder_options

[仕様を見る](../../docs/System.IO.Compression/ZstandardStream.md#with_encoder_options)

```rust
use alloc::vec::Vec;
use dotrs::System::IO::Compression::{
    CompressionLevel, CompressionResult, ZstandardStream, ZstdEncoderOptions,
};
use dotrs::System::IO::{Cursor, Write};

fn compress_with_checksum(payload: &[u8]) -> CompressionResult<Vec<u8>> {
    let opts = ZstdEncoderOptions::new()
        .with_level(CompressionLevel::Level(6))
        .with_checksum(true)
        .with_window_log(Some(18))
        .with_pledged_size(Some(payload.len() as u64));
    let mut enc = ZstandardStream::with_encoder_options(Cursor::new(Vec::new()), opts);
    enc.write_all(payload)?;
    Ok(enc.finish()?.into_inner())
}
```

## with_decoder_options

[仕様を見る](../../docs/System.IO.Compression/ZstandardStream.md#with_decoder_options)

```rust
use alloc::vec::Vec;
use dotrs::System::IO::Compression::{CompressionResult, ZstandardStream, ZstdDecoderOptions};
use dotrs::System::IO::{Cursor, Read};

fn decompress_safely(compressed: &[u8]) -> CompressionResult<Vec<u8>> {
    let opts = ZstdDecoderOptions::new()
        .with_max_window_size(1024 * 1024)
        .with_max_output_size(Some(4 * 1024 * 1024));
    let mut dec = ZstandardStream::with_decoder_options(Cursor::new(compressed), opts);
    let mut out = Vec::new();
    dec.read_to_end(&mut out)?;
    Ok(out)
}
```

## with_dictionary

[仕様を見る](../../docs/System.IO.Compression/ZstandardStream.md#with_dictionary)

```rust
use alloc::vec::Vec;
use dotrs::System::IO::Compression::{
    CompressionLevel, CompressionMode, CompressionResult, ZstandardStream, ZstdDictionary,
};
use dotrs::System::IO::{Cursor, Read, Write};

fn stream_roundtrip_with_dict(
    payload: &[u8],
    samples: &[&[u8]],
) -> CompressionResult<Vec<u8>> {
    let dict = ZstdDictionary::train(samples, 4096)?;

    let mut enc = ZstandardStream::with_dictionary(
        Cursor::new(Vec::new()),
        CompressionMode::Compress,
        CompressionLevel::Level(6),
        dict.clone(),
    );
    enc.write_all(payload)?;
    let compressed = enc.finish()?.into_inner();

    let mut dec = ZstandardStream::with_dictionary(
        Cursor::new(compressed),
        CompressionMode::Decompress,
        CompressionLevel::Level(6),
        dict,
    );
    let mut decoded = Vec::new();
    dec.read_to_end(&mut decoded)?;
    Ok(decoded)
}
```

## into_inner

[仕様を見る](../../docs/System.IO.Compression/ZstandardStream.md#into_inner)

```rust
use alloc::vec::Vec;
use dotrs::System::IO::Compression::{CompressionMode, ZstandardStream};
use dotrs::System::IO::Cursor;

fn unwrap_stream_without_finish(raw: Vec<u8>) -> Vec<u8> {
    let stream = ZstandardStream::new(Cursor::new(raw), CompressionMode::Decompress);
    let cursor = stream.into_inner();
    cursor.into_inner()
}
```

## get_ref

[仕様を見る](../../docs/System.IO.Compression/ZstandardStream.md#get_ref)

```rust
use alloc::vec::Vec;
use dotrs::System::IO::Compression::{CompressionLevel, ZstandardStream};
use dotrs::System::IO::Cursor;

fn written_len(stream: &ZstandardStream<Cursor<Vec<u8>>>) -> usize {
    stream.get_ref().get_ref().len()
}

fn demo_get_ref() -> usize {
    let stream = ZstandardStream::with_level(Cursor::new(Vec::new()), CompressionLevel::Fastest);
    written_len(&stream)
}
```

## get_mut

[仕様を見る](../../docs/System.IO.Compression/ZstandardStream.md#get_mut)

```rust
use alloc::vec::Vec;
use dotrs::System::IO::Compression::{CompressionMode, ZstandardStream};
use dotrs::System::IO::Cursor;

fn rewind_inner_cursor(stream: &mut ZstandardStream<Cursor<Vec<u8>>>) {
    stream.get_mut().set_position(0);
}

fn demo_get_mut(data: Vec<u8>) {
    let mut stream = ZstandardStream::new(Cursor::new(data), CompressionMode::Decompress);
    rewind_inner_cursor(&mut stream);
}
```

## finish

[仕様を見る](../../docs/System.IO.Compression/ZstandardStream.md#finish)

```rust
use alloc::vec::Vec;
use dotrs::System::IO::Compression::{
    CompressionErrorKind, CompressionLevel, CompressionMode, CompressionResult, ZstandardStream,
};
use dotrs::System::IO::{Cursor, Write};

fn compress_and_finish(payload: &[u8]) -> CompressionResult<Vec<u8>> {
    let mut enc = ZstandardStream::with_level(Cursor::new(Vec::new()), CompressionLevel::Level(4));
    enc.write_all(payload)?;
    let cursor = enc.finish()?;
    Ok(cursor.into_inner())
}

fn reject_finish_on_decompress() -> bool {
    let dec = ZstandardStream::new(Cursor::new(Vec::<u8>::new()), CompressionMode::Decompress);
    matches!(
        dec.finish(),
        Err(ref err) if err.kind() == CompressionErrorKind::InvalidParameter
    )
}
```

## finish_async

[仕様を見る](../../docs/System.IO.Compression/ZstandardStream.md#finish_async)

```rust
use alloc::vec::Vec;
use dotrs::System::IO::Compression::{
    CompressionLevel, CompressionMode, CompressionResult, ZstandardStream, ZstdEncoderOptions,
};
use dotrs::System::IO::{AsyncRead, AsyncWrite, Cursor};
use dotrs::System::Threading::block_on;

fn async_roundtrip(payload: &[u8]) -> CompressionResult<Vec<u8>> {
    block_on(async {
        let opts = ZstdEncoderOptions::new()
            .with_level(CompressionLevel::Level(7))
            .with_checksum(true);
        let mut enc = ZstandardStream::with_encoder_options(Cursor::new(Vec::new()), opts);
        enc.write_all_async(payload).await?;
        enc.flush_async().await?;
        let compressed = enc.finish_async().await?.into_inner();

        let mut dec = ZstandardStream::new(Cursor::new(compressed), CompressionMode::Decompress);
        let mut out = Vec::new();
        dec.read_to_end_async(&mut out).await?;
        Ok(out)
    })
}
```

## zstd_compress

[仕様を見る](../../docs/System.IO.Compression/ZstandardStream.md#zstd_compress)

```rust
use alloc::vec::Vec;
use dotrs::System::IO::Compression::{CompressionLevel, CompressionResult, zstd_compress};

fn compress_oneshot(data: &[u8]) -> CompressionResult<Vec<u8>> {
    zstd_compress(data, CompressionLevel::Optimal)
}
```

## zstd_decompress

[仕様を見る](../../docs/System.IO.Compression/ZstandardStream.md#zstd_decompress)

```rust
use alloc::vec::Vec;
use dotrs::System::IO::Compression::{CompressionResult, zstd_decompress};

fn decompress_oneshot(compressed: &[u8]) -> CompressionResult<Vec<u8>> {
    zstd_decompress(compressed)
}
```

## zstd_compress_with_dict

[仕様を見る](../../docs/System.IO.Compression/ZstandardStream.md#zstd_compress_with_dict)

```rust
use alloc::vec::Vec;
use dotrs::System::IO::Compression::{
    CompressionLevel, CompressionResult, ZstdDictionary, zstd_compress_with_dict,
};

fn compress_record(
    record: &[u8],
    dict: &ZstdDictionary,
) -> CompressionResult<Vec<u8>> {
    zstd_compress_with_dict(record, CompressionLevel::Level(6), dict)
}
```

## zstd_decompress_with_dict

[仕様を見る](../../docs/System.IO.Compression/ZstandardStream.md#zstd_decompress_with_dict)

```rust
use alloc::vec::Vec;
use dotrs::System::IO::Compression::{
    CompressionResult, ZstdDictionary, zstd_decompress_with_dict,
};

fn decompress_record(
    compressed: &[u8],
    dict: &ZstdDictionary,
) -> CompressionResult<Vec<u8>> {
    zstd_decompress_with_dict(compressed, dict)
}
```
