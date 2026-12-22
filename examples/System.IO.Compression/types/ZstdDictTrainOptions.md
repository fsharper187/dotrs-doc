[サンプル集トップ](../../index.md) > [System.IO.Compression](../index.md) > ZstdDictTrainOptions ｜ [仕様リファレンスへ戻る](../../../docs/System.IO.Compression/types/ZstdDictTrainOptions.md)

# ZstdDictTrainOptions コード例

## new

[仕様を見る](../../../docs/System.IO.Compression/types/ZstdDictTrainOptions.md#new)

```rust
use dotrs::System::IO::Compression::{CompressionResult, ZstdDictTrainOptions, ZstdDictionary};

const DEFAULT_TRAIN_OPTS: ZstdDictTrainOptions = ZstdDictTrainOptions::new();

fn train_with_default_opts(samples: &[&[u8]]) -> CompressionResult<ZstdDictionary> {
    ZstdDictionary::train_with_options(samples, 4096, DEFAULT_TRAIN_OPTS)
}
```

## with_kmer_len

[仕様を見る](../../../docs/System.IO.Compression/types/ZstdDictTrainOptions.md#with_kmer_len)

```rust
use dotrs::System::IO::Compression::ZstdDictTrainOptions;

const SHORT_TOKEN_OPTS: ZstdDictTrainOptions = ZstdDictTrainOptions::new().with_kmer_len(6);
```

## with_segment_size

[仕様を見る](../../../docs/System.IO.Compression/types/ZstdDictTrainOptions.md#with_segment_size)

```rust
use dotrs::System::IO::Compression::ZstdDictTrainOptions;

const SMALL_RECORD_OPTS: ZstdDictTrainOptions =
    ZstdDictTrainOptions::new().with_segment_size(512);
```

## with_dictionary_id

[仕様を見る](../../../docs/System.IO.Compression/types/ZstdDictTrainOptions.md#with_dictionary_id)

```rust
use dotrs::System::IO::Compression::{CompressionResult, ZstdDictTrainOptions, ZstdDictionary};

fn train_with_explicit_id(samples: &[&[u8]]) -> CompressionResult<(ZstdDictionary, Option<u32>)> {
    let opts = ZstdDictTrainOptions::new()
        .with_kmer_len(8)
        .with_segment_size(512)
        .with_dictionary_id(Some(0x1357_2468));
    let configured_id = opts.notification_id;
    let dict = ZstdDictionary::train_with_options(samples, 2048, opts)?;
    Ok((dict, configured_id))
}
```
