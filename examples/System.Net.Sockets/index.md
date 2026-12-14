[サンプル集トップ](../index.md) > System.Net.Sockets ｜ [仕様リファレンスへ戻る](../../docs/System.Net.Sockets/index.md)

# System.Net.Sockets コード例一覧

`dotrs::System::Net::Sockets` 名前空間の主役型・機能に対応するコンパイル可能な Panic-Free コード例ページ一覧です（`feature = "net"` が必要です）。

| 主役型 / 機能 | コード例 | 仕様リファレンス | 主な収録内容 |
| :--- | :--- | :--- | :--- |
| `TcpStream` | [TcpStream](./TcpStream.md) | [仕様](../../docs/System.Net.Sockets/TcpStream.md) | 同期／非同期接続、トークンキャンセル、`Read`/`Write`/`AsyncRead`/`AsyncWrite`、各種オプション |
| `TcpListener` | [TcpListener](./TcpListener.md) | [仕様](../../docs/System.Net.Sockets/TcpListener.md) | バインド（`SO_REUSEADDR` 指定含む）、同期／非同期 accept、着信イテレータ、オプション |
| `UdpSocket` | [UdpSocket](./UdpSocket.md) | [仕様](../../docs/System.Net.Sockets/UdpSocket.md) | 非接続／接続済み UDP 送受信、`peek`、キャンセルトークン、IPv4/IPv6 マルチキャスト |
| `LocalIpDiscovery` | [LocalIpDiscovery](./LocalIpDiscovery.md) | [仕様](../../docs/System.Net.Sockets/LocalIpDiscovery.md) | 宛先別ローカル IP 探索、プライマリ IPv4 / IPv6 アドレス取得 |
