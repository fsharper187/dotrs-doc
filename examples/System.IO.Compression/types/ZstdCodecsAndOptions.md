[サンプル集トップ](../../index.md) > [System.IO.Compression](../index.md) > ZstdCodecsAndOptions ｜ [仕様リファレンスへ戻る](../../../docs/System.IO.Compression/types/ZstdCodecsAndOptions.md)

# ZstdCodecsAndOptions コード例

## zstdencoder_new

[仕様を見る](../../../docs/System.IO.Compression/types/ZstdCodecsAndOptions.md#zstdencoder_new)

```rust
use alloc::vec::Vec;
use dotrs::System::IO::Compression::{
    CompressionLevel, CompressionResult, FlushMode, ZstdEncoder,
};

fn encode_with_new(input: &[u8]) -> CompressionResult<Vec<u8>> {
    // ZstdEncoder は Default 未実装のためレベルを明示指定する
    let mut enc = ZstdEncoder::new(CompressionLevel::Optimal);
    let mut out = Vec::new();
    let _ = enc.encode_step(input, &mut out, FlushMode::Finish)?;
    Ok(out)
}
```

## zstdencoder_with_options

[仕様を見る](../../../docs/System.IO.Compression/types/ZstdCodecsAndOptions.md#zstdencoder_with_options)

```rust
use alloc::vec::Vec;
use dotrs::System::IO::Compression::{
    CompressionLevel, CompressionResult, FlushMode, ZstdEncoder, ZstdEncoderOptions,
};

fn encode_with_custom_options(input: &[u8]) -> CompressionResult<Vec<u8>> {
    let opts = ZstdEncoderOptions::new()
        .with_level(CompressionLevel::Level(6))
        .with_checksum(true)
        .with_window_log(Some(18))
        .with_pledged_size(Some(input.len() as u64));
    let mut enc = ZstdEncoder::with_options(opts);
    let mut out = Vec::new();
    let _ = enc.encode_step(input, &mut out, FlushMode::Finish)?;
    Ok(out)
}
```

## zstdencoder_with_dictionary

[仕様を見る](../../../docs/System.IO.Compression/types/ZstdCodecsAndOptions.md#zstdencoder_with_dictionary)

```rust
use alloc::vec::Vec;
use dotrs::System::IO::Compression::{
    CompressionLevel, CompressionResult, FlushMode, ZstdDictionary, ZstdEncoder,
    ZstdEncoderOptions,
};

fn encode_with_dict(input: &[u8], dict: ZstdDictionary) -> CompressionResult<Vec<u8>> {
    let opts = ZstdEncoderOptions::new()
        .with_level(CompressionLevel::Level(6))
        .with_pledged_size(Some(input.len() as u64));
    let mut enc = ZstdEncoder::with_dictionary(opts, dict);
    let mut out = Vec::new();
    let _ = enc.encode_step(input, &mut out, FlushMode::Finish)?;
    Ok(out)
}
```

## zstdencoder_reset

[仕様を見る](../../../docs/System.IO.Compression/types/ZstdCodecsAndOptions.md#zstdencoder_reset)

```rust
use alloc::vec::Vec;
use dotrs::System::IO::Compression::{
    CompressionLevel, CompressionResult, FlushMode, ZstdEncoder, ZstdEncoderOptions,
};

fn encode_two_independent_frames(
    first: &[u8],
    second: &[u8],
) -> CompressionResult<(Vec<u8>, Vec<u8>)> {
    let opts = ZstdEncoderOptions::new()
        .with_level(CompressionLevel::Level(5))
        .with_checksum(true);
    let mut enc = ZstdEncoder::with_options(opts);

    let mut frame1 = Vec::new();
    let _ = enc.encode_step(first, &mut frame1, FlushMode::Finish)?;

    // reset() は辞書状態も含む全フレーム状態を初期化する
    enc.reset();
    let mut frame2 = Vec::new();
    let _ = enc.encode_step(second, &mut frame2, FlushMode::Finish)?;
    Ok((frame1, frame2))
}
```

## zstdencoder_encode_step

[仕様を見る](../../../docs/System.IO.Compression/types/ZstdCodecsAndOptions.md#zstdencoder_encode_step)

```rust
use alloc::vec::Vec;
use dotrs::System::IO::Compression::{
    CompressionLevel, CompressionResult, FlushMode, ZstdEncoder,
};

fn encode_in_chunks(payload: &[u8]) -> CompressionResult<Vec<u8>> {
    let mut enc = ZstdEncoder::new(CompressionLevel::Level(6));
    let mut out = Vec::new();
    let mut pos = 0usize;
    while pos < payload.len() {
        let end = pos.saturating_add(4096).min(payload.len());
        let chunk = payload.get(pos..end).unwrap_or(&[]);
        let flush = if end == payload.len() {
            FlushMode::Finish
        } else {
            FlushMode::None
        };
        let _ = enc.encode_step(chunk, &mut out, flush)?;
        pos = end;
    }
    if payload.is_empty() {
        let _ = enc.encode_step(&[], &mut out, FlushMode::Finish)?;
    }
    Ok(out)
}
```

## zstddecoder_new

[仕様を見る](../../../docs/System.IO.Compression/types/ZstdCodecsAndOptions.md#zstddecoder_new)

```rust
use alloc::vec::Vec;
use dotrs::System::IO::Compression::{CompressionResult, ZstdDecoder};

fn decode_all(compressed: &[u8]) -> CompressionResult<Vec<u8>> {
    let mut dec = ZstdDecoder::new();
    let mut out = Vec::new();
    let _ = dec.decode_step(compressed, &mut out, true)?;
    Ok(out)
}
```

## zstddecoder_with_options

[仕様を見る](../../../docs/System.IO.Compression/types/ZstdCodecsAndOptions.md#zstddecoder_with_options)

```rust
use alloc::vec::Vec;
use dotrs::System::IO::Compression::{CompressionResult, ZstdDecoder, ZstdDecoderOptions};

fn decode_with_limits(compressed: &[u8]) -> CompressionResult<Vec<u8>> {
    let opts = ZstdDecoderOptions::new()
        .with_max_window_size(1024 * 1024)
        .with_max_output_size(Some(2 * 1024 * 1024));
    let mut dec = ZstdDecoder::with_options(opts);
    let mut out = Vec::new();
    let _ = dec.decode_step(compressed, &mut out, true)?;
    Ok(out)
}
```

## zstddecoder_with_dictionary

[仕様を見る](../../../docs/System.IO.Compression/types/ZstdCodecsAndOptions.md#zstddecoder_with_dictionary)

```rust
use alloc::vec::Vec;
use dotrs::System::IO::Compression::{
    CompressionResult, ZstdDecoder, ZstdDecoderOptions, ZstdDictionary,
};

fn decode_with_dict(
    compressed: &[u8],
    dict: ZstdDictionary,
) -> CompressionResult<Vec<u8>> {
    let opts = ZstdDecoderOptions::new().with_max_window_size(8 * 1024 * 1024);
    let mut dec = ZstdDecoder::with_dictionary(opts, dict);
    let mut out = Vec::new();
    let _ = dec.decode_step(compressed, &mut out, true)?;
    Ok(out)
}
```

## zstddecoder_reset

[仕様を見る](../../../docs/System.IO.Compression/types/ZstdCodecsAndOptions.md#zstddecoder_reset)

```rust
use alloc::vec::Vec;
use dotrs::System::IO::Compression::{
    CompressionResult, ZstdDecoder, ZstdDecoderOptions, ZstdDictionary,
};

fn reuse_dict_decoder(
    frame1: &[u8],
    frame2: &[u8],
    dict: ZstdDictionary,
) -> CompressionResult<(Vec<u8>, Vec<u8>)> {
    let mut dec = ZstdDecoder::with_dictionary(ZstdDecoderOptions::new(), dict);
    let mut out1 = Vec::new();
    let _ = dec.decode_step(frame1, &mut out1, true)?;

    // ZstdDecoder::reset() は辞書データと options を保持したまま進行状態のみ初期化する
    dec.reset();
    let mut out2 = Vec::new();
    let _ = dec.decode_step(frame2, &mut out2, true)?;
    Ok((out1, out2))
}
```

## zstddecoder_frame_count

[仕様を見る](../../../docs/System.IO.Compression/types/ZstdCodecsAndOptions.md#zstddecoder_frame_count)

```rust
use alloc::vec::Vec;
use dotrs::System::IO::Compression::{CompressionResult, ZstdDecoder};

fn decode_and_count_frames(concatenated: &[u8]) -> CompressionResult<(Vec<u8>, usize)> {
    let mut dec = ZstdDecoder::new();
    let mut out = Vec::new();
    let _ = dec.decode_step(concatenated, &mut out, true)?;
    Ok((out, dec.frame_count()))
}
```

## zstddecoder_decode_step

[仕様を見る](../../../docs/System.IO.Compression/types/ZstdCodecsAndOptions.md#zstddecoder_decode_step)

```rust
use alloc::vec::Vec;
use dotrs::System::IO::Compression::{CompressionResult, ZstdDecoder};

fn decode_byte_by_byte(compressed: &[u8]) -> CompressionResult<Vec<u8>> {
    let mut dec = ZstdDecoder::new();
    let mut out = Vec::new();
    for byte in compressed {
        let _ = dec.decode_step(core::slice::from_ref(byte), &mut out, false)?;
    }
    let _ = dec.decode_step(&[], &mut out, true)?;
    Ok(out)
}
```

## zstdencoderoptions_new

[仕様を見る](../../../docs/System.IO.Compression/types/ZstdCodecsAndOptions.md#zstdencoderoptions_new)

```rust
use dotrs::System::IO::Compression::ZstdEncoderOptions;

const DEFAULT_ENC_OPTS: ZstdEncoderOptions = ZstdEncoderOptions::new();
```

## zstdencoderoptions_with_level

[仕様を見る](../../../docs/System.IO.Compression/types/ZstdCodecsAndOptions.md#zstdencoderoptions_with_level)

```rust
use dotrs::System::IO::Compression::{CompressionLevel, ZstdEncoderOptions};

const FAST_OPTS: ZstdEncoderOptions =
    ZstdEncoderOptions::new().with_level(CompressionLevel::Fastest);
```

## zstdencoderoptions_with_checksum

[仕様を見る](../../../docs/System.IO.Compression/types/ZstdCodecsAndOptions.md#zstdencoderoptions_with_checksum)

```rust
use dotrs::System::IO::Compression::ZstdEncoderOptions;

const CHECKED_OPTS: ZstdEncoderOptions = ZstdEncoderOptions::new().with_checksum(true);
```

## zstdencoderoptions_with_window_log

[仕様を見る](../../../docs/System.IO.Compression/types/ZstdCodecsAndOptions.md#zstdencoderoptions_with_window_log)

```rust
use dotrs::System::IO::Compression::ZstdEncoderOptions;

const COMPACT_WIN_OPTS: ZstdEncoderOptions = ZstdEncoderOptions::new().with_window_log(Some(16));
```

## zstdencoderoptions_with_pledged_size

[仕様を見る](../../../docs/System.IO.Compression/types/ZstdCodecsAndOptions.md#zstdencoderoptions_with_pledged_size)

```rust
use dotrs::System::IO::Compression::ZstdEncoderOptions;

fn make_sized_options(total_bytes: u64) -> ZstdEncoderOptions {
    ZstdEncoderOptions::new().with_pledged_size(Some(total_bytes))
}
```

## zstddecoderoptions_new

[仕様を見る](../../../docs/System.IO.Compression/types/ZstdCodecsAndOptions.md#zstddecoderoptions_new)

```rust
use dotrs::System::IO::Compression::ZstdDecoderOptions;

const DEFAULT_DEC_OPTS: ZstdDecoderOptions = ZstdDecoderOptions::new();
```

## zstddecoderoptions_with_max_window_size

[仕様を見る](../../../docs/System.IO.Compression/types/ZstdCodecsAndOptions.md#zstddecoderoptions_with_max_window_size)

```rust
use dotrs::System::IO::Compression::ZstdDecoderOptions;

const LIMITED_WIN_OPTS: ZstdDecoderOptions =
    ZstdDecoderOptions::new().with_max_window_size(1024 * 1024);
```

## zstddecoderoptions_with_max_output_size

[仕様を見る](../../../docs/System.IO.Compression/types/ZstdCodecsAndOptions.md#zstddecoderoptions_with_max_output_size)

```rust
use dotrs::System::IO::Compression::ZstdDecoderOptions;

const LIMITED_OUT_OPTS: ZstdDecoderOptions =
    ZstdDecoderOptions::new().with_max_output_size(Some(16 * 1024 * 1024));
```
