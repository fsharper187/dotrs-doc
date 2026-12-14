[サンプル集トップ](../../index.md) > [System.Diagnostics](../index.md) > ProcessOutput ｜ [仕様リファレンスへ戻る](../../../docs/System.Diagnostics/types/ProcessOutput.md)

# ProcessOutput コード例

`ProcessOutput` の全 8 公開メソッドのコンパイル可能なコード例です（`feature = "process"` が必要です）。

## success
[仕様を見る](../../../docs/System.Diagnostics/types/ProcessOutput.md#success)

```rust
use dotrs::prelude::*;
use dotrs::System::Diagnostics::ProcessOutput;

fn success_example() -> IoResult<bool> {
    let out: ProcessOutput = ProcessStartInfo::new("sh")
        .args(["-c", "exit 0"])
        .output()?;
    Ok(out.success())
}
```

## exit_code
[仕様を見る](../../../docs/System.Diagnostics/types/ProcessOutput.md#exit_code)

```rust
use dotrs::prelude::*;
use dotrs::System::Diagnostics::ProcessOutput;

fn exit_code_example() -> IoResult<i32> {
    let out: ProcessOutput = ProcessStartInfo::new("sh")
        .args(["-c", "exit 42"])
        .output()?;
    Ok(out.exit_code())
}
```

## stdout_str
[仕様を見る](../../../docs/System.Diagnostics/types/ProcessOutput.md#stdout_str)

```rust
use dotrs::prelude::*;
use dotrs::System::Diagnostics::{ExitStatus, ProcessOutput};

fn stdout_str_example() -> IoResult<bool> {
    let sample = ProcessOutput {
        status: ExitStatus::from_raw(0),
        stdout: b"\xEF\xBB\xBFhello".to_vec(),
        stderr: Vec::new(),
    };
    Ok(sample.stdout_str()? == "hello")
}
```

## stderr_str
[仕様を見る](../../../docs/System.Diagnostics/types/ProcessOutput.md#stderr_str)

```rust
use dotrs::prelude::*;
use dotrs::System::Diagnostics::ProcessOutput;

fn stderr_str_example() -> IoResult<bool> {
    let out: ProcessOutput = ProcessStartInfo::new("sh")
        .args(["-c", "printf 'warn' >&2"])
        .output()?;
    Ok(out.stderr_str()? == "warn")
}
```

## stdout_string
[仕様を見る](../../../docs/System.Diagnostics/types/ProcessOutput.md#stdout_string)

```rust
use dotrs::prelude::*;
use dotrs::System::Diagnostics::{ExitStatus, ProcessOutput};

fn stdout_string_example() -> IoResult<bool> {
    let sjis_bytes = vec![0x93, 0xFA, 0x96, 0x7B, 0x8C, 0xEA];
    let sample = ProcessOutput {
        status: ExitStatus::from_raw(0),
        stdout: sjis_bytes,
        stderr: Vec::new(),
    };
    let text = sample.stdout_string(ProcessEncoding::SHIFT_JIS)?;
    Ok(text == "日本語")
}
```

## stderr_string
[仕様を見る](../../../docs/System.Diagnostics/types/ProcessOutput.md#stderr_string)

```rust
use dotrs::prelude::*;
use dotrs::System::Diagnostics::{ExitStatus, ProcessOutput};

fn stderr_string_example() -> IoResult<bool> {
    let sample = ProcessOutput {
        status: ExitStatus::from_raw(1),
        stdout: Vec::new(),
        stderr: b"E\x00R\x00R\x00".to_vec(),
    };
    let text = sample.stderr_string(ProcessEncoding::Utf16Le)?;
    Ok(text == "ERR")
}
```

## stdout_string_lossy
[仕様を見る](../../../docs/System.Diagnostics/types/ProcessOutput.md#stdout_string_lossy)

```rust
use dotrs::prelude::*;
use dotrs::System::Diagnostics::{ExitStatus, ProcessOutput};

fn stdout_string_lossy_example() -> String {
    let sample = ProcessOutput {
        status: ExitStatus::from_raw(0),
        stdout: b"ok\xFFend".to_vec(),
        stderr: Vec::new(),
    };
    sample.stdout_string_lossy(ProcessEncoding::Utf8)
}
```

## stderr_string_lossy
[仕様を見る](../../../docs/System.Diagnostics/types/ProcessOutput.md#stderr_string_lossy)

```rust
use dotrs::prelude::*;
use dotrs::System::Diagnostics::{ExitStatus, ProcessOutput};

fn stderr_string_lossy_example() -> String {
    let sample = ProcessOutput {
        status: ExitStatus::from_raw(1),
        stdout: Vec::new(),
        stderr: b"err\xFE!".to_vec(),
    };
    sample.stderr_string_lossy(ProcessEncoding::Utf8)
}
```
