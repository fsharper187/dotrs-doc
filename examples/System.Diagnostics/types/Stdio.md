[サンプル集トップ](../../index.md) > [System.Diagnostics](../index.md) > Stdio ｜ [仕様リファレンスへ戻る](../../../docs/System.Diagnostics/types/Stdio.md)

# Stdio コード例

`Stdio` の各バリアントを [`ProcessStartInfo`](../../../docs/System.Diagnostics/types/ProcessStartInfo.md) へ設定して利用するコード例です（`feature = "process"` が必要です）。

## basic_usage
[仕様を見る](../../../docs/System.Diagnostics/types/Stdio.md)

```rust
use dotrs::prelude::*;

fn basic_usage_example() -> IoResult<bool> {
    let default_mode = Stdio::default();

    // 1. Null で入力即 EOF・出力破棄
    let null_status = ProcessStartInfo::new("sh")
        .args(["-c", "echo discarded && exit 0"])
        .stdin(Stdio::Null)
        .stdout(Stdio::Null)
        .stderr(Stdio::Null)
        .run()?;

    // 2. Piped で標準入出力を親プロセス側パイプへ接続
    let mut piped_child = ProcessStartInfo::new("sh")
        .args(["-c", "cat"])
        .stdin(Stdio::Piped)
        .stdout(Stdio::Piped)
        .stderr(Stdio::Null)
        .start()?;
    if let Some(mut stdin) = piped_child.stdin.take() {
        stdin.write_all(b"piped")?;
    }
    let piped_out = piped_child.wait_with_output()?;

    Ok(default_mode == Stdio::Inherit
        && null_status.success()
        && piped_out.stdout_str()? == "piped")
}
```
