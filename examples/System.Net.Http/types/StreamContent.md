[サンプル集トップ](../../index.md) > [System.Net.Http](../index.md) > StreamContent ｜ [仕様リファレンスへ戻る](../../../docs/System.Net.Http/types/StreamContent.md)

# StreamContent コード例

`StreamContent` の全 7 公開メソッドに関する Panic-Free なコンパイル可能コード例です。

## from_reader
[仕様を見る](../../../docs/System.Net.Http/types/StreamContent.md#from_reader)

```rust
use dotrs::prelude::*;

fn build_chunked_request() -> HttpResult<HttpRequestMessage> {
    let stream = StreamContent::from_reader(Cursor::new(b"chunked-stream-body".to_vec()));
    let req = HttpRequestMessage::new(HttpMethod::Post, Uri::parse("http://127.0.0.1:8080/upload")?)
        .with_stream_content(stream);
    Ok(req)
}
```

## from_sized_reader
[仕様を見る](../../../docs/System.Net.Http/types/StreamContent.md#from_sized_reader)

```rust
use dotrs::prelude::*;

fn build_sized_request(payload: Vec<u8>) -> HttpResult<HttpRequestMessage> {
    let len = payload.len() as u64;
    let stream = StreamContent::from_sized_reader(Cursor::new(payload), len)
        .with_content_type("application/octet-stream")?;
    let req = HttpRequestMessage::new(HttpMethod::Put, Uri::parse("http://127.0.0.1:8080/blob")?)
        .with_stream_content(stream);
    Ok(req)
}
```

## from_factory
[仕様を見る](../../../docs/System.Net.Http/types/StreamContent.md#from_factory)

```rust
use dotrs::prelude::*;

fn build_replayable_stream() -> StreamContent {
    let payload = b"replayable-payload-for-307-and-retry";
    let len = payload.len() as u64;
    StreamContent::from_factory(
        move || Ok(Box::new(Cursor::new(payload.to_vec()))),
        Some(len),
    )
}
```

## with_content_type
[仕様を見る](../../../docs/System.Net.Http/types/StreamContent.md#with_content_type)

```rust
use dotrs::prelude::*;

fn stream_with_ct() -> HttpResult<StreamContent> {
    let stream = StreamContent::from_reader(Cursor::new(b"{\"ok\":true}".to_vec()))
        .with_content_type("application/json; charset=utf-8")?;
    Ok(stream)
}
```

## content_type
[仕様を見る](../../../docs/System.Net.Http/types/StreamContent.md#content_type)

```rust
use dotrs::prelude::*;

fn inspect_stream_content_type() -> HttpResult<Option<String>> {
    let stream = StreamContent::from_reader(Cursor::new(b"hello".to_vec()))
        .with_content_type("text/plain; charset=utf-8")?;
    Ok(stream.content_type().map(String::from))
}
```

## content_length
[仕様を見る](../../../docs/System.Net.Http/types/StreamContent.md#content_length)

```rust
use dotrs::prelude::*;

fn inspect_stream_lengths() -> (Option<u64>, Option<u64>) {
    let chunked = StreamContent::from_reader(Cursor::new(b"abc".to_vec()));
    let sized = StreamContent::from_sized_reader(Cursor::new(b"abc".to_vec()), 3);
    (chunked.content_length(), sized.content_length())
}
```

## is_replayable
[仕様を見る](../../../docs/System.Net.Http/types/StreamContent.md#is_replayable)

```rust
use dotrs::prelude::*;

fn check_replayable_flags() -> (bool, bool) {
    let single = StreamContent::from_reader(Cursor::new(b"once".to_vec()));
    let factory = StreamContent::from_factory(|| Ok(Box::new(Cursor::new(b"many".to_vec()))), Some(4));
    (single.is_replayable(), factory.is_replayable())
}
```
