[サンプル集トップ](../index.md) > [System.Net.Http](./index.md) > HttpContent ｜ [仕様リファレンスへ戻る](../../docs/System.Net.Http/HttpContent.md)

# HttpContent コード例

`dotrs::System::Net::Http::HttpContent` の全公開メソッドに対応するコンパイル可能な Panic-Free コード例です。

## empty
[仕様を見る](../../docs/System.Net.Http/HttpContent.md#empty)

```rust
use dotrs::prelude::*;

fn create_empty() -> HttpContent {
    const EMPTY: HttpContent = HttpContent::empty();
    EMPTY
}
```

## bytes
[仕様を見る](../../docs/System.Net.Http/HttpContent.md#bytes)

```rust
use dotrs::prelude::*;

fn create_binary_content() -> HttpContent {
    HttpContent::bytes([0x01u8, 0x02, 0x03, 0x04])
}
```

## text
[仕様を見る](../../docs/System.Net.Http/HttpContent.md#text)

```rust
use dotrs::prelude::*;

fn create_text_content() -> HttpContent {
    HttpContent::text("こんにちは dotrs")
}
```

## json
[仕様を見る](../../docs/System.Net.Http/HttpContent.md#json)

```rust
use dotrs::prelude::*;

fn create_raw_json_content() -> HttpContent {
    HttpContent::json(r#"{"status":"ok"}"#)
}
```

## form_url_encoded
[仕様を見る](../../docs/System.Net.Http/HttpContent.md#form_url_encoded)

```rust
use dotrs::prelude::*;

fn create_form_content() -> HttpContent {
    HttpContent::form_url_encoded(&[("q", "Rust 標準"), ("page", "1")])
}
```

## with_content_type
[仕様を見る](../../docs/System.Net.Http/HttpContent.md#with_content_type)

```rust
use dotrs::prelude::*;

fn override_content_type() -> HttpResult<HttpContent> {
    HttpContent::bytes(b"<root/>".to_vec()).with_content_type("application/xml; charset=utf-8")
}
```

## content_type
[仕様を見る](../../docs/System.Net.Http/HttpContent.md#content_type)

```rust
use dotrs::prelude::*;

fn show_content_type(content: &HttpContent) {
    if let Some(ct) = content.content_type() {
        Console::write_line(ct);
    }
}
```

## content_length
[仕様を見る](../../docs/System.Net.Http/HttpContent.md#content_length)

```rust
use dotrs::prelude::*;

fn check_body_size(content: &HttpContent) -> usize {
    content.content_length()
}
```

## is_empty
[仕様を見る](../../docs/System.Net.Http/HttpContent.md#is_empty)

```rust
use dotrs::prelude::*;

fn has_body(content: &HttpContent) -> bool {
    !content.is_empty()
}
```

## as_bytes
[仕様を見る](../../docs/System.Net.Http/HttpContent.md#as_bytes)

```rust
use dotrs::prelude::*;

fn inspect_raw_bytes(content: &HttpContent) {
    let raw = content.as_bytes();
    Console::write_line(&format!("bytes={}", raw.len()));
}
```

## into_bytes
[仕様を見る](../../docs/System.Net.Http/HttpContent.md#into_bytes)

```rust
use dotrs::prelude::*;

fn extract_owned_bytes(content: HttpContent) -> Vec<u8> {
    content.into_bytes()
}
```

## as_str
[仕様を見る](../../docs/System.Net.Http/HttpContent.md#as_str)

```rust
use dotrs::prelude::*;

fn borrow_utf8_text(content: &HttpContent) -> HttpResult<()> {
    let s = content.as_str()?;
    Console::write_line(s);
    Ok(())
}
```

## into_string
[仕様を見る](../../docs/System.Net.Http/HttpContent.md#into_string)

```rust
use dotrs::prelude::*;

fn convert_to_owned_string(content: HttpContent) -> HttpResult<String> {
    content.into_string()
}
```

## parse_form_urlencoded
[仕様を見る](../../docs/System.Net.Http/HttpContent.md#parse_form_urlencoded)

```rust
use dotrs::prelude::*;

fn read_form_field() -> HttpResult<Option<String>> {
    let content = HttpContent::bytes(b"msg=hello+world%21&lang=%E6%97%A5%E6%9C%AC%E8%AA%9E".to_vec());
    let params = content.parse_form_urlencoded()?;
    Ok(params.get("lang").map(String::from))
}
```

## json_value
[仕様を見る](../../docs/System.Net.Http/HttpContent.md#json_value)

```rust
use dotrs::prelude::*;

fn build_from_json_macro() -> HttpContent {
    let val = json!({
        "service": "dotrs",
        "version": 1
    });
    HttpContent::json_value(&val)
}
```

## from_json
[仕様を見る](../../docs/System.Net.Http/HttpContent.md#from_json)

```rust
use dotrs::prelude::*;

struct PingPayload {
    message: String,
}

impl_json_struct!(PingPayload {
    message: "message",
});

fn serialize_payload(payload: &PingPayload) -> HttpResult<HttpContent> {
    HttpContent::from_json(payload)
}
```

## parse_json
[仕様を見る](../../docs/System.Net.Http/HttpContent.md#parse_json)

```rust
use dotrs::prelude::*;

fn read_dynamic_json(content: &HttpContent) -> HttpResult<()> {
    let val = content.parse_json()?;
    if let Some(status) = val.get("status").and_then(|v| v.as_str()) {
        Console::write_line(status);
    }
    Ok(())
}
```

## deserialize_json
[仕様を見る](../../docs/System.Net.Http/HttpContent.md#deserialize_json)

```rust
use dotrs::prelude::*;

struct PongResponse {
    ok: bool,
}

impl_json_struct!(PongResponse {
    ok: "ok",
});

fn decode_pong(content: &HttpContent) -> HttpResult<PongResponse> {
    content.deserialize_json()
}
```
