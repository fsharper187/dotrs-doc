[仕様トップ](../../index.md) > [System.Net.WebSockets](../index.md) > WebSocketFrameTypes ｜ [この型のコード例一覧へ](../../../examples/System.Net.WebSockets/types/WebSocketFrameTypes.md)

# WebSocketFrameTypes (`WebSocketFrameOptions`, `WebSocketOpcode`, `WebSocketRole`)

[`WebSocketCodec`](../WebSocketCodec.md) および [`ClientWebSocketOptions`](./ClientWebSocketOptions.md) で使用するフレーム設定・オペコード・ロールの補助型群です。

* **名前空間：** `dotrs::System::Net::WebSockets`（いずれも `dotrs::prelude` には含まれないため明示インポートして使用します）
* **対応する .NET 11 型：** なし（`dotrs` 独自拡張：Sans-I/O コーデックおよび OOM 防止用フレーム設定型群）
* **必要な Cargo Feature：** `ws`

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点**
> * **ヘッダ解析時点での OOM 防御設定（`WebSocketFrameOptions`）：** .NET の `ClientWebSocketOptions` にはフレーム単位の厳格な事前上限設定はありませんが、`dotrs` では 64 ビット長ヘッダ等による過大なメモリ確保攻撃をペイロード本体到着前に遮断するため、`max_frame_payload_bytes`（既定 4 MiB）と `max_message_bytes`（既定 16 MiB）を明示的に設定できます。
> * **RFC 6455 ロールと生オペコードの公開：** .NET ではフレームヘッダのマスク規則やオペコードは内部実装に隠蔽されていますが、`dotrs` では `WebSocketRole`（クライアント／サーバー共用）と `WebSocketOpcode` を公開し、テストやサーバー実装でも同一のコーデックを利用できます。

---

## 型定義一覧

#### `WebSocketFrameOptions`

```rust
#[derive(Clone, Copy, Debug, PartialEq, Eq)]
pub struct WebSocketFrameOptions {
    pub max_frame_payload_bytes: usize,
    pub max_message_bytes: usize,
}
```

1 フレームあたりおよびフラグメント結合後を含む 1 メッセージあたりの最大サイズ上限を設定する構造体です。`Default` トレイトを実装しており、`WebSocketFrameOptions::default()` は `WebSocketFrameOptions::new()` と同一です。

* **導出・実装トレイト：** `Clone`, `Copy`, `Debug`, `PartialEq`, `Eq`, `Default`

##### フィールド一覧

| フィールド | 型 | 既定値 | 説明 |
| :--- | :--- | :--- | :--- |
| `max_frame_payload_bytes` | `usize` | `4 * 1024 * 1024`（4 MiB） | 1 フレームあたりの最大ペイロードバイト数 |
| `max_message_bytes` | `usize` | `16 * 1024 * 1024`（16 MiB） | フラグメント結合後を含む 1 メッセージあたりの最大バイト数 |

#### `WebSocketOpcode`

```rust
#[derive(Clone, Copy, Debug, PartialEq, Eq)]
pub enum WebSocketOpcode {
    Continuation,
    Text,
    Binary,
    Close,
    Ping,
    Pong,
}
```

