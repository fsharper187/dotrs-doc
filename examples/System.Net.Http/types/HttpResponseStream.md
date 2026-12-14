[サンプル集トップ](../../index.md) > [System.Net.Http](../index.md) > HttpResponseStream ｜ [仕様リファレンスへ戻る](../../../docs/System.Net.Http/types/HttpResponseStream.md)

# HttpResponseStream コード例

`dotrs::System::Net::Http::HttpResponseStream` の全公開メソッドおよび `Read` / `AsyncRead` トレイト実装に対応するコンパイル可能な Panic-Free コード例です。

## version
[仕様を見る](../../../docs/System.Net.Http/types/HttpResponseStream.md#version)

```rust
use dotrs::prelude::*;

fn show_stream_version(stream: &HttpResponseStream) {
    Console::write_line(&format!("version={}", stream.version()));
}
```

## status_code
[仕様を見る](../../../docs/System.Net.Http/types/HttpResponseStream.md#status_code)

```rust
use dotrs::prelude::*;

fn show_stream_status(stream: &HttpResponseStream) -> HttpStatusCode {
    stream.status_code()
}
```

## reason_phrase
[仕様を見る](../../../docs/System.Net.Http/types/HttpResponseStream.md#reason_phrase)

```rust
use dotrs::prelude::*;

fn show_reason(stream: &HttpResponseStream) {
    Console::write_line(stream.reason_phrase());
}
```

## headers
[仕様を見る](../../../docs/System.Net.Http/types/HttpResponseStream.md#headers)

```rust
use dotrs::prelude::*;

fn get_stream_content_type(stream: &HttpResponseStream) -> Option<&str> {
    stream.headers().content_type()
}
```

## framing
[仕様を見る](../../../docs/System.Net.Http/types/HttpResponseStream.md#framing)

```rust
use dotrs::prelude::*;
use dotrs::System::Net::Http::BodyFraming;

fn is_chunked_stream(stream: &HttpResponseStream) -> bool {
    stream.framing() == BodyFraming::Chunked
}
```

## head
[仕様を見る](../../../docs/System.Net.Http/types/HttpResponseStream.md#head)

```rust
use dotrs::prelude::*;

fn inspect_head(stream: &HttpResponseStream) {
    let head = stream.head();
    Console::write_line(&format!("keep_alive={}", head.keep_alive));
}
```

## content_length
[仕様を見る](../../../docs/System.Net.Http/types/HttpResponseStream.md#content_length)

```rust
use dotrs::prelude::*;

fn inspect_declared_length(stream: &HttpResponseStream) -> HttpResult<Option<u64>> {
    stream.content_length()
}
```

## is_success_status_code
[仕様を見る](../../../docs/System.Net.Http/types/HttpResponseStream.md#is_success_status_code)

```rust
use dotrs::prelude::*;

fn check_stream_ok(stream: &HttpResponseStream) -> bool {
    stream.is_success_status_code()
}
```

## ensure_success_status_code
[仕様を見る](../../../docs/System.Net.Http/types/HttpResponseStream.md#ensure_success_status_code)

```rust
use dotrs::prelude::*;

fn require_stream_ok(client: &HttpClient, url: &str) -> HttpResult<HttpResponseStream> {
    let req = client.new_request(HttpMethod::Get, url)?;
    let stream = client.send_streaming(req)?;
    stream.ensure_success_status_code()?;
    Ok(stream)
}
```

## read_with_token_async
[仕様を見る](../../../docs/System.Net.Http/types/HttpResponseStream.md#read_with_token_async)

```rust
use dotrs::prelude::*;

async fn download_with_cancel(
    client: &HttpClient,
    url: &str,
    token: &CancellationToken,
) -> HttpResult<Vec<u8>> {
    let mut stream = client.get_stream_with_token_async(url, token).await?;
    let mut out = Vec::new();
    let mut buf = [0u8; 4096];
    loop {
        let n = stream.read_with_token_async(&mut buf, token).await?;
        if n == 0 {
            break;
        }
        if let Some(chunk) = buf.get(..n) {
            out.extend_from_slice(chunk);
        }
    }
    Ok(out)
}
```

## read
[仕様を見る](../../../docs/System.Net.Http/types/HttpResponseStream.md#read)

```rust
use dotrs::prelude::*;

fn read_stream_sync(client: &HttpClient, url: &str) -> HttpResult<Vec<u8>> {
    let mut stream = client.get_stream(url)?;
    let mut out = Vec::new();
    let mut buf = [0u8; 4096];
    loop {
        let n = stream.read(&mut buf)?;
        if n == 0 {
            break;
        }
        if let Some(chunk) = buf.get(..n) {
            out.extend_from_slice(chunk);
        }
    }
    Ok(out)
}
```

## read_async
[仕様を見る](../../../docs/System.Net.Http/types/HttpResponseStream.md#read_async)

```rust
use dotrs::prelude::*;

async fn read_stream_async(client: &HttpClient, url: &str) -> HttpResult<Vec<u8>> {
    let mut stream = client.get_stream_async(url).await?;
    let mut out = Vec::new();
    let mut buf = [0u8; 4096];
    loop {
        let n = stream.read_async(&mut buf).await?;
        if n == 0 {
            break;
        }
        if let Some(chunk) = buf.get(..n) {
            out.extend_from_slice(chunk);
        }
    }
    Ok(out)
}
```
