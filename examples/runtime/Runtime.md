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
    format!(
        "{}, {}!",
        items.first().copied().unwrap_or(""),
        items.get(1).copied().unwrap_or("")
    )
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

## uefi_context

[仕様を見る](../../docs/runtime/Runtime.md#uefi_context)

```rust
use dotrs::runtime::uefi_context;

pub fn has_uefi_boot_services() -> bool {
    match uefi_context() {
        Some(ctx) => ctx.image_handle_addr() != 0 && ctx.system_table_addr() != 0,
        None => false,
    }
}
```

## try_init_bare_metal

[仕様を見る](../../docs/runtime/Runtime.md#try_init_bare_metal)

```rust
use dotrs::runtime::{BareMetalConfig, RuntimeError, try_init_bare_metal};

fn console_write_hook(_bytes: &[u8]) -> Result<(), RuntimeError> {
    Ok(())
}

pub fn init_runtime_hooks(heap: &'static mut [u8]) -> Result<(), RuntimeError> {
    let config = BareMetalConfig::new()
        .with_heap(heap)
        .with_console_write(console_write_hook);
    try_init_bare_metal(config)
}
```

## try_enter_bare_metal_mode

[仕様を見る](../../docs/runtime/Runtime.md#try_enter_bare_metal_mode)

```rust
use dotrs::runtime::{RuntimeErrorKind, try_enter_bare_metal_mode};

pub fn transition_to_bare_metal() -> bool {
    match try_enter_bare_metal_mode() {
        Ok(()) => true,
        Err(err) => err.kind() == RuntimeErrorKind::UnsupportedPlatform,
    }
}
```

## try_register_fs_driver

[仕様を見る](../../docs/runtime/Runtime.md#try_register_fs_driver)

```rust
use dotrs::runtime::{BareMetalFsDriver, RuntimeError, try_register_fs_driver};

struct NullFsDriver;

impl BareMetalFsDriver for NullFsDriver {}

static NULL_FS: NullFsDriver = NullFsDriver;

pub fn register_null_fs() -> Result<(), RuntimeError> {
    try_register_fs_driver(&NULL_FS)
}
```

## try_register_net_driver

[仕様を見る](../../docs/runtime/Runtime.md#try_register_net_driver)

```rust
use dotrs::runtime::{BareMetalNetDriver, RuntimeError, try_register_net_driver};

struct NullNetDriver;

impl BareMetalNetDriver for NullNetDriver {}

static NULL_NET: NullNetDriver = NullNetDriver;

pub fn register_null_net() -> Result<(), RuntimeError> {
    try_register_net_driver(&NULL_NET)
}
```
