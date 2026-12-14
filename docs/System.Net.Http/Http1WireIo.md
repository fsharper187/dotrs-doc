[仕様トップ](../index.md) > [System.Net.Http](./index.md) > Http1WireIo ｜ [この機能群のコード例一覧へ](../../examples/System.Net.Http/Http1WireIo.md)

# Http1WireIo（HTTP/1.1 ワイヤレベル I/O 関数群）

[`TcpStream`](../System.Net.Sockets/TcpStream.md)、[`TlsStream`](../System.Net.Security/TlsStream.md)、[`Cursor`](../System.IO/Cursor.md) など、[`Read`](../System.IO/types/Read.md)・[`Write`](../System.IO/types/Write.md)・[`AsyncRead`](../System.IO/types/AsyncRead.md)・[`AsyncWrite`](../System.IO/types/AsyncWrite.md) を実装する任意のストリーム上で HTTP/1.1 / HTTP/1.0 メッセージを直接送受信するための低レベル関数群です。簡易 HTTP サーバー、WebSocket ハンドシェイク前処理、テストハーネス、および [`HttpClient`](./HttpClient.md) を経由しないカスタムプロトコル制御に利用できます。

* **名前空間：** `dotrs::System::Net::Http`（`dotrs::prelude` には含まれないため `use dotrs::System::Net::Http::*;` 等でインポートします）
* **対応する .NET 11 型：** なし（`dotrs` 独自拡張）
* **必要な Cargo Feature：** `net`

> [!NOTE]
> **`.NET 11` との位置づけと設計上の特徴**
> * **呼び出し側所有の `read_buf: &mut Vec<u8>`：** 受信関数（`read_request_head*`, `read_response_head*`, `read_response*`）はヘッダ終端 `\r\n\r\n` の後ろに余剰受信したボディ先頭バイトやパイプライン後続バイトを `read_buf` に残します。同一 Keep-Alive 接続で連続して複数メッセージを送受信する場合は、同じ `read_buf` をそのまま次回呼び出しへ渡してください。
> * **RFC 9112 準拠の厳格なフレーミング検証：** `Transfer-Encoding` と `Content-Length` の同時指定や未知の `Transfer-Encoding` は [`HttpError::InvalidProtocol`](./types/HttpError.md) として即座に拒否し、[`Http1Options`](./types/Http1Framing.md) の上限超過時は [`HttpError::HeadersTooLarge`](./types/HttpError.md) / [`HttpError::BodyTooLarge`](./types/HttpError.md) を返します。
> * **`1xx` 中間応答の自動スキップ：** `read_response_head*` および `read_response*` は `100 Continue` 等の `1xx` 中間応答（`101 Switching Protocols` を除く）を自動的に読み飛ばし、本応答ヘッダを返します。

---

## 関数一覧

