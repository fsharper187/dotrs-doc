[サンプル集トップ](../../index.md) > [System](../index.md) > Stdout ｜ [仕様リファレンスへ戻る](../../../docs/System/types/Stdout.md)

# Stdout コード例

## new

[仕様を見る](../../../docs/System/types/Stdout.md#new)

```rust
use dotrs::prelude::*;
use dotrs::System::Stdout;

pub fn create_stdout_handles() -> (Stdout, Stdout) {
    let o1 = Stdout::new();
    let o2 = Console::stdout();
    (o1, o2)
}
```

## write_str

[仕様を見る](../../../docs/System/types/Stdout.md#write_str)

```rust
use dotrs::prelude::*;

pub fn write_message_checked(msg: &str) -> IoResult<()> {
    let mut stdout = Console::stdout();
    stdout.write_str(msg)?;
    stdout.write_str(Environment::NEW_LINE)
}
```

## write

[仕様を見る](../../../docs/System/types/Stdout.md#write)

```rust
use dotrs::prelude::*;

pub fn write_bytes_to_stdout(data: &[u8]) -> IoResult<usize> {
    let mut stdout = Console::stdout();
    stdout.write_all(data)?;
    Ok(data.len())
}
```

## flush

[仕様を見る](../../../docs/System/types/Stdout.md#flush)

```rust
use dotrs::prelude::*;

pub fn write_prompt_and_flush(prompt: &str) -> IoResult<()> {
    let mut stdout = Console::stdout();
    stdout.write_str(prompt)?;
    stdout.flush()
}
```

## write_async

[仕様を見る](../../../docs/System/types/Stdout.md#write_async)

```rust
use dotrs::prelude::*;

pub async fn write_banner_async() -> IoResult<()> {
    let mut stdout = Console::stdout();
    stdout.write_all_async(b"Async stdout output\n").await?;
    Ok(())
}
```

## flush_async

[仕様を見る](../../../docs/System/types/Stdout.md#flush_async)

```rust
use dotrs::prelude::*;

pub async fn flush_stdout_async() -> IoResult<()> {
    let mut stdout = Console::stdout();
    let _ = stdout.write_async(b"flushing... ").await?;
    stdout.flush_async().await
}
```
