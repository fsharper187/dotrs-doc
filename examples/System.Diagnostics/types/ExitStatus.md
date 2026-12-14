[サンプル集トップ](../../index.md) > [System.Diagnostics](../index.md) > ExitStatus ｜ [仕様リファレンスへ戻る](../../../docs/System.Diagnostics/types/ExitStatus.md)

# ExitStatus コード例

`ExitStatus` の全 4 公開メソッドのコンパイル可能なコード例です（`feature = "process"` が必要です）。

## from_raw
[仕様を見る](../../../docs/System.Diagnostics/types/ExitStatus.md#from_raw)

```rust
use dotrs::System::Diagnostics::ExitStatus;

fn from_raw_example() -> bool {
    const OK_STATUS: ExitStatus = ExitStatus::from_raw(0);
    const ERR_STATUS: ExitStatus = ExitStatus::from_raw(42);
    OK_STATUS.success() && ERR_STATUS.code() == 42
}
```

## code
[仕様を見る](../../../docs/System.Diagnostics/types/ExitStatus.md#code)

```rust
use dotrs::prelude::*;
use dotrs::System::Diagnostics::ExitStatus;

fn code_example() -> IoResult<i32> {
    let status: ExitStatus = ProcessStartInfo::new("sh")
        .args(["-c", "exit 7"])
        .run()?;
    Ok(status.code())
}
```

## raw_code
[仕様を見る](../../../docs/System.Diagnostics/types/ExitStatus.md#raw_code)

```rust
use dotrs::System::Diagnostics::ExitStatus;

fn raw_code_example() -> bool {
    let status = ExitStatus::from_raw(0xC000_0005);
    status.raw_code() == 0xC000_0005 && status.code() < 0
}
```

## success
[仕様を見る](../../../docs/System.Diagnostics/types/ExitStatus.md#success)

```rust
use dotrs::prelude::*;

fn success_example() -> IoResult<bool> {
    let status = ProcessStartInfo::new("sh")
        .args(["-c", "exit 0"])
        .run()?;
    Ok(status.success())
}
```
