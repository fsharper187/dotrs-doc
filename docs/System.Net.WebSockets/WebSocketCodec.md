[仕様トップ](../index.md) > [System.Net.WebSockets](./index.md) > WebSocketCodec ｜ [このクラスのコード例一覧へ](../../examples/System.Net.WebSockets/WebSocketCodec.md)

# WebSocketCodec

100% Sans-I/O で動作する RFC 6455 双方向 WebSocket フレームエンコーダ／デコーダ構造体、およびハンドシェイク鍵生成／検証・XOR マスク処理の公開関数群です。I/O トランスポートに依存しないため、[`ClientWebSocket`](./ClientWebSocket.md) の内部実装だけでなく、独自の非同期／同期 WebSocket サーバー実装やフレーム単位のテストにもそのまま利用できます。

* **名前空間：** `dotrs::System::Net::WebSockets`（`WebSocketCodec` および関連関数群は `dotrs::prelude` には含まれないため明示インポートして使用します）
* **対応する .NET 11 型：** なし（`dotrs` 独自拡張：RFC 6455 Sans-I/O コーデックおよびハンドシェイク／マスク補助関数群）
* **必要な Cargo Feature：** `ws`
* **実装トレイト：** `core::fmt::Debug`

```rust
pub struct WebSocketCodec { /* 内部フィールド非公開 */ }
```

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点**
> * **完全 Sans-I/O かつクライアント／サーバー共用：** .NET にはクライアント／サーバーで共用できる低レベル Sans-I/O フレームコーデック API が公開されていませんが、`dotrs` では [`WebSocketRole`](./types/WebSocketFrameTypes.md)（`Client` / `Server`）を切り替えるだけでマスク付与・マスク検証・フラグメント結合・コントロールフレーム割り込み処理を同一の `WebSocketCodec` で実行できます。
> * **HTTP Upgrade 先読みバッファの引き継ぎ：** [`with_initial_buffer`](#with_initial_buffer) により、HTTP `101 Switching Protocols`（サーバー側では `GET` Upgrade）ヘッダ解析時にソケットから先読みしてしまった後続 WebSocket フレームバイト列をそのままデコーダへ引き継げます。
> * **ヘッダ解析時点での OOM 防御と最小長エンコード強制：** ペイロード本体が未到着でも、フレームヘッダで宣言された長さが [`WebSocketFrameOptions`](./types/WebSocketFrameTypes.md) の `max_frame_payload_bytes`（既定 4 MiB）または結合後 `max_message_bytes`（既定 16 MiB）を超過している場合、即座に [`IoErrorKind::InvalidData`](../System.IO/types/IoError.md) を返してメモリ枯渇を防ぎます。また、RSV ビット非ゼロ、未定義オペコード、非最小長エンコード（126/127）、64 ビット長の最上位ビット 1、ロールに反するマスク状態もすべて拒否します。
> * **UTF-8 境界をまたぐ分割フレーム対応：** `Text` メッセージを複数フレームへ分割する場合、フレーム単位では UTF-8 文字境界の途中で切断されていても許容され、最終 `Continuation` フレーム結合後に一括で UTF-8 妥当性が検証されます。

## メソッド・公開関数一覧

### `WebSocketCodec` コンストラクタ・状態参照

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `new` | 独自拡張 | `Self` | 既定のフレームサイズ制限で新しい `WebSocketCodec` を生成します（`const fn`） | [例](../../examples/System.Net.WebSockets/WebSocketCodec.md#new) |
| `with_options` | 独自拡張 | `Self` | 指定したサイズ上限オプションで新しい `WebSocketCodec` を生成します（`const fn`） | [例](../../examples/System.Net.WebSockets/WebSocketCodec.md#with_options) |
| `with_initial_buffer` | 独自拡張 | `Self` | HTTP Upgrade 先読み残余バイト列を引き継いで生成します | [例](../../examples/System.Net.WebSockets/WebSocketCodec.md#with_initial_buffer) |
| `role` | 独自拡張 | [`WebSocketRole`](./types/WebSocketFrameTypes.md) | 動作ロール（`Client` / `Server`）を返します（`const fn`） | [例](../../examples/System.Net.WebSockets/WebSocketCodec.md#role) |
| `options` | 独自拡張 | [`WebSocketFrameOptions`](./types/WebSocketFrameTypes.md) | フレームサイズ上限設定を返します（`const fn`） | [例](../../examples/System.Net.WebSockets/WebSocketCodec.md#options) |
| `buffered_len` | 独自拡張 | `usize` | 未解析のまま内部バッファに残っているバイト数を返します | [例](../../examples/System.Net.WebSockets/WebSocketCodec.md#buffered_len) |

### フレームエンコード（ワイヤ出力）

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `encode_frame` | 独自拡張 | [`IoResult<()>`](../System.IO/types/IoError.md) | 任意の `fin` / `opcode` / `payload` から RFC 6455 フレームを `out` へ書き出します | [例](../../examples/System.Net.WebSockets/WebSocketCodec.md#encode_frame) |
| `encode_text` | 独自拡張 | [`IoResult<()>`](../System.IO/types/IoError.md) | 単一テキストフレーム（`fin = true`, `Text`）を `out` へエンコードします | [例](../../examples/System.Net.WebSockets/WebSocketCodec.md#encode_text) |
| `encode_binary` | 独自拡張 | [`IoResult<()>`](../System.IO/types/IoError.md) | 単一バイナリフレーム（`fin = true`, `Binary`）を `out` へエンコードします | [例](../../examples/System.Net.WebSockets/WebSocketCodec.md#encode_binary) |
| `encode_ping` | 独自拡張 | [`IoResult<()>`](../System.IO/types/IoError.md) | `Ping` コントロールフレームを `out` へエンコードします | [例](../../examples/System.Net.WebSockets/WebSocketCodec.md#encode_ping) |
| `encode_pong` | 独自拡張 | [`IoResult<()>`](../System.IO/types/IoError.md) | `Pong` コントロールフレームを `out` へエンコードします | [例](../../examples/System.Net.WebSockets/WebSocketCodec.md#encode_pong) |
| `encode_close` | 独自拡張 | [`IoResult<()>`](../System.IO/types/IoError.md) | `Close` コントロールフレームを `out` へエンコードします | [例](../../examples/System.Net.WebSockets/WebSocketCodec.md#encode_close) |

### バイト供給・メッセージデコード

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `push_bytes` | 独自拡張 | [`IoResult<()>`](../System.IO/types/IoError.md) | 受信したバイト列を内部デコードバッファ末尾へ追加します | [例](../../examples/System.Net.WebSockets/WebSocketCodec.md#push_bytes) |
| `try_decode_message` | 独自拡張 | [`IoResult<Option<WebSocketMessage>>`](../System.IO/types/IoError.md) | 内部バッファから完結した次の `WebSocketMessage` を 1 件デコードします | [例](../../examples/System.Net.WebSockets/WebSocketCodec.md#try_decode_message) |

### ハンドシェイク鍵・マスク補助関数群

| 関数 | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `generate_websocket_key` | 独自拡張 | [`IoResult<String>`](../System.IO/types/IoError.md) | CSPRNG から 16 バイトのランダムな `Sec-WebSocket-Key`（Base64）を生成します | [例](../../examples/System.Net.WebSockets/WebSocketCodec.md#generate_websocket_key) |
| `compute_websocket_accept` | 独自拡張 | `String` | RFC 6455 に従い `Sec-WebSocket-Accept` の期待値を算出します | [例](../../examples/System.Net.WebSockets/WebSocketCodec.md#compute_websocket_accept) |
| `verify_websocket_accept` | 独自拡張 | `bool` | サーバーが返した `Sec-WebSocket-Accept` を定数時間比較で検証します | [例](../../examples/System.Net.WebSockets/WebSocketCodec.md#verify_websocket_accept) |
| `apply_mask` | 独自拡張 | `()` | RFC 6455 §5.3 の 4 バイト XOR マスクをインプレース適用／解除します | [例](../../examples/System.Net.WebSockets/WebSocketCodec.md#apply_mask) |

---

## メソッド・公開関数詳細

### new
[コード例を見る](../../examples/System.Net.WebSockets/WebSocketCodec.md#new)

```rust
pub const fn new(role: WebSocketRole) -> Self
```

既定のサイズ上限設定（[`WebSocketFrameOptions::new()`](./types/WebSocketFrameTypes.md#websocketframeoptions_new)：1 フレーム 4 MiB・1 メッセージ 16 MiB）で新しい `WebSocketCodec` を生成します。

* **引数：**
  * `role: WebSocketRole` — クライアント（`WebSocketRole::Client`）またはサーバー（`WebSocketRole::Server`）の動作ロール
* **戻り値：** 初期化された `WebSocketCodec`

### with_options
[コード例を見る](../../examples/System.Net.WebSockets/WebSocketCodec.md#with_options)

```rust
pub const fn with_options(role: WebSocketRole, options: WebSocketFrameOptions) -> Self
```

指定したフレーム／メッセージサイズ上限オプションで新しい `WebSocketCodec` を生成します。

* **引数：**
  * `role: WebSocketRole` — 動作ロール
  * `options: WebSocketFrameOptions` — フレームおよびメッセージ最大サイズ設定
* **戻り値：** 初期化された `WebSocketCodec`

### with_initial_buffer
[コード例を見る](../../examples/System.Net.WebSockets/WebSocketCodec.md#with_initial_buffer)

```rust
pub fn with_initial_buffer(
    role: WebSocketRole,
    options: WebSocketFrameOptions,
    initial_bytes: Vec<u8>,
) -> Self
```

HTTP Upgrade ヘッダ読み取り時に先読みされた残余バイト列（`initial_bytes`）を内部受信バッファへ引き継いで新しい `WebSocketCodec` を生成します。

* **引数：**
  * `role: WebSocketRole` — 動作ロール
  * `options: WebSocketFrameOptions` — フレームおよびメッセージ最大サイズ設定
  * `initial_bytes: Vec<u8>` — すでにソケットから読み取り済みの未解析バイト列
* **戻り値：** 先読みデータを保持した状態の `WebSocketCodec`

### role
[コード例を見る](../../examples/System.Net.WebSockets/WebSocketCodec.md#role)

```rust
pub const fn role(&self) -> WebSocketRole
```

このコーデックに設定されている動作ロール（`Client` または `Server`）を返します。

* **引数：** なし
* **戻り値：** [`WebSocketRole`](./types/WebSocketFrameTypes.md)

### options
[コード例を見る](../../examples/System.Net.WebSockets/WebSocketCodec.md#options)

```rust
pub const fn options(&self) -> WebSocketFrameOptions
```

このコーデックに設定されているフレーム／メッセージサイズ上限設定を返します。

* **引数：** なし
* **戻り値：** [`WebSocketFrameOptions`](./types/WebSocketFrameTypes.md)

### buffered_len
[コード例を見る](../../examples/System.Net.WebSockets/WebSocketCodec.md#buffered_len)

```rust
pub fn buffered_len(&self) -> usize
```

[`push_bytes`](#push_bytes) または [`with_initial_buffer`](#with_initial_buffer) で投入されたバイト列のうち、未消費・未解析のまま内部受信バッファに残っているバイト数を返します。

* **引数：** なし
* **戻り値：** 未解析の残りバイト数（`usize`）

### encode_frame
[コード例を見る](../../examples/System.Net.WebSockets/WebSocketCodec.md#encode_frame)

```rust
pub fn encode_frame(
    &self,
    fin: bool,
    opcode: WebSocketOpcode,
    payload: &[u8],
    out: &mut Vec<u8>,
) -> IoResult<()>
```

任意の `fin` フラグ・オペコード・ペイロードを指定して、RFC 6455 準拠のフレームバイト列を `out` 末尾へ追記します。フラグメント化されたデータフレーム（`fin = false` かつ `Continuation` を組み合わせた分割送信）を手動で生成する際にも使用します。`role` が `WebSocketRole::Client` の場合は CSPRNG による 4 バイトマスク鍵を自動生成してペイロードをマスクし、`WebSocketRole::Server` の場合は未マスクで書き出します。

* **引数：**
  * `fin: bool` — メッセージの最終フレームである場合は `true`、継続フラグメントが続く場合は `false`
  * `opcode: WebSocketOpcode` — フレーム種別（[`WebSocketOpcode`](./types/WebSocketFrameTypes.md)）
  * `payload: &[u8]` — フレームペイロードバイト列
  * `out: &mut Vec<u8>` — 出力先バイトバッファ（既存内容の末尾へ追記）
* **戻り値：** [`IoResult<()>`](../System.IO/types/IoError.md)
* **エラー条件：**
  * コントロールフレーム（`Close`, `Ping`, `Pong`）で `fin == false` を指定した場合：[`IoErrorKind::InvalidInput`](../System.IO/types/IoError.md)
  * コントロールフレームの `payload.len()` が `125` バイトを超える場合：[`IoErrorKind::InvalidInput`](../System.IO/types/IoError.md)
  * `opcode == WebSocketOpcode::Close` かつ `payload` が不正（長さ 1 バイト、無効な Close ステータスコード、または理由文字列が不正 UTF-8）な場合：[`IoErrorKind::InvalidInput`](../System.IO/types/IoError.md)
  * ペイロード長が 63 ビット上限を超過、または出力長計算が桁あふれした場合：[`IoErrorKind::InvalidInput`](../System.IO/types/IoError.md)
  * マスク鍵の CSPRNG 生成または出力バッファ `try_reserve` に失敗した場合：[`IoErrorKind::Other`](../System.IO/types/IoError.md)

### encode_text
[コード例を見る](../../examples/System.Net.WebSockets/WebSocketCodec.md#encode_text)

```rust
pub fn encode_text(&self, text: &str, out: &mut Vec<u8>) -> IoResult<()>
```

UTF-8 文字列 `text` を単一テキストフレーム（`fin = true`, `WebSocketOpcode::Text`）として `out` 末尾へエンコードします。

* **引数：**
  * `text: &str` — 送信する UTF-8 テキスト
  * `out: &mut Vec<u8>` — 出力先バイトバッファ
* **戻り値：** [`IoResult<()>`](../System.IO/types/IoError.md)
* **エラー条件：** 内部で [`encode_frame`](#encode_frame) を呼び出すため、出力バッファ確保失敗時等にエラーを返します

### encode_binary
[コード例を見る](../../examples/System.Net.WebSockets/WebSocketCodec.md#encode_binary)

```rust
pub fn encode_binary(&self, data: &[u8], out: &mut Vec<u8>) -> IoResult<()>
```

バイト列 `data` を単一バイナリフレーム（`fin = true`, `WebSocketOpcode::Binary`）として `out` 末尾へエンコードします。

* **引数：**
  * `data: &[u8]` — 送信するバイナリデータ
  * `out: &mut Vec<u8>` — 出力先バイトバッファ
* **戻り値：** [`IoResult<()>`](../System.IO/types/IoError.md)
* **エラー条件：** 内部で [`encode_frame`](#encode_frame) を呼び出すため、出力バッファ確保失敗時等にエラーを返します

### encode_ping
[コード例を見る](../../examples/System.Net.WebSockets/WebSocketCodec.md#encode_ping)

```rust
pub fn encode_ping(&self, payload: &[u8], out: &mut Vec<u8>) -> IoResult<()>
```

`Ping` コントロールフレーム（`fin = true`, `WebSocketOpcode::Ping`）を `out` 末尾へエンコードします。

* **引数：**
  * `payload: &[u8]` — `Ping` ペイロード（0〜125 バイト）
  * `out: &mut Vec<u8>` — 出力先バイトバッファ
* **戻り値：** [`IoResult<()>`](../System.IO/types/IoError.md)
* **エラー条件：** `payload.len() > 125` の場合は [`IoErrorKind::InvalidInput`](../System.IO/types/IoError.md) を返します

### encode_pong
[コード例を見る](../../examples/System.Net.WebSockets/WebSocketCodec.md#encode_pong)

```rust
pub fn encode_pong(&self, payload: &[u8], out: &mut Vec<u8>) -> IoResult<()>
```

`Pong` コントロールフレーム（`fin = true`, `WebSocketOpcode::Pong`）を `out` 末尾へエンコードします。

* **引数：**
  * `payload: &[u8]` — `Pong` ペイロード（0〜125 バイト）
  * `out: &mut Vec<u8>` — 出力先バイトバッファ
* **戻り値：** [`IoResult<()>`](../System.IO/types/IoError.md)
* **エラー条件：** `payload.len() > 125` の場合は [`IoErrorKind::InvalidInput`](../System.IO/types/IoError.md) を返します

### encode_close
[コード例を見る](../../examples/System.Net.WebSockets/WebSocketCodec.md#encode_close)

```rust
pub fn encode_close(
    &self,
    status: Option<(WebSocketCloseStatus, &str)>,
    out: &mut Vec<u8>,
) -> IoResult<()>
```

`Close` コントロールフレームを `out` 末尾へエンコードします。`status` が `None` の場合はペイロード 0 バイトの空 Close フレームを書き出し、`Some((code, reason))` の場合は 2 バイトのビッグエンディアンステータスコードに続けて UTF-8 理由文字列を書き出します。

* **引数：**
  * `status: Option<(WebSocketCloseStatus, &str)>` — Close ステータスコードと UTF-8 理由文字列（ペイロードなしの場合は `None`）
  * `out: &mut Vec<u8>` — 出力先バイトバッファ
* **戻り値：** [`IoResult<()>`](../System.IO/types/IoError.md)
* **エラー条件：**
  * `WebSocketCloseStatus::is_valid_wire_code` で無効なコード（`1005` = `Empty`、`1006`、`1015` 等）が指定された場合：[`IoErrorKind::InvalidInput`](../System.IO/types/IoError.md)
  * `2 + reason.len()` が `125` バイト（理由文字列として 123 バイト）を超える場合：[`IoErrorKind::InvalidInput`](../System.IO/types/IoError.md)

### push_bytes
[コード例を見る](../../examples/System.Net.WebSockets/WebSocketCodec.md#push_bytes)

```rust
pub fn push_bytes(&mut self, data: &[u8]) -> IoResult<()>
```

ソケット等から受信した生バイト列を内部のデコード用受信バッファ末尾へ追加します。消費済み領域が大きい場合（4096 バイト以上かつ全体の半分以上が解析済み）は、追加前に自動で内部バッファを前方コンパクションします。

* **引数：**
  * `data: &[u8]` — 追加する受信バイト列
* **戻り値：** [`IoResult<()>`](../System.IO/types/IoError.md)
* **エラー条件：**
  * `data` が空の場合はメモリ確保を行わず即座に `Ok(())` を返します
  * バッファ長が `usize` で桁あふれする場合は [`IoErrorKind::InvalidData`](../System.IO/types/IoError.md)、`try_reserve` 失敗時は [`IoErrorKind::Other`](../System.IO/types/IoError.md) を返します

### try_decode_message
[コード例を見る](../../examples/System.Net.WebSockets/WebSocketCodec.md#try_decode_message)

```rust
pub fn try_decode_message(&mut self) -> IoResult<Option<WebSocketMessage>>
```

内部バッファから次の完結した [`WebSocketMessage`](./types/WebSocketMessage.md) を 1 件デコードして返します。1 フレームまたはフラグメント群の途中までしか到着していない場合は、内部の読み取り位置や蓄積中フラグメント状態を破壊せずに `Ok(None)` を返します。また、分割された `Text` / `Binary` メッセージの途中に `Ping` / `Pong` / `Close` コントロールフレームが割り込んだ場合は、RFC 6455 に従いそのコントロールメッセージを先に返却し、後続の `Continuation` によるデータメッセージ結合を継続します。

* **引数：** なし
* **戻り値：** [`IoResult<Option<WebSocketMessage>>`](../System.IO/types/IoError.md)
  * `Ok(Some(msg))` — 1 件の完全なメッセージを取得
  * `Ok(None)` — ヘッダまたはペイロードがまだ不足しており追加の `push_bytes` が必要（または非最終フラグメントのみ受信し継続待ち）
* **エラー条件：**
  * RSV ビットが 0 以外、未定義オペコード、ロール規定（`Client` は未マスク受信、`Server` はマスク必須）違反、コントロールフレームの分割または 125 バイト超過、非最小長エンコード、64 ビット長の MSB が 1、孤立した `Continuation`、フラグメント途中の新規データフレーム割り込み、1 バイト長の `Close`、ワイヤ上無効な `Close` コード、または `max_frame_payload_bytes` / `max_message_bytes` 超過：[`IoErrorKind::InvalidData`](../System.IO/types/IoError.md)
  * `Text` フレーム（または結合後フラグメント）や `Close` 理由文字列に不正な UTF-8 バイト列が含まれている場合：[`IoErrorKind::InvalidUtf8`](../System.IO/types/IoError.md)

### generate_websocket_key
[コード例を見る](../../examples/System.Net.WebSockets/WebSocketCodec.md#generate_websocket_key)

```rust
pub fn generate_websocket_key() -> IoResult<String>
```

暗号論的疑似乱数生成器（`RandomNumberGenerator::get_array::<16>()`）から 16 バイトの乱数を取得し、RFC 6455 §4.1 準拠の Base64 エンコードされた `Sec-WebSocket-Key` 文字列（24 文字、末尾 `==`）を生成します。

* **引数：** なし
* **戻り値：** [`IoResult<String>`](../System.IO/types/IoError.md)
* **エラー条件：** OS からの乱数取得に失敗した場合は [`IoErrorKind::Other`](../System.IO/types/IoError.md) を返します

### compute_websocket_accept
[コード例を見る](../../examples/System.Net.WebSockets/WebSocketCodec.md#compute_websocket_accept)

```rust
pub fn compute_websocket_accept(key: &str) -> String
```

RFC 6455 §1.3 / §4.2.2 に従い、クライアントから受け取った `Sec-WebSocket-Key`（前後の空白をトリムした値）の末尾へマジック GUID `"258EAFA5-E914-47DA-95CA-C5AB0DC85B11"` を連結して SHA-1 ダイジェストを計算し、Base64 文字列として返します。サーバーハンドシェイクでの `Sec-WebSocket-Accept` 応答生成に使用できます。

* **引数：**
  * `key: &str` — `Sec-WebSocket-Key` ヘッダー値
* **戻り値：** 算出された `Sec-WebSocket-Accept` 文字列（28 文字）

### verify_websocket_accept
[コード例を見る](../../examples/System.Net.WebSockets/WebSocketCodec.md#verify_websocket_accept)

```rust
pub fn verify_websocket_accept(key: &str, accept_header: &str) -> bool
```

送信した `Sec-WebSocket-Key`（`key`）から期待される `Sec-WebSocket-Accept` を算出し、サーバーが返した `accept_header`（前後の空白をトリムした値）と定数時間比較（`fixed_time_eq`）で照合します。

* **引数：**
  * `key: &str` — リクエスト時に送信した `Sec-WebSocket-Key`
  * `accept_header: &str` — サーバーの `101` 応答に含まれていた `Sec-WebSocket-Accept` 値
* **戻り値：** 一致する場合は `true`、不一致の場合は `false`

### apply_mask
[コード例を見る](../../examples/System.Net.WebSockets/WebSocketCodec.md#apply_mask)

```rust
pub fn apply_mask(payload: &mut [u8], mask_key: [u8; 4])
```

RFC 6455 §5.3 で定義された 4 バイト循環 XOR マスクを `payload` に対してインプレースで適用（または再適用により解除）します。境界未検査の添字アクセスを使用せず、4 バイト単位チャンクのワード演算と残余バイト処理を組み合わせて高速かつ Panic-Free に動作します。

* **引数：**
  * `payload: &mut [u8]` — マスク適用／解除を行うペイロードスライス
  * `mask_key: [u8; 4]` — 4 バイトのマスク鍵
* **戻り値：** なし（`payload` を直接書き換えます）
* **境界挙動：** `mask_key` が `[0, 0, 0, 0]` の場合は XOR 結果が不変であるため即座にリターンします
