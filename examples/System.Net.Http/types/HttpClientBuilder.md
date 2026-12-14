[サンプル集トップ](../../index.md) > [System.Net.Http](../index.md) > HttpClientBuilder ｜ [仕様リファレンスへ戻る](../../../docs/System.Net.Http/types/HttpClientBuilder.md)

# HttpClientBuilder コード例

`dotrs::System::Net::Http::HttpClientBuilder` の全公開メソッドに対応するコンパイル可能な Panic-Free コード例です。

## new
[仕様を見る](../../../docs/System.Net.Http/types/HttpClientBuilder.md#new)

```rust
use dotrs::prelude::*;

fn default_builder() -> HttpClientBuilder {
    const BUILDER: HttpClientBuilder = HttpClientBuilder::new();
    BUILDER
}
```

## base_address
[仕様を見る](../../../docs/System.Net.Http/types/HttpClientBuilder.md#base_address)

```rust
use dotrs::prelude::*;

fn client_with_base_address() -> HttpResult<HttpClient> {
    Ok(HttpClientBuilder::new()
        .base_address("https://api.example.com/v1/")?
        .build())
}
```

## base_uri
[仕様を見る](../../../docs/System.Net.Http/types/HttpClientBuilder.md#base_uri)

```rust
use dotrs::prelude::*;

fn client_with_parsed_base_uri() -> HttpResult<HttpClient> {
    let uri = Uri::parse("http://127.0.0.1:8080")?;
    Ok(HttpClientBuilder::new().base_uri(uri)?.build())
}
```

## default_header
[仕様を見る](../../../docs/System.Net.Http/types/HttpClientBuilder.md#default_header)

```rust
use dotrs::prelude::*;

fn client_with_api_key() -> HttpResult<HttpClient> {
    Ok(HttpClientBuilder::new()
        .default_header("Accept", "application/json")?
        .default_header("X-Api-Version", "2026-01")?
        .build())
}
```

## try_add_default_header
[仕様を見る](../../../docs/System.Net.Http/types/HttpClientBuilder.md#try_add_default_header)

```rust
use dotrs::prelude::*;

fn client_with_multi_default_headers() -> HttpResult<HttpClient> {
    Ok(HttpClientBuilder::new()
        .try_add_default_header("X-Feature", "streaming")?
        .try_add_default_header("X-Feature", "retry")?
        .build())
}
```

## user_agent
[仕様を見る](../../../docs/System.Net.Http/types/HttpClientBuilder.md#user_agent)

```rust
use dotrs::prelude::*;

fn client_with_user_agent() -> HttpResult<HttpClient> {
    Ok(HttpClientBuilder::new().user_agent("dotrs-app/1.0")?.build())
}
```

## timeout
[仕様を見る](../../../docs/System.Net.Http/types/HttpClientBuilder.md#timeout)

```rust
use core::time::Duration;
use dotrs::prelude::*;

fn client_with_short_timeout() -> HttpClient {
    HttpClientBuilder::new()
        .timeout(Duration::from_secs(10))
        .build()
}
```

## no_timeout
[仕様を見る](../../../docs/System.Net.Http/types/HttpClientBuilder.md#no_timeout)

```rust
use dotrs::prelude::*;

fn client_without_request_timeout() -> HttpClient {
    HttpClientBuilder::new().no_timeout().build()
}
```

## connect_timeout
[仕様を見る](../../../docs/System.Net.Http/types/HttpClientBuilder.md#connect_timeout)

```rust
use core::time::Duration;
use dotrs::prelude::*;

fn client_with_connect_timeout() -> HttpClient {
    HttpClientBuilder::new()
        .connect_timeout(Duration::from_secs(5))
        .build()
}
```

## no_connect_timeout
[仕様を見る](../../../docs/System.Net.Http/types/HttpClientBuilder.md#no_connect_timeout)

```rust
use dotrs::prelude::*;

fn client_without_connect_timeout() -> HttpClient {
    HttpClientBuilder::new().no_connect_timeout().build()
}
```

## keep_alive
[仕様を見る](../../../docs/System.Net.Http/types/HttpClientBuilder.md#keep_alive)

```rust
use dotrs::prelude::*;

fn client_single_use_connections() -> HttpClient {
    HttpClientBuilder::new().keep_alive(false).build()
}
```

## max_connections_per_server
[仕様を見る](../../../docs/System.Net.Http/types/HttpClientBuilder.md#max_connections_per_server)

```rust
use dotrs::prelude::*;

fn client_with_pool_limit() -> HttpClient {
    HttpClientBuilder::new()
        .max_connections_per_server(16)
        .build()
}
```

## pooled_connection_lifetime
[仕様を見る](../../../docs/System.Net.Http/types/HttpClientBuilder.md#pooled_connection_lifetime)

```rust
use core::time::Duration;
use dotrs::prelude::*;

fn client_with_connection_lifetime() -> HttpClient {
    HttpClientBuilder::new()
        .pooled_connection_lifetime(Some(Duration::from_secs(60)))
        .build()
}
```

## pooled_connection_idle_timeout
[仕様を見る](../../../docs/System.Net.Http/types/HttpClientBuilder.md#pooled_connection_idle_timeout)

```rust
use core::time::Duration;
use dotrs::prelude::*;

fn client_with_idle_timeout() -> HttpClient {
    HttpClientBuilder::new()
        .pooled_connection_idle_timeout(Some(Duration::from_secs(30)))
        .build()
}
```

## allow_auto_redirect
[仕様を見る](../../../docs/System.Net.Http/types/HttpClientBuilder.md#allow_auto_redirect)

```rust
use dotrs::prelude::*;

fn client_manual_redirect() -> HttpClient {
    HttpClientBuilder::new().allow_auto_redirect(false).build()
}
```

## max_automatic_redirections
[仕様を見る](../../../docs/System.Net.Http/types/HttpClientBuilder.md#max_automatic_redirections)

```rust
use dotrs::prelude::*;

fn client_limit_redirects() -> HttpClient {
    HttpClientBuilder::new()
        .max_automatic_redirections(5)
        .build()
}
```

## tls_config
[仕様を見る](../../../docs/System.Net.Http/types/HttpClientBuilder.md#tls_config)

```rust
use dotrs::prelude::*;

fn client_with_custom_tls(tls_cfg: TlsClientConfig) -> HttpClient {
    HttpClientBuilder::new().tls_config(tls_cfg).build()
}
```

## danger_accept_invalid_certs
[仕様を見る](../../../docs/System.Net.Http/types/HttpClientBuilder.md#danger_accept_invalid_certs)

```rust
use dotrs::prelude::*;

fn client_for_local_self_signed_tls() -> HttpClient {
    HttpClientBuilder::new()
        .danger_accept_invalid_certs(true)
        .build()
}
```

## http1_options
[仕様を見る](../../../docs/System.Net.Http/types/HttpClientBuilder.md#http1_options)

```rust
use dotrs::prelude::*;
use dotrs::System::Net::Http::Http1Options;

fn client_with_strict_limits() -> HttpClient {
    let opts = Http1Options::new()
        .with_max_headers_bytes(16 * 1024)
        .with_max_body_bytes(4 * 1024 * 1024);
    HttpClientBuilder::new().http1_options(opts).build()
}
```

## register_content_decoder
[仕様を見る](../../../docs/System.Net.Http/types/HttpClientBuilder.md#register_content_decoder)

```rust
use dotrs::prelude::*;

struct PassthroughDecoder;

impl ContentDecoder for PassthroughDecoder {
    fn decode(&mut self, input: &[u8], output: &mut Vec<u8>, _eof: bool) -> IoResult<usize> {
        output.extend_from_slice(input);
        Ok(input.len())
    }
}

fn client_with_custom_decoder() -> HttpResult<HttpClient> {
    Ok(HttpClientBuilder::new()
        .register_content_decoder("x-pass", || Ok(Box::new(PassthroughDecoder)))?
        .build())
}
```

## auto_decompress
[仕様を見る](../../../docs/System.Net.Http/types/HttpClientBuilder.md#auto_decompress)

```rust
use dotrs::prelude::*;

fn client_keep_raw_compressed_body() -> HttpClient {
    HttpClientBuilder::new().auto_decompress(false).build()
}
```

## proxy
[仕様を見る](../../../docs/System.Net.Http/types/HttpClientBuilder.md#proxy)

```rust
use dotrs::prelude::*;

fn client_with_explicit_proxy() -> HttpResult<HttpClient> {
    let proxy = HttpProxy::parse("http://127.0.0.1:8080")?
        .with_no_proxy(&["localhost", "127.0.0.0/8"]);
    Ok(HttpClientBuilder::new().proxy(proxy).build())
}
```

## no_proxy
[仕様を見る](../../../docs/System.Net.Http/types/HttpClientBuilder.md#no_proxy)

```rust
use dotrs::prelude::*;

fn client_direct_only() -> HttpClient {
    HttpClientBuilder::new().no_proxy().build()
}
```

## proxy_from_env
[仕様を見る](../../../docs/System.Net.Http/types/HttpClientBuilder.md#proxy_from_env)

```rust
use dotrs::prelude::*;

fn client_using_env_proxy() -> HttpClient {
    HttpClientBuilder::new().proxy_from_env(true).build()
}
```

## retry_policy
[仕様を見る](../../../docs/System.Net.Http/types/HttpClientBuilder.md#retry_policy)

```rust
use core::time::Duration;
use dotrs::prelude::*;

fn client_with_retries() -> HttpClient {
    let policy = HttpRetryPolicy::standard().with_initial_backoff(Duration::from_millis(50));
    HttpClientBuilder::new().retry_policy(policy).build()
}
```

## build
[仕様を見る](../../../docs/System.Net.Http/types/HttpClientBuilder.md#build)

```rust
use dotrs::prelude::*;

fn build_configured_client() -> HttpResult<HttpClient> {
    Ok(HttpClient::builder()
        .base_address("https://example.com")?
        .user_agent("dotrs/1.0")?
        .build())
}
```
