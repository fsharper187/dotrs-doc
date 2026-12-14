[仕様トップ](../../index.md) > [System.Net.WebSockets](../index.md) > WebSocketState ｜ [この型のコード例一覧へ](../../../examples/System.Net.WebSockets/types/WebSocketState.md)

# WebSocketState

[`ClientWebSocket`](../ClientWebSocket.md) の現在の接続ライフサイクル状態を表す列挙型です。[`ClientWebSocket::state`](../ClientWebSocket.md#state) から取得します。

* **名前空間：** `dotrs::System::Net::WebSockets`（`dotrs::prelude::WebSocketState` でも再公開）
* **対応する .NET 11 型：** `System.Net.WebSockets.WebSocketState`
* **必要な Cargo Feature：** `ws`
* **導出トレイト：** `Clone`, `Copy`, `Debug`, `PartialEq`, `Eq`

```rust
#[derive(Clone, Copy, Debug, PartialEq, Eq)]
pub enum WebSocketState {
    Connecting,
    Open,
    CloseSent,
    CloseReceived,
    Closed,
    Aborted,
}
```

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点**
> * **`None` バリアントの廃止：** .NET の `WebSocketState` には未接続初期状態の `None = 0` がありますが、`dotrs` の [`ClientWebSocket`](../ClientWebSocket.md) は `connect` / `connect_async` 系メソッドでハンドシェイク完了後にのみインスタンスを返すため、`None` バリアントを持たず生成直後から `WebSocketState::Open` となります。
> * **固定整数値の非付与：** .NET の列挙値（`1`〜`6`）に相当する `#[repr]` 整数値定義は持たず、Rust の標準的な列挙型として定義されています。

## バリアント一覧

| バリアント | ペイロード | 意味 / 挙動 |
| :--- | :--- | :--- |
| `Connecting` | なし | WebSocket ハンドシェイク接続中を表す状態（防御的な状態判定用） |
| `Open` | なし | ハンドシェイクが完了し、双方向でフレームの送受信が可能な通常状態 |
| `CloseSent` | なし | 自側から Close フレームを送信済みで、相手側からの Close 応答を待っている状態（送信不可・受信は継続可能） |
| `CloseReceived` | なし | 相手側から Close フレームを受信済みで、自側からの Close 応答を送出可能な状態（受信不可・送信は継続可能） |
| `Closed` | なし | 双方向の Close ハンドシェイク（または Clean EOF）が完了し、通信が終了した状態 |
| `Aborted` | なし | 通信エラー、プロトコル違反、またはキャンセル要求により接続が異常終了した状態 |
