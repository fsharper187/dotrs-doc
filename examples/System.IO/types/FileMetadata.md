[サンプル集トップ](../../index.md) > [System.IO](../index.md) > FileMetadata ｜ [仕様リファレンスへ戻る](../../../docs/System.IO/types/FileMetadata.md)

# FileMetadata コード例

`FileMetadata` の全 11 公開メソッドの Panic-Free なコード例です（`feature = "fs"` が必要です）。

## file_type
[仕様を見る](../../../docs/System.IO/types/FileMetadata.md#file_type)

```rust
use dotrs::System::IO::FileType;
use dotrs::prelude::*;

fn check_file_type(path: Path<'_>) -> IoResult<&'static str> {
    let meta = File::symlink_metadata(path)?;
    Ok(match meta.file_type() {
        FileType::File => "file",
        FileType::Directory => "dir",
        FileType::Symlink => "symlink",
        FileType::Other => "other",
    })
}
```

## is_file
[仕様を見る](../../../docs/System.IO/types/FileMetadata.md#is_file)

```rust
use dotrs::prelude::*;

fn is_regular_file(path: Path<'_>) -> IoResult<bool> {
    let meta = File::metadata(path)?;
    Ok(meta.is_file())
}
```

## is_dir
[仕様を見る](../../../docs/System.IO/types/FileMetadata.md#is_dir)

```rust
use dotrs::prelude::*;

fn is_directory(path: Path<'_>) -> IoResult<bool> {
    let meta = File::metadata(path)?;
    Ok(meta.is_dir())
}
```

## is_symlink
[仕様を見る](../../../docs/System.IO/types/FileMetadata.md#is_symlink)

```rust
use dotrs::prelude::*;

fn inspect_link(path: Path<'_>) -> IoResult<(bool, bool)> {
    let sym_meta = File::symlink_metadata(path)?;
    let target_meta = File::metadata(path)?;
    Ok((sym_meta.is_symlink(), target_meta.is_symlink()))
}
```

## len
[仕様を見る](../../../docs/System.IO/types/FileMetadata.md#len)

```rust
use dotrs::prelude::*;

fn file_size_bytes(path: Path<'_>) -> IoResult<u64> {
    let meta = File::metadata(path)?;
    Ok(meta.len())
}
```

## is_empty
[仕様を見る](../../../docs/System.IO/types/FileMetadata.md#is_empty)

```rust
use dotrs::prelude::*;

fn check_empty_file() -> IoResult<bool> {
    let tmp = TempFile::create()?;
    let meta = File::metadata(tmp.path())?;
    Ok(meta.is_empty()) // true
}
```

## is_readonly
[仕様を見る](../../../docs/System.IO/types/FileMetadata.md#is_readonly)

```rust
use dotrs::prelude::*;

fn inspect_readonly(path: Path<'_>) -> IoResult<bool> {
    let meta = File::metadata(path)?;
    Ok(meta.is_readonly())
}
```

## modified
[仕様を見る](../../../docs/System.IO/types/FileMetadata.md#modified)

```rust
use dotrs::prelude::*;

fn modified_utc_unix_secs(path: Path<'_>) -> IoResult<Option<i64>> {
    let meta = File::metadata(path)?;
    Ok(meta.modified().map(|dt| dt.unix_secs()))
}
```

## modified_jst
[仕様を見る](../../../docs/System.IO/types/FileMetadata.md#modified_jst)

```rust
use dotrs::prelude::*;

fn modified_jst_string(path: Path<'_>) -> IoResult<String> {
    let meta = File::metadata(path)?;
    match meta.modified_jst() {
        Some(jst) => Ok(format!("{jst}")),
        None => Ok(String::from("unknown")),
    }
}
```

## created
[仕様を見る](../../../docs/System.IO/types/FileMetadata.md#created)

```rust
use dotrs::prelude::*;

fn created_utc_unix_secs(path: Path<'_>) -> IoResult<Option<i64>> {
    let meta = File::metadata(path)?;
    Ok(meta.created().map(|dt| dt.unix_secs()))
}
```

## created_jst
[仕様を見る](../../../docs/System.IO/types/FileMetadata.md#created_jst)

```rust
use dotrs::prelude::*;

fn created_jst_ymd(path: Path<'_>) -> IoResult<Option<(i32, u8, u8, u8, u8, u8)>> {
    let meta = File::metadata(path)?;
    Ok(meta.created_jst().map(|jst| jst.to_ymd_hms()))
}
```
