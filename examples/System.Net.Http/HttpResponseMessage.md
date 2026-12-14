[サンプル集トップ](../index.md) > [System.Net.Http](./index.md) > HttpResponseMessage ｜ [仕様リファレンスへ戻る](../../docs/System.Net.Http/HttpResponseMessage.md)

# HttpResponseMessage コード例

`dotrs::System::Net::Http::HttpResponseMessage` の全公開メソッドに対応するコンパイル可能な Panic-Free コード例です。

## new
[仕様を見る](../../docs/System.Net.Http/HttpResponseMessage.md#new)

```rust
use dotrs::prelude::*;

fn create_synthetic_response() -> HttpResponseMessage {
    HttpResponseMessage::new(HttpStatusCode::NO_CONTENT)
}
```

## version
[仕様を見る](../../docs/System.Net.Http/HttpResponseMessage.md#version)

```rust
use dotrs::prelude::*;

fn inspect_response_version(res: &HttpResponseMessage) {
    Console::write_line(&format!("version={}", res.version()));
}
```

## status_code
[仕様を見る](../../docs/System.Net.Http/HttpResponseMessage.md#status_code)

```rust
use dotrs::prelude::*;

fn is_not_found(res: &HttpResponseMessage) -> bool {
    res.status_code() == HttpStatusCode::NOT_FOUND
}
```

## reason_phrase
[仕様を見る](../../docs/System.Net.Http/HttpResponseMessage.md#reason_phrase)

```rust
use dotrs::prelude::*;

fn print_status_line(res: &HttpResponseMessage) {
    Console::write_line(&format!("{} {}", res.status_code().as_u16(), res.reason_phrase()));
}
```

## headers
[仕様を見る](../../docs/System.Net.Http/HttpResponseMessage.md#headers)

```rust
use dotrs::prelude::*;

fn read_etag(res: &HttpResponseMessage) -> Option<&str> {
    res.headers().get("ETag")
}
```

## headers_mut
[仕様を見る](../../docs/System.Net.Http/HttpResponseMessage.md#headers_mut)

```rust
use dotrs::prelude::*;

fn annotate_response(res: &mut HttpResponseMessage) -> HttpResult<()> {
    res.headers_mut().set("X-Processed", "true")
}
```

## content
[仕様を見る](../../docs/System.Net.Http/HttpResponseMessage.md#content)

```rust
use dotrs::prelude::*;

fn inspect_content_type(res: &HttpResponseMessage) -> Option<&str> {
    res.content().content_type()
}
```

## into_content
[仕様を見る](../../docs/System.Net.Http/HttpResponseMessage.md#into_content)

```rust
use dotrs::prelude::*;

fn take_owned_body_bytes(res: HttpResponseMessage) -> Vec<u8> {
    res.into_content().into_bytes()
}
```

## is_success_status_code
[仕様を見る](../../docs/System.Net.Http/HttpResponseMessage.md#is_success_status_code)

```rust
use dotrs::prelude::*;

fn check_ok(res: &HttpResponseMessage) -> bool {
    res.is_success_status_code()
}
```

## ensure_success_status_code
[仕様を見る](../../docs/System.Net.Http/HttpResponseMessage.md#ensure_success_status_code)

```rust
use dotrs::prelude::*;

fn require_success(res: &HttpResponseMessage) -> HttpResult<&str> {
    res.ensure_success_status_code()?;
    res.text()
}
```

## bytes
[仕様を見る](../../docs/System.Net.Http/HttpResponseMessage.md#bytes)

```rust
use dotrs::prelude::*;

fn body_length(res: &HttpResponseMessage) -> usize {
    res.bytes().len()
}
```

## text
[仕様を見る](../../docs/System.Net.Http/HttpResponseMessage.md#text)

```rust
use dotrs::prelude::*;

fn print_body_text(res: &HttpResponseMessage) -> HttpResult<()> {
    let text = res.text()?;
    Console::write_line(text);
    Ok(())
}
```

## json_value
[仕様を見る](../../docs/System.Net.Http/HttpResponseMessage.md#json_value)

```rust
use dotrs::prelude::*;

fn extract_id_from_json(res: &HttpResponseMessage) -> HttpResult<Option<i64>> {
    res.ensure_success_status_code()?;
    let val = res.json_value()?;
    Ok(val.get("id").and_then(|v| v.as_i64()))
}
```

## json
[仕様を見る](../../docs/System.Net.Http/HttpResponseMessage.md#json)

```rust
use dotrs::prelude::*;

struct ApiStatus {
    healthy: bool,
}

impl_json_struct!(ApiStatus {
    healthy: "healthy",
});

fn decode_api_status(res: &HttpResponseMessage) -> HttpResult<ApiStatus> {
    res.ensure_success_status_code()?;
    res.json()
}
```
