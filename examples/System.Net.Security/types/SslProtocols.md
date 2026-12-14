[サンプル集トップ](../../index.md) > [System.Net.Security](../index.md) > SslProtocols ｜ [仕様リファレンスへ戻る](../../../docs/System.Net.Security/types/SslProtocols.md)

# SslProtocols コード例

`SslProtocols` の設定指定およびネゴシエート済みバージョンの判定を行う Panic-Free なコード例です（`feature = "tls"` が必要です）。

## basic_usage
[仕様を見る](../../../docs/System.Net.Security/types/SslProtocols.md)

```rust
use dotrs::prelude::*;

fn build_tls13_configs(server_cert: TlsCertificate) -> (TlsClientConfig, TlsServerConfig) {
    let client_cfg = TlsClientConfig::new().with_protocols(SslProtocols::Tls13);
    let server_cfg =
        TlsServerConfig::from_certificate(server_cert).with_protocols(SslProtocols::Tls12Or13);
    (client_cfg, server_cfg)
}

fn describe_negotiated(stream: &TlsStream<TcpStream>) -> &'static str {
    match stream.negotiated_protocol() {
        Some(SslProtocols::Tls13) => "TLS 1.3",
        Some(SslProtocols::Tls12) => "TLS 1.2",
        Some(SslProtocols::Tls12Or13) | Some(SslProtocols::SystemDefault) | None => "その他または不明",
    }
}
```
