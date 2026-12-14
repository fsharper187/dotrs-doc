[サンプル集トップ](../../index.md) > [System.IO](../index.md) > DirEntry ｜ [仕様リファレンスへ戻る](../../../docs/System.IO/types/DirEntry.md)

# DirEntry コード例

`DirEntry` の全 9 公開メソッドの Panic-Free なコード例です（`feature = "fs"` が必要です）。

## path
[仕様を見る](../../../docs/System.IO/types/DirEntry.md#path)

```rust
use dotrs::prelude::*;

fn collect_paths(dir: Path<'_>) -> IoResult<Vec<String>> {
    let entries = Directory::read_dir(dir)?;
    Ok(entries.iter().map(|e| String::from(e.path().as_str())).collect())
}
```

## into_path_buf
[仕様を見る](../../../docs/System.IO/types/DirEntry.md#into_path_buf)

```rust
use dotrs::prelude::*;

fn collect_owned_paths(dir: Path<'_>) -> IoResult<Vec<PathBuf>> {
    let entries = Directory::read_dir(dir)?;
    Ok(entries.into_iter().map(|e| e.into_path_buf()).collect())
}
```

## file_name
[仕様を見る](../../../docs/System.IO/types/DirEntry.md#file_name)

```rust
use dotrs::prelude::*;

fn list_names(dir: Path<'_>) -> IoResult<Vec<String>> {
    let entries = Directory::read_dir(dir)?;
    Ok(entries.into_iter().map(|e| String::from(e.file_name())).collect())
}
```

## file_type
[仕様を見る](../../../docs/System.IO/types/DirEntry.md#file_type)

```rust
use dotrs::System::IO::FileType;
use dotrs::prelude::*;

fn count_symlinks(dir: Path<'_>) -> IoResult<usize> {
    let entries = Directory::read_dir(dir)?;
    Ok(entries
        .iter()
        .filter(|e| e.file_type() == FileType::Symlink)
        .count())
}
```

## is_file
[仕様を見る](../../../docs/System.IO/types/DirEntry.md#is_file)

```rust
use dotrs::prelude::*;

fn list_regular_files(dir: Path<'_>) -> IoResult<Vec<PathBuf>> {
    let entries = Directory::read_dir(dir)?;
    Ok(entries
        .into_iter()
        .filter(|e| e.is_file())
        .map(|e| e.into_path_buf())
        .collect())
}
```

## is_dir
[仕様を見る](../../../docs/System.IO/types/DirEntry.md#is_dir)

```rust
use dotrs::prelude::*;

fn list_subdirs(dir: Path<'_>) -> IoResult<Vec<PathBuf>> {
    let entries = Directory::read_dir(dir)?;
    Ok(entries
        .into_iter()
        .filter(|e| e.is_dir())
        .map(|e| e.into_path_buf())
        .collect())
}
```

## is_symlink
[仕様を見る](../../../docs/System.IO/types/DirEntry.md#is_symlink)

```rust
use dotrs::prelude::*;

fn list_symlinks(dir: Path<'_>) -> IoResult<Vec<String>> {
    let entries = Directory::read_dir(dir)?;
    Ok(entries
        .iter()
        .filter(|e| e.is_symlink())
        .map(|e| String::from(e.file_name()))
        .collect())
}
```

## metadata
[仕様を見る](../../../docs/System.IO/types/DirEntry.md#metadata)

```rust
use dotrs::prelude::*;

fn total_file_bytes(dir: Path<'_>) -> IoResult<u64> {
    let mut sum = 0u64;
    for entry in Directory::read_dir(dir)? {
        let meta = entry.metadata()?;
        if meta.is_file() {
            sum = sum.saturating_add(meta.len());
        }
    }
    Ok(sum)
}
```

## symlink_metadata
[仕様を見る](../../../docs/System.IO/types/DirEntry.md#symlink_metadata)

```rust
use dotrs::prelude::*;

fn inspect_entry_link(dir: Path<'_>) -> IoResult<Vec<(String, bool)>> {
    let mut out = Vec::new();
    for entry in Directory::read_dir(dir)? {
        let meta = entry.symlink_metadata()?;
        out.push((String::from(entry.file_name()), meta.is_symlink()));
    }
    Ok(out)
}
```
