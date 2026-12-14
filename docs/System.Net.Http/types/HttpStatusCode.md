[仕様トップ](../../index.md) > [System.Net.Http](../index.md) > HttpStatusCode ｜ [この型のコード例一覧へ](../../../examples/System.Net.Http/types/HttpStatusCode.md)

# HttpStatusCode

HTTP レスポンスの 3 桁ステータスコード（`100..=999`）を表す値型構造体です。代表的な 31 種の標準ステータス定数に加え、カスタムステータスコードの構築・数値変換・範囲分類判定・標準理由句取得メソッドを提供します。

* **名前空間：** `dotrs::System::Net::Http`（`dotrs::prelude::*` でも再公開）
* **対応する .NET 11 型：** `System.Net.HttpStatusCode`
* **必要な Cargo Feature：** `net`
* **導出・実装トレイト：** `Clone`, `Copy`, `Debug`, `PartialEq`, `Eq`, `PartialOrd`, `Ord`, `Hash`, `core::fmt::Display`

```rust
#[derive(Clone, Copy, Debug, PartialEq, Eq, PartialOrd, Ord, Hash)]
pub struct HttpStatusCode(u16);
```

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点**
> * **列挙型ではなく範囲検証付きニュータイプ構造体：** .NET の `HttpStatusCode` は `enum` ですが、`dotrs` では `u16` を包むニュータイプ構造体として定義しています。主要な標準コードは関連定数（`HttpStatusCode::OK` 等）で表現しつつ、[`from_u16`](#from_u16) によって拡張・独自ステータスコード（例: `418` や `599`）も `100..=999` の範囲内で安全に表現できます。
> * **範囲外数値の拒否：** [`from_u16`](#from_u16) に `99` 以下または `1000` 以上の数値を渡した場合は `Err(HttpError::InvalidProtocol)` を返します。
> * **分類ヘルパーと標準理由句の `const fn` 化：** `is_informational` / `is_success` / `is_redirection` / `is_client_error` / `is_server_error` および `reason_phrase` をすべて `const fn` で直接呼び出せます。
> * **`Display` 書式：** 標準理由句が定義されているコードでは `"200 OK"` のように数値＋理由句を出力し、未定義コードでは `"299"` のように数値のみを出力します。

## 定数一覧

| 定数 | 型 | 値 | 標準理由句（`reason_phrase`） |
| :--- | :--- | :--- | :--- |
| `HttpStatusCode::CONTINUE` | `HttpStatusCode` | `100` | `"Continue"` |
| `HttpStatusCode::SWITCHING_PROTOCOLS` | `HttpStatusCode` | `101` | `"Switching Protocols"` |
| `HttpStatusCode::OK` | `HttpStatusCode` | `200` | `"OK"` |
| `HttpStatusCode::CREATED` | `HttpStatusCode` | `201` | `"Created"` |
| `HttpStatusCode::ACCEPTED` | `HttpStatusCode` | `202` | `"Accepted"` |
| `HttpStatusCode::NO_CONTENT` | `HttpStatusCode` | `204` | `"No Content"` |
| `HttpStatusCode::PARTIAL_CONTENT` | `HttpStatusCode` | `206` | `"Partial Content"` |
| `HttpStatusCode::MOVED_PERMANENTLY` | `HttpStatusCode` | `301` | `"Moved Permanently"` |
| `HttpStatusCode::FOUND` | `HttpStatusCode` | `302` | `"Found"` |
| `HttpStatusCode::SEE_OTHER` | `HttpStatusCode` | `303` | `"See Other"` |
| `HttpStatusCode::NOT_MODIFIED` | `HttpStatusCode` | `304` | `"Not Modified"` |
| `HttpStatusCode::TEMPORARY_REDIRECT` | `HttpStatusCode` | `307` | `"Temporary Redirect"` |
| `HttpStatusCode::PERMANENT_REDIRECT` | `HttpStatusCode` | `308` | `"Permanent Redirect"` |
| `HttpStatusCode::BAD_REQUEST` | `HttpStatusCode` | `400` | `"Bad Request"` |
| `HttpStatusCode::UNAUTHORIZED` | `HttpStatusCode` | `401` | `"Unauthorized"` |
| `HttpStatusCode::FORBIDDEN` | `HttpStatusCode` | `403` | `"Forbidden"` |
| `HttpStatusCode::NOT_FOUND` | `HttpStatusCode` | `404` | `"Not Found"` |
| `HttpStatusCode::METHOD_NOT_ALLOWED` | `HttpStatusCode` | `405` | `"Method Not Allowed"` |
| `HttpStatusCode::REQUEST_TIMEOUT` | `HttpStatusCode` | `408` | `"Request Timeout"` |
| `HttpStatusCode::CONFLICT` | `HttpStatusCode` | `409` | `"Conflict"` |
| `HttpStatusCode::GONE` | `HttpStatusCode` | `410` | `"Gone"` |
| `HttpStatusCode::LENGTH_REQUIRED` | `HttpStatusCode` | `411` | `"Length Required"` |
| `HttpStatusCode::PAYLOAD_TOO_LARGE` | `HttpStatusCode` | `413` | `"Payload Too Large"` |
| `HttpStatusCode::UNSUPPORTED_MEDIA_TYPE` | `HttpStatusCode` | `415` | `"Unsupported Media Type"` |
| `HttpStatusCode::UNPROCESSABLE_CONTENT` | `HttpStatusCode` | `422` | `"Unprocessable Content"` |
| `HttpStatusCode::TOO_MANY_REQUESTS` | `HttpStatusCode` | `429` | `"Too Many Requests"` |
| `HttpStatusCode::INTERNAL_SERVER_ERROR` | `HttpStatusCode` | `500` | `"Internal Server Error"` |
| `HttpStatusCode::NOT_IMPLEMENTED` | `HttpStatusCode` | `501` | `"Not Implemented"` |
| `HttpStatusCode::BAD_GATEWAY` | `HttpStatusCode` | `502` | `"Bad Gateway"` |
| `HttpStatusCode::SERVICE_UNAVAILABLE` | `HttpStatusCode` | `503` | `"Service Unavailable"` |
| `HttpStatusCode::GATEWAY_TIMEOUT` | `HttpStatusCode` | `504` | `"Gateway Timeout"` |

## 実装トレイト

| トレイト | 挙動の概要 |
| :--- | :--- |
| `Clone`, `Copy`, `PartialEq`, `Eq`, `PartialOrd`, `Ord`, `Hash`, `Debug` | 内部の `u16` コード値に基づくコピー・等値比較・順序比較・ハッシュ化を行います。 |
| `core::fmt::Display` | 標準理由句が存在する場合は `"200 OK"`、空の場合は `"299"` の形式で出力します。 |

## メソッド一覧

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `from_u16` | `(HttpStatusCode)int` | `HttpResult<Self>` | `100..=999` の範囲を検証して生成します | [例](../../../examples/System.Net.Http/types/HttpStatusCode.md#from_u16) |
| `as_u16` | `(int)statusCode` | `u16` | 内部の数値コード（`u16`）を取得します | [例](../../../examples/System.Net.Http/types/HttpStatusCode.md#as_u16) |
| `is_informational` | 独自拡張 | `bool` | 1xx（`100..=199`）であるかを判定します | [例](../../../examples/System.Net.Http/types/HttpStatusCode.md#is_informational) |
| `is_success` | `IsSuccessStatusCode` | `bool` | 2xx（`200..=299`）であるかを判定します | [例](../../../examples/System.Net.Http/types/HttpStatusCode.md#is_success) |
| `is_redirection` | 独自拡張 | `bool` | 3xx（`300..=399`）であるかを判定します | [例](../../../examples/System.Net.Http/types/HttpStatusCode.md#is_redirection) |
| `is_client_error` | 独自拡張 | `bool` | 4xx（`400..=499`）であるかを判定します | [例](../../../examples/System.Net.Http/types/HttpStatusCode.md#is_client_error) |
| `is_server_error` | 独自拡張 | `bool` | 5xx（`500..=599`）であるかを判定します | [例](../../../examples/System.Net.Http/types/HttpStatusCode.md#is_server_error) |
| `reason_phrase` | `ReasonPhrase` 相当 | `&'static str` | 定数定義済みの標準理由句文字列を取得します | [例](../../../examples/System.Net.Http/types/HttpStatusCode.md#reason_phrase) |

## メソッド詳細

### from_u16
[コード例を見る](../../../examples/System.Net.Http/types/HttpStatusCode.md#from_u16)

```rust
pub fn from_u16(code: u16) -> HttpResult<Self>
```

3 桁の HTTP ステータスコード（`100..=999`）から `HttpStatusCode` を構築します。

* **引数：**
  * `code: u16` — ステータスコード数値
* **戻り値：** [`HttpResult<HttpStatusCode>`](./HttpError.md#httpresult)
* **エラー条件：** `code` が `100..=999` の範囲外である場合、`Err(HttpError::InvalidProtocol("HTTP ステータスコードが範囲外 (100-999) です"))` を返します。

### as_u16
[コード例を見る](../../../examples/System.Net.Http/types/HttpStatusCode.md#as_u16)

```rust
pub const fn as_u16(self) -> u16
```

内包するステータスコードの数値（`u16`）を返します。

* **引数：** なし
* **戻り値：** `100..=999` の `u16` 値

### is_informational
[コード例を見る](../../../examples/System.Net.Http/types/HttpStatusCode.md#is_informational)

```rust
pub const fn is_informational(self) -> bool
```

ステータスコードが 1xx（`100..=199`）の情報応答に該当するかを判定します。

* **引数：** なし
* **戻り値：** `100 <= code && code <= 199` なら `true`

### is_success
[コード例を見る](../../../examples/System.Net.Http/types/HttpStatusCode.md#is_success)

```rust
pub const fn is_success(self) -> bool
```

ステータスコードが 2xx（`200..=299`）の成功応答に該当するかを判定します。

* **引数：** なし
* **戻り値：** `200 <= code && code <= 299` なら `true`

### is_redirection
[コード例を見る](../../../examples/System.Net.Http/types/HttpStatusCode.md#is_redirection)

```rust
pub const fn is_redirection(self) -> bool
```

ステータスコードが 3xx（`300..=399`）のリダイレクト応答に該当するかを判定します。

* **引数：** なし
* **戻り値：** `300 <= code && code <= 399` なら `true`

### is_client_error
[コード例を見る](../../../examples/System.Net.Http/types/HttpStatusCode.md#is_client_error)

```rust
pub const fn is_client_error(self) -> bool
```

ステータスコードが 4xx（`400..=499`）のクライアントエラーに該当するかを判定します。

* **引数：** なし
* **戻り値：** `400 <= code && code <= 499` なら `true`

### is_server_error
[コード例を見る](../../../examples/System.Net.Http/types/HttpStatusCode.md#is_server_error)

```rust
pub const fn is_server_error(self) -> bool
```

ステータスコードが 5xx（`500..=599`）のサーバーエラーに該当するかを判定します。

* **引数：** なし
* **戻り値：** `500 <= code && code <= 599` なら `true`

### reason_phrase
[コード例を見る](../../../examples/System.Net.Http/types/HttpStatusCode.md#reason_phrase)

```rust
pub const fn reason_phrase(self) -> &'static str
```

定数として定義されている 31 種の標準ステータスコードに対応する英語の理由句（例: `200` -> `"OK"`、`404` -> `"Not Found"`）を返します。

* **引数：** なし
* **戻り値：** 対応する理由句の静的文字列スライス（定数テーブル外のカスタムコードでは空文字列 `""`）
