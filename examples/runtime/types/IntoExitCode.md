[サンプル集トップ](../../index.md) > [runtime](../index.md) > IntoExitCode ｜ [仕様リファレンスへ戻る](../../../docs/runtime/types/IntoExitCode.md)

# IntoExitCode コード例

## into_exit_code

[仕様を見る](../../../docs/runtime/types/IntoExitCode.md#into_exit_code)

```rust
use dotrs::prelude::*;
use dotrs::runtime::IntoExitCode;

pub fn check_exit_code_conversions() -> [u32; 5] {
    let code_unit = ().into_exit_code();
    let code_u32 = 7u32.into_exit_code();
    let code_i32 = 42i32.into_exit_code();
    let code_ok = Ok::<u32, IoError>(3).into_exit_code();
    let code_err = Err::<(), IoError>(IoError::new(
        IoErrorKind::InvalidInput,
        "引数の形式が不正です",
    ))
    .into_exit_code();

    // code_unit == 0, code_u32 == 7, code_i32 == 42, code_ok == 3, code_err == 1
    [code_unit, code_u32, code_i32, code_ok, code_err]
}
```
