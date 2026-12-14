[サンプル集トップ](../../index.md) > [System.IO](../index.md) > DiskSpaceInfo ｜ [仕様リファレンスへ戻る](../../../docs/System.IO/types/DiskSpaceInfo.md)

# DiskSpaceInfo コード例

## basic_usage

[仕様を見る](../../../docs/System.IO/types/DiskSpaceInfo.md)

```rust
use dotrs::prelude::*;
use dotrs::System::IO::DiskSpaceInfo;

fn disk_space_sample() -> IoResult<bool> {
    let temp_root = Path::temp_dir()?;
    let info: DiskSpaceInfo = Directory::space_info(&temp_root)?;

    let valid = info.total_bytes > 0
        && info.available_bytes <= info.free_bytes
        && info.free_bytes <= info.total_bytes;
    Ok(valid)
}
```
