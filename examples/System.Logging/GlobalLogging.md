[サンプル集トップ](../index.md) > [System.Logging](./index.md) > GlobalLogging ｜ [仕様リファレンスへ戻る](../../docs/System.Logging/GlobalLogging.md)

# GlobalLogging コード例

## set_global_logger

[仕様を見る](../../docs/System.Logging/GlobalLogging.md#set_global_logger)

```rust
use dotrs::prelude::*;
use dotrs::System::Diagnostics::Logging as DiagLogging;
use dotrs::System::Logging::{self, ColorChoice, ConsoleLogger, LogLevel, NullLogger};

fn main_example() {
    let logger = Arc::new(ConsoleLogger::new(LogLevel::Information).with_color(ColorChoice::Never));
    // set_global_logger は既存設定を上書きし、max_log_level も自動同期する
    Logging::set_global_logger(logger);
    Logging::log_info("app", format_args!("グローバルロガーを設定しました"));

    // 別名空間 System::Diagnostics::Logging からも同一のグローバルスロットへアクセス可能
    DiagLogging::set_global_logger(Arc::new(NullLogger));
}
```

## try_set_global_logger

[仕様を見る](../../docs/System.Logging/GlobalLogging.md#try_set_global_logger)

```rust
use dotrs::prelude::*;
use dotrs::System::Logging::{self, ConsoleLogger, LogLevel, Logger};

fn main_example() {
    let first: Arc<dyn Logger> = Arc::new(ConsoleLogger::new(LogLevel::Debug));
    match Logging::try_set_global_logger(first) {
        Ok(()) => Logging::log_debug("init", format_args!("初回グローバルロガー登録成功")),
        Err(_rejected) => Logging::log_warn("init", format_args!("既にグローバルロガーが登録済み")),
    }
}
```

## global_logger

[仕様を見る](../../docs/System.Logging/GlobalLogging.md#global_logger)

```rust
use dotrs::prelude::*;
use dotrs::System::Logging::{self, LogLevel, LogRecord};

fn main_example() {
    // 未設定時は NullLogger が返る
    let current = Logging::global_logger();
    if current.is_enabled(LogLevel::Information) {
        current.log(&LogRecord::new(
            LogLevel::Information,
            "direct",
            format_args!("取得したグローバルロガーへ直接出力"),
        ));
    }
}
```

## set_max_log_level

[仕様を見る](../../docs/System.Logging/GlobalLogging.md#set_max_log_level)

```rust
use dotrs::prelude::*;
use dotrs::System::Logging::{self, ConsoleLogger, LogLevel};

fn main_example() {
    Logging::set_global_logger(Arc::new(ConsoleLogger::new(LogLevel::Trace)));
    // 運用中に Warning 以上のみへ一時絞り込み
    Logging::set_max_log_level(LogLevel::Warning);
    Logging::log_info("metrics", format_args!("フィルタにより出力されない"));
    Logging::log_warn("metrics", format_args!("警告以上のため出力される"));
}
```

## max_log_level

[仕様を見る](../../docs/System.Logging/GlobalLogging.md#max_log_level)

```rust
use dotrs::prelude::*;
use dotrs::System::Logging::{self, ConsoleLogger, LogLevel};

fn main_example() {
    Logging::set_global_logger(Arc::new(ConsoleLogger::new(LogLevel::Debug)));
    let current_min = Logging::max_log_level();
    Console::write_line(&format!("現在のグローバル最小レベル: {current_min}"));
}
```

## log_record

[仕様を見る](../../docs/System.Logging/GlobalLogging.md#log_record)

```rust
use dotrs::prelude::*;
use dotrs::System::Logging::{self, ConsoleLogger, LogLevel, LogRecord};

fn main_example() {
    Logging::set_global_logger(Arc::new(ConsoleLogger::new(LogLevel::Information)));
    let kvs = [("request_id", "req-001"), ("status", "200")];
    let record = LogRecord::new(
        LogLevel::Information,
        "http.access",
        format_args!("リクエスト処理完了"),
    )
    .with_key_values(&kvs);

    Logging::log_record(&record);
}
```

## log

[仕様を見る](../../docs/System.Logging/GlobalLogging.md#log)

```rust
use dotrs::System::Logging::{self, LogLevel};

fn emit_dynamic(level: LogLevel, module: &str, code: i32) {
    Logging::log(level, module, format_args!("status_code={code}"));
}

fn main_example() {
    emit_dynamic(LogLevel::Warning, "health", 503);
}
```

## log_trace

[仕様を見る](../../docs/System.Logging/GlobalLogging.md#log_trace)

```rust
use dotrs::System::Logging;

fn main_example() {
    Logging::log_trace("parser", format_args!("トークン読込位置 byte_offset={}", 128));
}
```

## log_debug

[仕様を見る](../../docs/System.Logging/GlobalLogging.md#log_debug)

```rust
use dotrs::System::Logging;

fn main_example() {
    Logging::log_debug("cache", format_args!("キー検索ヒット hit_count={}", 42));
}
```

## log_info

[仕様を見る](../../docs/System.Logging/GlobalLogging.md#log_info)

```rust
use dotrs::System::Logging;

fn main_example() {
    Logging::log_info("app", format_args!("構成ファイルの読み込みが完了しました"));
}
```

## log_warn

[仕様を見る](../../docs/System.Logging/GlobalLogging.md#log_warn)

```rust
use dotrs::System::Logging;

fn main_example() {
    Logging::log_warn("pool", format_args!("接続プールの残容量が少なくなっています"));
}
```

## log_error

[仕様を見る](../../docs/System.Logging/GlobalLogging.md#log_error)

```rust
use dotrs::System::Logging;

fn main_example() {
    Logging::log_error("db", format_args!("トランザクションの確定に失敗しました"));
}
```

## log_critical

[仕様を見る](../../docs/System.Logging/GlobalLogging.md#log_critical)

```rust
use dotrs::System::Logging;

fn main_example() {
    Logging::log_critical("runtime", format_args!("回復不能なリソース枯渇を検出しました"));
}
```
