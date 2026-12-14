[サンプル集トップ](../../index.md) > [System.Text](../index.md) > KeyValueError ｜ [仕様リファレンスへ戻る](../../../docs/System.Text/types/KeyValueError.md)

# KeyValueError コード例

## new

[仕様を見る](../../../docs/System.Text/types/KeyValueError.md#new)

```rust
use dotrs::System::Text::KeyValueError;

const PARSE_ERR: KeyValueError = KeyValueError::new(3, "必須キーが不足しています");

fn build_error() -> KeyValueError {
    PARSE_ERR
}
```

## line

[仕様を見る](../../../docs/System.Text/types/KeyValueError.md#line)

```rust
use dotrs::System::Text::KeyValueDocument;

fn inspect_error_line() -> usize {
    match KeyValueDocument::parse("[broken\na=1") {
        Ok(_) => 0,
        Err(err) => err.line(), // 1
    }
}
```

## message

[仕様を見る](../../../docs/System.Text/types/KeyValueError.md#message)

```rust
use dotrs::System::Text::{KeyValueFormat, KeyValueText};

fn inspect_error_message() -> &'static str {
    match KeyValueText::parse_to_dictionary("BAD=\"unclosed", KeyValueFormat::DotEnv) {
        Ok(_) => "",
        Err(err) => err.message(),
    }
}
```
