[サンプル集トップ](../../index.md) > [System.IO](../index.md) > WalkOptions ｜ [仕様リファレンスへ戻る](../../../docs/System.IO/types/WalkOptions.md)

# WalkOptions コード例

## new

[仕様を見る](../../../docs/System.IO/types/WalkOptions.md#new)

```rust
use dotrs::prelude::*;
use dotrs::System::IO::{WalkEntry, WalkOptions};

fn walk_options_sample() -> IoResult<Vec<WalkEntry>> {
    let temp = TempDirectory::create()?;
    let sub = temp.path().join("a").join("b");
    Directory::create_all(&sub)?;
    File::write_all_text(temp.path().join("top.txt"), "top")?;
    File::write_all_text(sub.join("deep.txt"), "deep")?;

    let mut options = WalkOptions::new();
    options.max_depth = Some(2);
    options.follow_symlinks = false;

    Directory::walk_dir_with_options(temp.path(), options)
}
```
