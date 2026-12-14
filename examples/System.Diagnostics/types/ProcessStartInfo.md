[サンプル集トップ](../../index.md) > [System.Diagnostics](../index.md) > ProcessStartInfo ｜ [仕様リファレンスへ戻る](../../../docs/System.Diagnostics/types/ProcessStartInfo.md)

# ProcessStartInfo コード例

`ProcessStartInfo` の全 24 公開メソッドのコンパイル可能なコード例です（`feature = "process"` が必要です）。

## new
[仕様を見る](../../../docs/System.Diagnostics/types/ProcessStartInfo.md#new)

```rust
use dotrs::prelude::*;

fn new_example() -> bool {
    let info = ProcessStartInfo::new("sh");
    info.program() == "sh" && info.get_args().is_empty()
}
```

## arg
[仕様を見る](../../../docs/System.Diagnostics/types/ProcessStartInfo.md#arg)

```rust
use dotrs::prelude::*;

fn arg_example() -> bool {
    let info = ProcessStartInfo::new("sh").arg("-c").arg("echo hi");
    info.get_args().len() == 2
}
```

## args
[仕様を見る](../../../docs/System.Diagnostics/types/ProcessStartInfo.md#args)

```rust
use dotrs::prelude::*;

fn args_example() -> bool {
    let info = ProcessStartInfo::new("sh").args(["-c", "echo 123"]);
    info.get_args().first().map(String::as_str) == Some("-c")
}
```

## raw_args
[仕様を見る](../../../docs/System.Diagnostics/types/ProcessStartInfo.md#raw_args)

```rust
use dotrs::prelude::*;

fn raw_args_example() -> ProcessStartInfo {
    ProcessStartInfo::new("cmd.exe").raw_args("/c echo raw & exit /b 0")
}
```

## working_dir
[仕様を見る](../../../docs/System.Diagnostics/types/ProcessStartInfo.md#working_dir)

```rust
use dotrs::prelude::*;

fn working_dir_example() -> IoResult<bool> {
    let temp = Path::temp_dir()?;
    let info = ProcessStartInfo::new("sh")
        .args(["-c", "pwd"])
        .working_dir(&temp);
    Ok(info.get_working_dir().is_some())
}
```

## env
[仕様を見る](../../../docs/System.Diagnostics/types/ProcessStartInfo.md#env)

```rust
use dotrs::prelude::*;

fn env_example() -> IoResult<String> {
    let out = ProcessStartInfo::new("sh")
        .args(["-c", "printf '%s' \"$APP_MODE\""])
        .env("APP_MODE", "production")
        .output()?;
    Ok(String::from(out.stdout_str()?))
}
```

## envs
[仕様を見る](../../../docs/System.Diagnostics/types/ProcessStartInfo.md#envs)

```rust
use dotrs::prelude::*;

fn envs_example() -> IoResult<String> {
    let vars = [("A_KEY", "1"), ("B_KEY", "2")];
    let out = ProcessStartInfo::new("sh")
        .args(["-c", "printf '%s:%s' \"$A_KEY\" \"$B_KEY\""])
        .envs(vars)
        .output()?;
    Ok(String::from(out.stdout_str()?))
}
```

## env_remove
[仕様を見る](../../../docs/System.Diagnostics/types/ProcessStartInfo.md#env_remove)

```rust
use dotrs::prelude::*;

fn env_remove_example() -> IoResult<String> {
    let out = ProcessStartInfo::new("sh")
        .args(["-c", "printf '%s' \"${MY_SECRET:-NONE}\""])
        .env("MY_SECRET", "hidden")
        .env_remove("MY_SECRET")
        .output()?;
    Ok(String::from(out.stdout_str()?))
}
```

## env_clear
[仕様を見る](../../../docs/System.Diagnostics/types/ProcessStartInfo.md#env_clear)

```rust
use dotrs::prelude::*;

fn env_clear_example() -> IoResult<String> {
    let out = ProcessStartInfo::new("/bin/sh")
        .args(["-c", "printf '%s:%s' \"${HOME:-EMPTY}\" \"$ONLY_VAR\""])
        .env_clear()
        .env("ONLY_VAR", "ok")
        .output()?;
    Ok(String::from(out.stdout_str()?))
}
```

## stdin
[仕様を見る](../../../docs/System.Diagnostics/types/ProcessStartInfo.md#stdin)

```rust
use dotrs::prelude::*;

fn stdin_example() -> IoResult<bool> {
    let mut child = ProcessStartInfo::new("sh")
        .args(["-c", "cat"])
        .stdin(Stdio::Piped)
        .stdout(Stdio::Piped)
        .start()?;
    if let Some(mut stdin) = child.stdin.take() {
        stdin.write_all(b"data")?;
    }
    let out = child.wait_with_output()?;
    Ok(out.stdout_str()? == "data")
}
```

## stdout
[仕様を見る](../../../docs/System.Diagnostics/types/ProcessStartInfo.md#stdout)

```rust
use dotrs::prelude::*;

fn stdout_example() -> IoResult<bool> {
    let status = ProcessStartInfo::new("sh")
        .args(["-c", "echo ignored"])
        .stdin(Stdio::Null)
        .stdout(Stdio::Null)
        .run()?;
    Ok(status.success())
}
```

## stderr
[仕様を見る](../../../docs/System.Diagnostics/types/ProcessStartInfo.md#stderr)

```rust
use dotrs::prelude::*;

fn stderr_example() -> IoResult<bool> {
    let status = ProcessStartInfo::new("sh")
        .args(["-c", "echo err >&2"])
        .stdin(Stdio::Null)
        .stderr(Stdio::Null)
        .run()?;
    Ok(status.success())
}
```

## create_no_window
[仕様を見る](../../../docs/System.Diagnostics/types/ProcessStartInfo.md#create_no_window)

```rust
use dotrs::prelude::*;

fn create_no_window_example() -> IoResult<bool> {
    let status = ProcessStartInfo::new("sh")
        .args(["-c", "exit 0"])
        .create_no_window(true)
        .stdin(Stdio::Null)
        .run()?;
    Ok(status.success())
}
```

## kill_on_parent_exit
[仕様を見る](../../../docs/System.Diagnostics/types/ProcessStartInfo.md#kill_on_parent_exit)

```rust
use dotrs::prelude::*;

fn kill_on_parent_exit_example() -> IoResult<bool> {
    let status = ProcessStartInfo::new("sh")
        .args(["-c", "exit 0"])
        .kill_on_parent_exit(true)
        .stdin(Stdio::Null)
        .run()?;
    Ok(status.success())
}
```

## program
[仕様を見る](../../../docs/System.Diagnostics/types/ProcessStartInfo.md#program)

```rust
use dotrs::prelude::*;

fn program_example() -> bool {
    let info = ProcessStartInfo::new("git").args(["--version"]);
    info.program() == "git"
}
```

## get_args
[仕様を見る](../../../docs/System.Diagnostics/types/ProcessStartInfo.md#get_args)

```rust
use dotrs::prelude::*;

fn get_args_example() -> bool {
    let info = ProcessStartInfo::new("git").args(["status", "--short"]);
    info.get_args().first().map(String::as_str) == Some("status")
        && info.get_args().get(1).map(String::as_str) == Some("--short")
}
```

## get_working_dir
[仕様を見る](../../../docs/System.Diagnostics/types/ProcessStartInfo.md#get_working_dir)

```rust
use dotrs::prelude::*;

fn get_working_dir_example() -> bool {
    let info = ProcessStartInfo::new("sh").working_dir("/tmp");
    info.get_working_dir().map(PathBuf::as_str) == Some("/tmp")
}
```

## start
[仕様を見る](../../../docs/System.Diagnostics/types/ProcessStartInfo.md#start)

```rust
use dotrs::prelude::*;

fn start_example() -> IoResult<bool> {
    let mut child = ProcessStartInfo::new("sh")
        .args(["-c", "exit 0"])
        .stdin(Stdio::Null)
        .start()?;
    let status = child.wait()?;
    Ok(status.success())
}
```

## run
[仕様を見る](../../../docs/System.Diagnostics/types/ProcessStartInfo.md#run)

```rust
use dotrs::prelude::*;

fn run_example() -> IoResult<i32> {
    let status = ProcessStartInfo::new("sh")
        .args(["-c", "exit 3"])
        .stdin(Stdio::Null)
        .run()?;
    Ok(status.code())
}
```

## output
[仕様を見る](../../../docs/System.Diagnostics/types/ProcessStartInfo.md#output)

```rust
use dotrs::prelude::*;

fn output_example() -> IoResult<String> {
    let out = ProcessStartInfo::new("sh")
        .args(["-c", "printf 'hello'"])
        .output()?;
    Ok(String::from(out.stdout_str()?))
}
```

## run_async
[仕様を見る](../../../docs/System.Diagnostics/types/ProcessStartInfo.md#run_async)

```rust
use dotrs::prelude::*;

async fn run_async_example() -> IoResult<bool> {
    let status = ProcessStartInfo::new("sh")
        .args(["-c", "exit 0"])
        .stdin(Stdio::Null)
        .run_async()
        .await?;
    Ok(status.success())
}
```

## run_with_token_async
[仕様を見る](../../../docs/System.Diagnostics/types/ProcessStartInfo.md#run_with_token_async)

```rust
use dotrs::prelude::*;

async fn run_with_token_async_example() -> bool {
    let cts = CancellationTokenSource::new();
    cts.cancel_after_ms(20);
    let info = ProcessStartInfo::new("sh")
        .args(["-c", "sleep 5"])
        .stdin(Stdio::Null);
    match info.run_with_token_async(&cts.token()).await {
        Ok(status) => status.success(),
        Err(err) => err.kind() == IoErrorKind::OperationCanceled,
    }
}
```

## output_async
[仕様を見る](../../../docs/System.Diagnostics/types/ProcessStartInfo.md#output_async)

```rust
use dotrs::prelude::*;

async fn output_async_example() -> IoResult<String> {
    let out = ProcessStartInfo::new("sh")
        .args(["-c", "printf 'async'"])
        .output_async()
        .await?;
    Ok(String::from(out.stdout_str()?))
}
```

## output_with_token_async
[仕様を見る](../../../docs/System.Diagnostics/types/ProcessStartInfo.md#output_with_token_async)

```rust
use dotrs::prelude::*;

async fn output_with_token_async_example() -> bool {
    let cts = CancellationTokenSource::new();
    cts.cancel_after_ms(20);
    let info = ProcessStartInfo::new("sh").args(["-c", "sleep 5"]);
    match info.output_with_token_async(&cts.token()).await {
        Ok(out) => out.success(),
        Err(err) => err.kind() == IoErrorKind::OperationCanceled,
    }
}
```
