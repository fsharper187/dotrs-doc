[サンプル集トップ](../index.md) > [System.Net.Http](./index.md) > HttpHeaders ｜ [仕様リファレンスへ戻る](../../docs/System.Net.Http/HttpHeaders.md)

# HttpHeaders コード例

`dotrs::System::Net::Http::HttpHeaders` の全公開メソッドに対応するコンパイル可能な Panic-Free コード例です。

## new
[仕様を見る](../../docs/System.Net.Http/HttpHeaders.md#new)

```rust
use dotrs::prelude::*;

fn create_empty_headers() -> HttpHeaders {
    const EMPTY: HttpHeaders = HttpHeaders::new();
    EMPTY
}
```

## with_capacity
[仕様を見る](../../examples/System.Net.Http/HttpHeaders.md#with_capacity)

```rust
use dotrs::prelude::*;

fn build_headers_with_capacity() -> HttpResult<HttpHeaders> {
    let mut headers = HttpHeaders::with_capacity(4);
    headers.set("Accept", "application/json")?;
    headers.set("X-Request-Id", "req-001")?;
    Ok(headers)
}
```

## len
[仕様を見る](../../examples/System.Net.Http/HttpHeaders.md#len)

```rust
use dotrs::prelude::*;

fn count_header_entries() -> HttpResult<usize> {
    let mut headers = HttpHeaders::new();
    headers.try_add("Set-Cookie", "a=1")?;
    headers.try_add("Set-Cookie", "b=2")?;
    Ok(headers.len())
}
```

## is_empty
[仕様を見る](../../examples/System.Net.Http/HttpHeaders.md#is_empty)

```rust
use dotrs::prelude::*;

fn check_empty_state() -> HttpResult<bool> {
    let mut headers = HttpHeaders::new();
    let before = headers.is_empty();
    headers.set("User-Agent", "dotrs/1.0")?;
    let after = headers.is_empty();
    Ok(before && !after)
}
```

## clear
[仕様を見る](../../examples/System.Net.Http/HttpHeaders.md#clear)

```rust
use dotrs::prelude::*;

fn reset_headers(headers: &mut HttpHeaders) {
    headers.clear();
    Console::write_line(&format!("is_empty={}", headers.is_empty()));
}
```

## try_add
[仕様を見る](../../examples/System.Net.Http/HttpHeaders.md#try_add)

```rust
use dotrs::prelude::*;

fn append_multi_value_headers() -> HttpResult<()> {
    let mut headers = HttpHeaders::new();
    headers.try_add("Set-Cookie", "sid=abc; HttpOnly")?;
    headers.try_add("set-cookie", "theme=dark")?;

    // CRLF インジェクションを含む値は InvalidHeader として拒否されます
    if let Err(err) = headers.try_add("X-Test", "bad\r\nInjected: 1") {
        Console::write_line(&format!("rejected: {err}"));
    }
    Ok(())
}
```

## set
[仕様を見る](../../examples/System.Net.Http/HttpHeaders.md#set)

```rust
use dotrs::prelude::*;

fn overwrite_header() -> HttpResult<()> {
    let mut headers = HttpHeaders::new();
    headers.try_add("X-Custom", "first")?;
    headers.try_add("x-custom", "second")?;
    // 既存の重複を統合し単一の値に置き換えます
    headers.set("X-CUSTOM", "final")?;
    if let Some(v) = headers.get("x-custom") {
        Console::write_line(v);
    }
    Ok(())
}
```

## get
[仕様を見る](../../examples/System.Net.Http/HttpHeaders.md#get)

```rust
use dotrs::prelude::*;

fn read_first_header(headers: &HttpHeaders) {
    match headers.get("x-api-key") {
        Some(val) => Console::write_line(val),
        None => Console::write_line("X-Api-Key not present"),
    }
}
```

## get_all
[仕様を見る](../../examples/System.Net.Http/HttpHeaders.md#get_all)

```rust
use dotrs::prelude::*;

fn collect_all_cookies(headers: &HttpHeaders) -> Vec<&str> {
    headers.get_all("SET-COOKIE").collect()
}
```

## contains
[仕様を見る](../../examples/System.Net.Http/HttpHeaders.md#contains)

```rust
use dotrs::prelude::*;

fn has_authorization(headers: &HttpHeaders) -> bool {
    headers.contains("authorization")
}
```

## remove
[仕様を見る](../../examples/System.Net.Http/HttpHeaders.md#remove)

```rust
use dotrs::prelude::*;

fn strip_sensitive_headers(headers: &mut HttpHeaders) -> bool {
    headers.remove("Authorization")
}
```

## iter
[仕様を見る](../../examples/System.Net.Http/HttpHeaders.md#iter)

```rust
use dotrs::prelude::*;

fn print_all_headers(headers: &HttpHeaders) {
    for (name, value) in headers.iter() {
        Console::write_line(&format!("{name}: {value}"));
    }
}
```

## content_type
[仕様を見る](../../examples/System.Net.Http/HttpHeaders.md#content_type)

```rust
use dotrs::prelude::*;

fn inspect_content_type(headers: &HttpHeaders) {
    if let Some(ct) = headers.content_type() {
        Console::write_line(&format!("Content-Type: {ct}"));
    }
}
```

## content_length
[仕様を見る](../../examples/System.Net.Http/HttpHeaders.md#content_length)

```rust
use dotrs::prelude::*;

fn parse_content_length_safely() -> HttpResult<Option<u64>> {
    let mut headers = HttpHeaders::new();
    headers.set("Content-Length", "1024")?;
    headers.content_length()
}
```

## is_chunked
[仕様を見る](../../examples/System.Net.Http/HttpHeaders.md#is_chunked)

```rust
use dotrs::prelude::*;

fn detect_chunked_encoding() -> HttpResult<bool> {
    let mut headers = HttpHeaders::new();
    headers.set("Transfer-Encoding", "gzip, chunked")?;
    Ok(headers.is_chunked())
}
```

## keep_alive
[仕様を見る](../../examples/System.Net.Http/HttpHeaders.md#keep_alive)

```rust
use dotrs::prelude::*;

fn can_reuse_connection() -> HttpResult<(bool, bool)> {
    let headers = HttpHeaders::new();
    let v11 = headers.keep_alive(HttpVersion::HTTP_11);
    let v10 = headers.keep_alive(HttpVersion::HTTP_10);
    Ok((v11, v10))
}
```

## set_basic_auth
[仕様を見る](../../examples/System.Net.Http/HttpHeaders.md#set_basic_auth)

```rust
use dotrs::prelude::*;

fn apply_basic_auth() -> HttpResult<HttpHeaders> {
    let mut headers = HttpHeaders::new();
    headers.set_basic_auth("alice", "s3cr3t")?;
    Ok(headers)
}
```

## set_proxy_basic_auth
[仕様を見る](../../examples/System.Net.Http/HttpHeaders.md#set_proxy_basic_auth)

```rust
use dotrs::prelude::*;

fn apply_proxy_auth() -> HttpResult<HttpHeaders> {
    let mut headers = HttpHeaders::new();
    headers.set_proxy_basic_auth("proxy_user", "proxy_pass")?;
    Ok(headers)
}
```

## set_bearer_auth
[仕様を見る](../../examples/System.Net.Http/HttpHeaders.md#set_bearer_auth)

```rust
use dotrs::prelude::*;

fn apply_bearer_auth() -> HttpResult<HttpHeaders> {
    let mut headers = HttpHeaders::new();
    headers.set_bearer_auth("eyJhbGciOiJIUzI1NiJ9.payload.sig")?;
    Ok(headers)
}
```
