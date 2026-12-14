[仕様トップ](../../index.md) > [System.Net](../index.md) > ToSocketAddrs ｜ [この型のコード例一覧へ](../../../examples/System.Net/types/ToSocketAddrs.md)

# ToSocketAddrs (`ToSocketAddrs`, `AddrTarget`)

ソケット接続・バインド API（`TcpStream::connect`, `TcpListener::bind`, `UdpSocket::bind` 等）に対して、`SocketAddr` 値、IP アドレスとポートのタプル、`"host:port"` 形式文字列、および `("host", port)` タプルを統一的に渡すためのトレイト [`ToSocketAddrs`](#tosocketaddrs) と、事前変換プランを表す列挙型 [`AddrTarget`](#addrtarget) です。

* **名前空間：** `dotrs::System::Net`
* **対応する .NET 11 型：** なし（dotrs 独自拡張；`DnsEndPoint` / `IPEndPoint` の統一受け入れと Rust `std::net::ToSocketAddrs` の非同期対応設計に相当）
* **必要な Cargo Feature：** `net`

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点**
> * **2 段階解決による非同期ブロッキング回避：** Rust 標準ライブラリの `std::net::ToSocketAddrs` はトレイトメソッド内で同期的に DNS 解決を行うため、そのままでは非同期関数（`connect_async` 等）の呼び出し元スレッドをブロックします。`dotrs` の `ToSocketAddrs` は `to_addr_target()` で先に [`AddrTarget`](#addrtarget)（解決済み `Ready` または遅延解決計画 `Lookup`）へ分解することで、非同期 API が DNS 解決ごとバックグラウンドスレッドへ逃がせる設計になっています。
> * **IPv6 リテラル規則の厳格化：** `"host:port"` 文字列で IPv6 アドレスを指定する場合は必ず `"[::1]:8080"` のように角括弧で囲む必要があります。`"::1:8080"` のような角括弧なしの指定は `IoErrorKind::InvalidInput` となります。

---

## 型定義一覧

### `AddrTarget`

```rust
#[derive(Clone, Debug, PartialEq, Eq)]
pub enum AddrTarget {
    Ready(Vec<SocketAddr>),
    Lookup { host: String, port: u16 },
}
```

* **導出トレイト：** `Clone`, `Debug`, `PartialEq`, `Eq`

#### バリアント一覧 (`AddrTarget`)

| バリアント | ペイロード | 意味 |
| :--- | :--- | :--- |
| `Ready` | `Vec<SocketAddr>` | 追加の DNS 解決を必要とせず、即座に接続・バインド試行へ使える解決済みソケットアドレス一覧 |
| `Lookup` | `{ host: String, port: u16 }` | 接続・バインド実行時に [`Dns::lookup_host`](../Dns.md#lookup_host) 相当の名前解決を行うためのホスト名とポート番号 |

### `ToSocketAddrs`

```rust
pub trait ToSocketAddrs {
    fn to_addr_target(&self) -> IoResult<AddrTarget>;

    fn to_socket_addrs(&self) -> IoResult<Vec<SocketAddr>> {
        match self.to_addr_target()? {
            AddrTarget::Ready(addrs) => Ok(addrs),
            AddrTarget::Lookup { host, port } => Dns::lookup_host(&host, port),
        }
    }
}
```

#### 実装されている型一覧

| 実装対象型 | `to_addr_target` の変換結果 / 挙動 | 失敗条件（`IoErrorKind::InvalidInput`） |
| :--- | :--- | :--- |
| `&T`（`T: ToSocketAddrs + ?Sized`） | 参照先 `(**self).to_addr_target()` へ委譲 | 参照先の失敗条件に従う |
| [`SocketAddr`](./IpAddresses.md) | `Ready(vec![*self])` | なし |
| [`SocketAddrV4`](./IpAddresses.md) | `Ready(vec![SocketAddr::V4(*self)])` | なし |
| [`SocketAddrV6`](./IpAddresses.md) | `Ready(vec![SocketAddr::V6(*self)])` | なし |
| `[SocketAddr]` | `Ready(self.to_vec())` | スライスが空（`self.is_empty()`）の場合 |
| `Vec<SocketAddr>` | `self.as_slice().to_addr_target()` へ委譲 | ベクタが空の場合 |
| `(IpAddr, u16)` | `Ready(vec![SocketAddr::new(self.0, self.1)])` | なし |
| `(Ipv4Addr, u16)` | `Ready(vec![SocketAddr::V4(SocketAddrV4::new(self.0, self.1))])` | なし |
| `(Ipv6Addr, u16)` | `Ready(vec![SocketAddr::V6(SocketAddrV6::new(self.0, self.1, 0, 0))])`（`flowinfo = 0`, `scope_id = 0`） | なし |
| `(&str, u16)` | 先頭 `[`・末尾 `]` 除去後、`IpAddr` として解釈できれば `Ready`、それ以外は `Lookup { host, port }` | ホスト文字列が空の場合 |
| `(String, u16)` | `(self.0.as_str(), self.1).to_addr_target()` へ委譲 | ホスト文字列が空の場合 |
| `str` | `SocketAddr` として直接解析できれば `Ready`、そうでなければ `rsplit_once(':')` で `host` と `port` に分解し `(host, port)` へ委譲 | `:` がない、角括弧なし IPv6（`!host.starts_with('[') && host.contains(':')`）、ポートが `u16` 解析不可、またはホスト部が空の場合 |
| `String` | `self.as_str().to_addr_target()` へ委譲 | `str` の失敗条件に従う |

---

## メソッド一覧 (`ToSocketAddrs`)

| メソッド | 種別 | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `to_addr_target` | 必須メソッド | `IoResult<AddrTarget>` | 入力形式を検証し、解決済みアドレス一覧または DNS 解決プランへ変換します | [例](../../../examples/System.Net/types/ToSocketAddrs.md#tosocketaddrs_to_addr_target) |
| `to_socket_addrs` | デフォルト実装 | `IoResult<Vec<SocketAddr>>` | 必要なら同期 DNS 解決を実行し、`SocketAddr` 一覧を返します | [例](../../../examples/System.Net/types/ToSocketAddrs.md#tosocketaddrs_to_socket_addrs) |

---

## メソッド詳細 (`ToSocketAddrs`)

### tosocketaddrs_to_addr_target
[コード例を見る](../../../examples/System.Net/types/ToSocketAddrs.md#tosocketaddrs_to_addr_target)

```rust
fn to_addr_target(&self) -> IoResult<AddrTarget>
```

（必須メソッド）アドレス表現を検証し、即座に利用可能な [`AddrTarget::Ready`](#addrtarget) または遅延 DNS 解決用の [`AddrTarget::Lookup`](#addrtarget) へ変換します。このメソッド自体は OS の DNS リゾルバを呼び出さないため、非ブロッキングかつ高速に完了します。

* **引数：** なし（`&self`）
* **戻り値：** 事前解決プラン `AddrTarget` を包む [`IoResult`](../../System.IO/types/IoError.md)
* **エラー条件：**
  * 空の `[SocketAddr]` / `Vec<SocketAddr>`、空のホスト名、`host:port` 構文不正、角括弧なしの IPv6 文字列、または不正なポート番号を指定した場合は `Err(IoError::new(IoErrorKind::InvalidInput, ...))` を返します。

### tosocketaddrs_to_socket_addrs
[コード例を見る](../../../examples/System.Net/types/ToSocketAddrs.md#tosocketaddrs_to_socket_addrs)

```rust
fn to_socket_addrs(&self) -> IoResult<Vec<SocketAddr>>
```

（デフォルト実装）`self.to_addr_target()?` の結果が `AddrTarget::Ready(addrs)` であればそのまま `Ok(addrs)` を返し、`AddrTarget::Lookup { host, port }` であれば [`Dns::lookup_host(&host, port)`](../Dns.md#lookup_host) を呼び出して同期で名前解決を実行し、解決済み [`SocketAddr`](./IpAddresses.md) の一覧を返します。

* **引数：** なし（`&self`）
* **戻り値：** 解決された `SocketAddr` 一覧を包む [`IoResult`](../../System.IO/types/IoError.md)
* **エラー条件：**
  * `to_addr_target` での入力検証エラー（`IoErrorKind::InvalidInput`）に加えて、`AddrTarget::Lookup` 時に OS の DNS 名前解決が失敗した場合のエラーを返します。
