[サンプル集トップ](../index.md) > [runtime](./index.md) > Runtime ｜ [仕様リファレンスへ戻る](../../docs/runtime/Runtime.md)

# Runtime コード例

## entry

[仕様を見る](../../docs/runtime/Runtime.md#entry)

```rust
#![no_std]
#![no_main]
#![forbid(unsafe_code)]
#![windows_subsystem = "console"]

use dotrs::prelude::*;

fn app_main() -> IoResult<()> {
    let pid = Environment::process_id();
    Console::write_line(&format!("プロセス開始: PID={pid}"));
    Ok(())
}

dotrs::entry!(app_main);
```

## async_entry

[仕様を見る](../../docs/runtime/Runtime.md#async_entry)

```rust
#![no_std]
#![no_main]
#![forbid(unsafe_code)]
#![windows_subsystem = "console"]

use dotrs::prelude::*;

async fn async_main() -> IoResult<()> {
    Task::delay(10).await;
    Console::write_line("非同期エントリポイントの実行が完了しました");
    Ok(())
}

dotrs::async_entry!(async_main);
```

## system_allocator

[仕様を見る](../../docs/runtime/Runtime.md#system_allocator)

```rust
#![no_std]
#![forbid(unsafe_code)]

// `default-features = false` で `standalone-runtime` を無効化した環境向けの明示登録例
#[global_allocator]
static ALLOCATOR: dotrs::runtime::SystemAllocator = dotrs::runtime::SystemAllocator;

use dotrs::prelude::*;

pub fn build_greeting(name: &str) -> String {
    let mut items = Vec::new();
    items.push("Hello");
    items.push(name);
    format!("{}, {}!", items.first().copied().unwrap_or(""), items.get(1).copied().unwrap_or(""))
}
```

## exit_process

[仕様を見る](../../docs/runtime/Runtime.md#exit_process)

```rust
use dotrs::prelude::*;

pub fn abort_with_code(has_error: bool) -> u32 {
    if has_error {
        Console::write_error_line("致命的な設定不備を検出したため終了します");
        let _ = Console::flush_error();
        dotrs::runtime::exit_process(2);
    }
    0
}
```

## now_micros

[仕様を見る](../../docs/runtime/Runtime.md#now_micros)

```rust
use dotrs::prelude::*;

pub fn measure_micros_elapsed() -> u64 {
    let start = dotrs::runtime::now_micros();
    let mut sum = 0u64;
    for i in 1..=1_000u64 {
        sum = sum.saturating_add(i);
    }
    let end = dotrs::runtime::now_micros();
    let elapsed = end.saturating_sub(start);
    Console::write_line(&format!("計算結果={sum}, 経過={elapsed}us"));
    elapsed
}
```