RFC 6455 §5.2 で規定される 4 ビットのフレームオペコードを表す列挙型です。[`WebSocketCodec::encode_frame`](../WebSocketCodec.md#encode_frame) 等で使用します。

* **導出トレイト：** `Clone`, `Copy`, `Debug`, `PartialEq`, `Eq`

##### WebSocketOpcode バリアント一覧

| バリアント | ペイロード | 4 ビット値 | 種別 | 意味 |
| :--- | :--- | :--- | :--- | :--- |
| `Continuation` | なし | `0x0` | データ（継続） | 分割されたメッセージの 2 番目以降の断片フレーム |
| `Text` | なし | `0x1` | データ | UTF-8 テキストフレーム（または分割メッセージの先頭フレーム） |
| `Binary` | なし | `0x2` | データ | バイナリフレーム（または分割メッセージの先頭フレーム） |
| `Close` | なし | `0x8` | コントロール | 接続終了を通知する Close コントロールフレーム |
| `Ping` | なし | `0x9` | コントロール | ハートビート要求の Ping コントロールフレーム |
| `Pong` | なし | `0xA` | コントロール | Ping 応答（または単方向ハートビート）の Pong コントロールフレーム |

#### `WebSocketRole`

```rust
#[derive(Clone, Copy, Debug, PartialEq, Eq)]
pub enum WebSocketRole {
    Client,
    Server,
}
```

[`WebSocketCodec`](../WebSocketCodec.md) の動作ロール（RFC 6455 §5.3 に基づく送受信フレームのマスク規則）を指定する列挙型です。固有メソッドはありません。

* **導出トレイト：** `Clone`, `Copy`, `Debug`, `PartialEq`, `Eq`

##### WebSocketRole バリアント一覧

| バリアント | ペイロード | 意味 / 挙動 |
| :--- | :--- | :--- |
| `Client` | なし | クライアントロール：送信フレームに CSPRNG による 4 バイトマスクを付与（`MASK = 1`）し、受信フレームは未マスク（`MASK = 0`）であることを要求します（マスク付きサーバーフレームは `InvalidData` として拒否） |
| `Server` | なし | サーバーロール：送信フレームを未マスク（`MASK = 0`）で出力し、受信フレームにはクライアントマスク（`MASK = 1`）を要求して自動アンマスクします（未マスクのクライアントフレームは `InvalidData` として拒否） |

---

## メソッド一覧

| 型 / メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `WebSocketFrameOptions::new` | 独自拡張 | `Self` | 既定値（1 フレーム 4 MiB・1 メッセージ 16 MiB）で生成します（`const fn`） | [例](../../../examples/System.Net.WebSockets/types/WebSocketFrameTypes.md#websocketframeoptions_new) |
| `WebSocketFrameOptions::with_max_frame_payload_bytes` | 独自拡張 | `Self` | 1 フレームあたりの最大ペイロードバイト数を設定します（`const fn`） | [例](../../../examples/System.Net.WebSockets/types/WebSocketFrameTypes.md#websocketframeoptions_with_max_frame_payload_bytes) |
| `WebSocketFrameOptions::with_max_message_bytes` | 独自拡張 | `Self` | 1 メッセージあたりの最大バイト数を設定します（`const fn`） | [例](../../../examples/System.Net.WebSockets/types/WebSocketFrameTypes.md#websocketframeoptions_with_max_message_bytes) |
| `WebSocketOpcode::from_u8` | 独自拡張 | `Option<Self>` | 生の 4 ビット値から `WebSocketOpcode` を生成します（`const fn`） | [例](../../../examples/System.Net.WebSockets/types/WebSocketFrameTypes.md#websocketopcode_from_u8) |
| `WebSocketOpcode::as_u8` | 独自拡張 | `u8` | ワイヤ上の 4 ビット表現を返します（`const fn`） | [例](../../../examples/System.Net.WebSockets/types/WebSocketFrameTypes.md#websocketopcode_as_u8) |
| `WebSocketOpcode::is_control` | 独自拡張 | `bool` | コントロールフレーム（`Close` / `Ping` / `Pong`）かを判定します（`const fn`） | [例](../../../examples/System.Net.WebSockets/types/WebSocketFrameTypes.md#websocketopcode_is_control) |

---

## メソッド詳細

### websocketframeoptions_new
[コード例を見る](../../../examples/System.Net.WebSockets/types/WebSocketFrameTypes.md#websocketframeoptions_new)

```rust
pub const fn new() -> Self
```

既定の制限値（`max_frame_payload_bytes = 4 * 1024 * 1024`、`max_message_bytes = 16 * 1024 * 1024`）を持つ `WebSocketFrameOptions` を生成します。

* **引数：** なし
* **戻り値：** 既定値が設定された `WebSocketFrameOptions`

### websocketframeoptions_with_max_frame_payload_bytes
[コード例を見る](../../../examples/System.Net.WebSockets/types/WebSocketFrameTypes.md#websocketframeoptions_with_max_frame_payload_bytes)

```rust
pub const fn with_max_frame_payload_bytes(mut self, max_bytes: usize) -> Self
```

1 フレームあたりの最大ペイロードバイト数（`max_frame_payload_bytes`）を更新して自身を返します。

* **引数：**
  * `max_bytes: usize` — 許可する 1 フレームあたりの最大ペイロードバイト数
* **戻り値：** 更新された `WebSocketFrameOptions`
* **境界挙動：** [`WebSocketCodec::try_decode_message`](../WebSocketCodec.md#try_decode_message) は、ヘッダ解析時点でペイロード長が `max_frame_payload_bytes` を超過していると即座に `IoErrorKind::InvalidData` を返します

### websocketframeoptions_with_max_message_bytes
[コード例を見る](../../../examples/System.Net.WebSockets/types/WebSocketFrameTypes.md#websocketframeoptions_with_max_message_bytes)

```rust
pub const fn with_max_message_bytes(mut self, max_bytes: usize) -> Self
```

フラグメント結合後を含む 1 メッセージあたりの最大バイト数（`max_message_bytes`）を更新して自身を返します。

* **引数：**
  * `max_bytes: usize` — 許可する 1 メッセージあたりの最大バイト数
* **戻り値：** 更新された `WebSocketFrameOptions`
* **境界挙動：** 単一フレームおよび `Continuation` フラグメント結合後の合計長が `max_message_bytes` を超過すると、ヘッダ解析時点で即座に `IoErrorKind::InvalidData` を返します（コントロールフレームは `125` バイト上限が別途適用されます）

### websocketopcode_from_u8
[コード例を見る](../../../examples/System.Net.WebSockets/types/WebSocketFrameTypes.md#websocketopcode_from_u8)

```rust
pub const fn from_u8(raw: u8) -> Option<Self>
```

生の 4 ビットオペコード値 `raw` から `WebSocketOpcode` を構築します。

* **引数：**
  * `raw: u8` — RFC 6455 §5.2 のオペコード数値（下位 4 ビット相当）
* **戻り値：** 定義済みオペコード（`0x0`, `0x1`, `0x2`, `0x8`, `0x9`, `0xA`）の場合は `Some(opcode)`、予約済みや未定義値（`0x3..=0x7`, `0xB..=0xF` 等）の場合は `None`

### websocketopcode_as_u8
[コード例を見る](../../../examples/System.Net.WebSockets/types/WebSocketFrameTypes.md#websocketopcode_as_u8)

```rust
pub const fn as_u8(self) -> u8
```

この `WebSocketOpcode` のワイヤ上の 4 ビット表現（`u8`）を返します。

* **引数：** なし
* **戻り値：** 対応するオペコード数値（`0x0`, `0x1`, `0x2`, `0x8`, `0x9`, `0xA` のいずれか）

### websocketopcode_is_control
[コード例を見る](../../../examples/System.Net.WebSockets/types/WebSocketFrameTypes.md#websocketopcode_is_control)

```rust
pub const fn is_control(self) -> bool
```

このオペコードが RFC 6455 のコントロールフレーム（`Close`, `Ping`, `Pong`）に該当するかを判定します。

* **引数：** なし
* **戻り値：** `Close` / `Ping` / `Pong` の場合は `true`、`Continuation` / `Text` / `Binary` の場合は `false`
