[サンプル集トップ](../../index.md) > [System.Net.Http](../index.md) > HttpProxy ｜ [仕様リファレンスへ戻る](../../../docs/System.Net.Http/types/HttpProxy.md)

# HttpProxy コード例

`HttpProxy` の全 9 公開メソッドに関する Panic-Free なコンパイル可能コード例です。

## parse
[仕様を見る](../../../docs/System.Net.Http/types/HttpProxy.md#parse)

```rust
use dotrs::prelude::*;

fn create_proxy_from_str() -> HttpResult<HttpClient> {
    let proxy = HttpProxy::parse("http://127.0.0.1:8888")?;
    let client = HttpClient::builder().proxy(proxy).build();
    Ok(client)
}
```

## from_uri
[仕様を見る](../../../docs/System.Net.Http/types/HttpProxy.md#from_uri)

```rust
use dotrs::prelude::*;

fn create_proxy_from_uri() -> HttpResult<HttpProxy> {
    let uri = Uri::parse("http://proxy-user:proxy-secret@127.0.0.1:3128")?;
    HttpProxy::from_uri(uri)
}
```

## with_basic_auth
[仕様を見る](../../../docs/System.Net.Http/types/HttpProxy.md#with_basic_auth)

```rust
use dotrs::prelude::*;

fn configure_proxy_auth() -> HttpResult<HttpProxy> {
    let proxy = HttpProxy::parse("http://proxy.example:8080")?
        .with_basic_auth("svc-client", "token-value")?;
    Ok(proxy)
}
```

## with_no_proxy
[仕様を見る](../../../docs/System.Net.Http/types/HttpProxy.md#with_no_proxy)

```rust
use dotrs::prelude::*;

fn configure_bypass_list() -> HttpResult<HttpProxy> {
    let proxy = HttpProxy::parse("http://127.0.0.1:8888")?
        .with_no_proxy(&["localhost", "127.0.0.0/8", ".internal.local"]);
    Ok(proxy)
}
```

## add_no_proxy_rule
[仕様を見る](../../../docs/System.Net.Http/types/HttpProxy.md#add_no_proxy_rule)

```rust
use dotrs::prelude::*;

fn append_bypass_rules() -> HttpResult<HttpProxy> {
    let mut proxy = HttpProxy::parse("http://127.0.0.1:8888")?;
    proxy.add_no_proxy_rule("localhost,10.0.0.0/8,.corp.example:8443");
    Ok(proxy)
}
```

## uri
[仕様を見る](../../../docs/System.Net.Http/types/HttpProxy.md#uri)

```rust
use dotrs::prelude::*;

fn inspect_proxy_host() -> HttpResult<String> {
    let proxy = HttpProxy::parse("http://127.0.0.1:8888")?;
    Ok(String::from(proxy.uri().host_header()))
}
```

## should_bypass
[仕様を見る](../../../docs/System.Net.Http/types/HttpProxy.md#should_bypass)

```rust
use dotrs::prelude::*;

fn check_proxy_bypass() -> HttpResult<(bool, bool)> {
    let proxy = HttpProxy::parse("http://127.0.0.1:8888")?
        .with_no_proxy(&["localhost", "10.0.0.0/8", ".internal.local"]);

    let local_uri = Uri::parse("http://api.internal.local/health")?;
    let external_uri = Uri::parse("https://example.org/data")?;
    Ok((
        proxy.should_bypass(&local_uri),
        proxy.should_bypass(&external_uri),
    ))
}
```

## resolve_from_env
[仕様を見る](../../../docs/System.Net.Http/types/HttpProxy.md#resolve_from_env)

```rust
use dotrs::prelude::*;

fn resolve_proxy_from_process_env() -> HttpResult<Option<String>> {
    let target = Uri::parse("https://example.org/api")?;
    let resolved = HttpProxy::resolve_from_env(&target)?;
    Ok(resolved.map(|p| String::from(p.uri().as_str())))
}
```

## resolve_from_env_with
[仕様を見る](../../../docs/System.Net.Http/types/HttpProxy.md#resolve_from_env_with)

```rust
use dotrs::prelude::*;

fn resolve_proxy_deterministically() -> HttpResult<Option<String>> {
    let target = Uri::parse("https://api.example.org/v1")?;
    let resolved = HttpProxy::resolve_from_env_with(&target, |key| match key {
        "HTTPS_PROXY" => Some(String::from("http://127.0.0.1:8443")),
        "NO_PROXY" => Some(String::from("localhost,127.0.0.1")),
        _ => None,
    })?;
    Ok(resolved.map(|p| String::from(p.uri().as_str())))
}
```
