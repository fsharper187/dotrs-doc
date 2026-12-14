[仕様トップ](../index.md) > [System.Net](./index.md) > IPNetwork ｜ [このクラスのコード例一覧へ](../../examples/System.Net/IPNetwork.md)

# IPNetwork

IPv4 および IPv6 の CIDR サブネット（ネットワークアドレスとプレフィックス長）を表す不変の値型列挙型です。CIDR 文字列や IP アドレスからの正規化構築、ネットワーク範囲（マスク・ブロードキャスト・最終アドレス）の算出、および IP アドレスやサブネット同士の包含判定を提供します。

* **名前空間：** `dotrs::System::Net`（`dotrs::prelude::IPNetwork` でも再公開）
* **対応する .NET 11 型：** `System.Net.IPNetwork`
* **必要な Cargo Feature：** `net`

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点**
> * **自動ホストビット正規化：** .NET の `IPNetwork` コンストラクタはホストビットが `0` でないアドレスを渡すと `ArgumentException` を送出しますが、`dotrs` の `create` / `create_v4` / `create_v6` / `parse` は指定されたプレフィックス長でホストビットを自動的にマスクして正規化します（例：`"192.168.1.45/24"` は `192.168.1.0/24` になります）。
> * **例外廃止と `Result` 返却：** 解析や構築の失敗時は [`IpNetworkError`](./types/IpNetworkError.md) を `Err` で返します。Rust 標準の `FromStr` トレイトも実装しており、`"10.0.0.0/8".parse::<IPNetwork>()` の形式で変換できます。
> * **`const fn` 参照 API と拡張機能：** `network_address`・`base_address`・`prefix_length`・`is_ipv4`・`is_ipv6`・`netmask_v4`・`broadcast_v4`・`last_address`・`contains`・`contains_network` のすべてが `const fn` として利用できます。

---

## 型定義

```rust
#[derive(Clone, Copy, Debug, PartialEq, Eq, Hash)]
pub enum IPNetwork {
    V4 { network: Ipv4Addr, prefix_len: u8 },
    V6 { network: Ipv6Addr, prefix_len: u8 },
}
```

* **導出トレイト：** `Clone`, `Copy`, `Debug`, `PartialEq`, `Eq`, `Hash`
* **トレイト実装：**
  * `impl core::fmt::Display for IPNetwork` — `"{network}/{prefix_len}"` 形式（例：`"192.168.1.0/24"`, `"2001:db8::/32"`）で書式化します。
  * `impl core::str::FromStr for IPNetwork`（`type Err = IpNetworkError`）— `IPNetwork::parse` に委譲します。

### バリアント一覧

| バリアント | フィールド | 説明 |
| :--- | :--- | :--- |
| `V4` | `network: Ipv4Addr`, `prefix_len: u8` | IPv4 サブネット（正規化済み先頭アドレスおよび `0..=32` のプレフィックス長） |
| `V6` | `network: Ipv6Addr`, `prefix_len: u8` | IPv6 サブネット（正規化済み先頭アドレスおよび `0..=128` のプレフィックス長） |

