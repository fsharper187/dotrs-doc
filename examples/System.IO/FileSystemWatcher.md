[サンプル集トップ](../index.md) > [System.IO](./index.md) > FileSystemWatcher ｜ [仕様リファレンスへ戻る](../../docs/System.IO/FileSystemWatcher.md)

# FileSystemWatcher コード例

## create

[仕様を見る](../../docs/System.IO/FileSystemWatcher.md#create)

```rust
use dotrs::prelude::*;
use dotrs::System::IO::FileSystemWatcherOptions;

fn create_sample() -> IoResult<PathBuf> {
    let temp = TempDirectory::create()?;
    let options = FileSystemWatcherOptions::new().with_recursive(true);
    let watcher = FileSystemWatcher::create(temp.path(), options)?;
    Ok(watcher.root().to_path_buf())
}
```

## root

[仕様を見る](../../docs/System.IO/FileSystemWatcher.md#root)

```rust
use dotrs::prelude::*;
use dotrs::System::IO::FileSystemWatcherOptions;

fn root_sample() -> IoResult<bool> {
    let temp = TempDirectory::create()?;
    let watcher = FileSystemWatcher::create(temp.path(), FileSystemWatcherOptions::new())?;
    Ok(watcher.root() == temp.path())
}
```

## try_next_event

[仕様を見る](../../docs/System.IO/FileSystemWatcher.md#try_next_event)

```rust
use dotrs::prelude::*;
use dotrs::System::IO::{FileSystemWatcherOptions, WatchEvent};

fn drain_events_sample() -> IoResult<Vec<WatchEvent>> {
    let temp = TempDirectory::create()?;
    let mut watcher = FileSystemWatcher::create(temp.path(), FileSystemWatcherOptions::new())?;

    let mut collected = Vec::new();
    while let Some(ev) = watcher.try_next_event()? {
        collected.push(ev);
    }
    Ok(collected)
}
```

## next_event_timeout

[仕様を見る](../../docs/System.IO/FileSystemWatcher.md#next_event_timeout)

```rust
use dotrs::prelude::*;
use dotrs::System::IO::{FileSystemWatcherOptions, WatchEvent, WatchEventKind};

fn next_event_timeout_sample() -> IoResult<Option<WatchEvent>> {
    let temp = TempDirectory::create()?;
    let mut watcher = FileSystemWatcher::create(temp.path(), FileSystemWatcherOptions::new())?;

    let target = temp.path().join("created.txt");
    File::write_all_text(&target, "data")?;

    while let Some(ev) = watcher.next_event_timeout(TimeSpan::from_secs(2))? {
        if ev.kind == WatchEventKind::Created && ev.path == target {
            return Ok(Some(ev));
        }
    }
    Ok(None)
}
```

## next_event

[仕様を見る](../../docs/System.IO/FileSystemWatcher.md#next_event)

```rust
use dotrs::prelude::*;
use dotrs::System::IO::{FileSystemWatcherOptions, WatchEvent, WatchEventKind};
use dotrs::System::Threading::{sleep_ms, spawn_thread};

fn next_event_sample() -> IoResult<WatchEvent> {
    let temp = TempDirectory::create()?;
    let mut watcher = FileSystemWatcher::create(temp.path(), FileSystemWatcherOptions::new())?;
    let file_a = temp.path().join("before.txt");
    let file_b = temp.path().join("after.txt");
    File::write_all_text(&file_a, "rename target")?;

    let a_bg = file_a.clone();
    let b_bg = file_b.clone();
    let handle = spawn_thread(move || {
        sleep_ms(30);
        let _ = File::rename(&a_bg, &b_bg);
    });

    let found = loop {
        let ev = watcher.next_event()?;
        if ev.kind == WatchEventKind::Renamed && ev.path == file_b {
            break ev;
        }
    };
    if let Some(h) = handle {
        let _ = h.join();
    }
    Ok(found)
}
```

## next_event_async

[仕様を見る](../../docs/System.IO/FileSystemWatcher.md#next_event_async)

```rust
use dotrs::prelude::*;
use dotrs::System::IO::{FileSystemWatcherOptions, WatchEvent, WatchEventKind};
use dotrs::System::Threading::{sleep_ms, spawn_thread};

fn next_event_async_sample() -> IoResult<WatchEvent> {
    let temp = TempDirectory::create()?;
    let mut watcher = FileSystemWatcher::create(temp.path(), FileSystemWatcherOptions::new())?;
    let async_file = temp.path().join("async_event.txt");
    let bg_file = async_file.clone();

    let bg = spawn_thread(move || {
        sleep_ms(25);
        let _ = File::write_all_text(&bg_file, "hello");
    });

    let result: IoResult<WatchEvent> = block_on(async {
        loop {
            let ev = watcher.next_event_async().await?;
            if ev.kind == WatchEventKind::Created && ev.path == async_file {
                break Ok(ev);
            }
        }
    });
    if let Some(h) = bg {
        let _ = h.join();
    }
    result
}
```

## next_event_with_token_async

[仕様を見る](../../docs/System.IO/FileSystemWatcher.md#next_event_with_token_async)

```rust
use dotrs::prelude::*;
use dotrs::System::IO::FileSystemWatcherOptions;

fn next_event_with_token_sample() -> IoResult<bool> {
    let temp = TempDirectory::create()?;
    let mut watcher = FileSystemWatcher::create(temp.path(), FileSystemWatcherOptions::new())?;

    let cts = CancellationTokenSource::new();
    let token = cts.token();
    cts.cancel_after_ms(30);

    match block_on(watcher.next_event_with_token_async(&token)) {
        Err(err) if err.kind() == IoErrorKind::OperationCanceled => Ok(true),
        Err(err) => Err(err),
        Ok(_) => Ok(false),
    }
}
```

## close

[仕様を見る](../../docs/System.IO/FileSystemWatcher.md#close)

```rust
use dotrs::prelude::*;
use dotrs::System::IO::FileSystemWatcherOptions;

fn close_sample() -> IoResult<bool> {
    let temp = TempDirectory::create()?;
    let mut watcher = FileSystemWatcher::create(temp.path(), FileSystemWatcherOptions::new())?;
    watcher.close();

    match watcher.next_event() {
        Err(err) if err.kind() == IoErrorKind::OperationCanceled => Ok(true),
        Err(err) => Err(err),
        Ok(_) => Ok(false),
    }
}
```
