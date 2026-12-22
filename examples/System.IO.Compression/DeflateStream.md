[サンプル集トップ](../index.md) > [System.IO.Compression](./index.md) > DeflateStream ｜ [仕様リファレンスへ戻る](../../docs/System.IO.Compression/DeflateStream.md)

# DeflateStream コード例

`DeflateStream<S>` の全固有メソッド・トレイト実装メソッド、および一括関数 `deflate_compress` / `deflate_decompress` の `#![no_std]` + `alloc` 対応 Panic-Free コード例です。

## new
[仕様を見る](../../docs/System.IO.Compression/DeflateStream.md#new)

```rust
use alloc::vec::Vec;
use dotrs::System::IO::Compression::{
    CompressionMode, CompressionResult, DeflateStream,
};
use dotrs::System::IO::{Cursor, Read, Write};

fn new_example(input: &[u8]) -> CompressionResult<Vec<u8>> {
    let mut encoder = DeflateStream::new(Cursor::new(Vec::new()), CompressionMode::Compress);
    encoder.write_all(input)?;
    let compressed = encoder.finish()?.into_inner();

    let mut decoder = DeflateStream::new(Cursor::new(compressed), CompressionMode::Decompress);
    let mut restored = Vec::new();
    decoder.read_to_end(&mut restored)?;
    Ok(restored)
}
```

## with_level
[仕様を見る](../../docs/System.IO.Compression/DeflateStream.md#with_level)

```rust
use alloc::vec::Vec;
use dotrs::System::IO::Compression::{CompressionLevel, CompressionResult, DeflateStream};
use dotrs::System::IO::{Cursor, Write};

fn with_level_example(input: &[u8]) -> CompressionResult<(Vec<u8>, Vec<u8>)> {
    let mut stored = DeflateStream::with_level(Cursor::new(Vec::new()), CompressionLevel::NoCompression);
    stored.write_all(input)?;
    let raw_block = stored.finish()?.into_inner();

    let mut best = DeflateStream::with_level(Cursor::new(Vec::new()), CompressionLevel::SmallestSize);
    best.write_all(input)?;
    let tight_block = best.finish()?.into_inner();
    Ok((raw_block, tight_block))
}
```

## into_inner
[仕様を見る](../../docs/System.IO.Compression/DeflateStream.md#into_inner)

```rust
use alloc::vec::Vec;
use dotrs::System::IO::Compression::{CompressionMode, DeflateStream};
use dotrs::System::IO::{Cursor, IoResult, Read};

fn into_inner_example(compressed: Vec<u8>) -> IoResult<(Vec<u8>, u64)> {
    let mut decoder = DeflateStream::new(Cursor::new(compressed), CompressionMode::Decompress);
    let mut out = Vec::new();
    decoder.read_to_end(&mut out)?;
    let cursor = decoder.into_inner();
    Ok((out, cursor.position()))
}
```

## get_ref
[仕様を見る](../../docs/System.IO.Compression/DeflateStream.md#get_ref)

```rust
use alloc::vec::Vec;
use dotrs::System::IO::Compression::{CompressionLevel, DeflateStream};
use dotrs::System::IO::{Cursor, IoResult, Write};

fn get_ref_example(payload: &[u8]) -> IoResult<usize> {
    let mut encoder = DeflateStream::with_level(Cursor::new(Vec::new()), CompressionLevel::Fastest);
    encoder.write_all(payload)?;
    encoder.flush()?;
    Ok(encoder.get_ref().get_ref().len())
}
```

## get_mut
[仕様を見る](../../docs/System.IO.Compression/DeflateStream.md#get_mut)

```rust
use alloc::vec::Vec;
use dotrs::System::IO::Compression::{CompressionMode, DeflateStream};
use dotrs::System::IO::Cursor;

fn get_mut_example(data: Vec<u8>) -> u64 {
    let mut stream = DeflateStream::new(Cursor::new(data), CompressionMode::Decompress);
    let inner = stream.get_mut();
    inner.set_position(0);
    inner.position()
}
```

## finish
[仕様を見る](../../docs/System.IO.Compression/DeflateStream.md#finish)

```rust
use alloc::vec::Vec;
use dotrs::System::IO::Compression::{
    CompressionErrorKind, CompressionLevel, CompressionMode, CompressionResult, DeflateStream,
};
use dotrs::System::IO::{Cursor, Write};

fn finish_example(payload: &[u8]) -> CompressionResult<(Vec<u8>, bool)> {
    let mut enc = DeflateStream::with_level(Cursor::new(Vec::new()), CompressionLevel::Optimal);
    enc.write_all(payload)?;
    let encoded = enc.finish()?.into_inner();

    // 展開モードで finish を呼ぶと InvalidParameter になる
    let dec = DeflateStream::new(Cursor::new(Vec::new()), CompressionMode::Decompress);
    let is_invalid = matches!(
        dec.finish(),
        Err(err) if err.kind() == CompressionErrorKind::InvalidParameter
    );
    Ok((encoded, is_invalid))
}
```

## finish_async
[仕様を見る](../../docs/System.IO.Compression/DeflateStream.md#finish_async)

```rust
use alloc::vec::Vec;
use dotrs::System::IO::Compression::{CompressionLevel, CompressionResult, DeflateStream};
use dotrs::System::IO::{AsyncWrite, Cursor};
use dotrs::System::Threading::block_on;

fn finish_async_example(payload: &[u8]) -> CompressionResult<Vec<u8>> {
    block_on(async {
        let mut enc = DeflateStream::with_level(Cursor::new(Vec::new()), CompressionLevel::Optimal);
        enc.write_all_async(payload).await?;
        let cursor = enc.finish_async().await?;
        Ok(cursor.into_inner())
    })
}
```

## read
[仕様を見る](../../docs/System.IO.Compression/DeflateStream.md#read)

```rust
use alloc::vec::Vec;
use dotrs::System::IO::Compression::{CompressionMode, DeflateStream};
use dotrs::System::IO::{Cursor, IoResult, Read};

fn read_example(compressed: Vec<u8>) -> IoResult<Vec<u8>> {
    let mut dec = DeflateStream::new(Cursor::new(compressed), CompressionMode::Decompress);
    let mut buf = [0u8; 64];
    let mut out = Vec::new();
    loop {
        let n = dec.read(&mut buf)?;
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

## write
[仕様を見る](../../docs/System.IO.Compression/DeflateStream.md#write)

```rust
use alloc::vec::Vec;
use dotrs::System::IO::Compression::{CompressionLevel, CompressionResult, DeflateStream};
use dotrs::System::IO::{Cursor, Write};

fn write_example(first: &[u8], second: &[u8]) -> CompressionResult<Vec<u8>> {
    let mut enc = DeflateStream::with_level(Cursor::new(Vec::new()), CompressionLevel::Optimal);
    let _ = enc.write(first)?;
    let _ = enc.write(second)?;
    Ok(enc.finish()?.into_inner())
}
```

## flush
[仕様を見る](../../docs/System.IO.Compression/DeflateStream.md#flush)

```rust
use alloc::vec::Vec;
use dotrs::System::IO::Compression::{CompressionLevel, CompressionResult, DeflateStream};
use dotrs::System::IO::{Cursor, Write};

fn flush_example(part1: &[u8], part2: &[u8]) -> CompressionResult<(bool, Vec<u8>)> {
    let mut enc = DeflateStream::with_level(Cursor::new(Vec::new()), CompressionLevel::Optimal);
    enc.write_all(part1)?;
    enc.flush()?;
    let has_sync_marker = enc.get_ref().get_ref().ends_with(&[0x00, 0x00, 0xFF, 0xFF]);

    enc.write_all(part2)?;
    Ok((has_sync_marker, enc.finish()?.into_inner()))
}
```

## read_async
[仕様を見る](../../docs/System.IO.Compression/DeflateStream.md#read_async)

```rust
use alloc::vec::Vec;
use dotrs::System::IO::Compression::{CompressionMode, DeflateStream};
use dotrs::System::IO::{AsyncRead, Cursor, IoResult};
use dotrs::System::Threading::block_on;

fn read_async_example(compressed: Vec<u8>) -> IoResult<Vec<u8>> {
    block_on(async {
        let mut dec = DeflateStream::new(Cursor::new(compressed), CompressionMode::Decompress);
        let mut out = Vec::new();
        dec.read_to_end_async(&mut out).await?;
        Ok(out)
    })
}
```

## write_async
[仕様を見る](../../docs/System.IO.Compression/DeflateStream.md#write_async)

```rust
use alloc::vec::Vec;
use dotrs::System::IO::Compression::{CompressionLevel, CompressionResult, DeflateStream};
use dotrs::System::IO::{AsyncWrite, Cursor};
use dotrs::System::Threading::block_on;

fn write_async_example(data: &[u8]) -> CompressionResult<Vec<u8>> {
    block_on(async {
        let mut enc = DeflateStream::with_level(Cursor::new(Vec::new()), CompressionLevel::Fastest);
        enc.write_all_async(data).await?;
        Ok(enc.finish_async().await?.into_inner())
    })
}
```

## flush_async
[仕様を見る](../../docs/System.IO.Compression/DeflateStream.md#flush_async)

```rust
use alloc::vec::Vec;
use dotrs::System::IO::Compression::{CompressionMode, CompressionResult, DeflateStream};
use dotrs::System::IO::{AsyncWrite, Cursor};
use dotrs::System::Threading::block_on;

fn flush_async_example(chunk1: &[u8], chunk2: &[u8]) -> CompressionResult<Vec<u8>> {
    block_on(async {
        let mut enc = DeflateStream::new(Cursor::new(Vec::new()), CompressionMode::Compress);
        enc.write_all_async(chunk1).await?;
        enc.flush_async().await?;
        enc.write_all_async(chunk2).await?;
        Ok(enc.finish_async().await?.into_inner())
    })
}
```

## deflate_compress
[仕様を見る](../../docs/System.IO.Compression/DeflateStream.md#deflate_compress)

```rust
use alloc::vec::Vec;
use dotrs::System::IO::Compression::{CompressionLevel, CompressionResult, deflate_compress};

fn deflate_compress_example() -> CompressionResult<Vec<u8>> {
    let payload = b"dotrs Deflate compression! dotrs Deflate compression!";
    deflate_compress(payload, CompressionLevel::Optimal)
}
```

## deflate_decompress
[仕様を見る](../../docs/System.IO.Compression/DeflateStream.md#deflate_decompress)

```rust
use alloc::vec::Vec;
use dotrs::System::IO::Compression::{
    CompressionErrorKind, CompressionResult, deflate_decompress,
};

fn deflate_decompress_example() -> CompressionResult<(Vec<u8>, bool)> {
    // 固定ハフマン符号化された "Hello"
    let raw_hello = [0xF3u8, 0x48, 0xCD, 0xC9, 0xC9, 0x07, 0x00];
    let restored = deflate_decompress(&raw_hello)?;

    // 空入力は UnexpectedEof になる
    let empty_is_eof = matches!(
        deflate_decompress(&[]),
        Err(err) if err.kind() == CompressionErrorKind::UnexpectedEof
    );
    Ok((restored, empty_is_eof))
}
```
