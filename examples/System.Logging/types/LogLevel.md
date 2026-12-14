[サンプル集トップ](../../index.md) > [System.Logging](../index.md) > LogLevel ｜ [仕様リファレンスへ戻る](../../../docs/System.Logging/types/LogLevel.md)

# LogLevel コード例

## as_str

[仕様を見る](../../../docs/System.Logging/types/LogLevel.md#as_str)

```rust
use dotrs::prelude::*;
use dotrs::System::Logging::LogLevel;

const INFO_NAME: &str = LogLevel::Information.as_str();

fn main_example() {
    let levels = [
        LogLevel::Trace,
        LogLevel::Debug,
        LogLevel::Information,
        LogLevel::Warning,
        LogLevel::Error,
        LogLevel::Critical,
        LogLevel::None,
    ];
    for lvl in levels {
        Console::write_line(&format!("name={}, ord={}", lvl.as_str(), lvl as u8));
    }
    let _ = INFO_NAME;
}
```

## short_label

[仕様を見る](../../../docs/System.Logging/types/LogLevel.md#short_label)

```rust
use dotrs::prelude::*;
use dotrs::System::Logging::LogLevel;

const WARN_TAG: &str = LogLevel::Warning.short_label();

fn main_example() {
    Console::write_line(&format!(
        "{} < {} ({})",
        LogLevel::Debug.short_label(),
        LogLevel::Error.short_label(),
        WARN_TAG,
    ));
}
```

## fmt

[仕様を見る](../../../docs/System.Logging/types/LogLevel.md#fmt)

```rust
use dotrs::prelude::*;
use dotrs::System::Logging::LogLevel;

fn main_example() {
    let level = LogLevel::Critical;
    let text = format!("重要度: {level}");
    Console::write_line(&text);
}
```
