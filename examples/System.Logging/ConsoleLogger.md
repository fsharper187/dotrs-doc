[サンプル集トップ](../index.md) > [System.Logging](./index.md) > ConsoleLogger ｜ [仕様リファレンスへ戻る](../../docs/System.Logging/ConsoleLogger.md)

# ConsoleLogger コード例

## new

[仕様を見る](../../docs/System.Logging/ConsoleLogger.md#new)

```rust
use dotrs::System::Logging::{ConsoleLogger, LogLevel, Logger};

// const 文脈でも構築可能
const APP_LOGGER: ConsoleLogger = ConsoleLogger::new(LogLevel::Information);

fn main_example() {
    let _enabled = APP_LOGGER.is_enabled(LogLevel::Information);
}
```

## with_stderr

[仕様を見る](../../docs/System.Logging/ConsoleLogger.md#with_stderr)

```rust
use dotrs::System::Logging::{ConsoleLogger, LogLevel, LogRecord, Logger};

fn main_example() {
    // 出力先を標準エラー出力 (stderr) へ切り替える
    let err_logger = ConsoleLogger::new(LogLevel::Warning).with_stderr(true);
    let record = LogRecord::new(LogLevel::Error, "worker", format_args!("接続再試行に失敗"));
    err_logger.log(&record);
}
```

## with_color

[仕様を見る](../../docs/System.Logging/ConsoleLogger.md#with_color)

```rust
use dotrs::prelude::*;
use dotrs::System::Logging::{ColorChoice, ConsoleLogger, LogLevel, LogRecord};

fn main_example() {
    let plain = ConsoleLogger::new(LogLevel::Information).with_color(ColorChoice::Never);
    let colored = ConsoleLogger::new(LogLevel::Information).with_color(ColorChoice::Always);

    let record = LogRecord::new(LogLevel::Warning, "cache", format_args!("期限切れ検出"));
    Console::write_line(&plain.format_record(&record));
    Console::write_line(&colored.format_record(&record));
}
```

## with_jst

[仕様を見る](../../docs/System.Logging/ConsoleLogger.md#with_jst)

```rust
use dotrs::prelude::*;
use dotrs::System::Logging::{ColorChoice, ConsoleLogger, LogLevel, LogRecord};
use dotrs::System::UtcDateTime;

fn main_example() {
    let jst_logger = ConsoleLogger::new(LogLevel::Information)
        .with_color(ColorChoice::Never)
        .with_jst(true);

    if let Some(ts) = UtcDateTime::from_ymd_hms_nano(2026, 12, 13, 1, 2, 3, 45_000_000) {
        let record = LogRecord::new(LogLevel::Information, "batch", format_args!("日次処理完了"))
            .with_timestamp(ts);
        // "2026-12-13T10:02:03.045+09:00 [INF] [batch] 日次処理完了"
        Console::write_line(&jst_logger.format_record(&record));
    }
}
```

## format_record

[仕様を見る](../../docs/System.Logging/ConsoleLogger.md#format_record)

```rust
use dotrs::prelude::*;
use dotrs::System::Logging::{ColorChoice, ConsoleLogger, LogLevel, LogRecord};
use dotrs::System::UtcDateTime;

fn main_example() {
    let logger = ConsoleLogger::new(LogLevel::Information).with_color(ColorChoice::Never);
    let kvs = [("retry", "3"), ("msg", "hello world"), ("empty", "")];

    if let Some(ts) = UtcDateTime::from_ymd_hms_nano(2026, 12, 13, 1, 2, 3, 45_000_000) {
        let record = LogRecord::new(
            LogLevel::Warning,
            "http.server",
            format_args!("接続タイムアウト"),
        )
        .with_timestamp(ts)
        .with_key_values(&kvs);

        // 空白や空文字を含む KV 値は自動的に "..." でクォートされる
        let formatted = logger.format_record(&record);
        Console::write_line(&formatted);
    }
}
```

## default

[仕様を見る](../../docs/System.Logging/ConsoleLogger.md#default)

```rust
use dotrs::System::Logging::{ConsoleLogger, LogLevel, Logger};

fn main_example() {
    // 既定は LogLevel::Information / stdout / ColorChoice::Auto / UTC
    let logger = ConsoleLogger::default();
    if logger.is_enabled(LogLevel::Information) && !logger.is_enabled(LogLevel::Debug) {
        // 既定構成どおりのフィルタ判定
    }
}
```

## is_enabled

[仕様を見る](../../docs/System.Logging/ConsoleLogger.md#is_enabled)

```rust
use dotrs::System::Logging::{ConsoleLogger, LogLevel, Logger};

fn main_example() {
    let logger = ConsoleLogger::new(LogLevel::Warning);
    let warn_ok = logger.is_enabled(LogLevel::Warning);
    let err_ok = logger.is_enabled(LogLevel::Error);
    let info_ng = logger.is_enabled(LogLevel::Information);
    let none_ng = logger.is_enabled(LogLevel::None);
    let _ = (warn_ok, err_ok, info_ng, none_ng);
}
```

## log

[仕様を見る](../../docs/System.Logging/ConsoleLogger.md#log)

```rust
use dotrs::System::Logging::{ColorChoice, ConsoleLogger, LogLevel, LogRecord, Logger};

fn main_example() {
    let logger = ConsoleLogger::new(LogLevel::Information).with_color(ColorChoice::Auto);
    let kvs = [("user_id", "1001")];

    let debug_rec = LogRecord::new(LogLevel::Debug, "auth", format_args!("スキップされる詳細ログ"));
    logger.log(&debug_rec);

    let info_rec = LogRecord::new(LogLevel::Information, "auth", format_args!("ログイン成功"))
        .with_key_values(&kvs);
    logger.log(&info_rec);
}
```
