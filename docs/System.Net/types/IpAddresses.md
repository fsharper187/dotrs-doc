[仕様トップ](../../index.md) > [System.Net](../index.md) > IpAddresses ｜ [この型のコード例一覧へ](../../../examples/System.Net/types/IpAddresses.md)

# IpAddresses (`IpAddr`, `Ipv4Addr`, `Ipv6Addr`, `SocketAddr`, `SocketAddrV4`, `SocketAddrV6`, `AddrParseError`)

`dotrs::System::Net` で再公開されている、Rust 標準（`core::net`）の IP アドレス・ソケットアドレス値型および解析エラー型群です。[`Dns`](../Dns.md)、[`IPNetwork`](../IPNetwork.md)、[`ToSocketAddrs`](./ToSocketAddrs.md)、および `System::Net::Sockets` / `Http` 全体で共通して使用されます。

* **名前空間：** `dotrs::System::Net`（実体は `core::net` の再公開）
* **対応する .NET 11 型：** `System.Net.IPAddress`（`IpAddr` / `Ipv4Addr` / `Ipv6Addr`）、`System.Net.IPEndPoint`（`SocketAddr` / `SocketAddrV4` / `SocketAddrV6`）
* **必要な Cargo Feature：** `net`

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点**
> * **ヒープ確保不要の値型（`Copy`）とファミリ型安全：** .NET の `IPAddress` と `IPEndPoint` はクラス（参照型）であり単一型で IPv4 / IPv6 の双方を表しますが、`dotrs` ではスタック上で完結する `Copy` 値型を採用し、`Ipv4Addr` / `Ipv6Addr` および `SocketAddrV4` / `SocketAddrV6` として型レベルで分離しています。両者を統一的に扱う場合は列挙型 `IpAddr` / `SocketAddr` を使用します。
> * **例外なしのパース（`FromStr` -> `Result<_, AddrParseError>`）：** `IPAddress.Parse` や `IPEndPoint.Parse` に相当する操作は Rust の `str::parse`（`FromStr`）で行い、失敗時は例外を送出せず `Err(AddrParseError)` を返します。
> * **不変な値型・可変セッタの併用：** `SocketAddr` 等のポートや IP アドレス変更には `set_ip` / `set_port` を使用するか、新しい値を生成します。
> * **BSD 由来省略 IPv4 表記の拒否（SSRF 対策）：** `.NET 11`（`IPAddress.TryParse`）は `"1.2.3"` のような省略 IPv4 表記を `"1.2.0.3"` として受理しますが、`dotrs`（`IpAddr` / `Ipv4Addr`）はセキュリティ上の曖昧さおよび SSRF 脆弱性を排除するため標準的な 4 オクテット 10 進表記（`a.b.c.d`）のみを受理し、省略表記をエラー（`Err(AddrParseError)`）として拒否します。
> * **ソケットアドレスの `:port` 明示および IPv6 `[addr]:port` 必須：** `.NET 11`（`IPEndPoint.TryParse`）は `"127.0.0.1"` や `"[::1]"` のようにポートを省略するとポート `0` を自動補完し、角括弧なしの `"::1:8080"` もポート `0` の IPv6 アドレスとして解釈しますが、`dotrs`（`SocketAddr` / `SocketAddrV4` / `SocketAddrV6`）は誤解釈防止のため常に `:port` の明示および IPv6 の角括弧付き `[addr]:port` 形式を必須とし、これらをエラー（`Err(AddrParseError)`）として拒否します。

---

## 再公開型一覧

