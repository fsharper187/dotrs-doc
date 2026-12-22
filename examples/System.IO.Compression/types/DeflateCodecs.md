[サンプル集トップ](../../index.md) > [System.IO.Compression](../index.md) > DeflateCodecs ｜ [仕様リファレンスへ戻る](../../../docs/System.IO.Compression/types/DeflateCodecs.md)

# DeflateCodecs コード例

`DeflateEncoder`・`DeflateDecoder`・`ZLibEncoder`・`ZLibDecoder` の全 19 公開メソッドの `#![no_std]` + `alloc` 対応 Panic-Free コード例です。

## deflateencoder_new
[仕様を見る](../../../docs/System.IO.Compression/types/DeflateCodecs.md#deflateencoder_new)

```rust
use dotrs::System::IO::Compression::{CompressionLevel, DeflateEncoder};

fn deflateencoder_new_example() -> (bool, bool) {
    let enc_opt = DeflateEncoder::new(CompressionLevel::Optimal);
    let enc_default = DeflateEncoder::default();
    (enc_opt.is_finished(), enc_default.is_finished()) // (false, false)
}
```

## deflateencoder_reset
[仕様を見る](../../../docs/System.IO.Compression/types/DeflateCodecs.md#deflateencoder_reset)

```rust
use alloc::vec::Vec;
use dotrs::System::IO::Compression::{
    CompressionLevel, CompressionResult, DeflateEncoder, FlushMode,
};

fn deflateencoder_reset_example() -> CompressionResult<(Vec<u8>, Vec<u8>)> {
    let mut enc = DeflateEncoder::new(CompressionLevel::Fastest);
    let mut first = Vec::new();
    let _ = enc.encode_step(b"first stream", &mut first, FlushMode::Finish)?;

    enc.reset();
    let mut second = Vec::new();
    let _ = enc.encode_step(b"second stream", &mut second, FlushMode::Finish)?;
    Ok((first, second))
}
```

## deflateencoder_is_finished
[仕様を見る](../../../docs/System.IO.Compression/types/DeflateCodecs.md#deflateencoder_is_finished)

```rust
use alloc::vec::Vec;
use dotrs::System::IO::Compression::{
    CompressionLevel, CompressionResult, DeflateEncoder, FlushMode,
};

fn deflateencoder_is_finished_example() -> CompressionResult<(bool, bool)> {
    let mut enc = DeflateEncoder::new(CompressionLevel::Optimal);
    let mut out = Vec::new();
    let _ = enc.encode_step(b"partial", &mut out, FlushMode::Sync)?;
    let mid = enc.is_finished(); // false

    let _ = enc.encode_step(b"final", &mut out, FlushMode::Finish)?;
    let done = enc.is_finished(); // true
    Ok((mid, done))
}
```

## deflateencoder_encode_step
[仕様を見る](../../../docs/System.IO.Compression/types/DeflateCodecs.md#deflateencoder_encode_step)

```rust
use alloc::vec::Vec;
use dotrs::System::IO::Compression::{
    CompressionLevel, CompressionResult, DeflateEncoder, FlushMode,
};

fn deflateencoder_encode_step_example() -> CompressionResult<(Vec<u8>, bool)> {
    let mut enc = DeflateEncoder::new(CompressionLevel::Optimal);
    let mut compressed = Vec::new();

    let _ = enc.encode_step(b"First sync chunk! ", &mut compressed, FlushMode::Sync)?;
    let has_sync = compressed.ends_with(&[0x00, 0x00, 0xFF, 0xFF]);
    let (_, finished) = enc.encode_step(b"Last chunk!", &mut compressed, FlushMode::Finish)?;
    Ok((compressed, has_sync && finished))
}
```

## deflatedecoder_new
[仕様を見る](../../../docs/System.IO.Compression/types/DeflateCodecs.md#deflatedecoder_new)

```rust
use dotrs::System::IO::Compression::DeflateDecoder;

fn deflatedecoder_new_example() -> (bool, bool) {
    let dec = DeflateDecoder::new();
    let dec_default = DeflateDecoder::default();
    (dec.is_finished(), dec_default.is_finished()) // (false, false)
}
```

## deflatedecoder_reset
[仕様を見る](../../../docs/System.IO.Compression/types/DeflateCodecs.md#deflatedecoder_reset)

```rust
use alloc::vec::Vec;
use dotrs::System::IO::Compression::{CompressionResult, DeflateDecoder};

fn deflatedecoder_reset_example() -> CompressionResult<(Vec<u8>, Vec<u8>)> {
    let hello = [0xF3u8, 0x48, 0xCD, 0xC9, 0xC9, 0x07, 0x00];
    let mut dec = DeflateDecoder::new();
    let mut out1 = Vec::new();
    let _ = dec.decode_step(&hello, &mut out1, true)?;

    dec.reset();
    let mut out2 = Vec::new();
    let _ = dec.decode_step(&hello, &mut out2, true)?;
    Ok((out1, out2))
}
```

## deflatedecoder_is_finished
[仕様を見る](../../../docs/System.IO.Compression/types/DeflateCodecs.md#deflatedecoder_is_finished)

```rust
use alloc::vec::Vec;
use dotrs::System::IO::Compression::{CompressionResult, DeflateDecoder};

fn deflatedecoder_is_finished_example() -> CompressionResult<(bool, bool)> {
    let mut dec = DeflateDecoder::new();
    let mut out = Vec::new();
    let _ = dec.decode_step(&[0xF3u8, 0x48], &mut out, false)?;
    let mid = dec.is_finished(); // false

    let _ = dec.decode_step(&[0xCDu8, 0xC9, 0xC9, 0x07, 0x00], &mut out, true)?;
    let done = dec.is_finished(); // true
    Ok((mid, done))
}
```

## deflatedecoder_decode_step
[仕様を見る](../../../docs/System.IO.Compression/types/DeflateCodecs.md#deflatedecoder_decode_step)

```rust
use alloc::vec::Vec;
use dotrs::System::IO::Compression::{CompressionResult, DeflateDecoder};

fn deflatedecoder_decode_step_example(input: &[u8]) -> CompressionResult<(Vec<u8>, usize)> {
    // 1 バイトずつ分割供給しても正しく展開し、後続トレーラー手前で停止する
    let mut dec = DeflateDecoder::new();
    let mut out = Vec::new();
    let mut total_consumed = 0usize;
    for (idx, &byte) in input.iter().enumerate() {
        let eof = idx.saturating_add(1) == input.len();
        let (consumed, finished) = dec.decode_step(&[byte], &mut out, eof)?;
        total_consumed = total_consumed.saturating_add(consumed);
        if finished {
            break;
        }
    }
    Ok((out, total_consumed))
}
```

## zlibencoder_new
[仕様を見る](../../../docs/System.IO.Compression/types/DeflateCodecs.md#zlibencoder_new)

```rust
use dotrs::System::IO::Compression::{CompressionLevel, ZLibEncoder};

fn zlibencoder_new_example() -> (bool, u32) {
    let enc = ZLibEncoder::new(CompressionLevel::Optimal);
    (enc.is_finished(), enc.adler32()) // (false, 1)
}
```

## zlibencoder_reset
[仕様を見る](../../../docs/System.IO.Compression/types/DeflateCodecs.md#zlibencoder_reset)

```rust
use alloc::vec::Vec;
use dotrs::System::IO::Compression::{
    CompressionLevel, CompressionResult, FlushMode, ZLibEncoder,
};

fn zlibencoder_reset_example() -> CompressionResult<(Vec<u8>, Vec<u8>)> {
    let mut enc = ZLibEncoder::new(CompressionLevel::Fastest);
    let mut out1 = Vec::new();
    let _ = enc.encode_step(b"abc", &mut out1, FlushMode::Finish)?;

    enc.reset();
    let mut out2 = Vec::new();
    let _ = enc.encode_step(b"xyz", &mut out2, FlushMode::Finish)?;
    Ok((out1, out2))
}
```

## zlibencoder_is_finished
[仕様を見る](../../../docs/System.IO.Compression/types/DeflateCodecs.md#zlibencoder_is_finished)

```rust
use alloc::vec::Vec;
use dotrs::System::IO::Compression::{
    CompressionLevel, CompressionResult, FlushMode, ZLibEncoder,
};

fn zlibencoder_is_finished_example() -> CompressionResult<(bool, bool)> {
    let mut enc = ZLibEncoder::new(CompressionLevel::Optimal);
    let mut out = Vec::new();
    let _ = enc.encode_step(b"hello", &mut out, FlushMode::None)?;
    let mid = enc.is_finished(); // false

    let _ = enc.encode_step(b"", &mut out, FlushMode::Finish)?;
    let done = enc.is_finished(); // true
    Ok((mid, done))
}
```

## zlibencoder_adler32
[仕様を見る](../../../docs/System.IO.Compression/types/DeflateCodecs.md#zlibencoder_adler32)

```rust
use alloc::vec::Vec;
use dotrs::System::IO::Compression::{
    CompressionLevel, CompressionResult, FlushMode, ZLibEncoder,
};

fn zlibencoder_adler32_example() -> CompressionResult<u32> {
    let mut enc = ZLibEncoder::new(CompressionLevel::Optimal);
    let mut out = Vec::new();
    let _ = enc.encode_step(b"Wikipedia", &mut out, FlushMode::Finish)?;
    Ok(enc.adler32()) // 0x11E6_0398
}
```

## zlibencoder_encode_step
[仕様を見る](../../../docs/System.IO.Compression/types/DeflateCodecs.md#zlibencoder_encode_step)

```rust
use alloc::vec::Vec;
use dotrs::System::IO::Compression::{
    CompressionLevel, CompressionResult, FlushMode, ZLibEncoder,
};

fn zlibencoder_encode_step_example() -> CompressionResult<Vec<u8>> {
    let mut enc = ZLibEncoder::new(CompressionLevel::Optimal);
    let mut encoded = Vec::new();
    let _ = enc.encode_step(b"Wiki", &mut encoded, FlushMode::Sync)?;
    let _ = enc.encode_step(b"pedia", &mut encoded, FlushMode::Finish)?;
    Ok(encoded)
}
```

## zlibdecoder_new
[仕様を見る](../../../docs/System.IO.Compression/types/DeflateCodecs.md#zlibdecoder_new)

```rust
use dotrs::System::IO::Compression::ZLibDecoder;

fn zlibdecoder_new_example() -> (bool, u32) {
    let dec = ZLibDecoder::new();
    (dec.is_finished(), dec.adler32()) // (false, 1)
}
```

## zlibdecoder_with_dictionary
[仕様を見る](../../../docs/System.IO.Compression/types/DeflateCodecs.md#zlibdecoder_with_dictionary)

```rust
use alloc::vec::Vec;
use dotrs::System::IO::Compression::{
    Adler32, CompressionErrorKind, CompressionResult, ZLibDecoder,
};

fn zlibdecoder_with_dictionary_example() -> CompressionResult<(Vec<u8>, bool)> {
    let dict = b"HelloDict!";
    let dict_id = Adler32::hash_to_u32(dict).to_be_bytes();
    let mut stream = Vec::new();
    stream.extend_from_slice(&[0x78u8, 0xBB]); // FDICT=1
    stream.extend_from_slice(&dict_id);
    stream.extend_from_slice(&[0x43u8, 0xB0, 0x00]); // 辞書全体を参照する Deflate ブロック
    stream.extend_from_slice(&dict_id);

    let mut dec = ZLibDecoder::with_dictionary(dict);
    let mut out = Vec::new();
    let _ = dec.decode_step(&stream, &mut out, true)?;

    // 異なる辞書を渡すと DictionaryMismatch を返す
    let mut wrong_dec = ZLibDecoder::with_dictionary(b"WrongDict!");
    let wrong_err = matches!(
        wrong_dec.decode_step(&stream, &mut Vec::new(), true),
        Err(err) if err.kind() == CompressionErrorKind::DictionaryMismatch
    );
    Ok((out, wrong_err))
}
```

## zlibdecoder_reset
[仕様を見る](../../../docs/System.IO.Compression/types/DeflateCodecs.md#zlibdecoder_reset)

```rust
use alloc::vec::Vec;
use dotrs::System::IO::Compression::{Adler32, CompressionResult, ZLibDecoder};

fn zlibdecoder_reset_example() -> CompressionResult<(Vec<u8>, Vec<u8>)> {
    let dict = b"HelloDict!";
    let dict_id = Adler32::hash_to_u32(dict).to_be_bytes();
    let mut stream = Vec::new();
    stream.extend_from_slice(&[0x78u8, 0xBB]);
    stream.extend_from_slice(&dict_id);
    stream.extend_from_slice(&[0x43u8, 0xB0, 0x00]);
    stream.extend_from_slice(&dict_id);

    let mut dec = ZLibDecoder::with_dictionary(dict);
    let mut out1 = Vec::new();
    let _ = dec.decode_step(&stream, &mut out1, true)?;

    // reset 後も設定済みの辞書は保持される
    dec.reset();
    let mut out2 = Vec::new();
    let _ = dec.decode_step(&stream, &mut out2, true)?;
    Ok((out1, out2))
}
```

## zlibdecoder_is_finished
[仕様を見る](../../../docs/System.IO.Compression/types/DeflateCodecs.md#zlibdecoder_is_finished)

```rust
use alloc::vec::Vec;
use dotrs::System::IO::Compression::{CompressionResult, ZLibDecoder};

fn zlibdecoder_is_finished_example(encoded: &[u8]) -> CompressionResult<bool> {
    let mut dec = ZLibDecoder::new();
    let mut out = Vec::new();
    let _ = dec.decode_step(encoded, &mut out, true)?;
    Ok(dec.is_finished())
}
```

## zlibdecoder_adler32
[仕様を見る](../../../docs/System.IO.Compression/types/DeflateCodecs.md#zlibdecoder_adler32)

```rust
use alloc::vec::Vec;
use dotrs::System::IO::Compression::{
    CompressionLevel, CompressionResult, ZLibDecoder, zlib_compress,
};

fn zlibdecoder_adler32_example() -> CompressionResult<u32> {
    let encoded = zlib_compress(b"Wikipedia", CompressionLevel::Optimal)?;
    let mut dec = ZLibDecoder::new();
    let mut out = Vec::new();
    let _ = dec.decode_step(&encoded, &mut out, true)?;
    Ok(dec.adler32()) // 0x11E6_0398
}
```

## zlibdecoder_decode_step
[仕様を見る](../../../docs/System.IO.Compression/types/DeflateCodecs.md#zlibdecoder_decode_step)

```rust
use alloc::vec::Vec;
use dotrs::System::IO::Compression::{CompressionResult, ZLibDecoder};

fn zlibdecoder_decode_step_example(encoded: &[u8]) -> CompressionResult<(Vec<u8>, bool)> {
    let mut dec = ZLibDecoder::new();
    let mut out = Vec::new();
    for (idx, &byte) in encoded.iter().enumerate() {
        let eof = idx.saturating_add(1) == encoded.len();
        let (_, finished) = dec.decode_step(&[byte], &mut out, eof)?;
        if finished {
            return Ok((out, true));
        }
    }
    Ok((out, dec.is_finished()))
}
```
