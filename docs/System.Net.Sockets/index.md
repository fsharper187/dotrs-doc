[仕様トップ](../index.md) > System.Net.Sockets ｜ [この名前空間のコード例一覧へ](../../examples/System.Net.Sockets/index.md)

# System.Net.Sockets

`dotrs::System::Net::Sockets` は、TCP ストリーム通信（`TcpStream`）、TCP サーバー待受（`TcpListener`）、UDP ユニキャスト／ブロードキャスト／マルチキャスト通信（`UdpSocket`）、およびルーティングに基づくプライマリローカル IP アドレス探索関数群（`local_ip_for` / `primary_local_ip` / `primary_local_ipv4` / `primary_local_ipv6`）を提供する名前空間です。

* **必要な Cargo Feature：** `net`（`dotrs-net` クレートを有効化）
* **prelude 再公開：** `use dotrs::prelude::*;` により `feature = "net"` 有効時に `TcpListener`, `TcpStream`, `UdpSocket` がインポートされます。`Shutdown`, `Incoming`, `local_ip_for`, `primary_local_ip`, `primary_local_ipv4`, `primary_local_ipv6` は `dotrs::System::Net::Sockets` から明示的にインポートして使用します。

> [!NOTE]
> `Incoming<'a>` および `Shutdown` の補助型は [`TcpListener`](./TcpListener.md) と [`TcpStream`](./TcpStream.md) の各ページ内リンクから参照できます。名前解決（`Dns`）、CIDR 判定（`IPNetwork`）、IP/ソケットアドレス型、および `ToSocketAddrs` トレイトは [`System.Net`](../System.Net/index.md) に配置しています。

## 収録型一覧

| 主役型 / 機能 | Rust パス | 対応する .NET 11 型 | 必要な Feature | 概要 |
| :--- | :--- | :--- | :--- | :--- |
| [TcpStream](./TcpStream.md) | `dotrs::System::Net::Sockets::TcpStream` | `System.Net.Sockets.TcpClient` + `NetworkStream` | `net` | 同期・非同期・キャンセルトークン対応の TCP クライアント／接続ストリーム |
| [TcpListener](./TcpListener.md) | `dotrs::System::Net::Sockets::TcpListener` | `System.Net.Sockets.TcpListener` | `net` | 同期・非同期・キャンセルトークン対応の TCP サーバー待受リスナー |
| [UdpSocket](./UdpSocket.md) | `dotrs::System::Net::Sockets::UdpSocket` | `System.Net.Sockets.UdpClient` | `net` | 同期・非同期・キャンセルトークン・IPv4/IPv6 マルチキャスト対応 UDP ソケット |
| [LocalIpDiscovery](./LocalIpDiscovery.md) | `dotrs::System::Net::Sockets::{local_ip_for, primary_local_ip*}` | 独自拡張（`NetworkInterface` 経路探索相当） | `net` | 指定宛先や既定ルーティングで使われるローカル IP アドレスを取得する関数群 |