| 型名 | 種別 | 対応する .NET 11 型 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `IpAddr` | `enum` | `System.Net.IPAddress` | IPv4（`V4(Ipv4Addr)`）または IPv6（`V6(Ipv6Addr)`）を保持する列挙型 | [例](../../../examples/System.Net/types/IpAddresses.md#ipaddr) |
| `Ipv4Addr` | `struct` | `System.Net.IPAddress`（IPv4） | 32 bit IPv4 アドレス（4 オクテット） | [例](../../../examples/System.Net/types/IpAddresses.md#ipv4addr) |
| `Ipv6Addr` | `struct` | `System.Net.IPAddress`（IPv6） | 128 bit IPv6 アドレス（8 セグメント / 16 オクテット） | [例](../../../examples/System.Net/types/IpAddresses.md#ipv6addr) |
| `SocketAddr` | `enum` | `System.Net.IPEndPoint` | IPv4（`V4(SocketAddrV4)`）または IPv6（`V6(SocketAddrV6)`）のエンドポイント列挙型 | [例](../../../examples/System.Net/types/IpAddresses.md#socketaddr) |
| `SocketAddrV4` | `struct` | `System.Net.IPEndPoint`（IPv4） | `Ipv4Addr` と `u16` ポート番号の組 | [例](../../../examples/System.Net/types/IpAddresses.md#socketaddrv4) |
| `SocketAddrV6` | `struct` | `System.Net.IPEndPoint`（IPv6） | `Ipv6Addr`・`u16` ポート番号・`flowinfo`・`scope_id` の組 | [例](../../../examples/System.Net/types/IpAddresses.md#socketaddrv6) |
| `AddrParseError` | `struct` | なし（`FormatException` 相当） | IP アドレスまたはソケットアドレス文字列の解析失敗を表すエラー型 | [例](../../../examples/System.Net/types/IpAddresses.md#addrparseerror) |

---

## 型別詳細

### ipaddr
[コード例を見る](../../../examples/System.Net/types/IpAddresses.md#ipaddr)

```rust
pub enum IpAddr {
    V4(Ipv4Addr),
    V6(Ipv6Addr),
}
```

* **導出・実装トレイト：** `Clone`, `Copy`, `Debug`, `PartialEq`, `Eq`, `PartialOrd`, `Ord`, `Hash`, `Display`, `FromStr<Err = AddrParseError>`, `From<Ipv4Addr>`, `From<Ipv6Addr>`, `From<[u8; 4]>`, `From<[u8; 16]>`
* **主なメソッド：**
  * `pub const fn is_unspecified(&self) -> bool` — `0.0.0.0` または `::` であるかを判定します。
  * `pub const fn is_loopback(&self) -> bool` — `127.0.0.0/8`（IPv4）または `::1`（IPv6）であるかを判定します。
  * `pub const fn is_multicast(&self) -> bool` — マルチキャストアドレスであるかを判定します。
  * `pub const fn is_ipv4(&self) -> bool` / `pub const fn is_ipv6(&self) -> bool` — ファミリを判定します。
  * `pub const fn to_canonical(&self) -> IpAddr` — IPv4 射影 IPv6 アドレス（`::ffff:a.b.c.d`）を `IpAddr::V4` へ正規化します。

### ipv4addr
[コード例を見る](../../../examples/System.Net/types/IpAddresses.md#ipv4addr)

```rust
pub struct Ipv4Addr { /* 内部フィールド非公開 */ }
```

* **導出・実装トレイト：** `Clone`, `Copy`, `Debug`, `PartialEq`, `Eq`, `PartialOrd`, `Ord`, `Hash`, `Display`, `FromStr<Err = AddrParseError>`, `From<[u8; 4]>`, `From<u32>`
* **主な定数：**
  * `Ipv4Addr::LOCALHOST` — `127.0.0.1`
  * `Ipv4Addr::UNSPECIFIED` — `0.0.0.0`
  * `Ipv4Addr::BROADCAST` — `255.255.255.255`
* **主なメソッド：**
  * `pub const fn new(a: u8, b: u8, c: u8, d: u8) -> Self` — 4 つのオクテットから生成します。
  * `pub const fn octets(&self) -> [u8; 4]` — 4 バイト配列表現を返します。
  * `pub const fn is_loopback(&self) -> bool` / `is_private(&self) -> bool` / `is_unspecified(&self) -> bool` / `is_multicast(&self) -> bool` — 各種アドレス属性を判定します。
  * `pub const fn to_ipv6_mapped(&self) -> Ipv6Addr` — IPv4 射影 IPv6 アドレス（`::ffff:a.b.c.d`）へ変換します。

### ipv6addr
[コード例を見る](../../../examples/System.Net/types/IpAddresses.md#ipv6addr)

```rust
pub struct Ipv6Addr { /* 内部フィールド非公開 */ }
```

* **導出・実装トレイト：** `Clone`, `Copy`, `Debug`, `PartialEq`, `Eq`, `PartialOrd`, `Ord`, `Hash`, `Display`, `FromStr<Err = AddrParseError>`, `From<[u8; 16]>`, `From<[u16; 8]>`, `From<u128>`
* **主な定数：**
  * `Ipv6Addr::LOCALHOST` — `::1`
  * `Ipv6Addr::UNSPECIFIED` — `::`
* **主なメソッド：**
  * `pub const fn new(a: u16, b: u16, c: u16, d: u16, e: u16, f: u16, g: u16, h: u16) -> Self` — 8 つの 16 bit セグメントから生成します。
  * `pub const fn octets(&self) -> [u8; 16]` / `pub const fn segments(&self) -> [u16; 8]` — バイト列またはセグメント列を返します。
  * `pub const fn is_loopback(&self) -> bool` / `is_unspecified(&self) -> bool` / `is_multicast(&self) -> bool` — 各種アドレス属性を判定します。
  * `pub const fn to_ipv4_mapped(&self) -> Option<Ipv4Addr>` — IPv4 射影 IPv6 アドレスであれば対応する `Ipv4Addr` を返します。

### socketaddr
[コード例を見る](../../../examples/System.Net/types/IpAddresses.md#socketaddr)

```rust
pub enum SocketAddr {
    V4(SocketAddrV4),
    V6(SocketAddrV6),
}
```

* **導出・実装トレイト：** `Clone`, `Copy`, `Debug`, `PartialEq`, `Eq`, `PartialOrd`, `Ord`, `Hash`, `Display`, `FromStr<Err = AddrParseError>`, `From<SocketAddrV4>`, `From<SocketAddrV6>`, [`ToSocketAddrs`](./ToSocketAddrs.md)
* **主なメソッド：**
  * `pub const fn new(ip: IpAddr, port: u16) -> Self` — `IpAddr` とポート番号から生成します。
  * `pub const fn ip(&self) -> IpAddr` / `pub fn set_ip(&mut self, new_ip: IpAddr)` — IP アドレスの取得・変更を行います。
  * `pub const fn port(&self) -> u16` / `pub fn set_port(&mut self, new_port: u16)` — ポート番号の取得・変更を行います。
  * `pub const fn is_ipv4(&self) -> bool` / `pub const fn is_ipv6(&self) -> bool` — ファミリを判定します。

### socketaddrv4
[コード例を見る](../../../examples/System.Net/types/IpAddresses.md#socketaddrv4)

```rust
pub struct SocketAddrV4 { /* 内部フィールド非公開 */ }
```

* **導出・実装トレイト：** `Clone`, `Copy`, `Debug`, `PartialEq`, `Eq`, `PartialOrd`, `Ord`, `Hash`, `Display`, `FromStr<Err = AddrParseError>`, [`ToSocketAddrs`](./ToSocketAddrs.md)
* **主なメソッド：**
  * `pub const fn new(ip: Ipv4Addr, port: u16) -> Self` — `Ipv4Addr` とポート番号から生成します。
  * `pub const fn ip(&self) -> &Ipv4Addr` / `pub fn set_ip(&mut self, new_ip: Ipv4Addr)` — IPv4 アドレスの参照・変更を行います。
  * `pub const fn port(&self) -> u16` / `pub fn set_port(&mut self, new_port: u16)` — ポート番号の取得・変更を行います。

### socketaddrv6
[コード例を見る](../../../examples/System.Net/types/IpAddresses.md#socketaddrv6)

```rust
pub struct SocketAddrV6 { /* 内部フィールド非公開 */ }
```

* **導出・実装トレイト：** `Clone`, `Copy`, `Debug`, `PartialEq`, `Eq`, `PartialOrd`, `Ord`, `Hash`, `Display`, `FromStr<Err = AddrParseError>`, [`ToSocketAddrs`](./ToSocketAddrs.md)
* **主なメソッド：**
  * `pub const fn new(ip: Ipv6Addr, port: u16, flowinfo: u32, scope_id: u32) -> Self` — `Ipv6Addr`・ポート番号・フロー情報・スコープ ID から生成します。
  * `pub const fn ip(&self) -> &Ipv6Addr` / `pub fn set_ip(&mut self, new_ip: Ipv6Addr)` — IPv6 アドレスの参照・変更を行います。
  * `pub const fn port(&self) -> u16` / `pub fn set_port(&mut self, new_port: u16)` — ポート番号の取得・変更を行います。
  * `pub const fn flowinfo(&self) -> u32` / `pub fn set_flowinfo(&mut self, new_flowinfo: u32)` — IPv6 フロー情報の取得・変更を行います。
  * `pub const fn scope_id(&self) -> u32` / `pub fn set_scope_id(&mut self, new_scope_id: u32)` — IPv6 スコープ ID（リンクローカルアドレス等のインタフェース識別子）の取得・変更を行います。

### addrparseerror
[コード例を見る](../../../examples/System.Net/types/IpAddresses.md#addrparseerror)

```rust
pub struct AddrParseError( /* 内部フィールド非公開 */ );
```

* **導出・実装トレイト：** `Clone`, `Debug`, `PartialEq`, `Eq`, `Display`, `core::error::Error`
* **用途：** `"192.168.1.1".parse::<IpAddr>()` や `"[::1]:8080".parse::<SocketAddr>()` 等が不正な文字列により失敗した際の `Err` 型として返されます。
