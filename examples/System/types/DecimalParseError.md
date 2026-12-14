[サンプル集トップ](../../index.md) > [System](../index.md) > DecimalParseError ｜ [仕様リファレンスへ戻る](../../../docs/System/types/DecimalParseError.md)

# DecimalParseError コード例

## basic_usage

[仕様を見る](../../../docs/System/types/DecimalParseError.md)

```rust
use dotrs::prelude::*;
use dotrs::System::{Console, DecimalParseError};

fn classify_decimal_input(input: &str) -> Result<Decimal, DecimalParseError> {
    match Decimal::parse(input) {
        Ok(value) => Ok(value),
        Err(err) => {
            match err {
                DecimalParseError::Empty => {
                    Console::write_line("入力が空です");
                }
                DecimalParseError::InvalidFormat => {
                    Console::write_line("数値の書式が正しくありません");
                }
                DecimalParseError::Overflow => {
                    Console::write_line("Decimal の表現範囲を超過しました");
                }
            }
            // Display トレイト経由でメッセージを表示可能
            Console::write_line(&format!("詳細: {err}"));
            Err(err)
        }
    }
}

fn demo() {
    let _empty = classify_decimal_input("   ");
    let _invalid = "12.34.56".parse::<Decimal>();
    let _overflow = Decimal::parse("79228162514264337593543950336");
}
```
