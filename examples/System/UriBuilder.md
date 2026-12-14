[サンプル集トップ](../index.md) > [System](./index.md) > UriBuilder ｜ [仕様リファレンスへ戻る](../../docs/System/UriBuilder.md)

# UriBuilder コード例

`dotrs::System::UriBuilder` を使って URI を安全に組み立て・変更するサンプル集です。

## new
[仕様を見る](../../docs/System/UriBuilder.md#new)

```rust
use dotrs::prelude::*;

fn build_from_default() -> Result<(), UriError> {
    let uri = UriBuilder::new().build()?;
    Console::write_line(&format!("default = {uri}")); // "http://localhost/"
    Ok(())
}
```

## from_uri
[仕様を見る](../../docs/System/UriBuilder.md#from_uri)

```rust
use dotrs::prelude::*;

fn modify_existing_uri() -> Result<(), UriError> {
    let base = Uri::parse("https://example.com/api/v1/items?page=1")?;
    let mut builder = UriBuilder::from_uri(&base);
    builder.set_query_param("page", "2").fragment(Some("results"));
    let updated = builder.build()?;
    Console::write_line(&format!("updated = {updated}"));
    Ok(())
}
```

## parse
[仕様を見る](../../docs/System/UriBuilder.md#parse)

```rust
use dotrs::prelude::*;

fn parse_into_builder() -> Result<(), UriError> {
    let mut builder = UriBuilder::parse("http://api.example.com/users")?;
    builder.scheme("https").port(Some(8443));
    let uri = builder.build()?;
    Console::write_line(&format!("rebuilt = {uri}"));
    Ok(())
}
```

## scheme
[仕様を見る](../../docs/System/UriBuilder.md#scheme)

```rust
use dotrs::prelude::*;

fn set_scheme() -> Result<(), UriError> {
    let mut builder = UriBuilder::new();
    builder.scheme("wss").host("stream.example.com");
    let uri = builder.build()?;
    Console::write_line(&format!("uri = {uri}")); // "wss://stream.example.com/"
    Ok(())
}
```

## user_info
[仕様を見る](../../docs/System/UriBuilder.md#user_info)

```rust
use dotrs::prelude::*;

fn set_and_clear_user_info() -> Result<(), UriError> {
    let mut builder = UriBuilder::new();
    builder.host("example.com").user_info(Some("alice:token"));
    let with_auth = builder.build()?;
    builder.user_info(None);
    let without_auth = builder.build()?;
    Console::write_line(&format!("{with_auth} -> {without_auth}"));
    Ok(())
}
```

## host
[仕様を見る](../../docs/System/UriBuilder.md#host)

```rust
use dotrs::prelude::*;

fn set_ipv6_host() -> Result<(), UriError> {
    let mut builder = UriBuilder::new();
    // ブラケットなしの IPv6 を渡しても build() 時に自動補完されます
    builder.scheme("https").host("2001:db8::1").port(Some(8443));
    let uri = builder.build()?;
    Console::write_line(&format!("host_header = {}", uri.host_header())); // "[2001:db8::1]:8443"
    Ok(())
}
```

## port
[仕様を見る](../../docs/System/UriBuilder.md#port)

```rust
use dotrs::prelude::*;

fn set_port() -> Result<(), UriError> {
    let mut builder = UriBuilder::new();
    builder.host("127.0.0.1").port(Some(3000));
    let uri = builder.build()?;
    Console::write_line(&format!("uri = {uri}")); // "http://127.0.0.1:3000/"
    Ok(())
}
```

## path
[仕様を見る](../../docs/System/UriBuilder.md#path)

```rust
use dotrs::prelude::*;

fn set_path() -> Result<(), UriError> {
    let mut builder = UriBuilder::new();
    builder.host("example.com").path("v2/health");
    let uri = builder.build()?;
    Console::write_line(&format!("path = {}", uri.path())); // "/v2/health"
    Ok(())
}
```

## clear_path_segments
[仕様を見る](../../docs/System/UriBuilder.md#clear_path_segments)

```rust
use dotrs::prelude::*;

fn reset_path_segments() -> Result<(), UriError> {
    let mut builder = UriBuilder::parse("https://example.com/old/path")?;
    builder.clear_path_segments().append_path_segment("v2");
    let uri = builder.build()?;
    Console::write_line(&format!("uri = {uri}")); // "https://example.com/v2"
    Ok(())
}
```

## append_path_segment
[仕様を見る](../../docs/System/UriBuilder.md#append_path_segment)

```rust
use dotrs::prelude::*;

fn append_encoded_segments() -> Result<(), UriError> {
    let mut builder = UriBuilder::new();
    builder
        .scheme("https")
        .host("example.com")
        .append_path_segment("api")
        .append_path_segment("a/b")
        .append_path_segment("日本語 パス");
    let uri = builder.build()?;
    Console::write_line(&format!("path = {}", uri.path()));
    Ok(())
}
```

## raw_query
[仕様を見る](../../docs/System/UriBuilder.md#raw_query)

```rust
use dotrs::prelude::*;

fn set_raw_query() -> Result<(), UriError> {
    let mut builder = UriBuilder::new();
    builder.host("example.com").raw_query(Some("?mode=fast&limit=10"));
    let uri = builder.build()?;
    Console::write_line(&format!("query = {:?}", uri.query())); // Some("mode=fast&limit=10")
    Ok(())
}
```

## query_params
[仕様を見る](../../docs/System/UriBuilder.md#query_params)

```rust
use dotrs::prelude::*;

fn apply_query_params() -> Result<(), UriError> {
    let mut params = QueryParams::new();
    params.append("q", "Rust 標準").append("page", "1");

    let mut builder = UriBuilder::new();
    builder.scheme("https").host("example.com").query_params(&params);
    let uri = builder.build()?;
    Console::write_line(&format!("uri = {uri}"));
    Ok(())
}
```

## add_query_param
[仕様を見る](../../docs/System/UriBuilder.md#add_query_param)

```rust
use dotrs::prelude::*;

fn append_query_params() -> Result<(), UriError> {
    let mut builder = UriBuilder::new();
    builder
        .scheme("https")
        .host("example.com")
        .add_query_param("tag", "rust")
        .add_query_param("tag", "no_std");
    let uri = builder.build()?;
    Console::write_line(&format!("uri = {uri}")); // "https://example.com/?tag=rust&tag=no_std"
    Ok(())
}
```

## set_query_param
[仕様を見る](../../docs/System/UriBuilder.md#set_query_param)

```rust
use dotrs::prelude::*;

fn overwrite_query_param() -> Result<(), UriError> {
    let mut builder = UriBuilder::parse("https://example.com/search?tag=old&tag=dup&page=1")?;
    builder.set_query_param("tag", "new+v1");
    let uri = builder.build()?;
    Console::write_line(&format!("uri = {uri}"));
    Ok(())
}
```

## clear_query
[仕様を見る](../../docs/System/UriBuilder.md#clear_query)

```rust
use dotrs::prelude::*;

fn remove_query() -> Result<(), UriError> {
    let mut builder = UriBuilder::parse("https://example.com/search?q=test#top")?;
    builder.clear_query();
    let uri = builder.build()?;
    Console::write_line(&format!("uri = {uri}")); // "https://example.com/search#top"
    Ok(())
}
```

## fragment
[仕様を見る](../../docs/System/UriBuilder.md#fragment)

```rust
use dotrs::prelude::*;

fn set_fragment() -> Result<(), UriError> {
    let mut builder = UriBuilder::new();
    builder.host("example.com").fragment(Some("#sec-1"));
    let uri = builder.build()?;
    Console::write_line(&format!("fragment = {:?}", uri.fragment())); // Some("sec-1")
    Ok(())
}
```

## build
[仕様を見る](../../docs/System/UriBuilder.md#build)

```rust
use dotrs::prelude::*;

fn validate_on_build() {
    let res = UriBuilder::new()
        .scheme("https")
        .host("example.com\r\n")
        .build();

    match res {
        Ok(uri) => Console::write_line(&format!("built = {uri}")),
        Err(err) => Console::write_line(&format!("ビルドエラー: {err}")),
    }
}
```
