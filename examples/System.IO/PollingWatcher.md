[サンプル集トップ](../index.md) > [System.IO](./index.md) > PollingWatcher ｜ [仕様リファレンスへ戻る](../../docs/System.IO/PollingWatcher.md)

# PollingWatcher コード例

## create

[仕様を見る](../../docs/System.IO/PollingWatcher.md#create)

```rust
use dotrs::prelude::*;
use dotrs::System::IO::{PollingWatcherOptions, WatchEventKind};

fn create_sample() -> IoResult<usize> {
    let temp = TempDirectory::create()?;
    let options = PollingWatcherOptions::new()
        .with_recursive(true)
        .with_max_depth(Some(8));

    let mut watcher = PollingWatcher::create(temp.path(), options)?;
    File::write_all_text(temp.path().join("note.txt"), "hello")?;

    let events = watcher.poll_events()?;
    let created_count = events
        .iter()
        .filter(|ev| ev.kind == WatchEventKind::Created)
        .count();
    Ok(created_count)
}
```

## root

[仕様を見る](../../docs/System.IO/PollingWatcher.md#root)

```rust
use dotrs::prelude::*;
use dotrs::System::IO::PollingWatcherOptions;

fn root_sample() -> IoResult<PathBuf> {
    let temp = TempDirectory::create()?;
    let watcher = PollingWatcher::create(temp.path(), PollingWatcherOptions::new())?;
    Ok(watcher.root().to_path_buf())
}
```

## poll_events

[仕様を見る](../../docs/System.IO/PollingWatcher.md#poll_events)

```rust
use dotrs::prelude::*;
use dotrs::System::IO::{PollingWatcherOptions, WatchEvent, WatchEventKind};
use dotrs::System::Threading::sleep_ms;

fn poll_events_sample() -> IoResult<Vec<WatchEvent>> {
    let temp = TempDirectory::create()?;
    let options = PollingWatcherOptions::new()
        .with_settle_time(Some(TimeSpan::from_millis(50)));
    let mut watcher = PollingWatcher::create(temp.path(), options)?;

    let file_path = temp.path().join("report.txt");
    File::write_all_text(&file_path, "draft")?;

    // 作成直後は settle_time 未経過のため空になる
    let immediate = watcher.poll_events()?;
    if !immediate.is_empty() {
        return Ok(immediate);
    }

    sleep_ms(65);
    let settled = watcher.poll_events()?;
    for ev in &settled {
        if ev.kind == WatchEventKind::Created {
            Console::write_line(ev.path.as_str());
        }
    }
    Ok(settled)
}
```

## next_events_async

[仕様を見る](../../docs/System.IO/PollingWatcher.md#next_events_async)

```rust
use dotrs::prelude::*;
use dotrs::System::IO::{PollingWatcherOptions, WatchEvent};
use dotrs::System::Threading::sleep_ms;

fn next_events_async_sample() -> IoResult<Vec<WatchEvent>> {
    let temp = TempDirectory::create()?;
    let mut watcher = PollingWatcher::create(temp.path(), PollingWatcherOptions::new())?;
    let target = temp.path().join("async_item.txt");

    block_on(async {
        let writer = Task::run(move || {
            sleep_ms(20);
            let _ = File::write_all_text(&target, "created asynchronously");
        });
        let (events_res, ()) = Task::when_all(
            watcher.next_events_async(TimeSpan::from_millis(10)),
            writer,
        )
        .await;
        events_res
    })
}
```

## next_events_with_token_async

[仕様を見る](../../docs/System.IO/PollingWatcher.md#next_events_with_token_async)

```rust
use dotrs::prelude::*;
use dotrs::System::IO::PollingWatcherOptions;

fn next_events_with_token_sample() -> IoResult<bool> {
    let temp = TempDirectory::create()?;
    let mut watcher = PollingWatcher::create(temp.path(), PollingWatcherOptions::new())?;

    let cts = CancellationTokenSource::new();
    let token = cts.token();
    cts.cancel_after_ms(25);

    let res = block_on(watcher.next_events_with_token_async(
        TimeSpan::from_millis(200),
        &token,
    ));
    match res {
        Err(err) if err.kind() == IoErrorKind::OperationCanceled => Ok(true),
        Err(err) => Err(err),
        Ok(_) => Ok(false),
    }
}
```
