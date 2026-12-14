[サンプル集トップ](../../index.md) > [System.Diagnostics](../index.md) > ChildStreams ｜ [仕様リファレンスへ戻る](../../../docs/System.Diagnostics/types/ChildStreams.md)

# ChildStreams コード例

`ChildStdin`・`ChildStdout`・`ChildStderr` の全 12 トレイトメソッドのコンパイル可能なコード例です（`feature = "process"` が必要です）。

## childstdin_write
[仕様を見る](../../../docs/System.Diagnostics/types/ChildStreams.md#childstdin_write)

```rust
use dotrs::prelude::*;
use dotrs::System::Diagnostics::ChildStdin;

fn childstdin_write_example() -> IoResult<usize> {
    let mut child = ProcessStartInfo::new("sh")
        .args(["-c", "cat >/dev/null"])
        .stdin(Stdio::Piped)
        .start()?;
    let mut written = 0usize;
    if let Some(mut stdin) = child.stdin.take() {
        let stdin_ref: &mut ChildStdin = &mut stdin;
        written = stdin_ref.write(b"hello")?;
    }
    let _ = child.wait()?;
    Ok(written)
}
```

## childstdin_flush
[仕様を見る](../../../docs/System.Diagnostics/types/ChildStreams.md#childstdin_flush)

```rust
use dotrs::prelude::*;

fn childstdin_flush_example() -> IoResult<()> {
    let mut child = ProcessStartInfo::new("sh")
        .args(["-c", "cat >/dev/null"])
        .stdin(Stdio::Piped)
        .start()?;
    if let Some(mut stdin) = child.stdin.take() {
        stdin.write_all(b"line\n")?;
        stdin.flush()?;
    }
    let _ = child.wait()?;
    Ok(())
}
```

## childstdin_write_async
[仕様を見る](../../../docs/System.Diagnostics/types/ChildStreams.md#childstdin_write_async)

```rust
use dotrs::prelude::*;

async fn childstdin_write_async_example() -> IoResult<usize> {
    let mut child = ProcessStartInfo::new("sh")
        .args(["-c", "cat >/dev/null"])
        .stdin(Stdio::Piped)
        .start()?;
    let mut written = 0usize;
    if let Some(mut stdin) = child.stdin.take() {
        written = stdin.write_async(b"async-data").await?;
    }
    let _ = child.wait_async().await?;
    Ok(written)
}
```

## childstdin_flush_async
[仕様を見る](../../../docs/System.Diagnostics/types/ChildStreams.md#childstdin_flush_async)

```rust
use dotrs::prelude::*;

async fn childstdin_flush_async_example() -> IoResult<()> {
    let mut child = ProcessStartInfo::new("sh")
        .args(["-c", "cat >/dev/null"])
        .stdin(Stdio::Piped)
        .start()?;
    if let Some(mut stdin) = child.stdin.take() {
        stdin.write_all_async(b"hello\n").await?;
        stdin.flush_async().await?;
    }
    let _ = child.wait_async().await?;
    Ok(())
}
```

## childstdout_read
[仕様を見る](../../../docs/System.Diagnostics/types/ChildStreams.md#childstdout_read)

```rust
use dotrs::prelude::*;
use dotrs::System::Diagnostics::ChildStdout;

fn childstdout_read_example() -> IoResult<usize> {
    let mut child = ProcessStartInfo::new("sh")
        .args(["-c", "printf 'abc'"])
        .stdin(Stdio::Null)
        .stdout(Stdio::Piped)
        .start()?;
    let mut n = 0usize;
    if let Some(mut stdout) = child.stdout.take() {
        let out_ref: &mut ChildStdout = &mut stdout;
        let mut buf = [0u8; 16];
        n = out_ref.read(&mut buf)?;
    }
    let _ = child.wait()?;
    Ok(n)
}
```

## childstdout_read_to_end
[仕様を見る](../../../docs/System.Diagnostics/types/ChildStreams.md#childstdout_read_to_end)

```rust
use dotrs::prelude::*;

fn childstdout_read_to_end_example() -> IoResult<Vec<u8>> {
    let mut child = ProcessStartInfo::new("sh")
        .args(["-c", "printf 'stdout-all'"])
        .stdin(Stdio::Null)
        .stdout(Stdio::Piped)
        .start()?;
    let mut buf = Vec::new();
    if let Some(mut stdout) = child.stdout.take() {
        let _ = stdout.read_to_end(&mut buf)?;
    }
    let _ = child.wait()?;
    Ok(buf)
}
```

## childstdout_read_async
[仕様を見る](../../../docs/System.Diagnostics/types/ChildStreams.md#childstdout_read_async)

```rust
use dotrs::prelude::*;

async fn childstdout_read_async_example() -> IoResult<usize> {
    let mut child = ProcessStartInfo::new("sh")
        .args(["-c", "printf 'xyz'"])
        .stdin(Stdio::Null)
        .stdout(Stdio::Piped)
        .start()?;
    let mut n = 0usize;
    if let Some(mut stdout) = child.stdout.take() {
        let mut buf = [0u8; 16];
        n = stdout.read_async(&mut buf).await?;
    }
    let _ = child.wait_async().await?;
    Ok(n)
}
```

## childstdout_read_to_end_async
[仕様を見る](../../../docs/System.Diagnostics/types/ChildStreams.md#childstdout_read_to_end_async)

```rust
use dotrs::prelude::*;

async fn childstdout_read_to_end_async_example() -> IoResult<Vec<u8>> {
    let mut child = ProcessStartInfo::new("sh")
        .args(["-c", "printf 'async-stdout'"])
        .stdin(Stdio::Null)
        .stdout(Stdio::Piped)
        .start()?;
    let mut buf = Vec::new();
    if let Some(mut stdout) = child.stdout.take() {
        let _ = stdout.read_to_end_async(&mut buf).await?;
    }
    let _ = child.wait_async().await?;
    Ok(buf)
}
```

## childstderr_read
[仕様を見る](../../../docs/System.Diagnostics/types/ChildStreams.md#childstderr_read)

```rust
use dotrs::prelude::*;
use dotrs::System::Diagnostics::ChildStderr;

fn childstderr_read_example() -> IoResult<usize> {
    let mut child = ProcessStartInfo::new("sh")
        .args(["-c", "printf 'err' >&2"])
        .stdin(Stdio::Null)
        .stderr(Stdio::Piped)
        .start()?;
    let mut n = 0usize;
    if let Some(mut stderr) = child.stderr.take() {
        let err_ref: &mut ChildStderr = &mut stderr;
        let mut buf = [0u8; 16];
        n = err_ref.read(&mut buf)?;
    }
    let _ = child.wait()?;
    Ok(n)
}
```

## childstderr_read_to_end
[仕様を見る](../../../docs/System.Diagnostics/types/ChildStreams.md#childstderr_read_to_end)

```rust
use dotrs::prelude::*;

fn childstderr_read_to_end_example() -> IoResult<Vec<u8>> {
    let mut child = ProcessStartInfo::new("sh")
        .args(["-c", "printf 'stderr-all' >&2"])
        .stdin(Stdio::Null)
        .stderr(Stdio::Piped)
        .start()?;
    let mut buf = Vec::new();
    if let Some(mut stderr) = child.stderr.take() {
        let _ = stderr.read_to_end(&mut buf)?;
    }
    let _ = child.wait()?;
    Ok(buf)
}
```

## childstderr_read_async
[仕様を見る](../../../docs/System.Diagnostics/types/ChildStreams.md#childstderr_read_async)

```rust
use dotrs::prelude::*;

async fn childstderr_read_async_example() -> IoResult<usize> {
    let mut child = ProcessStartInfo::new("sh")
        .args(["-c", "printf 'e1' >&2"])
        .stdin(Stdio::Null)
        .stderr(Stdio::Piped)
        .start()?;
    let mut n = 0usize;
    if let Some(mut stderr) = child.stderr.take() {
        let mut buf = [0u8; 16];
        n = stderr.read_async(&mut buf).await?;
    }
    let _ = child.wait_async().await?;
    Ok(n)
}
```

## childstderr_read_to_end_async
[仕様を見る](../../../docs/System.Diagnostics/types/ChildStreams.md#childstderr_read_to_end_async)

```rust
use dotrs::prelude::*;

async fn childstderr_read_to_end_async_example() -> IoResult<Vec<u8>> {
    let mut child = ProcessStartInfo::new("sh")
        .args(["-c", "printf 'async-stderr' >&2"])
        .stdin(Stdio::Null)
        .stderr(Stdio::Piped)
        .start()?;
    let mut buf = Vec::new();
    if let Some(mut stderr) = child.stderr.take() {
        let _ = stderr.read_to_end_async(&mut buf).await?;
    }
    let _ = child.wait_async().await?;
    Ok(buf)
}
```
