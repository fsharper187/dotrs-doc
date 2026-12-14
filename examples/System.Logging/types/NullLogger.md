[サンプル集トップ](../../index.md) > [System.Logging](../index.md) > NullLogger ｜ [仕様リファレンスへ戻る](../../../docs/System.Logging/types/NullLogger.md)

# NullLogger コード例

## is_enabled

[仕様を見る](../../../docs/System.Logging/types/NullLogger.md#is_enabled)

```rust
use dotrs::System::Logging::{LogLevel, Logger, NULL_LOGGER, NullLogger};

fn main_example() {
    let local = NullLogger;
    // すべてのレベルに対して常に false を返す
    let trace_enabled = local.is_enabled(LogLevel::Trace);
    let critical_enabled = NULL_LOGGER.is_enabled(LogLevel::Critical);
    let none_enabled = NULL_LOGGER.is_enabled(LogLevel::None);
    let _ = (trace_enabled, critical_enabled, none_enabled);
}
```

## log

[仕様を見る](../../../docs/System.Logging/types/NullLogger.md#log)

```rust
use dotrs::prelude::*;
use dotrs::System::Logging::{self, LogLevel, LogRecord, Logger, NULL_LOGGER, NullLogger};

fn main_example() {
    // 静的インスタンス NULL_LOGGER を &dyn Logger として借用して渡せる
    let sink: &dyn Logger = &NULL_LOGGER;
    sink.log(&LogRecord::new(
        LogLevel::Critical,
        "null",
        format_args!("何も出力せずに破棄される"),
    ));

    // グローバルロガーを NullLogger でリセットする用途
    Logging::set_global_logger(Arc::new(NullLogger));
}
```
