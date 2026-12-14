[サンプル集トップ](../../index.md) > [System](../index.md) > Stdin ｜ [仕様リファレンスへ戻る](../../../docs/System/types/Stdin.md)

# Stdin コード例

## new

[仕様を見る](../../../docs/System/types/Stdin.md#new)

```rust
use dotrs::prelude::*;
use dotrs::System::Stdin;

pub fn create_stdin_handles() -> (Stdin, Stdin) {
    let s1 = Stdin::new();
    let s2 = Console::stdin();
    (s1, s2)
}
```

## read_line

[仕様を見る](../../../docs/System/types/Stdin.md#read_line)

```rust
use dotrs::prelude::*;
use dotrs::System::Stdin;

pub fn read_all_lines_sync() -> IoResult<Vec<String>> {
    let mut stdin = Stdin::new();
    let mut lines = Vec::new();
    while let Some(line) = stdin.read_line()? {
        lines.push(line);
    }
    Ok(lines)
}
```

## read_line_async

[仕様を見る](../../../docs/System/types/Stdin.md#read_line_async)

```rust
use dotrs::prelude::*;

pub async fn read_first_line_async() -> IoResult<Option<String>> {
    let mut stdin = Console::stdin();
    stdin.read_line_async().await
}
```

## read

[仕様を見る](../../../docs/System/types/Stdin.md#read)

```rust
use dotrs::prelude::*;

pub fn read_head_bytes() -> IoResult<Vec<u8>> {
    let mut stdin = Console::stdin();
    let mut buf = [0u8; 64];
    let n = stdin.read(&mut buf)?;
    let slice = buf.get(..n).unwrap_or(&[]);
    Ok(slice.to_vec())
}
```

## read_async

[仕様を見る](../../../docs/System/types/Stdin.md#read_async)

```rust
use dotrs::prelude::*;

pub async fn read_all_text_from_stdin_async() -> IoResult<String> {
    let mut stdin = Console::stdin();
    let mut text = String::new();
    stdin.read_to_string_async(&mut text).await?;
    Ok(text)
}
```
