[サンプル集トップ](../../index.md) > [System.Logging](../index.md) > ColorChoice ｜ [仕様リファレンスへ戻る](../../../docs/System.Logging/types/ColorChoice.md)

# ColorChoice コード例

## basic_usage

[仕様を見る](../../../docs/System.Logging/types/ColorChoice.md)

```rust
use dotrs::prelude::*;
use dotrs::System::Logging::{ColorChoice, ConsoleLogger, LogLevel, LogRecord};

fn describe_policy(choice: ColorChoice) -> &'static str {
    match choice {
        ColorChoice::Auto => "TTY かつ NO_COLOR 未設定時のみカラー出力",
        ColorChoice::Always => "常に ANSI カラーを出力",
        ColorChoice::Never => "常にプレーンテキストで出力",
    }
}

fn main_example() {
    let default_choice = ColorChoice::default();
    Console::write_line(describe_policy(default_choice));

    let plain_logger = ConsoleLogger::new(LogLevel::Information).with_color(ColorChoice::Never);
    let record = LogRecord::new(LogLevel::Information, "cli", format_args!("カラー無効出力"));
    Console::write_line(&plain_logger.format_record(&record));
}
```
