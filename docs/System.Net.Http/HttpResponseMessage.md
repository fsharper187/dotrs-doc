[仕様トップ](../index.md) > [System.Net.Http](./index.md) > HttpResponseMessage ｜ [このクラスのコード例一覧へ](../../examples/System.Net.Http/HttpResponseMessage.md)

# HttpResponseMessage

HTTP/1.x レスポンスのバージョン・ステータスコード・理由句・[`HttpHeaders`](./HttpHeaders.md)・および一括受信済みのレスポンスボディ（[`HttpContent`](./HttpContent.md)）を保持する構造体です。

* **名前空間：** `dotrs::System::Net::Http`（`dotrs::prelude::HttpResponseMessage` でも再公開）
* **対応する .NET 11 型：** `System.Net.Http.HttpResponseMessage`
* **必要な Cargo Feature：** `net`（`json_value`・`json` は `json` Feature が必要）

```rust
#[derive(Clone, Debug)]
pub struct HttpResponseMessage { /* 内部フィールド非公開 */ }
```

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点**
> * **例外廃止と `ensure_success_status_code` の返却値：** .NET の `EnsureSuccessStatusCode()` は非 2xx 時に `HttpRequestException` をスローしますが、`dotrs` の [`ensure_success_status_code`](#ensure_success_status_code) は `HttpResult<&Self>` を返し、200〜299 以外の場合は `Err(HttpError::StatusCode { status, reason })` を返却します。
> * **同期アクセサでのボディ読み取り：** `HttpClient::send` / `get` 等が返す `HttpResponseMessage` はすでにボディ受信（および自動展開）を完了しているため、[`bytes`](#bytes)・[`text`](#text)・[`json`](#json) は追加の非同期待ちなしで即座に参照・解析できます。ヘッダ受信直後に逐次ストリーミング読み取りを行いたい場合は [`HttpResponseStream`](./types/HttpResponseStream.md) を利用してください。
> * **JSON 解析の組み込み：** `json` Feature 有効時は [`json_value`](#json_value) および [`json`](#json) メソッドを標準で備えています。

---

## 実装トレイト一覧

| トレイト | 挙動・仕様 |
| :--- | :--- |
| `Clone` | バージョン・ステータス・理由句・ヘッダー・`HttpContent` を複製します |
| `Debug` | レスポンスの各フィールドをデバッグ出力します |

---

## メソッド一覧

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `new` | `new HttpResponseMessage(statusCode)` | `Self` | 指定ステータスコードの空レスポンス（`HTTP/1.1`）を生成します | [例](../../examples/System.Net.Http/HttpResponseMessage.md#new) |
| `version` | `Version` | [`HttpVersion`](./types/HttpVersion.md) | レスポンスの HTTP プロトコルバージョンを返します（`const fn`） | [例](../../examples/System.Net.Http/HttpResponseMessage.md#version) |
| `status_code` | `StatusCode` | [`HttpStatusCode`](./types/HttpStatusCode.md) | HTTP ステータスコードを返します（`const fn`） | [例](../../examples/System.Net.Http/HttpResponseMessage.md#status_code) |
| `reason_phrase` | `ReasonPhrase` | `&str` | ステータス行の理由句文字列を返します | [例](../../examples/System.Net.Http/HttpResponseMessage.md#reason_phrase) |
| `headers` | `Headers` | [`&HttpHeaders`](./HttpHeaders.md) | レスポンスヘッダーへの不変参照を返します（`const fn`） | [例](../../examples/System.Net.Http/HttpResponseMessage.md#headers) |
| `headers_mut` | `Headers`（変更用） | [`&mut HttpHeaders`](./HttpHeaders.md) | レスポンスヘッダーへの可変参照を返します | [例](../../examples/System.Net.Http/HttpResponseMessage.md#headers_mut) |
| `content` | `Content` | [`&HttpContent`](./HttpContent.md) | レスポンスボディへの不変参照を返します（`const fn`） | [例](../../examples/System.Net.Http/HttpResponseMessage.md#content) |
| `into_content` | `Content`（所有権移動） | [`HttpContent`](./HttpContent.md) | レスポンスを消費して [`HttpContent`](./HttpContent.md) を取り出します | [例](../../examples/System.Net.Http/HttpResponseMessage.md#into_content) |
| `is_success_status_code` | `IsSuccessStatusCode` | `bool` | ステータスコードが `200..=299` かどうかを返します（`const fn`） | [例](../../examples/System.Net.Http/HttpResponseMessage.md#is_success_status_code) |
| `ensure_success_status_code` | `EnsureSuccessStatusCode` | [`HttpResult<&Self>`](./types/HttpError.md) | 2xx 以外の場合に `HttpError::StatusCode` を返します | [例](../../examples/System.Net.Http/HttpResponseMessage.md#ensure_success_status_code) |
| `bytes` | `Content.ReadAsByteArray` 相当 | `&[u8]` | レスポンスボディの生バイト列スライスを返します | [例](../../examples/System.Net.Http/HttpResponseMessage.md#bytes) |
| `text` | `Content.ReadAsString` 相当 | [`HttpResult<&str>`](./types/HttpError.md) | レスポンスボディを UTF-8 文字列として検証・参照します | [例](../../examples/System.Net.Http/HttpResponseMessage.md#text) |
| `json_value` | `Content.ReadFromJsonAsync<JsonNode>` 相当（要 `json`） | [`HttpResult<JsonValue>`](./types/HttpError.md) | レスポンスボディを [`JsonValue`](../System.Text.Json/JsonValue.md) として解析します | [例](../../examples/System.Net.Http/HttpResponseMessage.md#json_value) |
| `json` | `Content.ReadFromJsonAsync<T>` 相当（要 `json`） | [`HttpResult<T>`](./types/HttpError.md) | レスポンスボディを型 `T: JsonDeserialize` へデシリアライズします | [例](../../examples/System.Net.Http/HttpResponseMessage.md#json) |

---

## メソッド詳細

### new
[コード例を見る](../../examples/System.Net.Http/HttpResponseMessage.md#new)

```rust
pub fn new(status_code: HttpStatusCode) -> Self
```

指定された [`HttpStatusCode`](./types/HttpStatusCode.md) を持つ新しい `HttpResponseMessage` を生成します。`version` は `HttpVersion::HTTP_11`、`reason_phrase` は `status_code.reason_phrase()`、ヘッダーは空、ボディは `HttpContent::empty()` で初期化されます。

* **引数：**
  * `status_code: HttpStatusCode` — HTTP ステータスコード
* **戻り値：** 新しい `HttpResponseMessage`

### version
[コード例を見る](../../examples/System.Net.Http/HttpResponseMessage.md#version)

```rust
pub const fn version(&self) -> HttpVersion
```

レスポンスの HTTP プロトコルバージョン（[`HttpVersion`](./types/HttpVersion.md)）を返します。

* **引数：** なし
* **戻り値：** `HttpVersion`

### status_code
[コード例を見る](../../examples/System.Net.Http/HttpResponseMessage.md#status_code)

```rust
pub const fn status_code(&self) -> HttpStatusCode
```

レスポンスの [`HttpStatusCode`](./types/HttpStatusCode.md) を返します。

* **引数：** なし
* **戻り値：** `HttpStatusCode`

### reason_phrase
[コード例を見る](../../examples/System.Net.Http/HttpResponseMessage.md#reason_phrase)

```rust
pub fn reason_phrase(&self) -> &str
```

レスポンスのステータス行に含まれていた理由句（例：`"OK"`, `"Not Found"`）を返します。受信したステータス行に理由句が空だった場合は、ステータスコードの既定理由句が補完されます。

* **引数：** なし
* **戻り値：** 理由句文字列スライス（`&str`）

### headers
[コード例を見る](../../examples/System.Net.Http/HttpResponseMessage.md#headers)

```rust
pub const fn headers(&self) -> &HttpHeaders
```

レスポンスに含まれる [`HttpHeaders`](./HttpHeaders.md) への不変参照を返します。

* **引数：** なし
* **戻り値：** `&HttpHeaders`
* **境界挙動：** [`HttpClient`](./HttpClient.md) で自動展開（`auto_decompress = true`）が実行された場合、`Content-Encoding` と `Content-Length` ヘッダーは展開に合わせて除去されます。

### headers_mut
[コード例を見る](../../examples/System.Net.Http/HttpResponseMessage.md#headers_mut)

```rust
pub fn headers_mut(&mut self) -> &mut HttpHeaders
```

レスポンスの [`HttpHeaders`](./HttpHeaders.md) への可変参照を返します。

* **引数：** なし
* **戻り値：** `&mut HttpHeaders`

### content
[コード例を見る](../../examples/System.Net.Http/HttpResponseMessage.md#content)

```rust
pub const fn content(&self) -> &HttpContent
```

レスポンスボディを保持する [`HttpContent`](./HttpContent.md) への不変参照を返します。

* **引数：** なし
* **戻り値：** `&HttpContent`

### into_content
[コード例を見る](../../examples/System.Net.Http/HttpResponseMessage.md#into_content)

```rust
pub fn into_content(self) -> HttpContent
```

`HttpResponseMessage` を消費して、内部の [`HttpContent`](./HttpContent.md) をコピーなしで取り出します。

* **引数：** なし
* **戻り値：** `HttpContent`

### is_success_status_code
[コード例を見る](../../examples/System.Net.Http/HttpResponseMessage.md#is_success_status_code)

```rust
pub const fn is_success_status_code(&self) -> bool
```

`status_code` が成功範囲（`200..=299`）であるかを判定します。

* **引数：** なし
* **戻り値：** `200..=299` であれば `true`、それ以外は `false`

### ensure_success_status_code
[コード例を見る](../../examples/System.Net.Http/HttpResponseMessage.md#ensure_success_status_code)

```rust
pub fn ensure_success_status_code(&self) -> HttpResult<&Self>
```

ステータスコードが `200..=299` であることを検証し、成功していれば `Ok(self)`、それ以外のステータスコード（1xx / 3xx / 4xx / 5xx）であれば `Err(HttpError::StatusCode { status, reason })` を返します。

* **引数：** なし
* **戻り値：** [`HttpResult<&Self>`](./types/HttpError.md)
* **エラー条件：** `is_success_status_code() == false` の場合、[`HttpError::StatusCode`](./types/HttpError.md) を返します。

### bytes
[コード例を見る](../../examples/System.Net.Http/HttpResponseMessage.md#bytes)

```rust
pub fn bytes(&self) -> &[u8]
```

レスポンスボディのバイト列全体への参照を返します（`self.content().as_bytes()` のショートカット）。

* **引数：** なし
* **戻り値：** `&[u8]`

### text
[コード例を見る](../../examples/System.Net.Http/HttpResponseMessage.md#text)

```rust
pub fn text(&self) -> HttpResult<&str>
```

レスポンスボディを UTF-8 文字列スライスとして検証・参照します（`self.content().as_str()` のショートカット）。

* **引数：** なし
* **戻り値：** [`HttpResult<&str>`](./types/HttpError.md)
* **エラー条件：** ボディが有効な UTF-8 バイト列でない場合は [`HttpError::InvalidUtf8`](./types/HttpError.md) を返します。

### json_value
[コード例を見る](../../examples/System.Net.Http/HttpResponseMessage.md#json_value)

```rust
#[cfg(feature = "json")]
pub fn json_value(&self) -> HttpResult<JsonValue>
```

レスポンスボディを [`HttpContent::parse_json`](./HttpContent.md#parse_json) によって動的 [`JsonValue`](../System.Text.Json/JsonValue.md) として解析します。

* **必要な Feature：** `json`
* **引数：** なし
* **戻り値：** [`HttpResult<JsonValue>`](./types/HttpError.md)
* **エラー条件：** UTF-8 不正時は [`HttpError::InvalidUtf8`](./types/HttpError.md)、JSON 解析失敗時は [`HttpError::Json`](./types/HttpError.md) を返します。

### json
[コード例を見る](../../examples/System.Net.Http/HttpResponseMessage.md#json)

```rust
#[cfg(feature = "json")]
pub fn json<T: JsonDeserialize>(&self) -> HttpResult<T>
```

レスポンスボディを [`HttpContent::deserialize_json`](./HttpContent.md#deserialize_json) によって型 `T` へデシリアライズします。

* **必要な Feature：** `json`
* **引数：** なし
* **戻り値：** [`HttpResult<T>`](./types/HttpError.md)
* **エラー条件：** UTF-8 不正時は [`HttpError::InvalidUtf8`](./types/HttpError.md)、JSON 解析・型変換失敗時は [`HttpError::Json`](./types/HttpError.md) を返します。
