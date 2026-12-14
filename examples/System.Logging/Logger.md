[サンプル集トップ](../index.md) > [System.Logging](./index.md) > Logger ｜ [仕様リファレンスへ戻る](../../docs/System.Logging/Logger.md)

# Logger コード例

## is_enabled

[仕様を見る](../../docs/System.Logging/Logger.md#is_enabled)

```rust
use dotrs::prelude::*;
use dotrs::System::Logging::{ConsoleLogger, LogLevel, Logger};

fn write_diagnostic(logger: &dyn Logger, elapsed_ms: u64) {
    // 無効レベルのフォーマットコストを回避するため事前に is_enabled で判定する
    if logger.is_enabled(LogLevel::Debug) {
        Console::write_line(&format!("Debug 有効: elapsed_ms={elapsed_ms}"));
    }
    if !logger.is_enabled(LogLevel::None) {
        Console::write_line("LogLevel::None は出力対象外");
    }
}

fn main_example() {
    let logger = ConsoleLogger::new(LogLevel::Information);
    write_diagnostic(&logger, 12);
}
```

## log

[仕様を見る](../../docs/System.Logging/Logger.md#log)

```rust
use dotrs::prelude::*;
use dotrs::System::Logging::{LogLevel, LogRecord, Logger};
use dotrs::System::Threading::Mutex;

struct InMemoryLogger {
    min_level: LogLevel,
    lines: Mutex<Vec<String>>,
}

impl InMemoryLogger {
    const fn new(min_level: LogLevel) -> Self {
        Self {
            min_level,
            lines: Mutex::new(Vec::new()),
        }
    }
}

impl Logger for InMemoryLogger {
    fn is_enabled(&self, level: LogLevel) -> bool {
        level != LogLevel::None && level >= self.min_level
    }

    fn log(&self, record: &LogRecord<'_>) {
        if !self.is_enabled(record.level) {
            return;
        }
        let line = format!("[{}] [{}] {}", record.level.short_label(), record.target, record.message);
        self.lines.lock().push(line);
    }
}

fn emit_startup(logger: &Arc<dyn Logger>) {
    let kvs = [("service", "api"), ("port", "8080")];
    let record = LogRecord::new(
        LogLevel::Information,
        "app.startup",
        format_args!("サーバーを起動しました"),
    )
    .with_key_values(&kvs);
    logger.log(&record);
}

fn main_example() {
    let mem = Arc::new(InMemoryLogger::new(LogLevel::Information));
    let shared: Arc<dyn Logger> = Arc::clone(&mem) as Arc<dyn Logger>;
    emit_startup(&shared);
    if let Some(first) = mem.lines.lock().first() {
        Console::write_line(first);
    }
}
```
