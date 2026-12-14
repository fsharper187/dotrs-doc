[サンプル集トップ](../index.md) > [System.Net.Http](./index.md) > HttpRequestMessage ｜ [仕様リファレンスへ戻る](../../docs/System.Net.Http/HttpRequestMessage.md)

# HttpRequestMessage コード例

`dotrs::System::Net::Http::HttpRequestMessage` の全公開メソッドに対応するコンパイル可能な Panic-Free コード例です。

## new
[仕様を見る](../../docs/System.Net.Http/HttpRequestMessage.md#new)

```rust
use dotrs::prelude::*;

fn build_head_request() -> HttpResult<HttpRequestMessage> {
    let uri = Uri::parse("https://example.com/health")?;
    Ok(HttpRequestMessage::new(HttpMethod::Head, uri))
}
```

## get
[仕様を見る](../../docs/System.Net.Http/HttpRequestMessage.md#get)

```rust
use dotrs::prelude::*;

fn build_get_request() -> HttpResult<HttpRequestMessage> {
    HttpRequestMessage::get("https://example.com/api/items")
}
```

## post
[仕様を見る](../../docs/System.Net.Http/HttpRequestMessage.md#post)

```rust
use dotrs::prelude::*;

fn build_post_request() -> HttpResult<HttpRequestMessage> {
    HttpRequestMessage::post(
        "https://example.com/api/echo",
        HttpContent::text("hello dotrs"),
    )
}
```

## put
[仕様を見る](../../docs/System.Net.Http/HttpRequestMessage.md#put)

```rust
use dotrs::prelude::*;

fn build_put_request() -> HttpResult<HttpRequestMessage> {
    HttpRequestMessage::put(
        "https://example.com/api/items/1",
        HttpContent::json(r#"{"name":"updated"}"#),
    )
}
```

## delete
[仕様を見る](../../docs/System.Net.Http/HttpRequestMessage.md#delete)

```rust
use dotrs::prelude::*;

fn build_delete_request() -> HttpResult<HttpRequestMessage> {
    HttpRequestMessage::delete("https://example.com/api/items/1")
}
```

## post_json
[仕様を見る](../../docs/System.Net.Http/HttpRequestMessage.md#post_json)

```rust
use dotrs::prelude::*;

struct CreateItem {
    title: String,
}

impl_json_struct!(CreateItem {
    title: "title",
});

fn build_post_json(item: &CreateItem) -> HttpResult<HttpRequestMessage> {
    HttpRequestMessage::post_json("https://example.com/api/items", item)
}
```

## put_json
[仕様を見る](../../docs/System.Net.Http/HttpRequestMessage.md#put_json)

```rust
use dotrs::prelude::*;

struct UpdateItem {
    title: String,
}

impl_json_struct!(UpdateItem {
    title: "title",
});

fn build_put_json(item: &UpdateItem) -> HttpResult<HttpRequestMessage> {
    HttpRequestMessage::put_json("https://example.com/api/items/1", item)
}
```

## with_version
[仕様を見る](../../docs/System.Net.Http/HttpRequestMessage.md#with_version)

```rust
use dotrs::prelude::*;

fn request_http10() -> HttpResult<HttpRequestMessage> {
    Ok(HttpRequestMessage::get("http://example.com/")?.with_version(HttpVersion::HTTP_10))
}
```

## with_header
[仕様を見る](../../docs/System.Net.Http/HttpRequestMessage.md#with_header)

```rust
use dotrs::prelude::*;

fn request_with_custom_header() -> HttpResult<HttpRequestMessage> {
    HttpRequestMessage::get("https://example.com/data")?
        .with_header("Accept", "application/json")?
        .with_header("X-Trace-Id", "trace-123")
}
```

## with_basic_auth
[仕様を見る](../../docs/System.Net.Http/HttpRequestMessage.md#with_basic_auth)

```rust
use dotrs::prelude::*;

fn request_with_basic() -> HttpResult<HttpRequestMessage> {
    HttpRequestMessage::get("https://example.com/protected")?
        .with_basic_auth("user", "password")
}
```

## with_bearer_auth
[仕様を見る](../../docs/System.Net.Http/HttpRequestMessage.md#with_bearer_auth)

```rust
use dotrs::prelude::*;

fn request_with_bearer() -> HttpResult<HttpRequestMessage> {
    HttpRequestMessage::get("https://example.com/me")?
        .with_bearer_auth("secret-jwt-token")
}
```

## with_content
[仕様を見る](../../docs/System.Net.Http/HttpRequestMessage.md#with_content)

```rust
use dotrs::prelude::*;

fn attach_form_body() -> HttpResult<HttpRequestMessage> {
    let uri = Uri::parse("https://example.com/search")?;
    Ok(HttpRequestMessage::new(HttpMethod::Post, uri)
        .with_content(HttpContent::form_url_encoded(&[("q", "dotrs")])))
}
```

## with_stream_content
[仕様を見る](../../docs/System.Net.Http/HttpRequestMessage.md#with_stream_content)

```rust
use dotrs::prelude::*;

fn attach_stream_body() -> HttpResult<HttpRequestMessage> {
    let payload = b"streaming-body-bytes".to_vec();
    let len = payload.len() as u64;
    let stream = StreamContent::from_sized_reader(Cursor::new(payload), len)
        .with_content_type("application/octet-stream")?;
    Ok(HttpRequestMessage::post("https://example.com/upload", HttpContent::empty())?
        .with_stream_content(stream))
}
```

## with_multipart
[仕様を見る](../../docs/System.Net.Http/HttpRequestMessage.md#with_multipart)

```rust
use dotrs::prelude::*;

fn attach_multipart_body() -> HttpResult<HttpRequestMessage> {
    let mut mp = MultipartFormDataContent::with_boundary("req-mp-01")?;
    mp.add_text("kind", "report")?
        .add_bytes("file", Some("report.txt"), Some("text/plain"), b"ok".to_vec())?;
    HttpRequestMessage::post("https://example.com/upload", HttpContent::empty())?
        .with_multipart(mp)
}
```

## with_json
[仕様を見る](../../docs/System.Net.Http/HttpRequestMessage.md#with_json)

```rust
use dotrs::prelude::*;

struct PatchTitle {
    title: String,
}

impl_json_struct!(PatchTitle {
    title: "title",
});

fn attach_json_to_patch(body: &PatchTitle) -> HttpResult<HttpRequestMessage> {
    let uri = Uri::parse("https://example.com/items/1")?;
    HttpRequestMessage::new(HttpMethod::Patch, uri).with_json(body)
}
```

## method
[仕様を見る](../../docs/System.Net.Http/HttpRequestMessage.md#method)

```rust
use dotrs::prelude::*;

fn inspect_method(req: &HttpRequestMessage) -> HttpMethod {
    req.method()
}
```

## set_method
[仕様を見る](../../docs/System.Net.Http/HttpRequestMessage.md#set_method)

```rust
use dotrs::prelude::*;

fn switch_to_head(req: &mut HttpRequestMessage) {
    req.set_method(HttpMethod::Head);
}
```

## uri
[仕様を見る](../../docs/System.Net.Http/HttpRequestMessage.md#uri)

```rust
use dotrs::prelude::*;

fn inspect_uri(req: &HttpRequestMessage) {
    Console::write_line(req.uri().as_str());
}
```

## set_uri
[仕様を見る](../../docs/System.Net.Http/HttpRequestMessage.md#set_uri)

```rust
use dotrs::prelude::*;

fn update_target_uri(req: &mut HttpRequestMessage) -> HttpResult<()> {
    let next = Uri::parse("https://example.com/v2/items")?;
    req.set_uri(next);
    Ok(())
}
```

## version
[仕様を見る](../../docs/System.Net.Http/HttpRequestMessage.md#version)

```rust
use dotrs::prelude::*;

fn inspect_version(req: &HttpRequestMessage) -> HttpVersion {
    req.version()
}
```

## headers
[仕様を見る](../../docs/System.Net.Http/HttpRequestMessage.md#headers)

```rust
use dotrs::prelude::*;

fn check_accept_header(req: &HttpRequestMessage) -> Option<&str> {
    req.headers().get("Accept")
}
```

## headers_mut
[仕様を見る](../../docs/System.Net.Http/HttpRequestMessage.md#headers_mut)

```rust
use dotrs::prelude::*;

fn add_multiple_cookies(req: &mut HttpRequestMessage) -> HttpResult<()> {
    req.headers_mut().try_add("Cookie", "a=1")?;
    req.headers_mut().try_add("Cookie", "b=2")?;
    Ok(())
}
```

## content
[仕様を見る](../../docs/System.Net.Http/HttpRequestMessage.md#content)

```rust
use dotrs::prelude::*;

fn inspect_content_len(req: &HttpRequestMessage) -> usize {
    req.content().map_or(0, HttpContent::content_length)
}
```

## content_mut
[仕様を見る](../../docs/System.Net.Http/HttpRequestMessage.md#content_mut)

```rust
use dotrs::prelude::*;

fn clear_in_memory_content(req: &mut HttpRequestMessage) {
    *req.content_mut() = None;
}
```

## stream_content
[仕様を見る](../../docs/System.Net.Http/HttpRequestMessage.md#stream_content)

```rust
use dotrs::prelude::*;

fn has_stream_body(req: &HttpRequestMessage) -> bool {
    req.stream_content().is_some()
}
```

## stream_content_mut
[仕様を見る](../../docs/System.Net.Http/HttpRequestMessage.md#stream_content_mut)

```rust
use dotrs::prelude::*;

fn clear_stream_body(req: &mut HttpRequestMessage) {
    *req.stream_content_mut() = None;
}
```
