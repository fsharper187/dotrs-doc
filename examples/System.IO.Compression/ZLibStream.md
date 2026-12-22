[サンプル集トップ](../index.md) > [System.IO.Compression](./index.md) > ZLibStream ｜ [仕様リファレンスへ戻る](../../docs/System.IO.Compression/ZLibStream.md)

# ZLibStream コード例

`ZLibStream<S>` の全固有メソッド・トレイト実装メソッド、および一括関数 `zlib_compress` / `zlib_decompress` の `#![no_std]` + `alloc` 対応 Panic-Free コード例です。

## new
[仕様を見る](../../docs/System.IO.Compression/ZLibStream.md#new)

```rust
use alloc::vec::Vec;
use dotrs::System::IO::Compression::{CompressionMode, CompressionResult, ZLibStream};
use dotrs::System::IO::{Cursor, Read, Write};

fn new_example(payload: &[u8]) -> CompressionResult<Vec<u8>> {
    let mut enc = ZLibStream::new(Cursor::new(Vec::new()), CompressionMode::Compress);
    enc.write_all(payload)?;
    let encoded = enc.finish()?.into_inner();

    let mut dec = ZLibStream::new(Cursor::new(encoded), CompressionMode::Decompress);
    let mut restored = Vec::new();
    dec.read_to_end(&mut restored)?;
    Ok(restored)
}
```

## with_level
[仕様を見る](../../docs/System.IO.Compression/ZLibStream.md#with_level)

```rust
use alloc::vec::Vec;
use dotrs::System::IO::Compression::{CompressionLevel, CompressionResult, ZLibStream};
use dotrs::System::IO::{Cursor, Write};

fn with_level_example(payload: &[u8]) -> CompressionResult<Vec<u8>> {
    let mut enc = ZLibStream::with_level(Cursor::new(Vec::new()), CompressionLevel::SmallestSize);
    enc.write_all(payload)?;
    Ok(enc.finish()?.into_inner())
}
```

## with_dictionary
[仕様を見る](../../docs/System.IO.Compression/ZLibStream.md#with_dictionary)

```rust
use alloc::vec::Vec;
use dotrs::System::IO::Compression::{Adler32, ZLibStream};
use dotrs::System::IO::{Cursor, IoResult, Read};

fn with_dictionary_example() -> IoResult<Vec<u8>> {
    let dict = b"HelloDict!";
    let dict_id = Adler32::hash_to_u32(dict).to_be_bytes();
    // CMF=0x78, FLG=0xBB (FDICT=1, 0x78BB % 31 == 0) + DICTID + 辞書参照 Deflate + Adler-32
    let mut stream_bytes = Vec::new();
    stream_bytes.extend_from_slice(&[0x78u8, 0xBB]);
    stream_bytes.extend_from_slice(&dict_id);
    stream_bytes.extend_from_slice(&[0x43u8, 0xB0, 0x00]);
    stream_bytes.extend_from_slice(&dict_id);

    let mut dec = ZLibStream::with_dictionary(Cursor::new(stream_bytes), dict);
    let mut restored = Vec::new();
    dec.read_to_end(&mut restored)?;
    Ok(restored) // b"HelloDict!"
}
```

## adler32
[仕様を見る](../../docs/System.IO.Compression/ZLibStream.md#adler32)

```rust
use alloc::vec::Vec;
use dotrs::System::IO::Compression::{CompressionLevel, CompressionMode, CompressionResult, ZLibStream};
use dotrs::System::IO::{Cursor, Read, Write};

fn adler32_example(payload: &[u8]) -> CompressionResult<bool> {
    let mut enc = ZLibStream::with_level(Cursor::new(Vec::new()), CompressionLevel::Optimal);
    enc.write_all(payload)?;
    let enc_sum = enc.adler32();
    let encoded = enc.finish()?.into_inner();

    let mut dec = ZLibStream::new(Cursor::new(encoded), CompressionMode::Decompress);
    let mut out = Vec::new();
    dec.read_to_end(&mut out)?;
    Ok(dec.adler32() == enc_sum)
}
```

## into_inner
[仕様を見る](../../docs/System.IO.Compression/ZLibStream.md#into_inner)

```rust
use alloc::vec::Vec;
use dotrs::System::IO::Compression::{CompressionMode, ZLibStream};
use dotrs::System::IO::{Cursor, IoResult, Read};

fn into_inner_example(encoded: Vec<u8>) -> IoResult<(Vec<u8>, u64)> {
    let mut dec = ZLibStream::new(Cursor::new(encoded), CompressionMode::Decompress);
    let mut out = Vec::new();
    dec.read_to_end(&mut out)?;
    let cursor = dec.into_inner();
    Ok((out, cursor.position()))
}
```

## get_ref
[仕様を見る](../../docs/System.IO.Compression/ZLibStream.md#get_ref)

```rust
use alloc::vec::Vec;
use dotrs::System::IO::Compression::{CompressionLevel, ZLibStream};
use dotrs::System::IO::{Cursor, IoResult, Write};

fn get_ref_example(payload: &[u8]) -> IoResult<usize> {
    let mut enc = ZLibStream::with_level(Cursor::new(Vec::new()), CompressionLevel::Fastest);
    enc.write_all(payload)?;
    enc.flush()?;
    Ok(enc.get_ref().get_ref().len())
}
```

## get_mut
[仕様を見る](../../docs/System.IO.Compression/ZLibStream.md#get_mut)

```rust
use alloc::vec::Vec;
use dotrs::System::IO::Compression::{CompressionMode, ZLibStream};
use dotrs::System::IO::Cursor;

fn get_mut_example(data: Vec<u8>) -> u64 {
    let mut dec = ZLibStream::new(Cursor::new(data), CompressionMode::Decompress);
    let inner = dec.get_mut();
    inner.set_position(0);
    inner.position()
}
```

## finish
[仕様を見る](../../docs/System.IO.Compression/ZLibStream.md#finish)

```rust
use alloc::vec::Vec;
use dotrs::System::IO::Compression::{
    CompressionErrorKind, CompressionLevel, CompressionMode, CompressionResult, ZLibStream,
};
use dotrs::System::IO::{Cursor, Write};

fn finish_example(payload: &[u8]) -> CompressionResult<(Vec<u8>, bool)> {
    let mut enc = ZLibStream::with_level(Cursor::new(Vec::new()), CompressionLevel::Optimal);
    enc.write_all(payload)?;
    let encoded = enc.finish()?.into_inner();

    // 展開モードで finish を呼ぶと InvalidParameter になる
    let dec = ZLibStream::new(Cursor::new(Vec::new()), CompressionMode::Decompress);
    let is_err = matches!(
        dec.finish(),
        Err(err) if err.kind() == CompressionErrorKind::InvalidParameter
    );
    Ok((encoded, is_err))
}
```

## finish_async
[仕様を見る](../../docs/System.IO.Compression/ZLibStream.md#finish_async)

```rust
use alloc::vec::Vec;
use dotrs::System::IO::Compression::{CompressionMode, CompressionResult, ZLibStream};
use dotrs::System::IO::{AsyncWrite, Cursor};
use dotrs::System::Threading::block_on;

fn finish_async_example(payload: &[u8]) -> CompressionResult<Vec<u8>> {
    block_on(async {
        let mut enc = ZLibStream::new(Cursor::new(Vec::new()), CompressionMode::Compress);
        enc.write_all_async(payload).await?;
        let cursor = enc.finish_async().await?;
        Ok(cursor.into_inner())
    })
}
```

## read
[仕様を見る](../../docs/System.IO.Compression/ZLibStream.md#read)

```rust
use alloc::vec::Vec;
use dotrs::System::IO::Compression::{CompressionMode, ZLibStream};
use dotrs::System::IO::{Cursor, IoResult, Read};

fn read_example(encoded: Vec<u8>) -> IoResult<Vec<u8>> {
    let mut dec = ZLibStream::new(Cursor::new(encoded), CompressionMode::Decompress);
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
[仕様を見る](../../docs/System.IO.Compression/ZLibStream.md#write)

```rust
use alloc::vec::Vec;
use dotrs::System::IO::Compression::{CompressionLevel, CompressionResult, ZLibStream};
use dotrs::System::IO::{Cursor, Write};

fn write_example(part1: &[u8], part2: &[u8]) -> CompressionResult<Vec<u8>> {
    let mut enc = ZLibStream::with_level(Cursor::new(Vec::new()), CompressionLevel::Optimal);
    let _ = enc.write(part1)?;
    let _ = enc.write(part2)?;
    Ok(enc.finish()?.into_inner())
}
```

## flush
[仕様を見る](../../docs/System.IO.Compression/ZLibStream.md#flush)

```rust
use alloc::vec::Vec;
use dotrs::System::IO::Compression::{CompressionLevel, CompressionResult, ZLibStream};
use dotrs::System::IO::{Cursor, Write};

fn flush_example(part1: &[u8], part2: &[u8]) -> CompressionResult<Vec<u8>> {
    let mut enc = ZLibStream::with_level(Cursor::new(Vec::new()), CompressionLevel::Fastest);
    enc.write_all(part1)?;
    enc.flush()?;
    enc.write_all(part2)?;
    Ok(enc.finish()?.into_inner())
}
```

## read_async
[仕様を見る](../../docs/System.IO.Compression/ZLibStream.md#read_async)

```rust
use alloc::vec::Vec;
use dotrs::System::IO::Compression::{CompressionMode, ZLibStream};
use dotrs::System::IO::{AsyncRead, Cursor, IoResult};
use dotrs::System::Threading::block_on;

fn read_async_example(encoded: Vec<u8>) -> IoResult<Vec<u8>> {
    block_on(async {
        let mut dec = ZLibStream::new(Cursor::new(encoded), CompressionMode::Decompress);
        let mut out = Vec::new();
        dec.read_to_end_async(&mut out).await?;
        Ok(out)
    })
}
```

## write_async
[仕様を見る](../../docs/System.IO.Compression/ZLibStream.md#write_async)

```rust
use alloc::vec::Vec;
use dotrs::System::IO::Compression::{CompressionMode, CompressionResult, ZLibStream};
use dotrs::System::IO::{AsyncWrite, Cursor};
use dotrs::System::Threading::block_on;

fn write_async_example(payload: &[u8]) -> CompressionResult<Vec<u8>> {
    block_on(async {
        let mut enc = ZLibStream::new(Cursor::new(Vec::new()), CompressionMode::Compress);
        enc.write_all_async(payload).await?;
        Ok(enc.finish_async().await?.into_inner())
    })
}
```

## flush_async
[仕様を見る](../../docs/System.IO.Compression/ZLibStream.md#flush_async)

```rust
use alloc::vec::Vec;
use dotrs::System::IO::Compression::{CompressionLevel, CompressionResult, ZLibStream};
use dotrs::System::IO::{AsyncWrite, Cursor};
use dotrs::System::Threading::block_on;

fn flush_async_example(part1: &[u8], part2: &[u8]) -> CompressionResult<Vec<u8>> {
    block_on(async {
        let mut enc = ZLibStream::with_level(Cursor::new(Vec::new()), CompressionLevel::Optimal);
        enc.write_all_async(part1).await?;
        enc.flush_async().await?;
        enc.write_all_async(part2).await?;
        Ok(enc.finish_async().await?.into_inner())
    })
}
```

## zlib_compress
[仕様を見る](../../docs/System.IO.Compression/ZLibStream.md#zlib_compress)

```rust
use alloc::vec::Vec;
use dotrs::System::IO::Compression::{CompressionLevel, CompressionResult, zlib_compress};

fn zlib_compress_example() -> CompressionResult<Vec<u8>> {
    zlib_compress(b"RFC 1950 ZLib payload!", CompressionLevel::Optimal)
}
```

## zlib_decompress
[仕様を見る](../../docs/System.IO.Compression/ZLibStream.md#zlib_decompress)

```rust
use alloc::vec::Vec;
use dotrs::System::IO::Compression::{
    CompressionErrorKind, CompressionLevel, CompressionResult, zlib_compress, zlib_decompress,
};

fn zlib_decompress_example() -> CompressionResult<(Vec<u8>, bool)> {
    let mut encoded = zlib_compress(b"RFC 1950 ZLib payload!", CompressionLevel::Optimal)?;
    let restored = zlib_decompress(&encoded)?;

    // 末尾 Adler-32 を 1 ビット反転させると ChecksumMismatch になる
    if let Some(last) = encoded.last_mut() {
        *last ^= 0x01;
    }
    let bad_checksum = matches!(
        zlib_decompress(&encoded),
        Err(err) if err.kind() == CompressionErrorKind::ChecksumMismatch
    );
    Ok((restored, bad_checksum))
}
```
