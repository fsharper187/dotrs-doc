[サンプル集トップ](../index.md) > [System.IO](./index.md) > Directory ｜ [仕様リファレンスへ戻る](../../docs/System.IO/Directory.md)

# Directory コード例

`Directory` の全 11 公開メソッドの Panic-Free なコード例です（`feature = "fs"` が必要です）。

## exists
[仕様を見る](../../docs/System.IO/Directory.md#exists)

```rust
use dotrs::prelude::*;

fn exists_example() -> IoResult<bool> {
    let tmp = Path::temp_dir()?;
    Ok(Directory::exists(&tmp))
}
```

## create
[仕様を見る](../../docs/System.IO/Directory.md#create)

```rust
use dotrs::prelude::*;

fn create_example() -> IoResult<()> {
    let base = TempDirectory::create()?;
    let child = base.path().join("single_dir");
    Directory::create(&child)?;
    Directory::delete(&child)
}
```

## create_all
[仕様を見る](../../docs/System.IO/Directory.md#create_all)

```rust
use dotrs::prelude::*;

fn create_all_example() -> IoResult<bool> {
    let base = TempDirectory::create()?;
    let nested = base.path().join("a").join("b").join("c");
    Directory::create_all(&nested)?;
    // 既存ディレクトリに対する再呼び出しも成功する
    Directory::create_all(&nested)?;
    Ok(Directory::exists(&nested))
}
```

## delete
[仕様を見る](../../docs/System.IO/Directory.md#delete)

```rust
use dotrs::prelude::*;

fn delete_example() -> IoResult<bool> {
    let base = TempDirectory::create()?;
    let empty = base.path().join("empty");
    Directory::create(&empty)?;
    Directory::delete(&empty)?;
    Ok(!Directory::exists(&empty))
}
```

## read_dir
[仕様を見る](../../docs/System.IO/Directory.md#read_dir)

```rust
use dotrs::prelude::*;

fn read_dir_example() -> IoResult<usize> {
    let base = TempDirectory::create()?;
    File::write_all_text(base.path().join("a.txt"), "hello")?;
    Directory::create(base.path().join("sub"))?;

    let entries = Directory::read_dir(base.path())?;
    Ok(entries.len()) // 2
}
```

## walk_dir
[仕様を見る](../../docs/System.IO/Directory.md#walk_dir)

```rust
use dotrs::prelude::*;

fn walk_dir_example() -> IoResult<Vec<(usize, String)>> {
    let base = TempDirectory::create()?;
    let sub = base.path().join("sub");
    Directory::create_all(&sub)?;
    File::write_all_text(base.path().join("root.txt"), "r")?;
    File::write_all_text(sub.join("leaf.txt"), "l")?;

    let walked = Directory::walk_dir(base.path())?;
    Ok(walked
        .into_iter()
        .map(|w| (w.depth, String::from(w.entry.file_name())))
        .collect())
}
```

## walk_dir_with_options
[仕様を見る](../../docs/System.IO/Directory.md#walk_dir_with_options)

```rust
use dotrs::System::IO::{WalkEntry, WalkOptions};
use dotrs::prelude::*;

fn walk_dir_with_options_example() -> IoResult<Vec<WalkEntry>> {
    let base = TempDirectory::create()?;
    Directory::create_all(base.path().join("a").join("b"))?;
    File::write_all_text(base.path().join("a").join("b").join("deep.txt"), "x")?;

    let opts = WalkOptions {
        follow_symlinks: false,
        max_depth: Some(2),
    };
    Directory::walk_dir_with_options(base.path(), opts)
}
```

## delete_all
[仕様を見る](../../docs/System.IO/Directory.md#delete_all)

```rust
use dotrs::prelude::*;

fn delete_all_example() -> IoResult<bool> {
    let base = TempDirectory::create()?;
    let target = base.path().join("tree");
    Directory::create_all(target.join("nested"))?;
    File::write_all_text(target.join("nested").join("item.txt"), "data")?;

    Directory::delete_all(&target)?;
    Ok(!Directory::exists(&target))
}
```

## copy_all
[仕様を見る](../../docs/System.IO/Directory.md#copy_all)

```rust
use dotrs::prelude::*;

fn copy_all_example() -> IoResult<String> {
    let base = TempDirectory::create()?;
    let src = base.path().join("src");
    let dst = base.path().join("dst");
    Directory::create_all(src.join("sub"))?;
    File::write_all_text(src.join("sub").join("config.json"), "{\"v\":1}")?;

    Directory::copy_all(&src, &dst, false)?;
    // 自己サブディレクトリへのコピーは InvalidInput で安全に拒否される
    if Directory::copy_all(&src, src.join("sub_out"), false).is_ok() {
        return Err(IoError::new(IoErrorKind::Other, "unexpected success"));
    }
    File::read_all_text(dst.join("sub").join("config.json"))
}
```

## create_symlink
[仕様を見る](../../docs/System.IO/Directory.md#create_symlink)

```rust
use dotrs::prelude::*;

fn create_symlink_example() -> IoResult<bool> {
    let base = TempDirectory::create()?;
    let real_dir = base.path().join("real");
    let link_dir = base.path().join("alias");
    Directory::create(&real_dir)?;
    File::write_all_text(real_dir.join("note.txt"), "ok")?;

    match Directory::create_symlink(&real_dir, &link_dir) {
        Ok(()) => Ok(File::exists(link_dir.join("note.txt"))),
        Err(err) if err.kind() == IoErrorKind::PermissionDenied => Ok(false),
        Err(err) => Err(err),
    }
}
```

## space_info
[仕様を見る](../../docs/System.IO/Directory.md#space_info)

```rust
use dotrs::System::IO::DiskSpaceInfo;
use dotrs::prelude::*;

fn space_info_example() -> IoResult<(u64, u64, u64)> {
    let tmp = Path::temp_dir()?;
    let info: DiskSpaceInfo = Directory::space_info(&tmp)?;
    Ok((info.total_bytes, info.free_bytes, info.available_bytes))
}
```
