[サンプル集トップ](../../index.md) > [System.IO](../index.md) > WalkEntry ｜ [仕様リファレンスへ戻る](../../../docs/System.IO/types/WalkEntry.md)

# WalkEntry コード例

## basic_usage

[仕様を見る](../../../docs/System.IO/types/WalkEntry.md)

```rust
use dotrs::prelude::*;
use dotrs::System::IO::{WalkEntry, WalkOptions};

fn walk_entry_sample() -> IoResult<usize> {
    let temp = TempDirectory::create()?;
    let nested = temp.path().join("sub");
    Directory::create_all(&nested)?;
    File::write_all_text(temp.path().join("root.txt"), "root")?;
    File::write_all_text(nested.join("child.txt"), "child")?;

    let entries: Vec<WalkEntry> =
        Directory::walk_dir_with_options(temp.path(), WalkOptions::default())?;

    let mut depth_two_files = 0usize;
    for item in &entries {
        if item.depth == 2 && item.entry.is_file() {
            depth_two_files += 1;
        }
    }
    Ok(depth_two_files)
}
```
