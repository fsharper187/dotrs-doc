[サンプル集トップ](../index.md) > [System.Net.Http](./index.md) > Http1WireIo ｜ [仕様リファレンスへ戻る](../../docs/System.Net.Http/Http1WireIo.md)

# Http1WireIo コード例

`dotrs::System::Net::Http` の低レベル HTTP/1.1 ワイヤ I/O 関数群全 10 種のコンパイル可能な Panic-Free コード例です。

## read_request_head
[仕様を見る](../../docs/System.Net.Http/Http1WireIo.md#read_request_head)

```rust
use dotrs::prelude::*;
use dotrs::System::Net::Http::{Http1Options, HttpRequestHead, read_request_head};

fn parse_incoming_request_head(raw: &[u8]) -> HttpResult<HttpRequestHead> {
    let mut cursor = Cursor::new(raw);
    let mut read_buf = Vec::new();
    let opts = Http1Options::new();
    read_request_head(&mut cursor, &mut read_buf, &opts)
}
```

## read_request_head_async
[仕様を見る](../../docs/System.Net.Http/Http1WireIo.md#read_request_head_async)

```rust
use dotrs::prelude::*;
use dotrs::System::Net::Http::{Http1Options, HttpRequestHead, read_request_head_async};

async fn parse_incoming_request_head_async(raw: &[u8]) -> HttpResult<HttpRequestHead> {
    let mut cursor = Cursor::new(raw);
    let mut read_buf = Vec::new();
    let opts = Http1Options::new();
    read_request_head_async(&mut cursor, &mut read_buf, &opts).await
}
```

## read_response_head
[仕様を見る](../../docs/System.Net.Http/Http1WireIo.md#read_response_head)

```rust
use dotrs::prelude::*;
use dotrs::System::Net::Http::{Http1Options, HttpResponseHead, read_response_head};

fn parse_response_head_only(raw: &[u8]) -> HttpResult<HttpResponseHead> {
    let mut cursor = Cursor::new(raw);
    let mut read_buf = Vec::new();
    let opts = Http1Options::new();
    read_response_head(&mut cursor, &mut read_buf, HttpMethod::Get, &opts)
}
```

## read_response_head_async
[仕様を見る](../../docs/System.Net.Http/Http1WireIo.md#read_response_head_async)

```rust
use dotrs::prelude::*;
use dotrs::System::Net::Http::{Http1Options, HttpResponseHead, read_response_head_async};

async fn parse_response_head_only_async(raw: &[u8]) -> HttpResult<HttpResponseHead> {
    let mut cursor = Cursor::new(raw);
    let mut read_buf = Vec::new();
    let opts = Http1Options::new();
    read_response_head_async(&mut cursor, &mut read_buf, HttpMethod::Get, &opts).await
}
```

## read_response
[仕様を見る](../../docs/System.Net.Http/Http1WireIo.md#read_response)

```rust
use dotrs::prelude::*;
use dotrs::System::Net::Http::{Http1Options, read_response};

fn read_full_wire_response(raw: &[u8]) -> HttpResult<(HttpResponseMessage, bool)> {
    let mut cursor = Cursor::new(raw);
    let mut read_buf = Vec::new();
    let opts = Http1Options::new();
    read_response(&mut cursor, &mut read_buf, HttpMethod::Get, &opts)
}
```

## read_response_async
[仕様を見る](../../docs/System.Net.Http/Http1WireIo.md#read_response_async)

```rust
use dotrs::prelude::*;
use dotrs::System::Net::Http::{Http1Options, read_response_async};

async fn read_full_wire_response_async(raw: &[u8]) -> HttpResult<(HttpResponseMessage, bool)> {
    let mut cursor = Cursor::new(raw);
    let mut read_buf = Vec::new();
    let opts = Http1Options::new();
    read_response_async(&mut cursor, &mut read_buf, HttpMethod::Get, &opts).await
}
```

## write_request
[仕様を見る](../../docs/System.Net.Http/Http1WireIo.md#write_request)

```rust
use dotrs::prelude::*;
use dotrs::System::Net::Http::write_request;

fn serialize_wire_request() -> HttpResult<Vec<u8>> {
    let req = HttpRequestMessage::post(
        "http://example.com/api/ping",
        HttpContent::json(r#"{"ping":1}"#),
    )?;
    let mut out = Cursor::new(Vec::new());
    write_request(&mut out, &req, true)?;
    Ok(out.into_inner())
}
```

## write_request_async
[仕様を見る](../../docs/System.Net.Http/Http1WireIo.md#write_request_async)

```rust
use dotrs::prelude::*;
use dotrs::System::Net::Http::write_request_async;

async fn serialize_wire_request_async() -> HttpResult<Vec<u8>> {
    let req = HttpRequestMessage::get("http://example.com/status")?;
    let mut out = Cursor::new(Vec::new());
    write_request_async(&mut out, &req, false).await?;
    Ok(out.into_inner())
}
```

## write_response_head
[仕様を見る](../../docs/System.Net.Http/Http1WireIo.md#write_response_head)

```rust
use dotrs::prelude::*;
use dotrs::System::Net::Http::{BodyFraming, HttpResponseHead, write_response_head};

fn send_server_head() -> HttpResult<Vec<u8>> {
    let body = b"hello";
    let mut head = HttpResponseHead::new(HttpStatusCode::OK);
    head.framing = BodyFraming::ContentLength(body.len() as u64);
    head.headers.set("Content-Type", "text/plain; charset=utf-8")?;

    let mut out = Cursor::new(Vec::new());
    write_response_head(&mut out, &head)?;
    out.write_all(body)?;
    Ok(out.into_inner())
}
```

## write_response_head_async
[仕様を見る](../../docs/System.Net.Http/Http1WireIo.md#write_response_head_async)

```rust
use dotrs::prelude::*;
use dotrs::System::Net::Http::{BodyFraming, HttpResponseHead, write_response_head_async};

async fn send_server_head_async() -> HttpResult<Vec<u8>> {
    let body = b"async-ok";
    let mut head = HttpResponseHead::new(HttpStatusCode::OK);
    head.framing = BodyFraming::ContentLength(body.len() as u64);

    let mut out = Cursor::new(Vec::new());
    write_response_head_async(&mut out, &head).await?;
    out.write_all_async(body).await?;
    Ok(out.into_inner())
}
```
