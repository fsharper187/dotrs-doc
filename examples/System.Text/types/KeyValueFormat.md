[サンプル集トップ](../../index.md) > [System.Text](../index.md) > KeyValueFormat ｜ [仕様リファレンスへ戻る](../../../docs/System.Text/types/KeyValueFormat.md)

# KeyValueFormat コード例

## basic_usage

[仕様を見る](../../../docs/System.Text/types/KeyValueFormat.md)

```rust
use dotrs::System::Text::{KeyValueDocument, KeyValueError, KeyValueFormat};

fn parse_by_format(text: &str, format: KeyValueFormat) -> Result<KeyValueDocument, KeyValueError> {
    match format {
        KeyValueFormat::Ini => KeyValueDocument::parse_with_format(text, KeyValueFormat::Ini),
        KeyValueFormat::DotEnv => KeyValueDocument::parse_with_format(text, KeyValueFormat::DotEnv),
        KeyValueFormat::Properties => {
            KeyValueDocument::parse_with_format(text, KeyValueFormat::Properties)
        }
    }
}

fn default_format_is_ini() -> KeyValueFormat {
    KeyValueFormat::default() // KeyValueFormat::Ini
}
```
