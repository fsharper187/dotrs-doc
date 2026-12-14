[仕様トップ](../index.md) > System.Net ｜ [この名前空間のコード例一覧へ](../../examples/System.Net/index.md)

# System.Net

`dotrs::System::Net` は、ホスト名からの同期 / 非同期 DNS 名前解決（[`Dns`](./Dns.md)）と、IPv4 / IPv6 の CIDR サブネット正規化・ネットワーク境界計算・包含判定を行う値型（[`IPNetwork`](./IPNetwork.md)）を提供する名前空間です。あわせて、ソケット API 等へ渡す接続先表現を統一するトレイト群および `core::net` の IP / ソケットアドレス型群を再公開しています。

* **必要な Cargo Feature：** `net`
* **prelude 再公開：** `use dotrs::prelude::*;` により `IPNetwork` および `IpNetworkError` がインポートされます（`Dns`, `ToSocketAddrs`, `AddrTarget`, および `core::net` 再公開型は `use dotrs::System::Net::*;` 等でインポートしてください）。

> [!NOTE]
> **補助型および関連サブ名前空間について**
> * アドレス解決トレイト・解決プラン（`ToSocketAddrs`, `AddrTarget`）、エラー型（`IpNetworkError`）、および `core::net` 再公開アドレス型群（`IpAddr`, `Ipv4Addr`, `Ipv6Addr`, `SocketAddr`, `SocketAddrV4`, `SocketAddrV6`, `AddrParseError`）は、各主役ページ内のリンク先から詳細仕様を参照できます。
> * トランスポート・上位プロトコルは `System::Net` 配下の各サブ名前空間に配置されています：[`System.Net.Http`](../System.Net.Http/index.md)、[`System.Net.Security`](../System.Net.Security/index.md)、[`System.Net.ServerSentEvents`](../System.Net.ServerSentEvents/index.md)、[`System.Net.Sockets`](../System.Net.Sockets/index.md)、[`System.Net.WebSockets`](../System.Net.WebSockets/index.md)。

## 主役型 / 機能一覧

| 主役型 / 機能 | Rust パス | 対応する .NET 11 型 | 必要な Feature | 概要 |
| :--- | :--- | :--- | :--- | :--- |
| [Dns](./Dns.md) | `dotrs::System::Net::Dns` | `System.Net.Dns` | `net` | ホスト名・IP リテラルからの同期 / 非同期 DNS 名前解決（`SocketAddr` / `IpAddr` 一覧取得） |
| [IPNetwork](./IPNetwork.md) | `dotrs::System::Net::IPNetwork` | `System.Net.IPNetwork` | `net` | IPv4 / IPv6 の CIDR サブネット正規化、マスク・終端アドレス算出、IP / サブネット包含判定 |
