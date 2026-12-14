[サンプル集トップ](../../index.md) > [System.IO](../index.md) > PollingWatcherOptions ｜ [仕様リファレンスへ戻る](../../../docs/System.IO/types/PollingWatcherOptions.md)

# PollingWatcherOptions コード例

## new

[仕様を見る](../../../docs/System.IO/types/PollingWatcherOptions.md#new)

```rust
use dotrs::prelude::*;
use dotrs::System::IO::PollingWatcherOptions;

const DEFAULT_OPTS: PollingWatcherOptions = PollingWatcherOptions::new();

fn new_sample() -> bool {
    DEFAULT_OPTS.recursive
        && DEFAULT_OPTS.max_depth == Some(64)
        && DEFAULT_OPTS.settle_time.is_none()
}
```

## with_recursive

[仕様を見る](../../../docs/System.IO/types/PollingWatcherOptions.md#with_recursive)

```rust
use dotrs::prelude::*;
use dotrs::System::IO::PollingWatcherOptions;

fn with_recursive_sample() -> IoResult<PollingWatcher> {
    let temp = TempDirectory::create()?;
    let options = PollingWatcherOptions::new().with_recursive(false);
    PollingWatcher::create(temp.path(), options)
}
```

## with_max_depth

[仕様を見る](../../../docs/System.IO/types/PollingWatcherOptions.md#with_max_depth)

```rust
use dotrs::prelude::*;
use dotrs::System::IO::PollingWatcherOptions;

fn with_max_depth_sample() -> IoResult<PollingWatcher> {
    let temp = TempDirectory::create()?;
    let options = PollingWatcherOptions::new().with_max_depth(Some(3));
    PollingWatcher::create(temp.path(), options)
}
```

## with_settle_time

[仕様を見る](../../../docs/System.IO/types/PollingWatcherOptions.md#with_settle_time)

```rust
use dotrs::prelude::*;
use dotrs::System::IO::PollingWatcherOptions;

fn with_settle_time_sample() -> IoResult<PollingWatcher> {
    let temp = TempDirectory::create()?;
    let options = PollingWatcherOptions::new()
        .with_settle_time(Some(TimeSpan::from_millis(100)));
    PollingWatcher::create(temp.path(), options)
}
```
