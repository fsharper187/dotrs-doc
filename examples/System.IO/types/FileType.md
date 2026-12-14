[サンプル集トップ](../../index.md) > [System.IO](../index.md) > FileType ｜ [仕様リファレンスへ戻る](../../../docs/System.IO/types/FileType.md)

# FileType コード例

`FileType` 列挙型の利用例です（`feature = "fs"` が必要です）。

## basic_usage
[仕様を見る](../../../docs/System.IO/types/FileType.md)

```rust
use dotrs::System::IO::FileType;
use dotrs::prelude::*;

fn classify_entries(dir: Path<'_>) -> IoResult<Vec<String>> {
    let entries = Directory::read_dir(dir)?;
    let mut summary = Vec::new();
    for entry in entries {
        let label = match entry.file_type() {
            FileType::File => "FILE",
            FileType::Directory => "DIR",
            FileType::Symlink => "LINK",
            FileType::Other => "OTHER",
        };
        summary.push(format!("{label}: {}", entry.file_name()));
    }
    Ok(summary)
}
```
