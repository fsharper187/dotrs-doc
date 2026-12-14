[サンプル集トップ](../../index.md) > [System.Net.WebSockets](../index.md) > ClientWebSocketOptions ｜ [仕様リファレンスへ戻る](../../../docs/System.Net.WebSockets/types/ClientWebSocketOptions.md)

# ClientWebSocketOptions コード例

`ClientWebSocketOptions` の各設定メソッドを使用するコンパイル可能な Panic-Free コード例です（`feature = "ws"`、TLS 系設定は追加で `feature = "tls"` が必要です）。

## new
[仕様を見る](../../../docs/System.Net.WebSockets/types/ClientWebSocketOptions.md#new)

```rust
use dotrs::prelude::*;

fn create_default_options() -> ClientWebSocketOptions {
    ClientWebSocketOptions::new()
}
```

## add_subprotocol
[仕様を見る](../../../docs/System.Net.WebSockets/types/ClientWebSocketOptions.md#add_subprotocol)

```rust
use dotrs::prelude::*;

fn configure_subprotocols_mut(opts: &mut ClientWebSocketOptions) -> HttpResult<()> {
    opts.add_subprotocol("chat.v1")?.add_subprotocol("chat.v2")?;
    Ok(())
}
```

## with_subprotocol
[仕様を見る](../../../docs/System.Net.WebSockets/types/ClientWebSocketOptions.md#with_subprotocol)

```rust
use dotrs::prelude::*;

fn build_with_subprotocols() -> HttpResult<ClientWebSocketOptions> {
    ClientWebSocketOptions::new()
        .with_subprotocol("chat.v1")?
        .with_subprotocol("chat.v2")
}
```

## set_header
[仕様を見る](../../../docs/System.Net.WebSockets/types/ClientWebSocketOptions.md#set_header)

```rust
use dotrs::prelude::*;

fn configure_headers_mut(opts: &mut ClientWebSocketOptions) -> HttpResult<()> {
    opts.set_header("Authorization", "Bearer sample-token")?;
    opts.set_header("X-Client", "dotrs-app")?;
    Ok(())
}
```

## with_header
[仕様を見る](../../../docs/System.Net.WebSockets/types/ClientWebSocketOptions.md#with_header)

```rust
use dotrs::prelude::*;

fn build_with_headers() -> HttpResult<ClientWebSocketOptions> {
    ClientWebSocketOptions::new()
        .with_header("X-Client", "dotrs-app")?
        .with_header("User-Agent", "dotrs-ws/1.0")
}
```

## with_connect_timeout
[仕様を見る](../../../docs/System.Net.WebSockets/types/ClientWebSocketOptions.md#with_connect_timeout)

```rust
use core::time::Duration;
use dotrs::prelude::*;

fn build_with_timeout() -> ClientWebSocketOptions {
    ClientWebSocketOptions::new().with_connect_timeout(Some(Duration::from_secs(10)))
}
```

## with_frame_options
[仕様を見る](../../../docs/System.Net.WebSockets/types/ClientWebSocketOptions.md#with_frame_options)

```rust
use dotrs::System::Net::WebSockets::WebSocketFrameOptions;
use dotrs::prelude::*;

fn build_with_frame_limits() -> ClientWebSocketOptions {
    let frame_opts = WebSocketFrameOptions::new()
        .with_max_frame_payload_bytes(1024 * 1024)
        .with_max_message_bytes(4 * 1024 * 1024);
    ClientWebSocketOptions::new().with_frame_options(frame_opts)
}
```

## with_auto_pong
[仕様を見る](../../../docs/System.Net.WebSockets/types/ClientWebSocketOptions.md#with_auto_pong)

```rust
use dotrs::prelude::*;

fn build_manual_pong_options() -> ClientWebSocketOptions {
    ClientWebSocketOptions::new().with_auto_pong(false)
}
```

## with_proxy
[仕様を見る](../../../docs/System.Net.WebSockets/types/ClientWebSocketOptions.md#with_proxy)

```rust
use dotrs::prelude::*;

fn build_with_proxy() -> HttpResult<ClientWebSocketOptions> {
    let proxy = HttpProxy::parse("http://proxy.example.com:8080")?;
    Ok(ClientWebSocketOptions::new().with_proxy(proxy))
}
```

## with_proxy_from_env
[仕様を見る](../../../docs/System.Net.WebSockets/types/ClientWebSocketOptions.md#with_proxy_from_env)

```rust
use dotrs::prelude::*;

fn build_with_env_proxy() -> ClientWebSocketOptions {
    ClientWebSocketOptions::new().with_proxy_from_env(true)
}
```

## with_tls_config
[仕様を見る](../../../docs/System.Net.WebSockets/types/ClientWebSocketOptions.md#with_tls_config)

```rust
use dotrs::prelude::*;

fn build_with_custom_ca(ca_pem: &[u8]) -> IoResult<ClientWebSocketOptions> {
    let tls_cfg = TlsClientConfig::new().add_root_certificate_pem(ca_pem)?;
    Ok(ClientWebSocketOptions::new().with_tls_config(tls_cfg))
}
```

## danger_accept_invalid_certs
[仕様を見る](../../../docs/System.Net.WebSockets/types/ClientWebSocketOptions.md#danger_accept_invalid_certs)

```rust
use dotrs::prelude::*;

fn build_insecure_dev_options() -> ClientWebSocketOptions {
    ClientWebSocketOptions::new().danger_accept_invalid_certs(true)
}
```
