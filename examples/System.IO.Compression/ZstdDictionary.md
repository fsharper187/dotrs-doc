[サンプル集トップ](../index.md) > [System.IO.Compression](./index.md) > ZstdDictionary ｜ [仕様リファレンスへ戻る](../../docs/System.IO.Compression/ZstdDictionary.md)

# ZstdDictionary コード例

## zstd_dict_magic

[仕様を見る](../../docs/System.IO.Compression/ZstdDictionary.md#zstd_dict_magic)

```rust
use dotrs::System::IO::Compression::ZSTD_DICT_MAGIC;

fn has_formatted_dict_magic(bytes: &[u8]) -> bool {
    match bytes.get(0..4) {
        Some(&[b0, b1, b2, b3]) => u32::from_le_bytes([b0, b1, b2, b3]) == ZSTD_DICT_MAGIC,
        _ => false,
    }
}
```

## parse

[仕様を見る](../../docs/System.IO.Compression/ZstdDictionary.md#parse)

```rust
use dotrs::System::IO::Compression::{CompressionResult, ZstdDictionary};

fn load_dictionary(raw_bytes: &[u8]) -> CompressionResult<(ZstdDictionary, bool)> {
    let dict = ZstdDictionary::parse(raw_bytes)?;
    let formatted = dict.is_formatted();
    Ok((dict, formatted))
}
```

## from_raw

[仕様を見る](../../docs/System.IO.Compression/ZstdDictionary.md#from_raw)

```rust
use alloc::vec::Vec;
use dotrs::System::IO::Compression::{
    CompressionLevel, CompressionResult, ZSTD_DICT_MAGIC, ZstdDictionary,
    zstd_compress_with_dict, zstd_decompress_with_dict,
};

fn raw_dict_even_with_magic(body: &[u8], payload: &[u8]) -> CompressionResult<Vec<u8>> {
    let mut raw_content = Vec::from(ZSTD_DICT_MAGIC.to_le_bytes());
    raw_content.extend_from_slice(body);

    // マジックナンバーで始まっていても Raw 辞書として保持される
    let dict = ZstdDictionary::from_raw(&raw_content, 0x00AB_CDEF)?;
    let compressed = zstd_compress_with_dict(payload, CompressionLevel::Level(6), &dict)?;
    zstd_decompress_with_dict(&compressed, &dict)
}
```

## train

[仕様を見る](../../docs/System.IO.Compression/ZstdDictionary.md#train)

```rust
use alloc::vec::Vec;
use dotrs::System::IO::Compression::{
    CompressionLevel, CompressionResult, ZstdDictionary, zstd_compress_with_dict,
    zstd_decompress_with_dict,
};

fn train_and_roundtrip(samples: &[&[u8]], target: &[u8]) -> CompressionResult<Vec<u8>> {
    let dict = ZstdDictionary::train(samples, 4096)?;
    let compressed = zstd_compress_with_dict(target, CompressionLevel::Level(6), &dict)?;
    zstd_decompress_with_dict(&compressed, &dict)
}
```

## train_with_options

[仕様を見る](../../docs/System.IO.Compression/ZstdDictionary.md#train_with_options)

```rust
use dotrs::System::IO::Compression::{CompressionResult, ZstdDictTrainOptions, ZstdDictionary};

fn train_custom_dict(samples: &[&[u8]]) -> CompressionResult<ZstdDictionary> {
    let opts = ZstdDictTrainOptions::new()
        .with_kmer_len(8)
        .with_segment_size(512)
        .with_dictionary_id(Some(0x1357_2468));
    ZstdDictionary::train_with_options(samples, 2048, opts)
}
```

## dictionary_id

[仕様を見る](../../docs/System.IO.Compression/ZstdDictionary.md#dictionary_id)

```rust
use dotrs::System::IO::Compression::ZstdDictionary;

fn read_dict_id(dict: &ZstdDictionary) -> Option<u32> {
    let id = dict.dictionary_id();
    if id == 0 { None } else { Some(id) }
}
```

## is_formatted

[仕様を見る](../../docs/System.IO.Compression/ZstdDictionary.md#is_formatted)

```rust
use dotrs::System::IO::Compression::ZstdDictionary;

fn describe_kind(dict: &ZstdDictionary) -> &'static str {
    if dict.is_formatted() {
        "RFC 8878 フォーマット済み辞書"
    } else {
        "Raw 辞書"
    }
}
```

## content

[仕様を見る](../../docs/System.IO.Compression/ZstdDictionary.md#content)

```rust
use dotrs::System::IO::Compression::ZstdDictionary;

fn prefix_len_and_head(dict: &ZstdDictionary) -> (usize, Option<u8>) {
    let bytes = dict.content();
    (bytes.len(), bytes.first().copied())
}
```

## to_bytes

[仕様を見る](../../docs/System.IO.Compression/ZstdDictionary.md#to_bytes)

```rust
use dotrs::System::IO::Compression::{CompressionResult, ZstdDictionary};

fn persist_and_reload(samples: &[&[u8]]) -> CompressionResult<ZstdDictionary> {
    let trained = ZstdDictionary::train(samples, 4096)?;
    let serialized = trained.to_bytes()?;
    ZstdDictionary::parse(&serialized)
}
```
