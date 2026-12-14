[サンプル集トップ](../../index.md) > [System](../index.md) > ConvertError ｜ [仕様リファレンスへ戻る](../../../docs/System/types/ConvertError.md)

# ConvertError コード例

## basic_usage

[仕様を見る](../../../docs/System/types/ConvertError.md)

```rust
use dotrs::prelude::*;
use dotrs::System::ConvertError;

fn inspect_convert_errors() {
    let samples = ["Zm9vCg=", "SGVs!G8=", "AB=="];
    for text in samples {
        match Convert::from_base64(text) {
            Ok(bytes) => Console::write_line(&format!("成功 ({} bytes)", bytes.len())),
            Err(ConvertError::InvalidLength) => {
                Console::write_line(&format!("{text}: 長さエラー ({})", ConvertError::InvalidLength));
            }
            Err(ConvertError::InvalidCharacter) => {
                Console::write_line(&format!("{text}: 不正文字エラー"));
            }
            Err(ConvertError::InvalidPadding) => {
                Console::write_line(&format!("{text}: パディングエラー"));
            }
        }
    }
}
```
