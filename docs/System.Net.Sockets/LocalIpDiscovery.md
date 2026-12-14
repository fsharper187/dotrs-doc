[仕様トップ](../index.md) > [System.Net.Sockets](./index.md) > LocalIpDiscovery ｜ [この機能のコード例一覧へ](../../examples/System.Net.Sockets/LocalIpDiscovery.md)

# LocalIpDiscovery (`local_ip_for`, `primary_local_ip`, `primary_local_ipv4`, `primary_local_ipv6`)

OS のルーティングテーブルに基づき、指定したリモートエンドポイントまたは既定の外部経路への送信時に選択されるローカル IP アドレスを取得する関数群です。

* **名前空間：** `dotrs::System::Net::Sockets`（`dotrs::prelude` には含まれないため明示インポートして使用します）
* **対応する .NET 11 型：** なし（`dotrs` 独自拡張：`System.Net.NetworkInformation.NetworkInterface` による送信元アドレス探索に相当）
* **必要な Cargo Feature：** `net`

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点**
> * **非接続 UDP `connect` トリックによる軽量な経路探索：** .NET で全ネットワークインターフェースを列挙してゲートウェイや運用状態（`OperationalStatus.Up`）を判定する代わりに、`dotrs` では OS へ UDP ソケットを作成して対象エンドポイントへ `connect`（実際にはパケットを送信しない）を行い、`getsockname` で OS カーネルが選んだ送信元 IP アドレスを直接取得します。
> * **ループバックや特定サブネットへの厳密な対応：** `local_ip_for` に `127.0.0.1:80` を渡せば `127.0.0.1` が返り、社内 VPN サブネット宛のアドレスを渡せば VPN インターフェースのローカル IP を取得できます。ポート番号に `0` を渡した場合は内部で便宜上ポート `80` に補完して経路解決します。
> * **オフライン環境での挙動：** `primary_local_ipv4` は `8.8.8.8:80`、`primary_local_ipv6` は `[2001:4860:4860::8888]:80` への経路を参照します。既定ゲートウェイが存在しない完全に孤立したネットワーク環境では [`IoErrorKind::AddrNotAvailable`](../System.IO/types/IoError.md) 等の OS エラーを返します。

## 関数一覧

| 関数 | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `local_ip_for` | 独自拡張 | [`IoResult<IpAddr>`](../System.IO/types/IoError.md) | 指定したリモートエンドポイントへの通信時に OS が選択するローカル IP を取得します | [例](../../examples/System.Net.Sockets/LocalIpDiscovery.md#local_ip_for) |
| `primary_local_ip` | 独自拡張 | [`IoResult<IpAddr>`](../System.IO/types/IoError.md) | 既定の外部経路で使われるプライマリローカル IP（IPv4 優先、失敗時は IPv6）を取得します | [例](../../examples/System.Net.Sockets/LocalIpDiscovery.md#primary_local_ip) |
| `primary_local_ipv4` | 独自拡張 | [`IoResult<Ipv4Addr>`](../System.IO/types/IoError.md) | 既定の外部経路で使われるプライマリ IPv4 ローカルアドレスを取得します | [例](../../examples/System.Net.Sockets/LocalIpDiscovery.md#primary_local_ipv4) |
| `primary_local_ipv6` | 独自拡張 | [`IoResult<Ipv6Addr>`](../System.IO/types/IoError.md) | 既定の外部経路で使われるプライマリ IPv6 ローカルアドレスを取得します | [例](../../examples/System.Net.Sockets/LocalIpDiscovery.md#primary_local_ipv6) |

## 関数詳細

### local_ip_for
[コード例を見る](../../examples/System.Net.Sockets/LocalIpDiscovery.md#local_ip_for)

```rust
pub fn local_ip_for(remote: &SocketAddr) -> IoResult<IpAddr>
```

指定されたリモートエンドポイント `remote` へ UDP パケットを送信すると仮定した場合に、OS のルーティングテーブルが選択するローカル送信元 IP アドレスを返します。実際にはネットワークへパケットを送信しません。

* **引数：**
  * `remote: &SocketAddr` — 経路解決の対象となるリモート [`SocketAddr`](../System.Net/types/IpAddresses.md)（ポート `0` が指定された場合は内部でポート `80` を補完してソケット接続します）
* **戻り値：** [`IoResult<IpAddr>`](../System.IO/types/IoError.md)（選択されたローカル [`IpAddr`](../System.Net/types/IpAddresses.md)）
* **エラー条件：** 対象アドレスファミリーへの経路が存在しない場合や未指定アドレス（`0.0.0.0` / `::`）のみが得られた場合は [`IoErrorKind::AddrNotAvailable`](../System.IO/types/IoError.md) 等の OS 起因 [`IoError`](../System.IO/types/IoError.md) を返します

### primary_local_ip
[コード例を見る](../../examples/System.Net.Sockets/LocalIpDiscovery.md#primary_local_ip)

```rust
pub fn primary_local_ip() -> IoResult<IpAddr>
```

既定の外部経路で使われるプライマリローカル IP アドレスを取得します。内部では最初に [`primary_local_ipv4`](#primary_local_ipv4) を試行し、成功すれば `IpAddr::V4` を返します。IPv4 経路が利用できない場合は [`primary_local_ipv6`](#primary_local_ipv6) へフォールバックし、`IpAddr::V6` を返します。

* **引数：** なし
* **戻り値：** [`IoResult<IpAddr>`](../System.IO/types/IoError.md)
* **エラー条件：** IPv4・IPv6 ともに既定の外部経路が存在しない場合は最後の [`IoError`](../System.IO/types/IoError.md) を返します

### primary_local_ipv4
[コード例を見る](../../examples/System.Net.Sockets/LocalIpDiscovery.md#primary_local_ipv4)

```rust
pub fn primary_local_ipv4() -> IoResult<Ipv4Addr>
```

既定の外部経路（内部参照先 `8.8.8.8:80`）で使われるプライマリ IPv4 ローカルアドレスを取得します。

* **引数：** なし
* **戻り値：** [`IoResult<Ipv4Addr>`](../System.IO/types/IoError.md)
* **エラー条件：** IPv4 既定経路が存在しない場合、または未指定アドレスしか得られない場合は [`IoErrorKind::AddrNotAvailable`](../System.IO/types/IoError.md) 等の [`IoError`](../System.IO/types/IoError.md) を返します

### primary_local_ipv6
[コード例を見る](../../examples/System.Net.Sockets/LocalIpDiscovery.md#primary_local_ipv6)

```rust
pub fn primary_local_ipv6() -> IoResult<Ipv6Addr>
```

既定の外部経路（内部参照先 `[2001:4860:4860::8888]:80`）で使われるプライマリ IPv6 ローカルアドレスを取得します。

* **引数：** なし
* **戻り値：** [`IoResult<Ipv6Addr>`](../System.IO/types/IoError.md)
* **エラー条件：** IPv6 既定経路が存在しない場合、または未指定アドレスしか得られない場合は [`IoErrorKind::AddrNotAvailable`](../System.IO/types/IoError.md) 等の [`IoError`](../System.IO/types/IoError.md) を返します
