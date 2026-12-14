[サンプル集トップ](../index.md) > System.Net ｜ [仕様リファレンスへ戻る](../../docs/System.Net/index.md)

# System.Net コード例一覧

`dotrs::System::Net` 名前空間の主役 2 型および補助型に対応するコンパイル可能な Panic-Free コード例ページ一覧です（要 `feature = "net"`）。

| 主役型 / 機能 | コード例 | 仕様リファレンス | 主な収録内容 |
| :--- | :--- | :--- | :--- |
| `Dns` | [Dns](./Dns.md) | [仕様](../../docs/System.Net/Dns.md) | 同期 / 非同期でのホスト名解決（`lookup_host*`）、重複除去済み IP 一覧取得（`get_host_addresses*`）、異常入力処理 |
| `IPNetwork` | [IPNetwork](./IPNetwork.md) | [仕様](../../docs/System.Net/IPNetwork.md) | IPv4 / IPv6 CIDR 解析・正規化、マスク・ブロードキャスト・終端アドレス算出、IP / サブネット包含判定 |

## 補助型のコード例

* [`IpAddr` / `Ipv4Addr` / `Ipv6Addr` / `SocketAddr*` / `AddrParseError`](./types/IpAddresses.md) — `core::net` 再公開アドレス型の構築・属性判定・変換・パースエラー処理
* [`IpNetworkError`](./types/IpNetworkError.md) — CIDR 解析・生成エラー 4 種別のパターンマッチと `Display` 整形
* [`ToSocketAddrs` / `AddrTarget`](./types/ToSocketAddrs.md) — ソケットアドレス・タプル・`"host:port"` の統一変換と遅延名前解決プラン分岐
