[サンプル集トップ](../../index.md) > [System.Net.Http](../index.md) > ContentDecoder ｜ [仕様リファレンスへ戻る](../../../docs/System.Net.Http/types/ContentDecoder.md)

# ContentDecoder コード例

`ContentDecoderFactory` および `ContentDecoder::decode` の Panic-Free な実装・登録例です。

## contentdecoderfactory_usage
[仕様を見る](../../../docs/System.Net.Http/types/ContentDecoder.md#contentdecoderfactory)

```rust
use dotrs::System::Net::Http::ContentDecoderFactory;
use dotrs::prelude::*;

struct PassThroughXorDecoder {
    key: u8,
}

impl ContentDecoder for PassThroughXorDecoder {
    fn decode(&mut self, input: &[u8], output: &mut Vec<u8>, _eof: bool) -> IoResult<usize> {
        for &b in input {
            output.push(b ^ self.key);
        }
        Ok(input.len())
    }
}

fn build_xor_factory(key: u8) -> ContentDecoderFactory {
    Arc::new(move || Ok(Box::new(PassThroughXorDecoder { key })))
}
```

## contentdecoder_decode
[仕様を見る](../../../docs/System.Net.Http/types/ContentDecoder.md#contentdecoder_decode)

```rust
use dotrs::prelude::*;

struct RlePairDecoder;

impl ContentDecoder for RlePairDecoder {
    fn decode(&mut self, input: &[u8], output: &mut Vec<u8>, eof: bool) -> IoResult<usize> {
        let mut idx = 0usize;
        while let (Some(&count), Some(&val)) = (input.get(idx), input.get(idx + 1)) {
            for _ in 0..count {
                output.push(val);
            }
            idx = idx.saturating_add(2);
        }
        if eof && idx < input.len() {
            return Err(IoError::new(
                IoErrorKind::UnexpectedEof,
                "RLE ストリーム末尾が不完全です",
            ));
        }
        Ok(idx)
    }
}

fn register_custom_decoder() -> HttpResult<HttpClient> {
    let client = HttpClient::builder()
        .register_content_decoder("x-rle", || Ok(Box::new(RlePairDecoder)))?
        .build();
    Ok(client)
}
```
