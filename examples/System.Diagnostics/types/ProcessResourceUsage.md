[サンプル集トップ](../../index.md) > [System.Diagnostics](../index.md) > ProcessResourceUsage ｜ [仕様リファレンスへ戻る](../../../docs/System.Diagnostics/types/ProcessResourceUsage.md)

# ProcessResourceUsage コード例

`ProcessResourceUsage` の公開フィールドおよび全 1 公開メソッドのコンパイル可能なコード例です（`feature = "process"` が必要です）。

## total_cpu_time
[仕様を見る](../../../docs/System.Diagnostics/types/ProcessResourceUsage.md#total_cpu_time)

```rust
use dotrs::prelude::*;

fn total_cpu_time_example() -> IoResult<bool> {
    let usage: ProcessResourceUsage = Process::current_resource_usage()?;
    let total = usage.total_cpu_time();
    Ok(usage.pid == Environment::process_id()
        && usage.working_set_bytes > 0
        && usage.peak_working_set_bytes >= usage.working_set_bytes
        && total == (usage.user_cpu_time + usage.system_cpu_time))
}
```
