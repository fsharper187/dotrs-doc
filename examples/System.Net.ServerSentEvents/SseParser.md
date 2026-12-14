[サンプル集トップ](../index.md) > [System.Net.ServerSentEvents](./index.md) > SseParser ｜ [仕様リファレンスへ戻る](../../docs/System.Net.ServerSentEvents/SseParser.md)

# SseParser コード例

`SseParser` の全 7 公開メソッドの Panic-Free なコード例です（`feature = "net"` が必要です）。

## new
[仕様を見る](../../docs/System.Net.ServerSentEvents/SseParser.md#new)

```rust
use dotrs::prelude::*;

fn create_parser() -> SseParser {
    SseParser::new()
}
```

## with_options
[仕様を見る](../../docs/System.Net.ServerSentEvents/SseParser.md#with_options)

```rust
use dotrs::System::Net::ServerSentEvents::SseOptions;
use dotrs::prelude::*;

fn create_strict_parser() -> SseParser {
    let opts = SseOptions::new()
        .with_max_line_bytes(4096)
        .with_max_event_data_bytes(32768);
    SseParser::with_options(opts)
}
```

## push_bytes
[仕様を見る](../../docs/System.Net.ServerSentEvents/SseParser.md#push_bytes)

```rust
use dotrs::prelude::*;

fn feed_chunks(chunks: &[&[u8]]) -> IoResult<Vec<SseEvent>> {
    let mut parser = SseParser::new();
    let mut collected = Vec::new();
    for chunk in chunks {
        parser.push_bytes(chunk)?;
        while let Some(ev) = parser.pop_event() {
            collected.push(ev);
        }
    }
    parser.finish()?;
    Ok(collected)
}
```

## finish
[仕様を見る](../../docs/System.Net.ServerSentEvents/SseParser.md#finish)

```rust
use dotrs::prelude::*;

fn parse_with_eof(input: &[u8]) -> IoResult<usize> {
    let mut parser = SseParser::new();
    parser.push_bytes(input)?;
    parser.finish()?;

    let mut count = 0usize;
    while parser.pop_event().is_some() {
        count = count.saturating_add(1);
    }
    Ok(count)
}
```

## pop_event
[仕様を見る](../../docs/System.Net.ServerSentEvents/SseParser.md#pop_event)

```rust
use dotrs::prelude::*;

fn drain_events(parser: &mut SseParser) -> Vec<String> {
    let mut lines = Vec::new();
    while let Some(ev) = parser.pop_event() {
        lines.push(String::from(ev.data()));
    }
    lines
}
```

## last_event_id
[仕様を見る](../../docs/System.Net.ServerSentEvents/SseParser.md#last_event_id)

```rust
use dotrs::prelude::*;

fn inspect_last_event_id(chunk: &[u8]) -> IoResult<Option<String>> {
    let mut parser = SseParser::new();
    parser.push_bytes(chunk)?;
    Ok(parser.last_event_id().map(String::from))
}
```

## reconnection_time
[仕様を見る](../../docs/System.Net.ServerSentEvents/SseParser.md#reconnection_time)

```rust
use core::time::Duration;
use dotrs::prelude::*;

fn inspect_retry_interval(chunk: &[u8]) -> IoResult<Duration> {
    let mut parser = SseParser::new();
    parser.push_bytes(chunk)?;
    Ok(parser.reconnection_time().unwrap_or(Duration::from_secs(3)))
}
```
