[サンプル集トップ](../../index.md) > [System.Logging](../index.md) > LogRecord ｜ [仕様リファレンスへ戻る](../../../docs/System.Logging/types/LogRecord.md)

# LogRecord コード例

## new

[仕様を見る](../../../docs/System.Logging/types/LogRecord.md#new)

```rust
use dotrs::prelude::*;
use dotrs::System::Logging::{ConsoleLogger, LogLevel, LogRecord, Logger};

fn main_example() {
    let logger = ConsoleLogger::new(LogLevel::Information);
    let port: u16 = 8080;
    let record = LogRecord::new(
        LogLevel::Information,
        "http.listener",
        format_args!("ポート {port} で待機開始"),
    );
    logger.log(&record);
}
```

## with_timestamp

[仕様を見る](../../../docs/System.Logging/types/LogRecord.md#with_timestamp)

```rust
use dotrs::prelude::*;
use dotrs::System::Logging::{ColorChoice, ConsoleLogger, LogLevel, LogRecord};
use dotrs::System::UtcDateTime;

fn main_example() {
    let logger = ConsoleLogger::new(LogLevel::Information).with_color(ColorChoice::Never);
    if let Some(fixed_ts) = UtcDateTime::from_ymd_hms_nano(2026, 12, 13, 1, 2, 3, 45_000_000) {
        let record = LogRecord::new(LogLevel::Information, "audit", format_args!("固定時刻出力"))
            .with_timestamp(fixed_ts);
        Console::write_line(&logger.format_record(&record));
    }
}
```

## with_key_values

[仕様を見る](../../../docs/System.Logging/types/LogRecord.md#with_key_values)

```rust
use dotrs::prelude::*;
use dotrs::System::Logging::{ColorChoice, ConsoleLogger, LogLevel, LogRecord};

fn main_example() {
    let logger = ConsoleLogger::new(LogLevel::Information).with_color(ColorChoice::Never);
    let kvs = [("req_id", "42"), ("note", "ok item")];
    let record = LogRecord::new(LogLevel::Warning, "worker", format_args!("再試行を実行"))
        .with_key_values(&kvs);
    Console::write_line(&logger.format_record(&record));
}
```
