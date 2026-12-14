[仕様トップ](../../index.md) > [System.Net.WebSockets](../index.md) > WebSocketMessage ｜ [この型のコード例一覧へ](../../../examples/System.Net.WebSockets/types/WebSocketMessage.md)

# WebSocketMessage

WebSocket 接続上で送受信・デコードされる完結した 1 メッセージ単位を表す列挙型です。[`ClientWebSocket::receive`](../ClientWebSocket.md#receive) 系メソッドや [`WebSocketCodec::try_decode_message`](../WebSocketCodec.md#try_decode_message) の戻り値として使用されます。

* **名前空間：** `dotrs::System::Net::WebSockets`（`dotrs::prelude::WebSocketMessage` でも再公開）
* **対応する .NET 11 型：** `System.Net.WebSockets.WebSocketReceiveResult` および `System.Net.WebSockets.WebSocketMessageType` に相当する統合メッセージ表現
* **必要な Cargo Feature：** `ws`
* **導出トレイト：** `Clone`, `Debug`, `PartialEq`, `Eq`

```rust
#[derive(Clone, Debug, PartialEq, Eq)]
pub enum WebSocketMessage {
    Text(String),
    Binary(Vec<u8>),
    Ping(Vec<u8>),
    Pong(Vec<u8>),
    Close(Option<(WebSocketCloseStatus, String)>),
}
```

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点**
> * **フラグメント自動結合済みのメッセージ単位表現：** .NET では `ReceiveAsync` がフレーム断片ごとに `WebSocketReceiveResult`（`EndOfMessage`, `Count`, `MessageType`）を返すため、呼び出し側で `EndOfMessage == true` までループしてバイト列や UTF-8 文字列を結合する必要があります。`dotrs` では [`WebSocketCodec`](../WebSocketCodec.md) 内部で Continuation フラグメントと途中のコントロールフレーム割り込みを自動処理し、結合・UTF-8 検証済みの 1 メッセージとして `WebSocketMessage` を返します。
> * **Close ペイロードの型安全な表現：** 0 バイトの Close フレームは `Close(None)`、ステータスコード（2 バイト）と UTF-8 理由文字列を含む場合は `Close(Some((WebSocketCloseStatus, String)))` として返されます（[`WebSocketCloseStatus`](./WebSocketCloseStatus.md) 参照）。

## バリアント一覧

| バリアント | ペイロード | 意味 / 挙動 |
| :--- | :--- | :--- |
| `Text` | `String` | UTF-8 検証済みのテキストメッセージ（分割フレーム結合後を含む） |
| `Binary` | `Vec<u8>` | 任意のバイナリメッセージ（分割フレーム結合後を含む） |
| `Ping` | `Vec<u8>` | `Ping` コントロールフレーム（ペイロードは 0〜125 バイト）。`ClientWebSocket` で `auto_pong = true` の場合は受信時に自動で `Pong` が返信され、通常は呼び出し元へ返りません |
| `Pong` | `Vec<u8>` | `Pong` コントロールフレーム（ペイロードは 0〜125 バイト） |
| `Close` | `Option<(WebSocketCloseStatus, String)>` | `Close` コントロールフレーム。空ペイロードの場合は `None`、ステータスコードと理由文字列がある場合は `Some((status, reason))` |
