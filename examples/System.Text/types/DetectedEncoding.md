[サンプル集トップ](../../index.md) > [System.Text](../index.md) > DetectedEncoding ｜ [仕様リファレンスへ戻る](../../../docs/System.Text/types/DetectedEncoding.md)

# DetectedEncoding コード例

`DetectedEncoding` のコンパイル可能な Panic-Free コード例です（`feature = "encoding"`）。

## basic_usage
[仕様を見る](../../../docs/System.Text/types/DetectedEncoding.md)

```rust
use dotrs::System::Text::{DetectedEncoding, Encoding, EncodingError};

fn decode_with_confidence_threshold(
    bytes: &[u8],
    min_confidence: u8,
) -> Result<Option<String>, EncodingError> {
    let detected: DetectedEncoding = Encoding::detect_detailed(bytes);
    if detected.confidence < min_confidence && !detected.has_bom {
        return Ok(None);
    }
    let text = detected.encoding.decode(bytes)?;
    Ok(Some(text))
}
```