| 関数 | モード | 戻り値 | 概要 | コード例 |
| :--- | :---: | :--- | :--- | :--- |
| `read_request_head` | 同期 | [`HttpResult<HttpRequestHead>`](./types/HttpError.md) | ストリームから HTTP/1.x リクエストヘッダ部を受信・解析します | [例](../../examples/System.Net.Http/Http1WireIo.md#read_request_head) |
| `read_request_head_async` | 非同期 | [`HttpResult<HttpRequestHead>`](./types/HttpError.md) | ストリームから HTTP/1.x リクエストヘッダ部を非同期受信・解析します | [例](../../examples/System.Net.Http/Http1WireIo.md#read_request_head_async) |
| `read_response_head` | 同期 | [`HttpResult<HttpResponseHead>`](./types/HttpError.md) | HTTP/1.x レスポンスのヘッダ部のみを受信・解析します | [例](../../examples/System.Net.Http/Http1WireIo.md#read_response_head) |
| `read_response_head_async` | 非同期 | [`HttpResult<HttpResponseHead>`](./types/HttpError.md) | HTTP/1.x レスポンスのヘッダ部のみを非同期受信・解析します | [例](../../examples/System.Net.Http/Http1WireIo.md#read_response_head_async) |
| `read_response` | 同期 | [`HttpResult<(HttpResponseMessage, bool)>`](./types/HttpError.md) | レスポンスのヘッダとボディをすべて受信し、Keep-Alive 可否とともに返します | [例](../../examples/System.Net.Http/Http1WireIo.md#read_response) |
| `read_response_async` | 非同期 | [`HttpResult<(HttpResponseMessage, bool)>`](./types/HttpError.md) | レスポンスのヘッダとボディを非同期受信し、Keep-Alive 可否とともに返します | [例](../../examples/System.Net.Http/Http1WireIo.md#read_response_async) |
| `write_request` | 同期 | [`HttpResult<()>`](./types/HttpError.md) | [`HttpRequestMessage`](./HttpRequestMessage.md) を HTTP/1.1 ワイヤ形式で送信します | [例](../../examples/System.Net.Http/Http1WireIo.md#write_request) |
| `write_request_async` | 非同期 | [`HttpResult<()>`](./types/HttpError.md) | [`HttpRequestMessage`](./HttpRequestMessage.md) を HTTP/1.1 ワイヤ形式で非同期送信します | [例](../../examples/System.Net.Http/Http1WireIo.md#write_request_async) |
| `write_response_head` | 同期 | [`HttpResult<()>`](./types/HttpError.md) | [`HttpResponseHead`](./types/Http1Framing.md) を HTTP/1.x レスポンスヘッダとして送信します | [例](../../examples/System.Net.Http/Http1WireIo.md#write_response_head) |
| `write_response_head_async` | 非同期 | [`HttpResult<()>`](./types/HttpError.md) | [`HttpResponseHead`](./types/Http1Framing.md) を非同期で送信します | [例](../../examples/System.Net.Http/Http1WireIo.md#write_response_head_async) |

---

## 関数詳細

### read_request_head
[コード例を見る](../../examples/System.Net.Http/Http1WireIo.md#read_request_head)

```rust
pub fn read_request_head<R: Read>(
    stream: &mut R,
    read_buf: &mut Vec<u8>,
    options: &Http1Options,
) -> HttpResult<HttpRequestHead>
```

`stream`（および `read_buf` に残っている先行データ）から `\r\n\r\n` までのリクエストラインとヘッダーブロックを同期で読み取り、解析済みの [`HttpRequestHead`](./types/Http1Framing.md) を返します。ヘッダ終端より後ろに読み込まれていたボディ先頭バイト等は `read_buf` に保持されます。

* **引数：**
  * `stream: &mut R` — [`Read`](../System.IO/types/Read.md) を実装した入力ストリーム
  * `read_buf: &mut Vec<u8>` — 受信済み先行バイトを保持する作業バッファ
  * `options: &Http1Options` — 最大ヘッダー長等の制限設定（[`Http1Options`](./types/Http1Framing.md)）
* **戻り値：** [`HttpResult<HttpRequestHead>`](./types/HttpError.md)
* **エラー条件：**
  * `read_buf` が空の状態で EOF に達した場合：[`HttpError::ConnectionClosed`](./types/HttpError.md)
  * ヘッダー途中で EOF に達した場合：[`HttpError::Io`](./types/HttpError.md)（`UnexpectedEof`）
  * ヘッダーサイズが `options.max_response_headers_bytes` を超えた場合：[`HttpError::HeadersTooLarge`](./types/HttpError.md)
  * リクエスト行・HTTP バージョン（`HTTP/1.0` / `HTTP/1.1` 以外）・`Transfer-Encoding`/`Content-Length` の組み合わせが不正な場合：[`HttpError::InvalidProtocol`](./types/HttpError.md) または [`HttpError::InvalidHeader`](./types/HttpError.md)

### read_request_head_async
[コード例を見る](../../examples/System.Net.Http/Http1WireIo.md#read_request_head_async)

```rust
pub async fn read_request_head_async<R: AsyncRead>(
    stream: &mut R,
    read_buf: &mut Vec<u8>,
    options: &Http1Options,
) -> HttpResult<HttpRequestHead>
```

[`read_request_head`](#read_request_head) の非同期版です。[`AsyncRead`](../System.IO/types/AsyncRead.md) を実装したストリームから非同期でリクエストヘッダ部を読み取り、[`HttpRequestHead`](./types/Http1Framing.md) を返します。

* **引数：**
  * `stream: &mut R` — [`AsyncRead`](../System.IO/types/AsyncRead.md) を実装した入力ストリーム
  * `read_buf: &mut Vec<u8>` — 作業用受信バッファ
  * `options: &Http1Options` — 制限設定
* **戻り値：** `impl Future<Output = ` [`HttpResult<HttpRequestHead>`](./types/HttpError.md) `>`
* **エラー条件：** [`read_request_head`](#read_request_head) と同一です。

### read_response_head
[コード例を見る](../../examples/System.Net.Http/Http1WireIo.md#read_response_head)

```rust
pub fn read_response_head<R: Read>(
    stream: &mut R,
    read_buf: &mut Vec<u8>,
    request_method: HttpMethod,
    options: &Http1Options,
) -> HttpResult<HttpResponseHead>
```

`stream` からレスポンスのステータス行とヘッダーブロックを同期で読み取り、ボディフレーミング（[`BodyFraming`](./types/Http1Framing.md)）と Keep-Alive 再利用可否を解決した [`HttpResponseHead`](./types/Http1Framing.md) を返します。

* **引数：**
  * `stream: &mut R` — 入力ストリーム
  * `read_buf: &mut Vec<u8>` — 作業用受信バッファ（ボディ先頭バイトが残る場合があります）
  * `request_method: HttpMethod` — 対応するリクエストの [`HttpMethod`](./types/HttpMethod.md)（`HEAD` 応答や `CONNECT` 成功応答のボディなし判定に使用）
  * `options: &Http1Options` — 制限設定
* **戻り値：** [`HttpResult<HttpResponseHead>`](./types/HttpError.md)
* **境界挙動・エラー条件：**
  * `101 Switching Protocols` 以外の `1xx` 中間応答（例：`100 Continue`）は自動的にスキップして次の本応答を読み取ります。
  * `101` または `CONNECT` の 2xx 応答は `framing = BodyFraming::Empty`, `keep_alive = false` となります。
  * `HEAD` 応答・`204 No Content`・`304 Not Modified` は `Content-Length` ヘッダーがあっても `framing = BodyFraming::Empty` となります。
  * エラー条件は `HeadersTooLarge`・`ConnectionClosed`・`InvalidProtocol`・`InvalidHeader`・`Io` です。

### read_response_head_async
[コード例を見る](../../examples/System.Net.Http/Http1WireIo.md#read_response_head_async)

```rust
pub async fn read_response_head_async<R: AsyncRead>(
    stream: &mut R,
    read_buf: &mut Vec<u8>,
    request_method: HttpMethod,
    options: &Http1Options,
) -> HttpResult<HttpResponseHead>
```

[`read_response_head`](#read_response_head) の非同期版です。

* **引数：**
  * `stream: &mut R` — [`AsyncRead`](../System.IO/types/AsyncRead.md) 入力ストリーム
  * `read_buf: &mut Vec<u8>` — 作業用受信バッファ
  * `request_method: HttpMethod` — リクエストのメソッド
  * `options: &Http1Options` — 制限設定
* **戻り値：** `impl Future<Output = ` [`HttpResult<HttpResponseHead>`](./types/HttpError.md) `>`
* **境界挙動・エラー条件：** [`read_response_head`](#read_response_head) と同一です。

### read_response
[コード例を見る](../../examples/System.Net.Http/Http1WireIo.md#read_response)

```rust
pub fn read_response<R: Read>(
    stream: &mut R,
    read_buf: &mut Vec<u8>,
    request_method: HttpMethod,
    options: &Http1Options,
) -> HttpResult<(HttpResponseMessage, bool)>
```

[`read_response_head`](#read_response_head) でヘッダを受信したうえで、解決された [`BodyFraming`](./types/Http1Framing.md)（`Empty` / `ContentLength` / `Chunked` / `UntilEof`）に従ってボディ全体を同期受信し、`(レスポンスメッセージ, Keep-Alive 再利用可否)` のタプルを返します。

* **引数：**
  * `stream: &mut R` — 入力ストリーム
  * `read_buf: &mut Vec<u8>` — 作業用受信バッファ
  * `request_method: HttpMethod` — リクエストの [`HttpMethod`](./types/HttpMethod.md)
  * `options: &Http1Options` — ヘッダー・ボディの上限設定
* **戻り値：** [`HttpResult<(HttpResponseMessage, bool)>`](./types/HttpError.md)
* **エラー条件：**
  * ボディ長（またはデコード後のチャンク合計・EOF までの受信サイズ）が `options.max_response_body_bytes` を超える場合：[`HttpError::BodyTooLarge`](./types/HttpError.md)
  * チャンク構文不正・トレーラーサイズ超過・受信完了前の切断時は [`HttpError::InvalidProtocol`](./types/HttpError.md) / [`HttpError::HeadersTooLarge`](./types/HttpError.md) / [`HttpError::Io`](./types/HttpError.md) を返します。

### read_response_async
[コード例を見る](../../examples/System.Net.Http/Http1WireIo.md#read_response_async)

```rust
pub async fn read_response_async<R: AsyncRead>(
    stream: &mut R,
    read_buf: &mut Vec<u8>,
    request_method: HttpMethod,
    options: &Http1Options,
) -> HttpResult<(HttpResponseMessage, bool)>
```

[`read_response`](#read_response) の非同期版です。

* **引数：**
  * `stream: &mut R` — [`AsyncRead`](../System.IO/types/AsyncRead.md) 入力ストリーム
  * `read_buf: &mut Vec<u8>` — 作業用受信バッファ
  * `request_method: HttpMethod` — リクエストの [`HttpMethod`](./types/HttpMethod.md)
  * `options: &Http1Options` — ヘッダー・ボディの上限設定
* **戻り値：** `impl Future<Output = ` [`HttpResult<(HttpResponseMessage, bool)>`](./types/HttpError.md) `>`
* **エラー条件：** [`read_response`](#read_response) と同一です。

### write_request
[コード例を見る](../../examples/System.Net.Http/Http1WireIo.md#write_request)

```rust
pub fn write_request<W: Write>(
    stream: &mut W,
    request: &HttpRequestMessage,
    keep_alive: bool,
) -> HttpResult<()>
```

[`HttpRequestMessage`](./HttpRequestMessage.md) を HTTP/1.x ワイヤ形式へシリアライズし、ヘッダおよびボディ（[`HttpContent`](./HttpContent.md) または [`StreamContent`](./types/StreamContent.md)）を `stream` へ同期書き込みして `flush()` します。

* **引数：**
  * `stream: &mut W` — [`Write`](../System.IO/types/Write.md) を実装した出力ストリーム
  * `request: &HttpRequestMessage` — 送信するリクエストメッセージ
  * `keep_alive: bool` — `Connection` ヘッダー未指定時に `Connection: keep-alive`（`true`）または `Connection: close`（`false`）を補完するかどうか
* **戻り値：** [`HttpResult<()>`](./types/HttpError.md)
* **境界挙動・エラー条件：**
  * `Host`、`Content-Type`、`Content-Length` / `Transfer-Encoding: chunked`、`Connection` は未指定時のみ自動出力されます（`POST` / `PUT` でボディ未設定の場合は `Content-Length: 0` を出力）。
  * 固定長 [`StreamContent`](./types/StreamContent.md) に対して手動の `Content-Length` が矛盾する場合や `Transfer-Encoding: chunked` が併用された場合、あるいは長さ不明の `StreamContent` に `Content-Length` が指定された場合は [`HttpError::InvalidHeader`](./types/HttpError.md) を返します。
  * 固定長 `StreamContent` の実際の読み出しバイト数が宣言長より不足または超過した場合は [`HttpError::Io`](./types/HttpError.md)（`UnexpectedEof` / `InvalidData`）を返します。

### write_request_async
[コード例を見る](../../examples/System.Net.Http/Http1WireIo.md#write_request_async)

```rust
pub async fn write_request_async<W: AsyncWrite>(
    stream: &mut W,
    request: &HttpRequestMessage,
    keep_alive: bool,
) -> HttpResult<()>
```

[`write_request`](#write_request) の非同期版です。[`AsyncWrite`](../System.IO/types/AsyncWrite.md) 実装ストリームへヘッダとボディを非同期で書き込み、`flush_async()` します。[`StreamContent`](./types/StreamContent.md) が設定されている場合は 16 KiB 単位で同期 `Read` を [`Task::run`](../System.Threading/Task.md#run) にオフロードしながら逐次送信します。

* **引数：**
  * `stream: &mut W` — [`AsyncWrite`](../System.IO/types/AsyncWrite.md) を実装した出力ストリーム
  * `request: &HttpRequestMessage` — 送信するリクエストメッセージ
  * `keep_alive: bool` — `Connection` 自動補完フラグ
* **戻り値：** `impl Future<Output = ` [`HttpResult<()>`](./types/HttpError.md) `>`
* **エラー条件：** [`write_request`](#write_request) と同一です。

### write_response_head
[コード例を見る](../../examples/System.Net.Http/Http1WireIo.md#write_response_head)

```rust
pub fn write_response_head<W: Write>(
    stream: &mut W,
    head: &HttpResponseHead,
) -> HttpResult<()>
```

[`HttpResponseHead`](./types/Http1Framing.md) を HTTP/1.x レスポンスのステータス行とヘッダーブロックへ直列化し、`stream` へ同期書き込みして `flush()` します。

* **引数：**
  * `stream: &mut W` — [`Write`](../System.IO/types/Write.md) を実装した出力ストリーム
  * `head: &HttpResponseHead` — 送信するレスポンスヘッダ構造体
* **戻り値：** [`HttpResult<()>`](./types/HttpError.md)
* **境界挙動・エラー条件：**
  * `head.reason_phrase` に改行や制御文字が含まれる場合は [`HttpError::InvalidHeader`](./types/HttpError.md) を返します（空文字列の場合は `head.status_code.reason_phrase()` を自動補完します）。
  * `head.framing` に応じて `Content-Length` または `Transfer-Encoding: chunked` が未設定時のみ補完され、`head.keep_alive` に応じて `Connection` ヘッダー（`1xx` を除く）も補完されます。

### write_response_head_async
[コード例を見る](../../examples/System.Net.Http/Http1WireIo.md#write_response_head_async)

```rust
pub async fn write_response_head_async<W: AsyncWrite>(
    stream: &mut W,
    head: &HttpResponseHead,
) -> HttpResult<()>
```

[`write_response_head`](#write_response_head) の非同期版です。[`AsyncWrite`](../System.IO/types/AsyncWrite.md) ストリームへレスポンスヘッダを非同期送信して `flush_async()` します。

* **引数：**
  * `stream: &mut W` — [`AsyncWrite`](../System.IO/types/AsyncWrite.md) 出力ストリーム
  * `head: &HttpResponseHead` — 送信するレスポンスヘッダ構造体
* **戻り値：** `impl Future<Output = ` [`HttpResult<()>`](./types/HttpError.md) `>`
* **エラー条件：** [`write_response_head`](#write_response_head) と同一です。
