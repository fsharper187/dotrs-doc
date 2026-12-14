[サンプル集トップ](../index.md) > [System.Diagnostics](./index.md) > Process ｜ [仕様リファレンスへ戻る](../../docs/System.Diagnostics/Process.md)

# Process コード例

`Process` の全 21 公開メソッドのコンパイル可能なコード例です（`feature = "process"` が必要です）。

## start
[仕様を見る](../../docs/System.Diagnostics/Process.md#start)

```rust
use dotrs::prelude::*;

fn start_example() -> IoResult<bool> {
    let info = ProcessStartInfo::new("sh")
        .args(["-c", "echo started"])
        .stdin(Stdio::Null)
        .stdout(Stdio::Piped);
    let mut child = Process::start(&info)?;
    let status = child.wait()?;
    Ok(status.success())
}
```

## run
[仕様を見る](../../docs/System.Diagnostics/Process.md#run)

```rust
use dotrs::prelude::*;
use dotrs::System::Diagnostics::ExitStatus;

fn run_example() -> IoResult<ExitStatus> {
    let info = ProcessStartInfo::new("sh").args(["-c", "exit 0"]);
    Process::run(&info)
}
```

## run_async
[仕様を見る](../../docs/System.Diagnostics/Process.md#run_async)

```rust
use dotrs::prelude::*;
use dotrs::System::Diagnostics::ExitStatus;

async fn run_async_example() -> IoResult<ExitStatus> {
    let info = ProcessStartInfo::new("sh").args(["-c", "exit 0"]);
    Process::run_async(&info).await
}
```

## run_with_token_async
[仕様を見る](../../docs/System.Diagnostics/Process.md#run_with_token_async)

```rust
use dotrs::prelude::*;

async fn run_with_token_async_example() -> bool {
    let info = ProcessStartInfo::new("sh")
        .args(["-c", "sleep 5"])
        .stdin(Stdio::Null)
        .stdout(Stdio::Null)
        .stderr(Stdio::Null);
    let cts = CancellationTokenSource::new();
    cts.cancel_after_ms(20);
    match Process::run_with_token_async(&info, &cts.token()).await {
        Ok(status) => status.success(),
        Err(err) => err.kind() == IoErrorKind::OperationCanceled,
    }
}
```

## output
[仕様を見る](../../docs/System.Diagnostics/Process.md#output)

```rust
use dotrs::prelude::*;

fn output_example() -> IoResult<String> {
    let info = ProcessStartInfo::new("sh").args(["-c", "echo hello"]);
    let out = Process::output(&info)?;
    Ok(String::from(out.stdout_str()?))
}
```

## output_async
[仕様を見る](../../docs/System.Diagnostics/Process.md#output_async)

```rust
use dotrs::prelude::*;

async fn output_async_example() -> IoResult<String> {
    let info = ProcessStartInfo::new("sh").args(["-c", "echo async_hello"]);
    let out = Process::output_async(&info).await?;
    Ok(String::from(out.stdout_str()?))
}
```

## output_with_token_async
[仕様を見る](../../docs/System.Diagnostics/Process.md#output_with_token_async)

```rust
use dotrs::prelude::*;

async fn output_with_token_async_example() -> bool {
    let info = ProcessStartInfo::new("sh").args(["-c", "sleep 5"]);
    let cts = CancellationTokenSource::new();
    cts.cancel_after_ms(20);
    match Process::output_with_token_async(&info, &cts.token()).await {
        Ok(out) => out.success(),
        Err(err) => err.kind() == IoErrorKind::OperationCanceled,
    }
}
```

## id
[仕様を見る](../../docs/System.Diagnostics/Process.md#id)

```rust
use dotrs::prelude::*;

fn id_example() -> IoResult<u32> {
    let mut child = ProcessStartInfo::new("sh")
        .args(["-c", "exit 0"])
        .stdin(Stdio::Null)
        .start()?;
    let pid = child.id();
    let _ = child.wait()?;
    Ok(pid)
}
```

## current_resource_usage
[仕様を見る](../../docs/System.Diagnostics/Process.md#current_resource_usage)

```rust
use dotrs::prelude::*;

fn current_resource_usage_example() -> IoResult<bool> {
    let usage = Process::current_resource_usage()?;
    Ok(usage.pid == Environment::process_id() && usage.working_set_bytes > 0)
}
```

## is_running
[仕様を見る](../../docs/System.Diagnostics/Process.md#is_running)

```rust
use dotrs::prelude::*;

fn is_running_example() -> bool {
    let self_alive = Process::is_running(Environment::process_id());
    let zero_alive = Process::is_running(0);
    self_alive && !zero_alive
}
```

## try_wait
[仕様を見る](../../docs/System.Diagnostics/Process.md#try_wait)

```rust
use dotrs::prelude::*;

fn try_wait_example() -> IoResult<bool> {
    let mut child = ProcessStartInfo::new("sh")
        .args(["-c", "sleep 1"])
        .stdin(Stdio::Null)
        .start()?;
    let still_running = child.try_wait()?.is_none();
    child.kill()?;
    let _ = child.wait()?;
    Ok(still_running)
}
```

## wait
[仕様を見る](../../docs/System.Diagnostics/Process.md#wait)

```rust
use dotrs::prelude::*;

fn wait_example() -> IoResult<i32> {
    let mut child = ProcessStartInfo::new("sh")
        .args(["-c", "exit 7"])
        .stdin(Stdio::Null)
        .start()?;
    let status = child.wait()?;
    Ok(status.code())
}
```

## wait_timeout
[仕様を見る](../../docs/System.Diagnostics/Process.md#wait_timeout)

```rust
use dotrs::prelude::*;

fn wait_timeout_example() -> IoResult<bool> {
    let mut child = ProcessStartInfo::new("sh")
        .args(["-c", "sleep 1"])
        .stdin(Stdio::Null)
        .start()?;
    let timed_out = child.wait_timeout(TimeSpan::from_millis(15))?.is_none();
    child.kill()?;
    let _ = child.wait()?;
    Ok(timed_out)
}
```

## wait_or_kill_timeout
[仕様を見る](../../docs/System.Diagnostics/Process.md#wait_or_kill_timeout)

```rust
use dotrs::prelude::*;

fn wait_or_kill_timeout_example() -> bool {
    let Ok(mut child) = ProcessStartInfo::new("sh")
        .args(["-c", "sleep 5"])
        .stdin(Stdio::Null)
        .start()
    else {
        return false;
    };
    match child.wait_or_kill_timeout(TimeSpan::from_millis(20)) {
        Ok(status) => status.success(),
        Err(err) => err.kind() == IoErrorKind::TimedOut,
    }
}
```

## kill
[仕様を見る](../../docs/System.Diagnostics/Process.md#kill)

```rust
use dotrs::prelude::*;

fn kill_example() -> IoResult<()> {
    let mut child = ProcessStartInfo::new("sh")
        .args(["-c", "sleep 5"])
        .stdin(Stdio::Null)
        .start()?;
    child.kill()?;
    let _ = child.wait()?;
    Ok(())
}
```

## wait_with_output
[仕様を見る](../../docs/System.Diagnostics/Process.md#wait_with_output)

```rust
use dotrs::prelude::*;

fn wait_with_output_example() -> IoResult<bool> {
    let mut child = ProcessStartInfo::new("sh")
        .args(["-c", "cat"])
        .stdin(Stdio::Piped)
        .stdout(Stdio::Piped)
        .stderr(Stdio::Piped)
        .start()?;
    if let Some(mut stdin) = child.stdin.take() {
        stdin.write_all(b"ping")?;
        stdin.flush()?;
    }
    let out = child.wait_with_output()?;
    Ok(out.success() && out.stdout_str()? == "ping")
}
```

## wait_async
[仕様を見る](../../docs/System.Diagnostics/Process.md#wait_async)

```rust
use dotrs::prelude::*;

async fn wait_async_example() -> IoResult<bool> {
    let mut child = ProcessStartInfo::new("sh")
        .args(["-c", "exit 0"])
        .stdin(Stdio::Null)
        .start()?;
    let status = child.wait_async().await?;
    Ok(status.success())
}
```

## wait_with_token_async
[仕様を見る](../../docs/System.Diagnostics/Process.md#wait_with_token_async)

```rust
use dotrs::prelude::*;

async fn wait_with_token_async_example() -> IoResult<bool> {
    let mut child = ProcessStartInfo::new("sh")
        .args(["-c", "sleep 2"])
        .stdin(Stdio::Null)
        .start()?;
    let cts = CancellationTokenSource::new();
    cts.cancel_after_ms(15);
    let wait_canceled = matches!(
        child.wait_with_token_async(&cts.token()).await,
        Err(err) if err.kind() == IoErrorKind::OperationCanceled
    );
    let still_alive = child.try_wait()?.is_none();
    child.kill()?;
    let _ = child.wait()?;
    Ok(wait_canceled && still_alive)
}
```

## wait_or_kill_async
[仕様を見る](../../docs/System.Diagnostics/Process.md#wait_or_kill_async)

```rust
use dotrs::prelude::*;

async fn wait_or_kill_async_example() -> IoResult<bool> {
    let mut child = ProcessStartInfo::new("sh")
        .args(["-c", "sleep 5"])
        .stdin(Stdio::Null)
        .start()?;
    let cts = CancellationTokenSource::new();
    cts.cancel_after_ms(20);
    let canceled = matches!(
        child.wait_or_kill_async(&cts.token()).await,
        Err(err) if err.kind() == IoErrorKind::OperationCanceled
    );
    let exited = child.try_wait()?.is_some();
    Ok(canceled && exited)
}
```

## wait_with_output_async
[仕様を見る](../../docs/System.Diagnostics/Process.md#wait_with_output_async)

```rust
use dotrs::prelude::*;

async fn wait_with_output_async_example() -> IoResult<bool> {
    let child = ProcessStartInfo::new("sh")
        .args(["-c", "echo ok"])
        .stdin(Stdio::Null)
        .stdout(Stdio::Piped)
        .stderr(Stdio::Piped)
        .start()?;
    let out = child.wait_with_output_async().await?;
    Ok(out.success())
}
```

## wait_with_output_or_kill_async
[仕様を見る](../../docs/System.Diagnostics/Process.md#wait_with_output_or_kill_async)

```rust
use dotrs::prelude::*;

async fn wait_with_output_or_kill_async_example() -> IoResult<bool> {
    let child = ProcessStartInfo::new("sh")
        .args(["-c", "sleep 5"])
        .stdin(Stdio::Null)
        .stdout(Stdio::Piped)
        .stderr(Stdio::Piped)
        .start()?;
    let cts = CancellationTokenSource::new();
    cts.cancel_after_ms(20);
    match child.wait_with_output_or_kill_async(&cts.token()).await {
        Ok(out) => Ok(out.success()),
        Err(err) => Ok(err.kind() == IoErrorKind::OperationCanceled),
    }
}
```
