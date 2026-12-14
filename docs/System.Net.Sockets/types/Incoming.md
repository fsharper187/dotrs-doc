[仕様トップ](../../index.md) > [System.Net.Sockets](../index.md) > Incoming ｜ [この型のコード例一覧へ](../../../examples/System.Net.Sockets/types/Incoming.md)

# Incoming (`Incoming<'a>`)

[`TcpListener::incoming`](../TcpListener.md#incoming) が返す着信 TCP 接続ストリームのイテレータ構造体です。1 回の反復ごとに内部リスナーの [`TcpListener::accept`](../TcpListener.md#accept) を呼び出し、クライアントとの接続が確立した [`TcpStream`](../TcpStream.md) を `IoResult<TcpStream>` として順に生成します。

* **名前空間：** `dotrs::System::Net::Sockets`（`dotrs::prelude` には含まれないため、`TcpListener::incoming` 経由で生成するか `dotrs::System::Net::Sockets::Incoming` を明示インポートして使用します）
* **対応する .NET 11 型：** なし（`TcpListener.AcceptTcpClient` の反復ループ相当）
* **必要な Cargo Feature：** `net`

```rust
pub struct Incoming<'a> { /* 内部フィールド非公開 */ }
```

`Incoming<'a>` の生成は [`TcpListener::incoming`](../TcpListener.md#incoming) を使用します。

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点**
> * **無限イテレータとしての同期 `accept` ループ：** `Incoming<'a>` の `Iterator::next` は毎回 `Some(self.listener.accept().map(|(stream, _)| stream))` を返すため、リスナーが閉じられるかループ内で `break` するまで `None` を返さず継続します。
> * **ピアアドレスの破棄とエラー返却：** `accept()` が返す `(TcpStream, SocketAddr)` のうちクライアント側 [`SocketAddr`](../../System.Net/types/IpAddresses.md) は破棄され、`TcpStream` のみが `Some(Ok(stream))` として返ります。接続先のアドレスも同時に取得したい場合や非同期・キャンセル対応が必要な場合は [`TcpListener::accept`](../TcpListener.md#accept) / [`accept_async`](../TcpListener.md#accept_async) / [`accept_with_token_async`](../TcpListener.md#accept_with_token_async) を使用してください。

## トレイト実装

* **`impl Iterator for Incoming<'_>`**（`type Item = IoResult<TcpStream>;`）

## メソッド一覧

| メソッド | 実装トレイト | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `next` | `Iterator` | `Option<IoResult<TcpStream>>` | 次のクライアント接続を待機して受け入れます | [例](../../../examples/System.Net.Sockets/types/Incoming.md#next) |

## メソッド詳細

### next
[コード例を見る](../../../examples/System.Net.Sockets/types/Incoming.md#next)

```rust
fn next(&mut self) -> Option<IoResult<TcpStream>>
```

内部で保持している [`TcpListener`](../TcpListener.md) に対して [`accept`](../TcpListener.md#accept) を呼び出し、受け入れた [`TcpStream`](../TcpStream.md) を `Some(Ok(stream))` として返します。`accept` がエラーを返した場合は `Some(Err(err))` を返します（このイテレータは常に `Some(...)` を返します）。

* **引数：** なし
* **戻り値：** `Option<`[`IoResult<TcpStream>`](../../System.IO/types/IoError.md)`>`（常に `Some(...)`）
* **エラー条件：** リスナーソケットが非ブロッキング設定時の [`IoErrorKind::WouldBlock`](../../System.IO/types/IoError.md) やソケットクローズ等の下位 OS エラー発生時に `Some(Err(err))` を返します
