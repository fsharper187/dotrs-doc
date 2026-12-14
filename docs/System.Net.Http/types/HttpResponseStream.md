[仕様トップ](../../index.md) > [System.Net.Http](../index.md) > HttpResponseStream ｜ [この型のコード例一覧へ](../../../examples/System.Net.Http/types/HttpResponseStream.md)

# HttpResponseStream

[`HttpClient::send_streaming`](../HttpClient.md#send_streaming) / [`send_streaming_async`](../HttpClient.md#send_streaming_async) / [`get_stream`](../HttpClient.md#get_stream) 等がレスポンスヘッダ受信直後に返す、ボディ逐次読み出し専用のストリーミングレスポンス型です。[`Read`](../../System.IO/types/Read.md) および [`AsyncRead`](../../System.IO/types/AsyncRead.md) トレイトを実装しており、大容量レスポンスをメモリへ全展開せずに処理できます。

* **名前空間：** `dotrs::System::Net::Http`（`dotrs::prelude::HttpResponseStream` でも再公開）
* **対応する .NET 11 型：** `HttpResponseMessage` + `HttpCompletionOption.ResponseHeadersRead` 取得時のストリーム相当
* **必要な Cargo Feature：** `net`

```rust
pub struct HttpResponseStream { /* 内部フィールド非公開 */ }
```

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点**
> * **終端到達時の自動プール返却と途中破棄：** ボディを最後まで（`Ok(0)` まで）正常に読み終え、かつ Keep-Alive 条件を満たして未読先行バイトが残っていない場合は、その時点で即座に接続を [`HttpClient`](../HttpClient.md) のアイドルプールへ自動返却します。逆に、ボディの途中で `drop` された場合や読み取りエラー・キャンセルが発生した場合は接続を破棄してプールへ返却しません。
> * **ボディが空の応答での即時返却：** `204 No Content`・`304 Not Modified`・`HEAD` 応答・`Content-Length: 0` などボディが空の場合は、生成された時点で即座に接続をプールへ返却します。
> * **チャンク転送および登録済みデコーダの透過処理：** `Transfer-Encoding: chunked` のデフレームや [`HttpClientBuilder::register_content_decoder`](./HttpClientBuilder.md#register_content_decoder) で登録された `Content-Encoding` の逐次展開が [`read`](#read) / [`read_async`](#read_async) / [`read_with_token_async`](#read_with_token_async) の内部で透過的に行われます。展開パイプラインが有効な場合は `Http1Options::max_response_body_bytes` を超過すると `IoErrorKind::InvalidData` を返します（非圧縮のチャンク／固定長生ストリーム自体は任意長を読み出せます）。

---

## 実装トレイト一覧

| トレイト | 提供メソッド / 仕様 |
| :--- | :--- |
| `core::fmt::Debug` | `version`・`status_code`・`framing`・`keep_alive`・`aborted` をデバッグ出力します |
| [`Read`](../../System.IO/types/Read.md) | `read`（およびデフォルト実装 `read_exact`, `read_to_end`, `read_to_string`, `take`） |
| [`AsyncRead`](../../System.IO/types/AsyncRead.md) | `read_async`（およびデフォルト実装 `read_exact_async`, `read_to_end_async`, `read_to_string_async`） |

---

## メソッド一覧

### 固有メソッド

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `version` | `Version` | [`HttpVersion`](./HttpVersion.md) | レスポンスの HTTP プロトコルバージョンを返します（`const fn`） | [例](../../../examples/System.Net.Http/types/HttpResponseStream.md#version) |
| `status_code` | `StatusCode` | [`HttpStatusCode`](./HttpStatusCode.md) | HTTP ステータスコードを返します（`const fn`） | [例](../../../examples/System.Net.Http/types/HttpResponseStream.md#status_code) |
| `reason_phrase` | `ReasonPhrase` | `&str` | ステータス行の理由句文字列を返します | [例](../../../examples/System.Net.Http/types/HttpResponseStream.md#reason_phrase) |
| `headers` | `Headers` | [`&HttpHeaders`](../HttpHeaders.md) | レスポンスヘッダーへの参照を返します（`const fn`） | [例](../../../examples/System.Net.Http/types/HttpResponseStream.md#headers) |
| `framing` | 独自拡張 | [`BodyFraming`](./Http1Framing.md) | 解決されたボディフレーミング種別を返します（`const fn`） | [例](../../../examples/System.Net.Http/types/HttpResponseStream.md#framing) |
| `head` | 独自拡張 | [`&HttpResponseHead`](./Http1Framing.md) | 解析済みレスポンスヘッダ構造体全体への参照を返します（`const fn`） | [例](../../../examples/System.Net.Http/types/HttpResponseStream.md#head) |
| `content_length` | `Content.Headers.ContentLength` | [`HttpResult<Option<u64>>`](./HttpError.md) | レスポンスヘッダーの `Content-Length` を解析して返します | [例](../../../examples/System.Net.Http/types/HttpResponseStream.md#content_length) |
| `is_success_status_code` | `IsSuccessStatusCode` | `bool` | ステータスコードが `200..=299` かどうかを返します（`const fn`） | [例](../../../examples/System.Net.Http/types/HttpResponseStream.md#is_success_status_code) |
| `ensure_success_status_code` | `EnsureSuccessStatusCode` | [`HttpResult<&Self>`](./HttpError.md) | 2xx 以外の場合に `HttpError::StatusCode` を返します | [例](../../../examples/System.Net.Http/types/HttpResponseStream.md#ensure_success_status_code) |
| `read_with_token_async` | `Stream.ReadAsync(..., CancellationToken)` | [`IoResult<usize>`](../../System.IO/types/IoError.md) | キャンセルトークン監視付きで非同期読み取りを行います | [例](../../../examples/System.Net.Http/types/HttpResponseStream.md#read_with_token_async) |

### トレイト実装メソッド

| メソッド | 実装トレイト | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `read` | [`Read`](../../System.IO/types/Read.md) | [`IoResult<usize>`](../../System.IO/types/IoError.md) | レスポンスボディを同期で逐次読み取ります | [例](../../../examples/System.Net.Http/types/HttpResponseStream.md#read) |
| `read_async` | [`AsyncRead`](../../System.IO/types/AsyncRead.md) | [`IoResult<usize>`](../../System.IO/types/IoError.md) | レスポンスボディを非同期で逐次読み取ります | [例](../../../examples/System.Net.Http/types/HttpResponseStream.md#read_async) |

---

## メソッド詳細

### version
[コード例を見る](../../../examples/System.Net.Http/types/HttpResponseStream.md#version)

```rust
pub const fn version(&self) -> HttpVersion
```

レスポンスヘッダに格納された [`HttpVersion`](./HttpVersion.md) を返します。

* **引数：** なし
* **戻り値：** `HttpVersion`

### status_code
[コード例を見る](../../../examples/System.Net.Http/types/HttpResponseStream.md#status_code)

```rust
pub const fn status_code(&self) -> HttpStatusCode
```

レスポンスの [`HttpStatusCode`](./HttpStatusCode.md) を返します。

* **引数：** なし
* **戻り値：** `HttpStatusCode`

### reason_phrase
[コード例を見る](../../../examples/System.Net.Http/types/HttpResponseStream.md#reason_phrase)

```rust
pub fn reason_phrase(&self) -> &str
```

ステータス行の理由句文字列を返します。

* **引数：** なし
* **戻り値：** `&str`

### headers
[コード例を見る](../../../examples/System.Net.Http/types/HttpResponseStream.md#headers)

```rust
pub const fn headers(&self) -> &HttpHeaders
```

レスポンスの [`HttpHeaders`](../HttpHeaders.md) への不変参照を返します。

* **引数：** なし
* **戻り値：** `&HttpHeaders`
* **境界挙動：** 自動展開が適用された場合は `Content-Encoding` および `Content-Length` ヘッダーが除去された状態で参照されます。

### framing
[コード例を見る](../../../examples/System.Net.Http/types/HttpResponseStream.md#framing)

```rust
pub const fn framing(&self) -> BodyFraming
```

レスポンスヘッダから解決された [`BodyFraming`](./Http1Framing.md)（`Empty` / `ContentLength` / `Chunked` / `UntilEof`）を返します。

* **引数：** なし
* **戻り値：** `BodyFraming`

### head
[コード例を見る](../../../examples/System.Net.Http/types/HttpResponseStream.md#head)

```rust
pub const fn head(&self) -> &HttpResponseHead
```

受信済みの [`HttpResponseHead`](./Http1Framing.md) 全体への不変参照を返します。

* **引数：** なし
* **戻り値：** `&HttpResponseHead`

### content_length
[コード例を見る](../../../examples/System.Net.Http/types/HttpResponseStream.md#content_length)

```rust
pub fn content_length(&self) -> HttpResult<Option<u64>>
```

レスポンスヘッダーの `Content-Length` を [`HttpHeaders::content_length`](../HttpHeaders.md#content_length) で解析して返します。

* **引数：** なし
* **戻り値：** [`HttpResult<Option<u64>>`](./HttpError.md)
* **境界挙動：** 自動展開が有効化されたレスポンスでは生成時に `Content-Length` が除去されるため `Ok(None)` を返します。

### is_success_status_code
[コード例を見る](../../../examples/System.Net.Http/types/HttpResponseStream.md#is_success_status_code)

```rust
pub const fn is_success_status_code(&self) -> bool
```

ステータスコードが `200..=299` であるかを判定します。

* **引数：** なし
* **戻り値：** 成功範囲であれば `true`、それ以外は `false`

### ensure_success_status_code
[コード例を見る](../../../examples/System.Net.Http/types/HttpResponseStream.md#ensure_success_status_code)

```rust
pub fn ensure_success_status_code(&self) -> HttpResult<&Self>
```

ステータスコードが `200..=299` であれば `Ok(self)` を返し、それ以外であれば `Err(HttpError::StatusCode { status, reason })` を返します。

* **引数：** なし
* **戻り値：** [`HttpResult<&Self>`](./HttpError.md)
* **エラー条件：** 非 2xx ステータスの場合、[`HttpError::StatusCode`](./HttpError.md) を返します。

### read_with_token_async
[コード例を見る](../../../examples/System.Net.Http/types/HttpResponseStream.md#read_with_token_async)

```rust
pub async fn read_with_token_async(
    &mut self,
    buf: &mut [u8],
    token: &CancellationToken,
) -> IoResult<usize>
```

[`CancellationToken`](../../System.Threading/types/CancellationToken.md) を監視しながら非同期でレスポンスボディを `buf` へ読み取り、読み取ったバイト数を返します。ボディ終端に到達すると `Ok(0)` を返し、条件を満たしていれば接続を自動プール返却します。

* **引数：**
  * `buf: &mut [u8]` — 読み取ったデータの格納先スライス
  * `token: &CancellationToken` — 読み取り待機を中断するキャンセルトークン
* **戻り値：** `impl Future<Output = ` [`IoResult<usize>`](../../System.IO/types/IoError.md) `>`
* **境界挙動・エラー条件：**
  * `token` がキャンセルされた場合：内部接続を中断破棄（`aborted = true`）して [`IoErrorKind::OperationCanceled`](../../System.IO/types/IoError.md) を返します。以降の読み取り呼び出しは [`IoErrorKind::NotConnected`](../../System.IO/types/IoError.md) を返します。
  * `buf.is_empty()` の場合（未中断・未キャンセル時）：即座に `Ok(0)` を返します。
  * `Content-Length` やチャンク終端前の切断は [`IoErrorKind::UnexpectedEof`](../../System.IO/types/IoError.md)、デコーダの出力サイズ上限超過等は [`IoErrorKind::InvalidData`](../../System.IO/types/IoError.md) を返します。

### read
[コード例を見る](../../../examples/System.Net.Http/types/HttpResponseStream.md#read)

```rust
fn read(&mut self, buf: &mut [u8]) -> IoResult<usize>
```

[`Read::read`](../../System.IO/types/Read.md#read) の実装です。レスポンスボディ（必要に応じてチャンク復号および `ContentDecoder` 展開を伴う）を同期で読み取り、読み取ったバイト数を返します。終端到達時は `Ok(0)` を返します。

* **引数：**
  * `buf: &mut [u8]` — 格納先バッファ
* **戻り値：** [`IoResult<usize>`](../../System.IO/types/IoError.md)
* **境界挙動・エラー条件：** エラー発生時は内部接続を即座に中断破棄し、`UnexpectedEof`・`InvalidData`・`TimedOut` 等の [`IoError`](../../System.IO/types/IoError.md) を返します。

### read_async
[コード例を見る](../../../examples/System.Net.Http/types/HttpResponseStream.md#read_async)

```rust
async fn read_async(&mut self, buf: &mut [u8]) -> IoResult<usize>
```

[`AsyncRead::read_async`](../../System.IO/types/AsyncRead.md#read_async) の実装です。内部で `self.read_with_token_async(buf, &CancellationToken::none()).await` を呼び出して非同期読み取りを行います。

* **引数：**
  * `buf: &mut [u8]` — 格納先バッファ
* **戻り値：** `impl Future<Output = ` [`IoResult<usize>`](../../System.IO/types/IoError.md) `>`
* **エラー条件：** [`read_with_token_async`](#read_with_token_async) と同一です。
