[サンプル集トップ](../../index.md) > [System.IO](../index.md) > WatchEvent ｜ [仕様リファレンスへ戻る](../../../docs/System.IO/types/WatchEvent.md)

# WatchEvent / WatchEventKind コード例

## watcheventkind_usage

[仕様を見る](../../../docs/System.IO/types/WatchEvent.md)

```rust
use dotrs::prelude::*;
use dotrs::System::IO::{WatchEvent, WatchEventKind};

fn format_watch_event(ev: &WatchEvent) -> String {
    match ev.kind {
        WatchEventKind::Created => format!("CREATED: {}", ev.path.as_str()),
        WatchEventKind::Modified => format!("MODIFIED: {}", ev.path.as_str()),
        WatchEventKind::Removed => format!("REMOVED: {}", ev.path.as_str()),
        WatchEventKind::Renamed => match &ev.old_path {
            Some(old) => format!("RENAMED: {} -> {}", old.as_str(), ev.path.as_str()),
            None => format!("RENAMED: {}", ev.path.as_str()),
        },
    }
}
```

## watchevent_usage

[仕様を見る](../../../docs/System.IO/types/WatchEvent.md)

```rust
use dotrs::prelude::*;
use dotrs::System::IO::{PollingWatcherOptions, WatchEvent, WatchEventKind};

fn watchevent_collect_sample() -> IoResult<Vec<WatchEvent>> {
    let temp = TempDirectory::create()?;
    let mut watcher = PollingWatcher::create(temp.path(), PollingWatcherOptions::new())?;

    File::write_all_text(temp.path().join("alpha.txt"), "one")?;
    let events = watcher.poll_events()?;

    let created_only: Vec<WatchEvent> = events
        .into_iter()
        .filter(|ev| ev.kind == WatchEventKind::Created)
        .collect();
    Ok(created_only)
}
```
