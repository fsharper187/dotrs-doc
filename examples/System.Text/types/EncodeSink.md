[サンプル集トップ](../../index.md) > [System.Text](../index.md) > EncodeSink ｜ [仕様リファレンスへ戻る](../../../docs/System.Text/types/EncodeSink.md)

# EncodeSink コード例

`EncodeSink`・`UnmappedChar`・`UnmappedBytes` のコンパイル可能な Panic-Free コード例です（`feature = "encoding"`）。

## encodesink_write_replacement_str
[仕様を見る](../../../docs/System.Text/types/EncodeSink.md#encodesink_write_replacement_str)

```rust
use dotrs::System::Text::{Encoding, EncodingError, UnmappedChar};

fn encode_emoji_as_codepoint(text: &str) -> Result<Vec<u8>, EncodingError> {
    Encoding::Ascii.encode_with_hook(text, |info: UnmappedChar, sink| {
        let tag = alloc::format!("[U+{:X}@{}]", info.ch as u32, info.offset);
        sink.write_replacement_str(&tag)
    })
}
```

## encodesink_write_raw_sbcs
[仕様を見る](../../../docs/System.Text/types/EncodeSink.md#encodesink_write_raw_sbcs)

```rust
use dotrs::System::Text::{Encoding, EncodingError};

fn encode_with_raw_sbcs_tag(text: &str) -> Result<Vec<u8>, EncodingError> {
    Encoding::Iso2022Jp.encode_with_hook(text, |_info, sink| {
        // JIS0208 シフト中でも自動的に ESC ( B へ戻してから生 ASCII バイト列を出力
        sink.write_raw_sbcs(b"[GAIJI]")
    })
}
```

## encodesink_write_raw_dbcs_pair
[仕様を見る](../../../docs/System.Text/types/EncodeSink.md#encodesink_write_raw_dbcs_pair)

```rust
use dotrs::System::Text::{Encoding, EncodingError};

fn encode_ebcdic_gaiji(text: &str) -> Result<Vec<u8>, EncodingError> {
    Encoding::Cp939.encode_with_hook(text, |_info, sink| {
        // 必要に応じて SO (0x0E) を自動挿入し、終了時は自動で SI (0x0F) が閉じられる
        sink.write_raw_dbcs_pair(0x40, 0x40)
    })
}
```

## basic_usage
[仕様を見る](../../../docs/System.Text/types/EncodeSink.md)

```rust
use dotrs::System::Text::{Encoding, EncodingError, UnmappedBytes};

fn decode_logging_bad_bytes(bytes: &[u8]) -> Result<String, EncodingError> {
    Encoding::ShiftJis.decode_with_hook(bytes, |info: UnmappedBytes<'_>| {
        Ok(alloc::format!(
            "[err:{:?}@{} len={}]",
            info.kind,
            info.offset,
            info.bytes.len()
        ))
    })
}
```
