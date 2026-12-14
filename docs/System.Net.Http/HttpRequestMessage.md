[仕様トップ](../index.md) > [System.Net.Http](./index.md) > HttpRequestMessage ｜ [このクラスのコード例一覧へ](../../examples/System.Net.Http/HttpRequestMessage.md)

# HttpRequestMessage

HTTP リクエストのメソッド・送信先 [`Uri`](../System/Uri.md)・HTTP バージョン・[`HttpHeaders`](./HttpHeaders.md)・およびリクエストボディ（[`HttpContent`](./HttpContent.md) または [`StreamContent`](./types/StreamContent.md)）を保持するメッセージ構造体です。ビルダー風のチェーンメソッドと可変アクセサの双方を備えています。

* **名前空間：** `dotrs::System::Net::Http`（`dotrs::prelude::HttpRequestMessage` でも再公開）
* **対応する .NET 11 型：** `System.Net.Http.HttpRequestMessage`
* **必要な Cargo Feature：** `net`（`with_json`・`post_json`・`put_json` は `json` Feature が必要）

```rust
#[derive(Clone, Debug)]
pub struct HttpRequestMessage { /* 内部フィールド非公開 */ }
```

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点**
> * **インメモリボディとストリームボディの排他保持：** [`with_content`](#with_content) を呼ぶと `stream_content` が自動的に `None` へクリアされ、[`with_stream_content`](#with_stream_content) を呼ぶと `content` が自動的に `None` へクリアされます。[`with_multipart`](#with_multipart) はストリームパートの有無を自動判定し、含まない場合は [`HttpContent`](./HttpContent.md)、含む場合は [`StreamContent`](./types/StreamContent.md) として設定します。
> * **絶対 URI 前提の構築と [`HttpClient::new_request`](./HttpClient.md#new_request)：** `HttpRequestMessage::get` / `post` / `put` / `delete` / `post_json` / `put_json` は絶対 URI 文字列を受け取ります。[`HttpClient`](./HttpClient.md) の `base_address` を基準に相対パスで組み立てる場合は [`HttpClient::new_request`](./HttpClient.md#new_request) を使用してください。
> * **例外廃止と `HttpResult` 返却：** URI パース失敗やヘッダー制御文字検証失敗（CRLF インジェクション等）は [`HttpResult`](./types/HttpError.md) として返却されます。
> * **自動補完ヘッダー：** [`HttpClient`](./HttpClient.md) や [`write_request`](./Http1WireIo.md#write_request) で送信する際、`Host`、`Content-Type`、`Content-Length` / `Transfer-Encoding: chunked`、`Connection` ヘッダーが未指定であればリクエスト内容に応じて自動設定されます。

---

## 実装トレイト一覧

| トレイト | 挙動・仕様 |
| :--- | :--- |
| `Clone` | メソッド・URI・バージョン・ヘッダー・`content`・`stream_content`（内部 `Arc` 共有）を複製します |
| `Debug` | リクエストの各構成要素をデバッグ出力します |

---

## メソッド一覧

### 生成・メソッド別ファクトリ

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `new` | `new HttpRequestMessage(method, uri)` | `Self` | メソッドと解析済み [`Uri`](../System/Uri.md) から生成します（`const fn`） | [例](../../examples/System.Net.Http/HttpRequestMessage.md#new) |
| `get` | `new HttpRequestMessage(HttpMethod.Get, uri)` | [`HttpResult<Self>`](./types/HttpError.md) | 文字列 URI を解析して `GET` リクエストを生成します | [例](../../examples/System.Net.Http/HttpRequestMessage.md#get) |
| `post` | `new HttpRequestMessage(HttpMethod.Post, uri)` | [`HttpResult<Self>`](./types/HttpError.md) | 文字列 URI と [`HttpContent`](./HttpContent.md) で `POST` リクエストを生成します | [例](../../examples/System.Net.Http/HttpRequestMessage.md#post) |
| `put` | `new HttpRequestMessage(HttpMethod.Put, uri)` | [`HttpResult<Self>`](./types/HttpError.md) | 文字列 URI と [`HttpContent`](./HttpContent.md) で `PUT` リクエストを生成します | [例](../../examples/System.Net.Http/HttpRequestMessage.md#put) |
| `delete` | `new HttpRequestMessage(HttpMethod.Delete, uri)` | [`HttpResult<Self>`](./types/HttpError.md) | 文字列 URI を解析して `DELETE` リクエストを生成します | [例](../../examples/System.Net.Http/HttpRequestMessage.md#delete) |
| `post_json` | 独自拡張（要 `json`） | [`HttpResult<Self>`](./types/HttpError.md) | 値を JSON 直列化して `POST` リクエストを生成します | [例](../../examples/System.Net.Http/HttpRequestMessage.md#post_json) |
| `put_json` | 独自拡張（要 `json`） | [`HttpResult<Self>`](./types/HttpError.md) | 値を JSON 直列化して `PUT` リクエストを生成します | [例](../../examples/System.Net.Http/HttpRequestMessage.md#put_json) |

### チェーン設定メソッド

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `with_version` | `Version` 設定相当 | `Self` | 送信に使用する [`HttpVersion`](./types/HttpVersion.md) を設定します | [例](../../examples/System.Net.Http/HttpRequestMessage.md#with_version) |
| `with_header` | `Headers.Add` / 置換設定相当 | [`HttpResult<Self>`](./types/HttpError.md) | 指定ヘッダーを [`HttpHeaders::set`](./HttpHeaders.md#set) で設定します | [例](../../examples/System.Net.Http/HttpRequestMessage.md#with_header) |
| `with_basic_auth` | `Headers.Authorization` 設定相当 | [`HttpResult<Self>`](./types/HttpError.md) | `Authorization: Basic ...` ヘッダーを設定します | [例](../../examples/System.Net.Http/HttpRequestMessage.md#with_basic_auth) |
| `with_bearer_auth` | `Headers.Authorization` 設定相当 | [`HttpResult<Self>`](./types/HttpError.md) | `Authorization: Bearer ...` ヘッダーを設定します | [例](../../examples/System.Net.Http/HttpRequestMessage.md#with_bearer_auth) |
| `with_content` | `Content` 設定相当 | `Self` | インメモリボディ [`HttpContent`](./HttpContent.md) を設定します | [例](../../examples/System.Net.Http/HttpRequestMessage.md#with_content) |
| `with_stream_content` | `Content` 設定相当（ストリーム） | `Self` | ストリーミングボディ [`StreamContent`](./types/StreamContent.md) を設定します | [例](../../examples/System.Net.Http/HttpRequestMessage.md#with_stream_content) |
| `with_multipart` | `Content` 設定相当（マルチパート） | [`HttpResult<Self>`](./types/HttpError.md) | [`MultipartFormDataContent`](./MultipartFormDataContent.md) を最適な形式でボディ設定します | [例](../../examples/System.Net.Http/HttpRequestMessage.md#with_multipart) |
| `with_json` | 独自拡張（要 `json`） | [`HttpResult<Self>`](./types/HttpError.md) | 値を JSON 直列化して [`HttpContent`](./HttpContent.md) として設定します | [例](../../examples/System.Net.Http/HttpRequestMessage.md#with_json) |

### 参照・可変アクセサ

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `method` | `Method` (get) | [`HttpMethod`](./types/HttpMethod.md) | 設定されている HTTP メソッドを返します（`const fn`） | [例](../../examples/System.Net.Http/HttpRequestMessage.md#method) |
| `set_method` | `Method` (set) | `()` | HTTP メソッドを変更します | [例](../../examples/System.Net.Http/HttpRequestMessage.md#set_method) |
| `uri` | `RequestUri` (get) | [`&Uri`](../System/Uri.md) | 送信先 URI への参照を返します（`const fn`） | [例](../../examples/System.Net.Http/HttpRequestMessage.md#uri) |
| `set_uri` | `RequestUri` (set) | `()` | 送信先 URI を変更します | [例](../../examples/System.Net.Http/HttpRequestMessage.md#set_uri) |
| `version` | `Version` (get) | [`HttpVersion`](./types/HttpVersion.md) | 設定されている HTTP バージョンを返します（`const fn`） | [例](../../examples/System.Net.Http/HttpRequestMessage.md#version) |
| `headers` | `Headers` (get) | [`&HttpHeaders`](./HttpHeaders.md) | リクエストヘッダーへの不変参照を返します（`const fn`） | [例](../../examples/System.Net.Http/HttpRequestMessage.md#headers) |
| `headers_mut` | `Headers` (変更用) | [`&mut HttpHeaders`](./HttpHeaders.md) | リクエストヘッダーへの可変参照を返します | [例](../../examples/System.Net.Http/HttpRequestMessage.md#headers_mut) |
| `content` | `Content` (get) | `Option<&HttpContent>` | インメモリボディへの不変参照を返します（`const fn`） | [例](../../examples/System.Net.Http/HttpRequestMessage.md#content) |
| `content_mut` | `Content` (変更用) | `&mut Option<HttpContent>` | インメモリボディスロットへの可変参照を返します | [例](../../examples/System.Net.Http/HttpRequestMessage.md#content_mut) |
| `stream_content` | 独自拡張 | `Option<&StreamContent>` | ストリーミングボディへの不変参照を返します（`const fn`） | [例](../../examples/System.Net.Http/HttpRequestMessage.md#stream_content) |
| `stream_content_mut` | 独自拡張 | `&mut Option<StreamContent>` | ストリーミングボディスロットへの可変参照を返します | [例](../../examples/System.Net.Http/HttpRequestMessage.md#stream_content_mut) |

---

## メソッド詳細

### new
[コード例を見る](../../examples/System.Net.Http/HttpRequestMessage.md#new)

```rust
pub const fn new(method: HttpMethod, uri: Uri) -> Self
```

指定された [`HttpMethod`](./types/HttpMethod.md) と [`Uri`](../System/Uri.md) から新しい `HttpRequestMessage` を生成します。既定の HTTP バージョンは [`HttpVersion::HTTP_11`](./types/HttpVersion.md)、ヘッダーは空、ボディは未設定（`None`）です。

* **引数：**
  * `method: HttpMethod` — HTTP リクエストメソッド
  * `uri: Uri` — 解析済みの絶対 URI
* **戻り値：** 新しい `HttpRequestMessage`

### get
[コード例を見る](../../examples/System.Net.Http/HttpRequestMessage.md#get)

```rust
pub fn get(uri: &str) -> HttpResult<Self>
```

URI 文字列を [`Uri::parse`](../System/Uri.md#parse) で解析し、`HttpMethod::Get` の `HttpRequestMessage` を生成します。

* **引数：**
  * `uri: &str` — 絶対 URI 文字列
* **戻り値：** [`HttpResult<Self>`](./types/HttpError.md)
* **エラー条件：** URI 解析に失敗した場合は [`HttpError::InvalidUri`](./types/HttpError.md) を返します。

### post
[コード例を見る](../../examples/System.Net.Http/HttpRequestMessage.md#post)

```rust
pub fn post(uri: &str, content: HttpContent) -> HttpResult<Self>
```

URI 文字列を解析し、指定された [`HttpContent`](./HttpContent.md) を持つ `HttpMethod::Post` の `HttpRequestMessage` を生成します。

* **引数：**
  * `uri: &str` — 絶対 URI 文字列
  * `content: HttpContent` — 送信するインメモリボディ
* **戻り値：** [`HttpResult<Self>`](./types/HttpError.md)
* **エラー条件：** URI 解析に失敗した場合は [`HttpError::InvalidUri`](./types/HttpError.md) を返します。

### put
[コード例を見る](../../examples/System.Net.Http/HttpRequestMessage.md#put)

```rust
pub fn put(uri: &str, content: HttpContent) -> HttpResult<Self>
```

URI 文字列を解析し、指定された [`HttpContent`](./HttpContent.md) を持つ `HttpMethod::Put` の `HttpRequestMessage` を生成します。

* **引数：**
  * `uri: &str` — 絶対 URI 文字列
  * `content: HttpContent` — 送信するインメモリボディ
* **戻り値：** [`HttpResult<Self>`](./types/HttpError.md)
* **エラー条件：** URI 解析に失敗した場合は [`HttpError::InvalidUri`](./types/HttpError.md) を返します。

### delete
[コード例を見る](../../examples/System.Net.Http/HttpRequestMessage.md#delete)

```rust
pub fn delete(uri: &str) -> HttpResult<Self>
```

URI 文字列を解析し、`HttpMethod::Delete` の `HttpRequestMessage` を生成します。

* **引数：**
  * `uri: &str` — 絶対 URI 文字列
* **戻り値：** [`HttpResult<Self>`](./types/HttpError.md)
* **エラー条件：** URI 解析に失敗した場合は [`HttpError::InvalidUri`](./types/HttpError.md) を返します。

### with_version
[コード例を見る](../../examples/System.Net.Http/HttpRequestMessage.md#with_version)

```rust
pub fn with_version(mut self, version: HttpVersion) -> Self
```

リクエストラインに出力する HTTP プロトコルバージョン（`HTTP/1.0` や `HTTP/1.1`）を変更して `self` を返します。

* **引数：**
  * `version: HttpVersion` — 設定する [`HttpVersion`](./types/HttpVersion.md)
* **戻り値：** 更新された `HttpRequestMessage`

### with_header
[コード例を見る](../../examples/System.Net.Http/HttpRequestMessage.md#with_header)

```rust
pub fn with_header(mut self, name: &str, value: &str) -> HttpResult<Self>
```

[`HttpHeaders::set`](./HttpHeaders.md#set) を呼び出してリクエストヘッダーを設定（既存同名ヘッダーは上書き）し、`self` を返します。複数値のヘッダーを追加したい場合は [`headers_mut`](#headers_mut) から [`try_add`](./HttpHeaders.md#try_add) を使用してください。

* **引数：**
  * `name: &str` — ヘッダー名
  * `value: &str` — ヘッダー値
* **戻り値：** [`HttpResult<Self>`](./types/HttpError.md)
* **エラー条件：** ヘッダー名またはヘッダー値が不正な場合は [`HttpError::InvalidHeader`](./types/HttpError.md) を返します。

### with_basic_auth
[コード例を見る](../../examples/System.Net.Http/HttpRequestMessage.md#with_basic_auth)

```rust
pub fn with_basic_auth(mut self, username: &str, password: &str) -> HttpResult<Self>
```

[`HttpHeaders::set_basic_auth`](./HttpHeaders.md#set_basic_auth) を呼び出して `Authorization: Basic <base64>` ヘッダーを設定します。

* **引数：**
  * `username: &str` — ユーザー名（`:` や制御文字不可）
  * `password: &str` — パスワード（制御文字不可）
* **戻り値：** [`HttpResult<Self>`](./types/HttpError.md)
* **エラー条件：** `username` に `:` が含まれる場合や、制御文字が含まれる場合は [`HttpError::InvalidHeader`](./types/HttpError.md) を返します。

### with_bearer_auth
[コード例を見る](../../examples/System.Net.Http/HttpRequestMessage.md#with_bearer_auth)

```rust
pub fn with_bearer_auth(mut self, token: &str) -> HttpResult<Self>
```

[`HttpHeaders::set_bearer_auth`](./HttpHeaders.md#set_bearer_auth) を呼び出して `Authorization: Bearer <token>` ヘッダーを設定します。

* **引数：**
  * `token: &str` — Bearer トークン文字列
* **戻り値：** [`HttpResult<Self>`](./types/HttpError.md)
* **エラー条件：** `token` が空または空白・制御文字を含む場合は [`HttpError::InvalidHeader`](./types/HttpError.md) を返します。

### with_content
[コード例を見る](../../examples/System.Net.Http/HttpRequestMessage.md#with_content)

```rust
pub fn with_content(mut self, content: HttpContent) -> Self
```

インメモリのリクエストボディとして [`HttpContent`](./HttpContent.md) を設定します。

* **引数：**
  * `content: HttpContent` — 設定するインメモリボディ
* **戻り値：** 更新された `HttpRequestMessage`
* **境界挙動：** 以前に [`with_stream_content`](#with_stream_content) で設定されていた `stream_content` は自動的に `None` へクリアされます。

### with_stream_content
[コード例を見る](../../examples/System.Net.Http/HttpRequestMessage.md#with_stream_content)

```rust
pub fn with_stream_content(mut self, stream: StreamContent) -> Self
```

ストリーミング送信用のリクエストボディとして [`StreamContent`](./types/StreamContent.md) を設定します。

* **引数：**
  * `stream: StreamContent` — 設定するストリーミングボディ
* **戻り値：** 更新された `HttpRequestMessage`
* **境界挙動：** 以前に [`with_content`](#with_content) で設定されていた `content` は自動的に `None` へクリアされます。

### with_multipart
[コード例を見る](../../examples/System.Net.Http/HttpRequestMessage.md#with_multipart)

```rust
pub fn with_multipart(self, multipart: MultipartFormDataContent) -> HttpResult<Self>
```

[`MultipartFormDataContent`](./MultipartFormDataContent.md) をリクエストボディとして設定します。

* **引数：**
  * `multipart: MultipartFormDataContent` — 構築済みのマルチパートフォームコンテナ
* **戻り値：** [`HttpResult<Self>`](./types/HttpError.md)
* **境界挙動：**
  * `multipart` に [`StreamContent`](./types/StreamContent.md) パートが含まれる場合は [`into_stream_content`](./MultipartFormDataContent.md#into_stream_content) を呼び出して [`with_stream_content`](#with_stream_content) で設定します。
  * ストリームパートを含まない場合は [`into_http_content`](./MultipartFormDataContent.md#into_http_content) を呼び出して [`with_content`](#with_content) で設定します。
* **エラー条件：** インメモリ変換時に合計サイズが `usize` を超える場合は [`HttpError::Io`](./types/HttpError.md) を返します。

### with_json
[コード例を見る](../../examples/System.Net.Http/HttpRequestMessage.md#with_json)

```rust
#[cfg(feature = "json")]
pub fn with_json<T: JsonSerialize + ?Sized>(self, value: &T) -> HttpResult<Self>
```

`value` を [`HttpContent::from_json`](./HttpContent.md#from_json) でシリアライズし、[`with_content`](#with_content) でリクエストボディに設定します。

* **必要な Feature：** `json`
* **引数：**
  * `value: &T` — [`JsonSerialize`](../System.Text.Json/types/JsonTraits.md) を実装した送信データ
* **戻り値：** [`HttpResult<Self>`](./types/HttpError.md)
* **エラー条件：** JSON シリアライズ失敗時は [`HttpError::Json`](./types/HttpError.md) を返します。

### post_json
[コード例を見る](../../examples/System.Net.Http/HttpRequestMessage.md#post_json)

```rust
#[cfg(feature = "json")]
pub fn post_json<T: JsonSerialize + ?Sized>(uri: &str, value: &T) -> HttpResult<Self>
```

`value` を JSON シリアライズし、指定 URI への `POST` リクエストを生成します。

* **必要な Feature：** `json`
* **引数：**
  * `uri: &str` — 絶対 URI 文字列
  * `value: &T` — JSON へシリアライズする値
* **戻り値：** [`HttpResult<Self>`](./types/HttpError.md)
* **エラー条件：** JSON シリアライズ失敗時は [`HttpError::Json`](./types/HttpError.md)、URI 解析失敗時は [`HttpError::InvalidUri`](./types/HttpError.md) を返します。

### put_json
[コード例を見る](../../examples/System.Net.Http/HttpRequestMessage.md#put_json)

```rust
#[cfg(feature = "json")]
pub fn put_json<T: JsonSerialize + ?Sized>(uri: &str, value: &T) -> HttpResult<Self>
```

`value` を JSON シリアライズし、指定 URI への `PUT` リクエストを生成します。

* **必要な Feature：** `json`
* **引数：**
  * `uri: &str` — 絶対 URI 文字列
  * `value: &T` — JSON へシリアライズする値
* **戻り値：** [`HttpResult<Self>`](./types/HttpError.md)
* **エラー条件：** JSON シリアライズ失敗時は [`HttpError::Json`](./types/HttpError.md)、URI 解析失敗時は [`HttpError::InvalidUri`](./types/HttpError.md) を返します。

### method
[コード例を見る](../../examples/System.Net.Http/HttpRequestMessage.md#method)

```rust
pub const fn method(&self) -> HttpMethod
```

現在設定されている [`HttpMethod`](./types/HttpMethod.md) を返します。

* **引数：** なし
* **戻り値：** `HttpMethod`

### set_method
[コード例を見る](../../examples/System.Net.Http/HttpRequestMessage.md#set_method)

```rust
pub fn set_method(&mut self, method: HttpMethod)
```

リクエストの [`HttpMethod`](./types/HttpMethod.md) を上書き変更します。

* **引数：**
  * `method: HttpMethod` — 新しい HTTP メソッド
* **戻り値：** なし

### uri
[コード例を見る](../../examples/System.Net.Http/HttpRequestMessage.md#uri)

```rust
pub const fn uri(&self) -> &Uri
```

送信先の [`Uri`](../System/Uri.md) への不変参照を返します。

* **引数：** なし
* **戻り値：** `&Uri`

### set_uri
[コード例を見る](../../examples/System.Net.Http/HttpRequestMessage.md#set_uri)

```rust
pub fn set_uri(&mut self, uri: Uri)
```

送信先の [`Uri`](../System/Uri.md) を上書き変更します。

* **引数：**
  * `uri: Uri` — 新しい送信先 URI
* **戻り値：** なし

### version
[コード例を見る](../../examples/System.Net.Http/HttpRequestMessage.md#version)

```rust
pub const fn version(&self) -> HttpVersion
```

リクエストに設定されている [`HttpVersion`](./types/HttpVersion.md) を返します。

* **引数：** なし
* **戻り値：** `HttpVersion`

### headers
[コード例を見る](../../examples/System.Net.Http/HttpRequestMessage.md#headers)

```rust
pub const fn headers(&self) -> &HttpHeaders
```

リクエストに設定されている [`HttpHeaders`](./HttpHeaders.md) への不変参照を返します。

* **引数：** なし
* **戻り値：** `&HttpHeaders`

### headers_mut
[コード例を見る](../../examples/System.Net.Http/HttpRequestMessage.md#headers_mut)

```rust
pub fn headers_mut(&mut self) -> &mut HttpHeaders
```

リクエストに設定されている [`HttpHeaders`](./HttpHeaders.md) への可変参照を返します。[`try_add`](./HttpHeaders.md#try_add) で同名ヘッダーを複数追加したい場合などに使用します。

* **引数：** なし
* **戻り値：** `&mut HttpHeaders`

### content
[コード例を見る](../../examples/System.Net.Http/HttpRequestMessage.md#content)

```rust
pub const fn content(&self) -> Option<&HttpContent>
```

インメモリボディ（[`HttpContent`](./HttpContent.md)）が設定されている場合にその不変参照を返します。

* **引数：** なし
* **戻り値：** 設定時は `Some(&HttpContent)`、未設定時または `StreamContent` 使用時は `None`

### content_mut
[コード例を見る](../../examples/System.Net.Http/HttpRequestMessage.md#content_mut)

```rust
pub fn content_mut(&mut self) -> &mut Option<HttpContent>
```

インメモリボディスロット（`Option<HttpContent>`）への可変参照を返します。

* **引数：** なし
* **戻り値：** `&mut Option<HttpContent>`

### stream_content
[コード例を見る](../../examples/System.Net.Http/HttpRequestMessage.md#stream_content)

```rust
pub const fn stream_content(&self) -> Option<&StreamContent>
```

ストリーミングボディ（[`StreamContent`](./types/StreamContent.md)）が設定されている場合にその不変参照を返します。

* **引数：** なし
* **戻り値：** 設定時は `Some(&StreamContent)`、未設定時または `HttpContent` 使用時は `None`

### stream_content_mut
[コード例を見る](../../examples/System.Net.Http/HttpRequestMessage.md#stream_content_mut)

```rust
pub fn stream_content_mut(&mut self) -> &mut Option<StreamContent>
```

ストリーミングボディスロット（`Option<StreamContent>`）への可変参照を返します。

* **引数：** なし
* **戻り値：** `&mut Option<StreamContent>`
