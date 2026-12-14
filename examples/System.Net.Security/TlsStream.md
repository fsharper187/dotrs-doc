[サンプル集トップ](../index.md) > [System.Net.Security](./index.md) > TlsStream ｜ [仕様リファレンスへ戻る](../../docs/System.Net.Security/TlsStream.md)

# TlsStream コード例

`TlsStream<S>` の全公開メソッド（固有メソッド 15 件・トレイト実装メソッド 6 件）の Panic-Free なコード例です（`feature = "tls"` が必要です）。

## negotiated_protocol
[仕様を見る](../../docs/System.Net.Security/TlsStream.md#negotiated_protocol)

```rust
use dotrs::prelude::*;

fn check_tls_version(tls: &TlsStream<TcpStream>) -> &'static str {
    match tls.negotiated_protocol() {
        Some(SslProtocols::Tls13) => "TLS 1.3",
        Some(SslProtocols::Tls12) => "TLS 1.2",
        _ => "Unknown",
    }
}
```

## negotiated_alpn
[仕様を見る](../../docs/System.Net.Security/TlsStream.md#negotiated_alpn)

```rust
use dotrs::prelude::*;

fn is_http2_bytes(tls: &TlsStream<TcpStream>) -> bool {
    tls.negotiated_alpn() == Some(b"h2")
}
```

## negotiated_alpn_str
[仕様を見る](../../docs/System.Net.Security/TlsStream.md#negotiated_alpn_str)

```rust
use dotrs::prelude::*;

fn select_protocol_handler(tls: &TlsStream<TcpStream>) -> &'static str {
    match tls.negotiated_alpn_str() {
        Some("h2") => "HTTP/2",
        Some("http/1.1") => "HTTP/1.1",
        _ => "Raw",
    }
}
```

## peer_certificate_present
[仕様を見る](../../docs/System.Net.Security/TlsStream.md#peer_certificate_present)

```rust
use dotrs::prelude::*;

fn has_verified_peer_cert(tls: &TlsStream<TcpStream>) -> bool {
    tls.peer_certificate_present()
}
```

## get_ref
[仕様を見る](../../docs/System.Net.Security/TlsStream.md#get_ref)

```rust
use dotrs::System::Net::SocketAddr;
use dotrs::prelude::*;

fn remote_endpoint(tls: &TlsStream<TcpStream>) -> IoResult<SocketAddr> {
    tls.get_ref().peer_addr()
}
```

## get_mut
[仕様を見る](../../docs/System.Net.Security/TlsStream.md#get_mut)

```rust
use core::time::Duration;
use dotrs::prelude::*;

fn update_socket_read_timeout(tls: &mut TlsStream<TcpStream>) -> IoResult<()> {
    tls.get_mut().set_read_timeout(Some(Duration::from_secs(5)))
}
```

## into_inner
[仕様を見る](../../docs/System.Net.Security/TlsStream.md#into_inner)

```rust
use dotrs::prelude::*;

fn unwrap_tcp_stream(tls: TlsStream<TcpStream>) -> TcpStream {
    tls.into_inner()
}
```

## connect
[仕様を見る](../../docs/System.Net.Security/TlsStream.md#connect)

```rust
use dotrs::prelude::*;

fn connect_https_sync(host: &str) -> IoResult<TlsStream<TcpStream>> {
    let tcp = TcpStream::connect((host, 443))?;
    TlsStream::connect(tcp, host)
}
```

## connect_with_config
[仕様を見る](../../docs/System.Net.Security/TlsStream.md#connect_with_config)

```rust
use dotrs::prelude::*;

fn connect_with_alpn_sync(host: &str, port: u16) -> IoResult<TlsStream<TcpStream>> {
    let tcp = TcpStream::connect((host, port))?;
    let config = TlsClientConfig::new()
        .with_protocols(SslProtocols::Tls12Or13)
        .with_alpn_protocols(&["h2", "http/1.1"])?;
    TlsStream::connect_with_config(tcp, host, &config)
}
```

## accept
[仕様を見る](../../docs/System.Net.Security/TlsStream.md#accept)

```rust
use dotrs::prelude::*;

fn accept_one_tls_client(listener: &TcpListener) -> IoResult<TlsStream<TcpStream>> {
    let server_cfg = TlsServerConfig::self_signed("CN=localhost")?;
    let (tcp, _) = listener.accept()?;
    TlsStream::accept(tcp, &server_cfg)
}
```

## shutdown_tls
[仕様を見る](../../docs/System.Net.Security/TlsStream.md#shutdown_tls)

```rust
use dotrs::prelude::*;

fn send_and_close_sync(tls: &mut TlsStream<TcpStream>) -> IoResult<()> {
    tls.write_all(b"GOODBYE\n")?;
    tls.flush()?;
    tls.shutdown_tls()
}
```

## connect_async
[仕様を見る](../../docs/System.Net.Security/TlsStream.md#connect_async)

```rust
use dotrs::prelude::*;

async fn connect_https_async(host: &str) -> IoResult<TlsStream<TcpStream>> {
    let tcp = TcpStream::connect_async((host, 443)).await?;
    TlsStream::connect_async(tcp, host).await
}
```

## connect_with_config_async
[仕様を見る](../../docs/System.Net.Security/TlsStream.md#connect_with_config_async)

```rust
use dotrs::prelude::*;

async fn connect_with_custom_root_async(
    host: &str,
    port: u16,
    ca_pem: &str,
) -> IoResult<TlsStream<TcpStream>> {
    let tcp = TcpStream::connect_async((host, port)).await?;
    let config = TlsClientConfig::new()
        .add_root_certificate_pem(ca_pem)?
        .with_alpn_protocols(&["http/1.1"])?;
    TlsStream::connect_with_config_async(tcp, host, &config).await
}
```

## accept_async
[仕様を見る](../../docs/System.Net.Security/TlsStream.md#accept_async)

```rust
use dotrs::prelude::*;

async fn accept_one_tls_client_async(
    listener: &TcpListener,
    server_cfg: &TlsServerConfig,
) -> IoResult<TlsStream<TcpStream>> {
    let (tcp, _) = listener.accept_async().await?;
    TlsStream::accept_async(tcp, server_cfg).await
}
```

## shutdown_tls_async
[仕様を見る](../../docs/System.Net.Security/TlsStream.md#shutdown_tls_async)

```rust
use dotrs::prelude::*;

async fn send_and_close_async(tls: &mut TlsStream<TcpStream>) -> IoResult<()> {
    tls.write_all_async(b"GOODBYE\n").await?;
    tls.flush_async().await?;
    tls.shutdown_tls_async().await
}
```

## read
[仕様を見る](../../docs/System.Net.Security/TlsStream.md#read)

```rust
use dotrs::prelude::*;

fn read_chunk_sync(tls: &mut TlsStream<TcpStream>) -> IoResult<Vec<u8>> {
    let mut buf = [0u8; 1024];
    let n = tls.read(&mut buf)?;
    match buf.get(..n) {
        Some(slice) => Ok(slice.to_vec()),
        None => Err(IoError::new(IoErrorKind::InvalidData, "読み取り長が不正です")),
    }
}
```

## write
[仕様を見る](../../docs/System.Net.Security/TlsStream.md#write)

```rust
use dotrs::prelude::*;

fn write_chunk_sync(tls: &mut TlsStream<TcpStream>, payload: &[u8]) -> IoResult<usize> {
    tls.write(payload)
}
```

## flush
[仕様を見る](../../docs/System.Net.Security/TlsStream.md#flush)

```rust
use dotrs::prelude::*;

fn flush_sync_tls(tls: &mut TlsStream<TcpStream>) -> IoResult<()> {
    tls.write_all(b"PING")?;
    tls.flush()
}
```

## read_async
[仕様を見る](../../docs/System.Net.Security/TlsStream.md#read_async)

```rust
use dotrs::prelude::*;

async fn read_chunk_async(tls: &mut TlsStream<TcpStream>) -> IoResult<Vec<u8>> {
    let mut buf = [0u8; 1024];
    let n = tls.read_async(&mut buf).await?;
    match buf.get(..n) {
        Some(slice) => Ok(slice.to_vec()),
        None => Err(IoError::new(IoErrorKind::InvalidData, "読み取り長が不正です")),
    }
}
```

## write_async
[仕様を見る](../../docs/System.Net.Security/TlsStream.md#write_async)

```rust
use dotrs::prelude::*;

async fn write_chunk_async(tls: &mut TlsStream<TcpStream>, payload: &[u8]) -> IoResult<usize> {
    tls.write_async(payload).await
}
```

## flush_async
[仕様を見る](../../docs/System.Net.Security/TlsStream.md#flush_async)

```rust
use dotrs::prelude::*;

async fn flush_async_tls(tls: &mut TlsStream<TcpStream>) -> IoResult<()> {
    tls.write_all_async(b"PING").await?;
    tls.flush_async().await
}
```
