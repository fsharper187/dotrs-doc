[仕様トップ](../../index.md) > [System.Net.Sockets](../index.md) > Shutdown ｜ [この型のコード例一覧へ](../../../examples/System.Net.Sockets/types/Shutdown.md)

# Shutdown

[`TcpStream::shutdown`](../TcpStream.md#shutdown) で指定する TCP コネクションのシャットダウン方向を表す列挙型です。

* **名前空間：** `dotrs::System::Net::Sockets`（`dotrs::prelude` には含まれないため `dotrs::System::Net::Sockets::Shutdown` を明示インポートして使用します）
* **対応する .NET 11 型：** `System.Net.Sockets.SocketShutdown`
* **必要な Cargo Feature：** `net`
* **導出トレイト：** `Clone`, `Copy`, `Debug`, `PartialEq`, `Eq`

```rust
#[derive(Clone, Copy, Debug, PartialEq, Eq)]
pub enum Shutdown {
    Read,
    Write,
    Both,
}
```

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点**
> * **Rust 慣用のバリアント命名：** .NET の `SocketShutdown.Receive` / `Send` / `Both` に対応するバリアント名が、Rust 標準ライブラリと同じ `Shutdown::Read` / `Write` / `Both` に統一されています。
> * **半閉鎖（Half-Close）パターンでの活用：** リクエスト全量を書き込んだ後に `stream.shutdown(Shutdown::Write)` を呼ぶことで、相手側へ FIN（EOF）を通知しつつ、自身は引き続き相手からのレスポンスを `read` / `read_to_end` で受信し続けられます。

## バリアント一覧

| バリアント | ペイロード | 意味 / 挙動 |
| :--- | :--- | :--- |
| `Read` | なし | このソケットの受信側（`.NET` の `Receive` 相当）をシャットダウンします |
| `Write` | なし | このソケットの送信側（`.NET` の `Send` 相当）をシャットダウンし、相手側へ EOF（FIN）を送出します |
| `Both` | なし | 受信側と送信側の両方をシャットダウンします |
