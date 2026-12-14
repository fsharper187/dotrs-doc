[仕様トップ](../../index.md) > [System.Net.Http](../index.md) > Http1Framing ｜ [この型のコード例一覧へ](../../../examples/System.Net.Http/types/Http1Framing.md)

# Http1Framing (`Http1Options`, `BodyFraming`, `HttpRequestHead`, `HttpResponseHead`)

HTTP/1.x ワイヤプロトコル層のサイズ上限設定 [`Http1Options`](#http1options)、ボディフレーミング種別 [`BodyFraming`](#bodyframing)、解析済みリクエストヘッダ [`HttpRequestHead`](#httprequesthead)、および解析済みレスポンスヘッダ [`HttpResponseHead`](#httpresponsehead) の 4 型を収録しています。[`HttpClient`](../HttpClient.md) のオプション設定・[`HttpResponseStream`](./HttpResponseStream.md) の状態取得・低レベル HTTP/1.x ワイヤ入出力関数群で共用されます。

* **名前空間：** `dotrs::System::Net::Http`
* **対応する .NET 11 型：** `SocketsHttpHandler.MaxResponseHeadersLength` / `HttpClient.MaxResponseContentBufferSize`（`Http1Options`）、および低レベル HTTP/1.x ヘッダー・フレーミング表現（`dotrs` 独自拡張）
* **必要な Cargo Feature：** `net`

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点**
> * **バイト単位の統合制限設定（`Http1Options`）：** .NET では `MaxResponseHeadersLength`（KiB 単位）や `MaxResponseContentBufferSize` 等が別々のプロパティに分散していますが、`dotrs` ではヘッダー最大バイト数（既定 64 KiB）とボディ最大バイト数（既定 64 MiB）を `Http1Options` にまとめて保持し、[`HttpClient`](../HttpClient.md) と低レベル HTTP/1.x 関数群の双方で共用します。
> * **RFC 9112 準拠のフレーミング表現（`BodyFraming`）：** `Transfer-Encoding: chunked` と `Content-Length` の同時指定はヘッダー解析段階で `HttpError::InvalidProtocol` として拒否され、101 以外の 1xx 中間応答（`100 Continue` 等）は応答ヘッダー読み取り時に自動スキップされます。
> * **サーバー・テストサーバー共用のリクエスト／レスポンス先頭構造体：** `HttpRequestHead` と `HttpResponseHead` はクライアント受信だけでなく、軽量 HTTP サーバーやテストハーネスの応答生成（`HttpResponseHead::new` ＋ `write_response_head`）にも直接利用できます。

## Http1Options

```rust
#[derive(Clone, Copy, Debug)]
pub struct Http1Options {
    pub max_response_headers_bytes: usize,
    pub max_response_body_bytes: usize,
}
```

HTTP/1.1 送受信におけるヘッダーおよびボディの最大サイズ上限を設定する構造体です。`Default::default()` は `Http1Options::new()` を返します。

### Http1Options のフィールド一覧

| フィールド | 型 | 既定値 | 説明 |
| :--- | :--- | :--- | :--- |
| `max_response_headers_bytes` | `usize` | `64 * 1024`（64 KiB） | ヘッダーブロック（およびチャンク終端トレーラー）の最大許容バイト数 |
| `max_response_body_bytes` | `usize` | `64 * 1024 * 1024`（64 MiB） | 一括受信ボディおよび [`ContentDecoder`](./ContentDecoder.md) 展開後ボディの最大許容バイト数 |

### Http1Options の実装トレイト

* `Clone`, `Copy`, `Debug`
* `Default` — `Http1Options::new()` を返します。

### Http1Options のメソッド一覧

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `http1options_new` (`Http1Options::new`) | 独自拡張 | `Self` | 既定値（ヘッダー 64 KiB、ボディ 64 MiB）で生成します | [例](../../../examples/System.Net.Http/types/Http1Framing.md#http1options_new) |
| `http1options_with_max_headers_bytes` (`Http1Options::with_max_headers_bytes`) | `MaxResponseHeadersLength` 相当 | `Self` | ヘッダー最大バイト数を設定します | [例](../../../examples/System.Net.Http/types/Http1Framing.md#http1options_with_max_headers_bytes) |
| `http1options_with_max_body_bytes` (`Http1Options::with_max_body_bytes`) | `MaxResponseContentBufferSize` 相当 | `Self` | ボディ最大バイト数を設定します | [例](../../../examples/System.Net.Http/types/Http1Framing.md#http1options_with_max_body_bytes) |

## BodyFraming

[コード例を見る](../../../examples/System.Net.Http/types/Http1Framing.md#bodyframing_usage)

```rust
#[derive(Clone, Copy, Debug, PartialEq, Eq)]
pub enum BodyFraming {
    Empty,
    ContentLength(u64),
    Chunked,
    UntilEof,
}
```

HTTP/1.x メッセージボディの終端判定方法（フレーミング種別）を表す列挙型です。

### BodyFraming のバリアント一覧

| バリアント | ペイロード | 主な適用条件 |
| :--- | :--- | :--- |
| `Empty` | なし | `HEAD` 応答、1xx・204・304 応答、101 / 成功 `CONNECT` 応答、`Content-Length` / `Transfer-Encoding` 無しのリクエスト |
| `ContentLength` | `u64` | `Content-Length` ヘッダーによる固定長ボディ |
| `Chunked` | なし | `Transfer-Encoding: chunked` によるチャンク形式ボディ |
| `UntilEof` | なし | `Content-Length` も `Transfer-Encoding` も含まないレスポンス（接続クローズまで読み取り、Keep-Alive 不可） |

### BodyFraming の実装トレイト

* `Clone`, `Copy`, `Debug`, `PartialEq`, `Eq`

## HttpRequestHead

[コード例を見る](../../../examples/System.Net.Http/types/Http1Framing.md#httprequesthead_usage)

```rust
#[derive(Clone, Debug)]
pub struct HttpRequestHead {
    pub method: HttpMethod,
    pub raw_target: String,
    pub version: HttpVersion,
    pub headers: HttpHeaders,
    pub framing: BodyFraming,
    pub keep_alive: bool,
}
```

`read_request_head` / `read_request_head_async` によって解析された HTTP/1.x リクエスト先頭情報を保持する構造体です。

### HttpRequestHead のフィールド一覧

| フィールド | 型 | 説明 |
| :--- | :--- | :--- |
| `method` | [`HttpMethod`](./HttpMethod.md) | リクエストメソッド（`GET`, `POST` 等） |
| `raw_target` | `String` | リクエスト行のリクエストターゲット生文字列（例: `"/api/items?page=1"`） |
| `version` | [`HttpVersion`](./HttpVersion.md) | 解析された HTTP バージョン（`HTTP_10` または `HTTP_11`） |
| `headers` | [`HttpHeaders`](../HttpHeaders.md) | 解析済みリクエストヘッダーコレクション |
| `framing` | [`BodyFraming`](#bodyframing) | RFC 9112 に従い決定されたリクエストボディのフレーミング種別 |
| `keep_alive` | `bool` | メッセージ完了後に接続の再利用（Keep-Alive）が可能か |

### HttpRequestHead の実装トレイト

* `Clone`, `Debug`

## HttpResponseHead

```rust
#[derive(Clone, Debug)]
pub struct HttpResponseHead {
    pub version: HttpVersion,
    pub status_code: HttpStatusCode,
    pub reason_phrase: String,
    pub headers: HttpHeaders,
    pub framing: BodyFraming,
    pub keep_alive: bool,
}
```

`read_response_head` / `read_response_head_async` で解析された HTTP/1.x レスポンスヘッダ、および `write_response_head` / `write_response_head_async` で送信するレスポンスヘッダを表す構造体です。

### HttpResponseHead のフィールド一覧

| フィールド | 型 | 既定値（`new` 時） | 説明 |
| :--- | :--- | :--- | :--- |
| `version` | [`HttpVersion`](./HttpVersion.md) | `HttpVersion::HTTP_11` | HTTP プロトコルバージョン |
| `status_code` | [`HttpStatusCode`](./HttpStatusCode.md) | 引数 `status_code` | レスポンスステータスコード |
| `reason_phrase` | `String` | `status_code.reason_phrase()` | ステータス行の理由句 |
| `headers` | [`HttpHeaders`](../HttpHeaders.md) | `HttpHeaders::new()` | レスポンスヘッダーコレクション |
| `framing` | [`BodyFraming`](#bodyframing) | `BodyFraming::Empty` | レスポンスボディのフレーミング種別（`write_response_head` 時は対応ヘッダーを自動補完） |
| `keep_alive` | `bool` | `true` | Keep-Alive 接続再利用の可否（`false` かつ `Connection` 未設定時は `Connection: close` を出力） |

### HttpResponseHead の実装トレイト

* `Clone`, `Debug`

### HttpResponseHead のメソッド一覧

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `httpresponsehead_new` (`HttpResponseHead::new`) | 独自拡張 | `Self` | 指定ステータスコードの既定 HTTP/1.1 レスポンスヘッダを生成します | [例](../../../examples/System.Net.Http/types/Http1Framing.md#httpresponsehead_new) |

## メソッド詳細

### http1options_new
[コード例を見る](../../../examples/System.Net.Http/types/Http1Framing.md#http1options_new)

```rust
pub const fn new() -> Self
```

既定の上限値（`max_response_headers_bytes = 64 * 1024`、`max_response_body_bytes = 64 * 1024 * 1024`）を持つ `Http1Options` を生成します。

* **引数：** なし
* **戻り値：** 既定設定の `Http1Options`

### http1options_with_max_headers_bytes
[コード例を見る](../../../examples/System.Net.Http/types/Http1Framing.md#http1options_with_max_headers_bytes)

```rust
pub const fn with_max_headers_bytes(mut self, max_bytes: usize) -> Self
```

ヘッダーブロックおよびチャンク終端トレーラーの最大許容バイト数を設定して自身を返します。超過時は `HttpError::HeadersTooLarge` を返します。

* **引数：**
  * `max_bytes: usize` — ヘッダー最大バイト数
* **戻り値：** 更新後の `Http1Options`

### http1options_with_max_body_bytes
[コード例を見る](../../../examples/System.Net.Http/types/Http1Framing.md#http1options_with_max_body_bytes)

```rust
pub const fn with_max_body_bytes(mut self, max_bytes: usize) -> Self
```

一括受信ボディおよび圧縮展開後ボディの最大許容バイト数を設定して自身を返します。超過時は `HttpError::BodyTooLarge`（ストリーミング展開時は `IoErrorKind::InvalidData`）を返します。

* **引数：**
  * `max_bytes: usize` — ボディ最大バイト数
* **戻り値：** 更新後の `Http1Options`

### httpresponsehead_new
[コード例を見る](../../../examples/System.Net.Http/types/Http1Framing.md#httpresponsehead_new)

```rust
pub fn new(status_code: HttpStatusCode) -> Self
```

指定した [`HttpStatusCode`](./HttpStatusCode.md) に対して、`HTTP/1.1`・標準理由句・空ヘッダー・`BodyFraming::Empty`・`keep_alive: true` を設定した `HttpResponseHead` を生成します。

* **引数：**
  * `status_code: HttpStatusCode` — レスポンスのステータスコード
* **戻り値：** 初期化された `HttpResponseHead`
