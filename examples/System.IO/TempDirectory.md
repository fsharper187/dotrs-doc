[サンプル集トップ](../index.md) > [System.IO](./index.md) > TempDirectory ｜ [仕様リファレンスへ戻る](../../docs/System.IO/TempDirectory.md)

# TempDirectory コード例

`TempDirectory`（および別名 `TempDir`）の全 5 公開メソッドの Panic-Free なコード例です（`feature = "fs"` が必要です）。

## create
[仕様を見る](../../docs/System.IO/TempDirectory.md#create)

```rust
use dotrs::prelude::*;

fn create_example() -> IoResult<bool> {
    let dir_path;
    {
        let td: TempDir = TempDirectory::create()?;
        dir_path = td.path().to_path_buf();
        let nested = td.path().join("sub").join("deep");
        Directory::create_all(&nested)?;
        File::write_all_text(nested.join("data.txt"), "hello")?;
        if !Directory::exists(&nested) {
            return Ok(false);
        }
    } // スコープ終了時に配下ごと自動削除される
    Ok(!Directory::exists(&dir_path))
}
```

## create_in
[仕様を見る](../../docs/System.IO/TempDirectory.md#create_in)

```rust
use dotrs::prelude::*;

fn create_in_example() -> IoResult<bool> {
    let parent = TempDirectory::create()?;
    let child = TempDirectory::create_in(parent.path())?;
    Ok(Directory::exists(child.path()))
}
```

## with_prefix
[仕様を見る](../../docs/System.IO/TempDirectory.md#with_prefix)

```rust
use dotrs::prelude::*;

fn with_prefix_example() -> IoResult<bool> {
    let parent = TempDirectory::create()?;
    let child = TempDir::with_prefix(parent.path(), "build_")?;
    let has_prefix = child
        .path()
        .file_name()
        .is_some_and(|name| name.starts_with("build_"));
    Ok(has_prefix)
}
```

## path
[仕様を見る](../../docs/System.IO/TempDirectory.md#path)

```rust
use dotrs::prelude::*;

fn path_example() -> IoResult<String> {
    let td = TempDirectory::create()?;
    let file_path = td.path().join("sample.txt");
    File::write_all_text(&file_path, "OK")?;
    File::read_all_text(&file_path)
}
```

## keep
[仕様を見る](../../docs/System.IO/TempDirectory.md#keep)

```rust
use dotrs::prelude::*;

fn keep_example() -> IoResult<bool> {
    let td = TempDirectory::create()?;
    File::write_all_text(td.path().join("keep.txt"), "retained")?;
    let kept_path = td.keep();
    let still_exists = Directory::exists(&kept_path);
    // 後始末として明示的に一括削除する
    Directory::delete_all(&kept_path)?;
    Ok(still_exists)
}
```
