[仕様トップ](../../index.md) > [System.Net.WebSockets](../index.md) > WebSocketCloseStatus ｜ [この型のコード例一覧へ](../../../examples/System.Net.WebSockets/types/WebSocketCloseStatus.md)

# WebSocketCloseStatus

RFC 6455 §7.4 に準拠した WebSocket Close フレームのステータスコードを表す列挙型です。[`ClientWebSocket::close`](../ClientWebSocket.md#close)・[`ClientWebSocket::close_status`](../ClientWebSocket.md#close_status)・[`WebSocketMessage::Close`](./WebSocketMessage.md)・[`WebSocketCodec::encode_close`](../WebSocketCodec.md#encode_close) 等で使用します。

* **名前空間：** `dotrs::System::Net::WebSockets`（`dotrs::prelude::WebSocketCloseStatus` でも再公開）
* **対応する .NET 11 型：** `System.Net.WebSockets.WebSocketCloseStatus`
* **必要な Cargo Feature：** `ws`
* **導出トレイト：** `Clone`, `Copy`, `Debug`, `PartialEq`, `Eq`, `Hash`

```rust
#[derive(Clone, Copy, Debug, PartialEq, Eq, Hash)]
pub enum WebSocketCloseStatus {
    NormalClosure,
    GoingAway,
    ProtocolError,
    InvalidMessageType,
    Empty,
    InvalidPayloadData,
    PolicyViolation,
    MessageTooBig,
    MandatoryExtension,
    InternalServerError,
    Custom(u16),
}
```

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点**
> * **RFC 6455 準拠の命名と `Custom(u16)` バリアント：** .NET の `EndpointUnavailable`（`1001`）は RFC 6455 に合わせた `GoingAway` として定義されています。また、アプリケーション固有の拡張コード（`3000`〜`4999` 等）をキャストなしで安全に表現できるよう `Custom(u16)` バリアントを備えています。
> * **ワイヤ送出可否の検証メソッド：** 任意の `u16` や列挙値が RFC 6455 §7.4 上で実際のワイヤ（ネットワーク）に送出可能なコードかどうかを判定する `const fn` メソッド [`is_valid_wire_code`](#is_valid_wire_code) および [`is_valid_on_wire`](#is_valid_on_wire) を提供しています。`Empty`（`1005`）や `1006`、`1015` などの予約済みコードをワイヤへ直接エンコードしようとするとエラー（`IoErrorKind::InvalidInput` 等）として拒否されます。

## バリアント一覧

| バリアント | ペイロード | 数値コード | 意味 / 挙動 |
| :--- | :--- | :--- | :--- |
| `NormalClosure` | なし | `1000` | 正常終了（要求された処理の完了） |
| `GoingAway` | なし | `1001` | サーバー停止やブラウザのページ離脱等による切断（.NET の `EndpointUnavailable` 相当） |
| `ProtocolError` | なし | `1002` | プロトコル違反による切断 |
| `InvalidMessageType` | なし | `1003` | 受理できないデータ種別（テキストのみ受付時にバイナリを受信等）による切断 |
| `Empty` | なし | `1005` | ステータスコードなしの空 Close フレームを受信した際の内部表現（ワイヤ上への直接送出は不可） |
| `InvalidPayloadData` | なし | `1007` | メッセージ種別と整合しない不正なペイロード（テキストフレーム内の不正 UTF-8 等）による切断 |
| `PolicyViolation` | なし | `1008` | ポリシー違反による切断 |
| `MessageTooBig` | なし | `1009` | 処理上限を超えるサイズのメッセージ受信による切断 |
| `MandatoryExtension` | なし | `1010` | クライアントが要求した必須拡張をサーバーが交渉しなかったことによる切断 |
| `InternalServerError` | なし | `1011` | サーバー内部で予期しないエラーが発生したことによる切断 |
| `Custom` | `u16` | 任意値 | 標準バリアント以外の数値ステータスコード（主にプライベート／アプリケーション固有の `3000..=4999` 用） |

## メソッド一覧

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `from_u16` | キャスト変換相当 | `Self` | 数値ステータスコードから `WebSocketCloseStatus` を構築します（`const fn`） | [例](../../../examples/System.Net.WebSockets/types/WebSocketCloseStatus.md#from_u16) |
| `as_u16` | キャスト変換相当 | `u16` | 対応する 16 ビット符号なし整数ステータスコードを返します（`const fn`） | [例](../../../examples/System.Net.WebSockets/types/WebSocketCloseStatus.md#as_u16) |
| `is_valid_wire_code` | 独自拡張 | `bool` | 指定された数値コードが RFC 6455 §7.4 でワイヤ上送受信可能かを判定します（`const fn`） | [例](../../../examples/System.Net.WebSockets/types/WebSocketCloseStatus.md#is_valid_wire_code) |
| `is_valid_on_wire` | 独自拡張 | `bool` | このステータスコード値がワイヤ上で送受信可能かを判定します（`const fn`） | [例](../../../examples/System.Net.WebSockets/types/WebSocketCloseStatus.md#is_valid_on_wire) |

## メソッド詳細

### from_u16
[コード例を見る](../../../examples/System.Net.WebSockets/types/WebSocketCloseStatus.md#from_u16)

```rust
pub const fn from_u16(code: u16) -> Self
```

16 ビット整数コード `code` を対応する `WebSocketCloseStatus` バリアントへ変換します。定義済みの標準コード（`1000`〜`1003`, `1005`, `1007`〜`1011`）は専用バリアントになり、それ以外は `WebSocketCloseStatus::Custom(code)` になります。

* **引数：**
  * `code: u16` — 変換元の数値 Close ステータスコード
* **戻り値：** 対応する `WebSocketCloseStatus`
* **境界挙動：** ワイヤ上で無効な数値（例: `0`, `1004`, `1006`, `5000`）を渡した場合でもエラーにはならず `Custom(code)` を返します。ワイヤ送出可否を確認する場合は [`is_valid_wire_code`](#is_valid_wire_code) を使用してください

### as_u16
[コード例を見る](../../../examples/System.Net.WebSockets/types/WebSocketCloseStatus.md#as_u16)

```rust
pub const fn as_u16(self) -> u16
```

この `WebSocketCloseStatus` が表す 16 ビット整数ステータスコードを返します。

* **引数：** なし
* **戻り値：** 対応する `u16` 値（`NormalClosure` なら `1000`、`Custom(c)` なら `c`）

### is_valid_wire_code
[コード例を見る](../../../examples/System.Net.WebSockets/types/WebSocketCloseStatus.md#is_valid_wire_code)

```rust
pub const fn is_valid_wire_code(code: u16) -> bool
```

RFC 6455 §7.4 の規定に基づき、指定した数値ステータスコード `code` が Close フレームとしてネットワーク（ワイヤ）上で送受信可能なコードであるかを判定します。

* **引数：**
  * `code: u16` — 検証対象の数値ステータスコード
* **戻り値：** ワイヤ上で有効な場合は `true`、無効な場合は `false`
* **境界挙動：** `1000..=1003`、`1007..=1011`、および `3000..=4999` の範囲で `true` を返します。`0..=999`、`1004`、`1005`（`Empty`）、`1006`、`1012..=2999`、`5000..=u16::MAX` はすべて `false` となります

### is_valid_on_wire
[コード例を見る](../../../examples/System.Net.WebSockets/types/WebSocketCloseStatus.md#is_valid_on_wire)

```rust
pub const fn is_valid_on_wire(self) -> bool
```

`self.as_u16()` に対して [`WebSocketCloseStatus::is_valid_wire_code`](#is_valid_wire_code) を適用し、この値がワイヤ上で送受信可能かを判定します。

* **引数：** なし
* **戻り値：** ワイヤ上で送受信可能な場合は `true`、`WebSocketCloseStatus::Empty`（`1005`）等の場合は `false`
