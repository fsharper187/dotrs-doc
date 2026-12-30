[サンプル集トップ](../../index.md) > [runtime](../index.md) > BareMetalConfig ｜ [仕様リファレンスへ戻る](../../../docs/runtime/types/BareMetalConfig.md)

# BareMetalConfig コード例

## new

[仕様を見る](../../../docs/runtime/types/BareMetalConfig.md#new)

```rust
use dotrs::runtime::BareMetalConfig;

pub fn build_empty_config() -> BareMetalConfig {
    BareMetalConfig::new()
}
```

## with_heap

[仕様を見る](../../../docs/runtime/types/BareMetalConfig.md#with_heap)

```rust
use dotrs::runtime::BareMetalConfig;

pub fn config_with_heap(region: &'static mut [u8]) -> BareMetalConfig {
    BareMetalConfig::new().with_heap(region)
}
```

## with_console_write

[仕様を見る](../../../docs/runtime/types/BareMetalConfig.md#with_console_write)

```rust
use dotrs::runtime::{BareMetalConfig, RuntimeError};

fn write_stdout_hook(_bytes: &[u8]) -> Result<(), RuntimeError> {
    Ok(())
}

pub fn config_with_console_write() -> BareMetalConfig {
    BareMetalConfig::new().with_console_write(write_stdout_hook)
}
```

## with_console_error_write

[仕様を見る](../../../docs/runtime/types/BareMetalConfig.md#with_console_error_write)

```rust
use dotrs::runtime::{BareMetalConfig, RuntimeError};

fn write_stderr_hook(_bytes: &[u8]) -> Result<(), RuntimeError> {
    Ok(())
}

pub fn config_with_console_error_write() -> BareMetalConfig {
    BareMetalConfig::new().with_console_error_write(write_stderr_hook)
}
```

## with_console_read

[仕様を見る](../../../docs/runtime/types/BareMetalConfig.md#with_console_read)

```rust
use dotrs::runtime::{BareMetalConfig, RuntimeError};

fn read_stdin_hook(_buf: &mut [u8]) -> Result<usize, RuntimeError> {
    Ok(0)
}

pub fn config_with_console_read() -> BareMetalConfig {
    BareMetalConfig::new().with_console_read(read_stdin_hook)
}
```

## with_monotonic_micros

[仕様を見る](../../../docs/runtime/types/BareMetalConfig.md#with_monotonic_micros)

```rust
use dotrs::runtime::BareMetalConfig;

fn mono_micros_hook() -> u64 {
    0
}

pub fn config_with_monotonic_micros() -> BareMetalConfig {
    BareMetalConfig::new().with_monotonic_micros(mono_micros_hook)
}
```

## with_utc_unix_nanos

[仕様を見る](../../../docs/runtime/types/BareMetalConfig.md#with_utc_unix_nanos)

```rust
use dotrs::runtime::BareMetalConfig;

fn utc_nanos_hook() -> Option<i128> {
    None
}

pub fn config_with_utc_unix_nanos() -> BareMetalConfig {
    BareMetalConfig::new().with_utc_unix_nanos(utc_nanos_hook)
}
```

## with_sleep_micros

[仕様を見る](../../../docs/runtime/types/BareMetalConfig.md#with_sleep_micros)

```rust
use dotrs::runtime::BareMetalConfig;

fn sleep_micros_hook(micros: u64) {
    let mut left = micros;
    while left > 0 {
        core::hint::spin_loop();
        left = left.saturating_sub(1);
    }
}

pub fn config_with_sleep_micros() -> BareMetalConfig {
    BareMetalConfig::new().with_sleep_micros(sleep_micros_hook)
}
```

## with_fill_random

[仕様を見る](../../../docs/runtime/types/BareMetalConfig.md#with_fill_random)

```rust
use dotrs::runtime::{BareMetalConfig, RuntimeError, RuntimeErrorKind};

fn fill_random_hook(_dest: &mut [u8]) -> Result<(), RuntimeError> {
    Err(RuntimeError::new(RuntimeErrorKind::UnsupportedPlatform))
}

pub fn config_with_fill_random() -> BareMetalConfig {
    BareMetalConfig::new().with_fill_random(fill_random_hook)
}
```

## with_exit_handler

[仕様を見る](../../../docs/runtime/types/BareMetalConfig.md#with_exit_handler)

```rust
use dotrs::runtime::BareMetalConfig;

fn exit_hook(_code: i32) -> ! {
    loop {
        core::hint::spin_loop();
    }
}

pub fn config_with_exit_handler() -> BareMetalConfig {
    BareMetalConfig::new().with_exit_handler(exit_hook)
}
```