> [!WARNING]
> 列挙型バリアントをリテラルで直接構築すると、ホストビットの正規化および `prefix_len` の範囲チェックが行われません。通常の構築には必ず [`create`](#create)・[`create_v4`](#create_v4)・[`create_v6`](#create_v6)・[`parse`](#parse) を使用してください。

---

## メソッド一覧

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `create` | `IPNetwork(IPAddress, int)` | `Result<Self, IpNetworkError>` | `IpAddr` とプレフィックス長から正規化済み `IPNetwork` を生成します | [例](../../examples/System.Net/IPNetwork.md#create) |
| `create_v4` | 独自拡張 | `Result<Self, IpNetworkError>` | `Ipv4Addr` とプレフィックス長（`0..=32`）から生成します | [例](../../examples/System.Net/IPNetwork.md#create_v4) |
| `create_v6` | 独自拡張 | `Result<Self, IpNetworkError>` | `Ipv6Addr` とプレフィックス長（`0..=128`）から生成します | [例](../../examples/System.Net/IPNetwork.md#create_v6) |
| `parse` | `IPNetwork.Parse` / `TryParse` | `Result<Self, IpNetworkError>` | CIDR 形式文字列を解析・正規化して `IPNetwork` を生成します | [例](../../examples/System.Net/IPNetwork.md#parse) |
| `network_address` | `IPNetwork.BaseAddress` | `IpAddr` | 正規化済みのネットワークアドレス（先頭アドレス）を返します | [例](../../examples/System.Net/IPNetwork.md#network_address) |
| `base_address` | `IPNetwork.BaseAddress` | `IpAddr` | `network_address` の .NET 親和別名です | [例](../../examples/System.Net/IPNetwork.md#base_address) |
| `prefix_length` | `IPNetwork.PrefixLength` | `u8` | プレフィックス長（IPv4 は `0..=32`、IPv6 は `0..=128`）を返します | [例](../../examples/System.Net/IPNetwork.md#prefix_length) |
| `is_ipv4` | 独自拡張 | `bool` | IPv4 サブネットであるかを返します | [例](../../examples/System.Net/IPNetwork.md#is_ipv4) |
| `is_ipv6` | 独自拡張 | `bool` | IPv6 サブネットであるかを返します | [例](../../examples/System.Net/IPNetwork.md#is_ipv6) |
| `netmask_v4` | 独自拡張 | `Option<Ipv4Addr>` | IPv4 サブネットマスクを返します（IPv6 の場合は `None`） | [例](../../examples/System.Net/IPNetwork.md#netmask_v4) |
| `broadcast_v4` | 独自拡張 | `Option<Ipv4Addr>` | IPv4 ブロードキャストアドレスを返します（IPv6 の場合は `None`） | [例](../../examples/System.Net/IPNetwork.md#broadcast_v4) |
| `last_address` | 独自拡張 | `IpAddr` | サブネット範囲内の最終アドレスを返します | [例](../../examples/System.Net/IPNetwork.md#last_address) |
| `contains` | `IPNetwork.Contains` | `bool` | 指定された IP アドレスがサブネットに含まれるかを判定します | [例](../../examples/System.Net/IPNetwork.md#contains) |
| `contains_network` | 独自拡張 | `bool` | 別の `IPNetwork` がこのネットワークに完全に包含されるかを判定します | [例](../../examples/System.Net/IPNetwork.md#contains_network) |

---

## メソッド詳細

### create
[コード例を見る](../../examples/System.Net/IPNetwork.md#create)

```rust
pub fn create(addr: IpAddr, prefix_len: u8) -> Result<Self, IpNetworkError>
```

任意の [`IpAddr`](./types/IpAddresses.md) とプレフィックス長から、ホストビットをゼロに正規化した `IPNetwork` を生成します。

* **引数：**
  * `addr: IpAddr` — 基準となる IPv4 または IPv6 アドレス
  * `prefix_len: u8` — プレフィックス長（IPv4 は `0..=32`、IPv6 は `0..=128`）
* **戻り値：** 正規化済み `IPNetwork` または [`IpNetworkError`](./types/IpNetworkError.md)
* **エラー条件：**
  * `prefix_len` がアドレスファミリの最大長（IPv4 は `32`、IPv6 は `128`）を超える場合は `Err(IpNetworkError::InvalidPrefixLength)` を返します。

### create_v4
[コード例を見る](../../examples/System.Net/IPNetwork.md#create_v4)

```rust
pub fn create_v4(addr: Ipv4Addr, prefix_len: u8) -> Result<Self, IpNetworkError>
```

[`Ipv4Addr`](./types/IpAddresses.md) とプレフィックス長（`0..=32`）から、ホストビットをマスクした IPv4 の `IPNetwork` を生成します。

* **引数：**
  * `addr: Ipv4Addr` — 基準となる IPv4 アドレス
  * `prefix_len: u8` — プレフィックス長（`0..=32`）
* **戻り値：** 正規化済み `IPNetwork::V4` または `IpNetworkError`
* **エラー条件：**
  * `prefix_len > 32` の場合は `Err(IpNetworkError::InvalidPrefixLength)` を返します。

### create_v6
[コード例を見る](../../examples/System.Net/IPNetwork.md#create_v6)

```rust
pub fn create_v6(addr: Ipv6Addr, prefix_len: u8) -> Result<Self, IpNetworkError>
```

[`Ipv6Addr`](./types/IpAddresses.md) とプレフィックス長（`0..=128`）から、ホストビットをマスクした IPv6 の `IPNetwork` を生成します。

* **引数：**
  * `addr: Ipv6Addr` — 基準となる IPv6 アドレス
  * `prefix_len: u8` — プレフィックス長（`0..=128`）
* **戻り値：** 正規化済み `IPNetwork::V6` または `IpNetworkError`
* **エラー条件：**
  * `prefix_len > 128` の場合は `Err(IpNetworkError::InvalidPrefixLength)` を返します。

### parse
[コード例を見る](../../examples/System.Net/IPNetwork.md#parse)

```rust
pub fn parse(cidr: &str) -> Result<Self, IpNetworkError>
```

CIDR 形式の文字列（例：`"192.168.1.45/24"`, `"2001:db8::/32"`）を解析し、ホストビットをマスクして正規化した `IPNetwork` を生成します。

* **引数：**
  * `cidr: &str` — `<IPアドレス>/<プレフィックス長>` 形式の CIDR 文字列
* **戻り値：** 正規化済み `IPNetwork` または [`IpNetworkError`](./types/IpNetworkError.md)
* **境界挙動・エラー条件：**
  * 空文字列の場合は `Err(IpNetworkError::Empty)` を返します。
  * `'/'` が含まれない場合は `Err(IpNetworkError::MissingPrefixLength)` を返します。
  * `'/'` より前の部分が有効な IPv4 / IPv6 アドレスとして解析できない場合（前後の空白を含む場合等）は `Err(IpNetworkError::InvalidAddress)` を返します。
  * `'/'` より後の部分が空文字列、ASCII 数字以外の文字（符号・空白・追加の `'/'` 等）を含む、`u8` として解析できない、またはアドレスファミリの上限（32 / 128）を超える場合は `Err(IpNetworkError::InvalidPrefixLength)` を返します。

### network_address
[コード例を見る](../../examples/System.Net/IPNetwork.md#network_address)

```rust
pub const fn network_address(&self) -> IpAddr
```

このサブネットの正規化済みネットワークアドレス（先頭アドレス）を [`IpAddr`](./types/IpAddresses.md) として返します。

* **引数：** なし
* **戻り値：** サブネットの先頭アドレス

### base_address
[コード例を見る](../../examples/System.Net/IPNetwork.md#base_address)

```rust
pub const fn base_address(&self) -> IpAddr
```

`network_address(&self)` と同一の値を返す、.NET の `IPNetwork.BaseAddress` に合わせた別名メソッドです。

* **引数：** なし
* **戻り値：** サブネットの基底アドレス（先頭アドレス）

### prefix_length
[コード例を見る](../../examples/System.Net/IPNetwork.md#prefix_length)

```rust
pub const fn prefix_length(&self) -> u8
```

サブネットのプレフィックス長（IPv4 は `0..=32`、IPv6 は `0..=128`）を返します。

* **引数：** なし
* **戻り値：** プレフィックス長（`u8`）

### is_ipv4
[コード例を見る](../../examples/System.Net/IPNetwork.md#is_ipv4)

```rust
pub const fn is_ipv4(&self) -> bool
```

このネットワークが IPv4 サブネット（`IPNetwork::V4`）である場合に `true` を返します。

* **引数：** なし
* **戻り値：** IPv4 の場合は `true`、IPv6 の場合は `false`

### is_ipv6
[コード例を見る](../../examples/System.Net/IPNetwork.md#is_ipv6)

```rust
pub const fn is_ipv6(&self) -> bool
```

このネットワークが IPv6 サブネット（`IPNetwork::V6`）である場合に `true` を返します。

* **引数：** なし
* **戻り値：** IPv6 の場合は `true`、IPv4 の場合は `false`

### netmask_v4
[コード例を見る](../../examples/System.Net/IPNetwork.md#netmask_v4)

```rust
pub const fn netmask_v4(&self) -> Option<Ipv4Addr>
```

IPv4 サブネットのサブネットマスク（例：`/24` なら `255.255.255.0`、`/0` なら `0.0.0.0`、`/32` なら `255.255.255.255`）を返します。

* **引数：** なし
* **戻り値：** IPv4 の場合は `Some(Ipv4Addr)`、IPv6 の場合は `None`

### broadcast_v4
[コード例を見る](../../examples/System.Net/IPNetwork.md#broadcast_v4)

```rust
pub const fn broadcast_v4(&self) -> Option<Ipv4Addr>
```

IPv4 サブネットのブロードキャストアドレス（サブネットの最終アドレス）を返します。

* **引数：** なし
* **戻り値：** IPv4 の場合は `Some(Ipv4Addr)`（`/32` の場合は単一ホストアドレス自身、`/0` の場合は `255.255.255.255`）、IPv6 の場合は `None`

### last_address
[コード例を見る](../../examples/System.Net/IPNetwork.md#last_address)

```rust
pub const fn last_address(&self) -> IpAddr
```

IPv4 / IPv6 の双方に対応し、サブネット範囲内の最終アドレス（ホストビットがすべて `1` のアドレス）を [`IpAddr`](./types/IpAddresses.md) として返します。

* **引数：** なし
* **戻り値：** サブネットの最終アドレス（IPv4 `/0` は `255.255.255.255`、IPv6 `/0` は `ffff:ffff:ffff:ffff:ffff:ffff:ffff:ffff`）

### contains
[コード例を見る](../../examples/System.Net/IPNetwork.md#contains)

```rust
pub const fn contains(&self, ip: IpAddr) -> bool
```

指定された [`IpAddr`](./types/IpAddresses.md) がこのサブネット範囲内に含まれるかを判定します。

* **引数：**
  * `ip: IpAddr` — 判定対象の IP アドレス
* **戻り値：** 含まれる場合は `true`、範囲外またはアドレスファミリが異なる場合（例：IPv4 サブネットに対する `IpAddr::V6`、あるいは IPv4 射影 IPv6 アドレス）は常に `false`

### contains_network
[コード例を見る](../../examples/System.Net/IPNetwork.md#contains_network)

```rust
pub const fn contains_network(&self, other: &Self) -> bool
```

別のサブネット `other` の全アドレス範囲が、このネットワークの範囲に完全に包含されるかを判定します（同一ネットワーク同士の比較では `true` となります）。

* **引数：**
  * `other: &Self` — 内包される側として判定する別の `IPNetwork`
* **戻り値：** 同一アドレスファミリであり、`self.prefix_length() <= other.prefix_length()` かつ `self.contains(other.network_address())` を満たす場合は `true`。それ以外（異ファミリ間を含む）は `false`
