[仕様トップ](../index.md) > [System.Net](./index.md) > Dns ｜ [このクラスのコード例一覧へ](../../examples/System.Net/Dns.md)

# Dns

ホスト名または IP アドレス文字列から、接続候補となるソケットアドレス一覧（[`SocketAddr`](./types/IpAddresses.md)）や IP アドレス一覧（[`IpAddr`](./types/IpAddresses.md)）を取得する静的ユーティリティ型です。同期メソッドと `async` メソッドの双方を提供します。

* **名前空間：** `dotrs::System::Net`
* **対応する .NET 11 型：** `System.Net.Dns`
* **必要な Cargo Feature：** `net`

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点**
> * **例外廃止と `IoResult` 返却：** `ArgumentException` や `SocketException` を送出せず、すべて [`IoResult`](../System.IO/types/IoError.md)（`Result<T, IoError>`）として返却します。空文字列や不正入力は `IoErrorKind::InvalidInput`、名前解決失敗等の OS エラーは `IoError::from_os_error` を通じて `IoErrorKind::HostNotFound` 等へ変換されます。
> * **IP リテラルおよび `[...]` ブラケット記法の高速解決：** `"[::1]"` のような角括弧付き IPv6 リテラルや `"127.0.0.1"` のような IP リテラルを渡した場合は、OS の DNS リゾルバを呼び出さず即座に `IpAddr` パース結果を返します。
> * **ポート番号付き `SocketAddr` 解決の提供：** .NET の `GetHostAddresses` 相当の `get_host_addresses` / `get_host_addresses_async` に加え、ソケット接続へそのまま渡せるポート番号付きの `lookup_host` / `lookup_host_async` を提供します。
> * **非同期実行モデル：** `lookup_host_async` および `get_host_addresses_async` は、`dotrs` 内部の [`Task::run`](../System.Threading/Task.md) によりブロッキング DNS 呼び出しをワーカースレッドへ逃がして実行します。キャンセル トークン引数や旧来の APM（`Begin*`/`End*`）・`IPHostEntry` ラッパは持ちません。

---

## 型定義

```rust
pub struct Dns;
```

インスタンス状態を持たないユニット構造体です。すべての機能は関連関数（`Dns::...`）として提供されます。

---

## メソッド一覧

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `lookup_host` | 独自拡張 | `IoResult<Vec<SocketAddr>>` | ホスト名とポート番号から同期で `SocketAddr` 一覧を取得します | [例](../../examples/System.Net/Dns.md#lookup_host) |
| `lookup_host_async` | 独自拡張 | `IoResult<Vec<SocketAddr>>`（`async`） | ホスト名とポート番号から非同期で `SocketAddr` 一覧を取得します | [例](../../examples/System.Net/Dns.md#lookup_host_async) |
| `get_host_addresses` | `Dns.GetHostAddresses` | `IoResult<Vec<IpAddr>>` | ホスト名に対応する一意な `IpAddr` 一覧を同期で取得します | [例](../../examples/System.Net/Dns.md#get_host_addresses) |
| `get_host_addresses_async` | `Dns.GetHostAddressesAsync` | `IoResult<Vec<IpAddr>>`（`async`） | ホスト名に対応する一意な `IpAddr` 一覧を非同期で取得します | [例](../../examples/System.Net/Dns.md#get_host_addresses_async) |

---

## メソッド詳細

### lookup_host
[コード例を見る](../../examples/System.Net/Dns.md#lookup_host)

```rust
pub fn lookup_host(host: &str, port: u16) -> IoResult<Vec<SocketAddr>>
```

指定されたホスト名（または IP アドレス文字列）とポート番号から、接続候補となる [`SocketAddr`](./types/IpAddresses.md) の一覧を同期で取得します。

* **引数：**
  * `host: &str` — 解決対象のホスト名または IP リテラル（IPv6 の `"[::1]"` 形式も許容）
  * `port: u16` — 返却する各 `SocketAddr` に設定するポート番号
* **戻り値：** 解決された `SocketAddr` のベクタ（重複アドレスは除去されます）を包む [`IoResult`](../System.IO/types/IoError.md)
* **境界挙動・エラー条件：**
  * `host` が空文字列の場合は `Err(IoError::new(IoErrorKind::InvalidInput, "ホスト名が空です"))` を返します。
  * `host` の先頭 `[` と末尾 `]`（両方存在する場合のみ）を取り除いた文字列が `IpAddr` として解釈できる場合、OS の名前解決は実行せず `Ok(vec![SocketAddr::new(ip, port)])` を返します。
  * 文字列内に NUL バイト（`\0`）が含まれる場合は `IoErrorKind::InvalidInput` となります。
  * OS の名前解決が失敗した場合は、`IoError::from_os_error` により OS エラーを変換して返します。

### lookup_host_async
[コード例を見る](../../examples/System.Net/Dns.md#lookup_host_async)

```rust
pub async fn lookup_host_async(host: &str, port: u16) -> IoResult<Vec<SocketAddr>>
```

`lookup_host` と同じ解決処理を非同期タスク（バックグラウンドスレッドへのオフロード）として実行し、[`SocketAddr`](./types/IpAddresses.md) 一覧を取得します。

* **引数：**
  * `host: &str` — 解決対象のホスト名または IP リテラル
  * `port: u16` — 返却する各 `SocketAddr` に設定するポート番号
* **戻り値：** 解決された `SocketAddr` 一覧を包む [`IoResult`](../System.IO/types/IoError.md)
* **境界挙動・エラー条件：**
  * 内部で `host` を所有権付き `String` へ複製してからバックグラウンド実行するため、`Future` が参照ライフタイムに縛られません。エラー条件は `lookup_host` と同一です。

### get_host_addresses
[コード例を見る](../../examples/System.Net/Dns.md#get_host_addresses)

```rust
pub fn get_host_addresses(host: &str) -> IoResult<Vec<IpAddr>>
```

指定されたホスト名に対応する [`IpAddr`](./types/IpAddresses.md) の一覧を同期で取得します。

* **引数：**
  * `host: &str` — 解決対象のホスト名または IP リテラル
* **戻り値：** 重複を除去した `IpAddr` のベクタ（出現順を維持）を包む [`IoResult`](../System.IO/types/IoError.md)
* **境界挙動・エラー条件：**
  * 内部で `Dns::lookup_host(host, 0)?` を呼び出し、各 `SocketAddr` から `ip()` を抽出して重複を除きます。エラー条件は `lookup_host` と同一です。

### get_host_addresses_async
[コード例を見る](../../examples/System.Net/Dns.md#get_host_addresses_async)

```rust
pub async fn get_host_addresses_async(host: &str) -> IoResult<Vec<IpAddr>>
```

`get_host_addresses` と同じ IP アドレス解決処理を非同期で実行します。

* **引数：**
  * `host: &str` — 解決対象のホスト名または IP リテラル
* **戻り値：** 重複を除去した `IpAddr` のベクタを包む [`IoResult`](../System.IO/types/IoError.md)
* **境界挙動・エラー条件：**
  * エラー条件は `lookup_host` と同一です。
