[サンプル集トップ](../../index.md) > [System.Net.Http](../index.md) > Http1Framing ｜ [仕様リファレンスへ戻る](../../../docs/System.Net.Http/types/Http1Framing.md)

# Http1Framing コード例

`Http1Options`、`BodyFraming`、`HttpRequestHead`、`HttpResponseHead` に関する Panic-Free なコンパイル可能コード例です。

## http1options_new
[仕様を見る](../../../docs/System.Net.Http/types/Http1Framing.md#http1options_new)

```rust
use dotrs::System::Net::Http::Http1Options;

fn default_http1_limits() -> (usize, usize) {
    const OPTS: Http1Options = Http1Options::new();
    (OPTS.max_response_headers_bytes, OPTS.max_response_body_bytes)
}
```

## http1options_with_max_headers_bytes
[仕様を見る](../../../docs/System.Net.Http/types/Http1Framing.md#http1options_with_max_headers_bytes)

```rust
use dotrs::System::Net::Http::Http1Options;
use dotrs::prelude::*;

fn client_with_strict_header_limit() -> HttpClient {
    let opts = Http1Options::new().with_max_headers_bytes(16 * 1024);
    HttpClient::builder().http1_options(opts).build()
}
```

## http1options_with_max_body_bytes
[仕様を見る](../../../docs/System.Net.Http/types/Http1Framing.md#http1options_with_max_body_bytes)

```rust
use dotrs::System::Net::Http::Http1Options;
use dotrs::prelude::*;

fn client_with_body_limit() -> HttpClient {
    let opts = Http1Options::new().with_max_body_bytes(4 * 1024 * 1024);
    HttpClient::builder().http1_options(opts).build()
}
```

## bodyframing_usage
[仕様を見る](../../../docs/System.Net.Http/types/Http1Framing.md#bodyframing)

```rust
use dotrs::System::Net::Http::BodyFraming;

fn describe_framing(framing: BodyFraming) -> &'static str {
    match framing {
        BodyFraming::Empty => "ボディなし",
        BodyFraming::ContentLength(_) => "固定長 Content-Length",
        BodyFraming::Chunked => "Transfer-Encoding: chunked",
        BodyFraming::UntilEof => "EOF まで読み取り",
    }
}
```

## httprequesthead_usage
[仕様を見る](../../../docs/System.Net.Http/types/Http1Framing.md#httprequesthead)

```rust
use dotrs::System::Net::Http::{Http1Options, HttpRequestHead, read_request_head};
use dotrs::prelude::*;

fn parse_request_head_from_bytes(raw: &[u8]) -> HttpResult<(HttpMethod, String, bool)> {
    let mut cursor = Cursor::new(raw);
    let mut buf = Vec::new();
    let head: HttpRequestHead = read_request_head(&mut cursor, &mut buf, &Http1Options::new())?;
    Ok((head.method, head.raw_target, head.keep_alive))
}
```

## httpresponsehead_new
[仕様を見る](../../../docs/System.Net.Http/types/Http1Framing.md#httpresponsehead_new)

```rust
use dotrs::System::Net::Http::{BodyFraming, HttpResponseHead, write_response_head};
use dotrs::prelude::*;

fn serialize_json_response_head(payload_len: u64) -> HttpResult<Vec<u8>> {
    let mut head = HttpResponseHead::new(HttpStatusCode::OK);
    head.framing = BodyFraming::ContentLength(payload_len);
    head.headers.set("Content-Type", "application/json; charset=utf-8")?;

    let mut out = Cursor::new(Vec::new());
    write_response_head(&mut out, &head)?;
    Ok(out.into_inner())
}
```
