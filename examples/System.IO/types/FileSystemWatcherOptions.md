[サンプル集トップ](../../index.md) > [System.IO](../index.md) > FileSystemWatcherOptions ｜ [仕様リファレンスへ戻る](../../../docs/System.IO/types/FileSystemWatcherOptions.md)

# FileSystemWatcherOptions コード例

## new

[仕様を見る](../../../docs/System.IO/types/FileSystemWatcherOptions.md#new)

```rust
use dotrs::prelude::*;
use dotrs::System::IO::FileSystemWatcherOptions;

const DEFAULT_NATIVE_OPTS: FileSystemWatcherOptions = FileSystemWatcherOptions::new();

fn new_sample() -> IoResult<FileSystemWatcher> {
    let temp = TempDirectory::create()?;
    FileSystemWatcher::create(temp.path(), DEFAULT_NATIVE_OPTS)
}
```

## with_recursive

[仕様を見る](../../../docs/System.IO/types/FileSystemWatcherOptions.md#with_recursive)

```rust
use dotrs::prelude::*;
use dotrs::System::IO::FileSystemWatcherOptions;

fn with_recursive_sample() -> IoResult<FileSystemWatcher> {
    let temp = TempDirectory::create()?;
    let options = FileSystemWatcherOptions::new().with_recursive(false);
    FileSystemWatcher::create(temp.path(), options)
}
```
