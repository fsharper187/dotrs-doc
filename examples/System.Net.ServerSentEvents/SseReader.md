[サンプル集トップ](../index.md) > [System.Net.ServerSentEvents](./index.md) > SseReader ｜ [仕様リファレンスへ戻る](../../docs/System.Net.ServerSentEvents/SseReader.md)

# SseReader コード例

`SseReader<R>` の全 7 公開メソッドの Panic-Free なコード例です（`feature = "net"` が必要です）。

## new
[仕様を見る](../../docs/System.Net.ServerSentEvents/SseReader.md#new)

```rust
use dotrs::prelude::*;

fn create_sync_sse_reader(raw: &[u8]) -> SseReader<Cursor<&[u8]>> {
    SseReader::new(Cursor::new(raw))
}
```

## with_options
[仕様を見る](../../docs/System.Net.ServerSentEvents/SseReader.md#with_options)

```rust
use dotrs::System::Net::ServerSentEvents::SseOptions;
use dotrs::prelude::*;

fn create_bounded_sse_reader(raw: &[u8]) -> SseReader<Cursor<&[u8]>> {
    let options = SseOptions::new()
        .with_max_line_bytes(8192)
        .with_max_event_data_bytes(65536);
    SseReader::with_options(Cursor::new(raw), options)
}
```

## parser
[仕様を見る](../../docs/System.Net.ServerSentEvents/SseReader.md#parser)

```rust
use dotrs::prelude::*;

fn read_with_last_id(raw: &[u8]) -> IoResult<Option<String>> {
    let mut reader = SseReader::new(Cursor::new(raw));
    while let Some(_ev) = reader.next_event()? {}
    Ok(reader.parser().last_event_id().map(String::from))
}
```

## into_inner
[仕様を見る](../../docs/System.Net.ServerSentEvents/SseReader.md#into_inner)

```rust
use dotrs::prelude::*;

fn consume_and_check_position(raw: &[u8]) -> IoResult<u64> {
    let mut reader = SseReader::new(Cursor::new(raw));
    while let Some(_ev) = reader.next_event()? {}
    let cursor = reader.into_inner();
    Ok(cursor.position())
}
```

## next_event
[仕様を見る](../../docs/System.Net.ServerSentEvents/SseReader.md#next_event)

```rust
use dotrs::prelude::*;

fn collect_sync_events(raw: &[u8]) -> IoResult<Vec<String>> {
    let mut reader = SseReader::new(Cursor::new(raw));
    let mut out = Vec::new();
    while let Some(ev) = reader.next_event()? {
        out.push(format!("{}: {}", ev.event_type(), ev.data()));
    }
    Ok(out)
}
```

## next_event_async
[仕様を見る](../../docs/System.Net.ServerSentEvents/SseReader.md#next_event_async)

```rust
use dotrs::prelude::*;

async fn collect_async_events<R: AsyncRead>(stream: R) -> IoResult<Vec<SseEvent>> {
    let mut reader = SseReader::new(stream);
    let mut events = Vec::new();
    while let Some(ev) = reader.next_event_async().await? {
        events.push(ev);
    }
    Ok(events)
}
```

## next_event_with_token_async
[仕様を見る](../../docs/System.Net.ServerSentEvents/SseReader.md#next_event_with_token_async)

```rust
use dotrs::prelude::*;

async fn stream_http_sse(
    client: &HttpClient,
    url: &str,
    token: &CancellationToken,
) -> Result<(), HttpError> {
    let stream = client.get_stream_async(url).await?;
    let mut reader = SseReader::new(stream);
    loop {
        match reader.next_event_with_token_async(token).await {
            Ok(Some(ev)) => {
                Console::write_line(&format!("[{}] {}", ev.event_type(), ev.data()));
            }
            Ok(None) => break,
            Err(err) if err.kind() == IoErrorKind::OperationCanceled => break,
            Err(err) => return Err(HttpError::from(err)),
        }
    }
    Ok(())
}
```
