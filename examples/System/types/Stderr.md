[サンプル集トップ](../../index.md) > [System](../index.md) > Stderr ｜ [仕様リファレンスへ戻る](../../../docs/System/types/Stderr.md)

# Stderr コード例

## new

[仕様を見る](../../../docs/System/types/Stderr.md#new)

```rust
use dotrs::prelude::*;
use dotrs::System::Stderr;

pub fn create_stderr_handles() -> (Stderr, Stderr) {
    let e1 = Stderr::new();
    let e2 = Console::stderr();
    (e1, e2)
}
```

## write_str

[仕様を見る](../../../docs/System/types/Stderr.md#write_str)

```rust
use dotrs::prelude::*;

pub fn report_warning(msg: &str) -> IoResult<()> {
    let mut stderr = Console::stderr();
    stderr.write_str("WARN: ")?;
    stderr.write_str(msg)?;
    stderr.write_str(Environment::NEW_LINE)
}
```

## write

[仕様を見る](../../../docs/System/types/Stderr.md#write)

```rust
use dotrs::prelude::*;

pub fn write_error_bytes(data: &[u8]) -> IoResult<()> {
    let mut stderr = Console::stderr();
    stderr.write_all(data)
}
```

## flush

[仕様を見る](../../../docs/System/types/Stderr.md#flush)

```rust
use dotrs::prelude::*;

pub fn log_and_flush_err(msg: &str) -> IoResult<()> {
    let mut stderr = Console::stderr();
    stderr.write_str(msg)?;
    stderr.flush()
}
```

## write_async

[仕様を見る](../../../docs/System/types/Stderr.md#write_async)

```rust
use dotrs::prelude::*;

pub async fn write_error_async(msg: &[u8]) -> IoResult<usize> {
    let mut stderr = Console::stderr();
    stderr.write_async(msg).await
}
```

## flush_async

[仕様を見る](../../../docs/System/types/Stderr.md#flush_async)

```rust
use dotrs::prelude::*;

pub async fn write_and_flush_error_async() -> IoResult<()> {
    let mut stderr = Console::stderr();
    stderr.write_all_async(b"ERR: operation failed\n").await?;
    stderr.flush_async().await
}
```
