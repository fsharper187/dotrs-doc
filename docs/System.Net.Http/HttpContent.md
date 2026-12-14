[仕様トップ](../index.md) > [System.Net.Http](./index.md) > HttpContent ｜ [このクラスのコード例一覧へ](../../examples/System.Net.Http/HttpContent.md)

# HttpContent

HTTP リクエストおよびレスポンスのインメモリボディ本体と `Content-Type` メタデータを保持する値型です。.NET の `ByteArrayContent`・`StringContent`・`FormUrlEncodedContent`・`JsonContent` 相当の機能を単一の構造体に統合しています。

* **名前空間：** `dotrs::System::Net::Http`（`dotrs::prelude::HttpContent` でも再公開）
* **対応する .NET 11 型：** `System.Net.Http.HttpContent` / `ByteArrayContent` / `StringContent` / `FormUrlEncodedContent` / `System.Net.Http.Json.JsonContent`
* **必要な Cargo Feature：** `net`（`json_value`・`from_json`・`parse_json`・`deserialize_json` は `json` Feature が必要）

```rust
#[derive(Clone, Debug, Default, PartialEq, Eq)]
pub struct HttpContent { /* 内部フィールド非公開 */ }
```

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点**
> * **継承階層から具象値型への統合：** .NET では用途ごとに `HttpContent` 派生クラスが分かれていますが、`dotrs` ではバイト列と任意の `Content-Type` を保持する単一の値型 `HttpContent` に統合し、ファクトリメソッド（`empty` / `bytes` / `text` / `json` / `form_url_encoded` / `json_value` / `from_json`）で生成します。
> * **ストリーミング・マルチパートとの分離：** 大容量ボディをインメモリ展開せずに送信する場合は [`StreamContent`](./types/StreamContent.md) を、マルチパートフォームを構築する場合は [`MultipartFormDataContent`](./MultipartFormDataContent.md) を使用します。
> * **JSON メソッド群の Feature ゲート：** `json` Feature が有効な場合、[`JsonValue`](../System.Text.Json/JsonValue.md) や [`JsonSerialize`](../System.Text.Json/types/JsonTraits.md) / [`JsonDeserialize`](../System.Text.Json/types/JsonTraits.md) 実装型と直接相互変換できます。
> * **ヘッダーインジェクション防止：** [`with_content_type`](#with_content_type) は CRLF や制御文字を検証し、不正な値は [`HttpError::InvalidHeader`](./types/HttpError.md) として拒否します。

---

## 実装トレイト一覧

| トレイト | 挙動・仕様 |
| :--- | :--- |
| `Clone` | ボディバイト列と `Content-Type` を複製します |
| `Debug` | 内部バイト列と `Content-Type` をデバッグ出力します |
| `Default` | 空のバイト列（`Vec::new()`）と `Content-Type: None` の空コンテンツ（`HttpContent::empty()` と同等）を生成します |
| `PartialEq`, `Eq` | ボディバイト列と `Content-Type` の双方が一致するか比較します |

---

## メソッド一覧

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `empty` | 空の `HttpContent` | `Self` | 空バイト列・`Content-Type` 未設定のコンテンツを生成します（`const fn`） | [例](../../examples/System.Net.Http/HttpContent.md#empty) |
| `bytes` | `new ByteArrayContent(byte[])` | `Self` | 任意バイト列から `application/octet-stream` コンテンツを生成します | [例](../../examples/System.Net.Http/HttpContent.md#bytes) |
| `text` | `new StringContent(string)` | `Self` | UTF-8 文字列から `text/plain; charset=utf-8` コンテンツを生成します | [例](../../examples/System.Net.Http/HttpContent.md#text) |
| `json` | `new StringContent(json, "application/json")` | `Self` | JSON 文字列から `application/json; charset=utf-8` コンテンツを生成します | [例](../../examples/System.Net.Http/HttpContent.md#json) |
| `form_url_encoded` | `new FormUrlEncodedContent(...)` | `Self` | キー／値ペアを `application/x-www-form-urlencoded` 形式で生成します | [例](../../examples/System.Net.Http/HttpContent.md#form_url_encoded) |
| `with_content_type` | `Headers.ContentType` 設定相当 | [`HttpResult<Self>`](./types/HttpError.md) | 検証付きで `Content-Type` を上書き設定します | [例](../../examples/System.Net.Http/HttpContent.md#with_content_type) |
| `content_type` | `Headers.ContentType` 取得相当 | `Option<&str>` | 設定されている `Content-Type` 文字列を返します | [例](../../examples/System.Net.Http/HttpContent.md#content_type) |
| `content_length` | `Headers.ContentLength` 相当 | `usize` | ボディのバイト長を返します | [例](../../examples/System.Net.Http/HttpContent.md#content_length) |
| `is_empty` | 独自拡張 | `bool` | ボディが空（`0` バイト）であるかを返します | [例](../../examples/System.Net.Http/HttpContent.md#is_empty) |
| `as_bytes` | `ReadAsByteArray` 相当（借用） | `&[u8]` | ボディの生バイト列への参照スライスを返します | [例](../../examples/System.Net.Http/HttpContent.md#as_bytes) |
| `into_bytes` | `ReadAsByteArray` 相当（所有権移動） | `Vec<u8>` | 所有権を移動してボディの `Vec<u8>` を取り出します | [例](../../examples/System.Net.Http/HttpContent.md#into_bytes) |
| `as_str` | `ReadAsString` 相当（借用） | [`HttpResult<&str>`](./types/HttpError.md) | ボディを UTF-8 文字列スライスとして検証・参照します | [例](../../examples/System.Net.Http/HttpContent.md#as_str) |
| `into_string` | `ReadAsString` 相当（所有権移動） | [`HttpResult<String>`](./types/HttpError.md) | 所有権を移動して UTF-8 `String` として取り出します | [例](../../examples/System.Net.Http/HttpContent.md#into_string) |
| `parse_form_urlencoded` | `HttpUtility.ParseQueryString` 相当 | [`HttpResult<QueryParams>`](./types/HttpError.md) | `application/x-www-form-urlencoded` ボディを解析します | [例](../../examples/System.Net.Http/HttpContent.md#parse_form_urlencoded) |
| `json_value` | `JsonContent.Create(JsonNode)` 相当（要 `json`） | `Self` | `JsonValue` から `application/json; charset=utf-8` コンテンツを生成します | [例](../../examples/System.Net.Http/HttpContent.md#json_value) |
| `from_json` | `JsonContent.Create<T>(T)`（要 `json`） | [`HttpResult<Self>`](./types/HttpError.md) | 任意の `JsonSerialize` 型を直列化して JSON コンテンツを生成します | [例](../../examples/System.Net.Http/HttpContent.md#from_json) |
| `parse_json` | `ReadFromJsonAsync<JsonNode>` 相当（要 `json`） | [`HttpResult<JsonValue>`](./types/HttpError.md) | ボディを動的 `JsonValue` として解析します | [例](../../examples/System.Net.Http/HttpContent.md#parse_json) |
| `deserialize_json` | `ReadFromJsonAsync<T>` 相当（要 `json`） | [`HttpResult<T>`](./types/HttpError.md) | ボディを型 `T: JsonDeserialize` へデシリアライズします | [例](../../examples/System.Net.Http/HttpContent.md#deserialize_json) |

---

## メソッド詳細

### empty
[コード例を見る](../../examples/System.Net.Http/HttpContent.md#empty)

```rust
pub const fn empty() -> Self
```

ボディが空（`0` バイト）で `Content-Type` も設定されていない（`None`）の `HttpContent` を生成します。`const` コンテキストでも利用できます。

* **引数：** なし
* **戻り値：** 空の `HttpContent`

### bytes
[コード例を見る](../../examples/System.Net.Http/HttpContent.md#bytes)

```rust
pub fn bytes(data: impl Into<Vec<u8>>) -> Self
```

任意のバイト列から、`Content-Type` が `"application/octet-stream"` に設定された `HttpContent` を生成します。

* **引数：**
  * `data: impl Into<Vec<u8>>` — 送信または保持するバイト列（`Vec<u8>`, `&[u8]` 等）
* **戻り値：** `HttpContent`

### text
[コード例を見る](../../examples/System.Net.Http/HttpContent.md#text)

```rust
pub fn text(text: impl Into<String>) -> Self
```

UTF-8 文字列から、`Content-Type` が `"text/plain; charset=utf-8"` に設定された `HttpContent` を生成します。

* **引数：**
  * `text: impl Into<String>` — テキスト文字列（`&str`, `String` 等）
* **戻り値：** `HttpContent`

### json
[コード例を見る](../../examples/System.Net.Http/HttpContent.md#json)

```rust
pub fn json(json_text: impl Into<String>) -> Self
```

JSON テキスト文字列から、`Content-Type` が `"application/json; charset=utf-8"` に設定された `HttpContent` を生成します。

* **引数：**
  * `json_text: impl Into<String>` — 生の JSON 文字列（構文検証は呼び出し側で保証するか [`from_json`](#from_json) を使用してください）
* **戻り値：** `HttpContent`

### form_url_encoded
[コード例を見る](../../examples/System.Net.Http/HttpContent.md#form_url_encoded)

```rust
pub fn form_url_encoded(pairs: &[(&str, &str)]) -> Self
```

キーと値のペア列を [`Uri::encode_component`](../System/Uri.md#encode_component) でパーセントエンコードし、`k1=v1&k2=v2` 形式のバイト列と `Content-Type: application/x-www-form-urlencoded` を持つ `HttpContent` を生成します。

* **引数：**
  * `pairs: &[(&str, &str)]` — フォームフィールドの `(キー, 値)` スライス
* **戻り値：** エンコード済みの `HttpContent`
* **境界挙動：** `pairs` が空スライス `&[]` の場合はボディが空の `application/x-www-form-urlencoded` コンテンツを生成します。スペースは `%20` としてエンコードされます。

### with_content_type
[コード例を見る](../../examples/System.Net.Http/HttpContent.md#with_content_type)

```rust
pub fn with_content_type(mut self, content_type: &str) -> HttpResult<Self>
```

既存の `HttpContent` の `Content-Type` を指定された文字列へ上書き変更します。

* **引数：**
  * `content_type: &str` — 設定する `Content-Type` ヘッダー値
* **戻り値：** [`HttpResult<Self>`](./types/HttpError.md)
* **エラー条件：** `content_type` に `\r`・`\n`・NUL 等の制御文字が含まれる場合は [`HttpError::InvalidHeader`](./types/HttpError.md) を返します。

### content_type
[コード例を見る](../../examples/System.Net.Http/HttpContent.md#content_type)

```rust
pub fn content_type(&self) -> Option<&str>
```

設定されている `Content-Type` 文字列を返します。

* **引数：** なし
* **戻り値：** 設定されている場合は `Some(&str)`、未設定（`empty()` 等）の場合は `None`

### content_length
[コード例を見る](../../examples/System.Net.Http/HttpContent.md#content_length)

```rust
pub fn content_length(&self) -> usize
```

内部ボディバイト列の長さ（バイト数）を返します。

* **引数：** なし
* **戻り値：** ボディのバイト数（`usize`）

### is_empty
[コード例を見る](../../examples/System.Net.Http/HttpContent.md#is_empty)

```rust
pub fn is_empty(&self) -> bool
```

ボディバイト列の長さが `0` であるかを判定します。

* **引数：** なし
* **戻り値：** 空であれば `true`、1 バイト以上あれば `false`

### as_bytes
[コード例を見る](../../examples/System.Net.Http/HttpContent.md#as_bytes)

```rust
pub fn as_bytes(&self) -> &[u8]
```

内部ボディバイト列全体への不変スライスをゼロコピーで返します。

* **引数：** なし
* **戻り値：** `&[u8]`

### into_bytes
[コード例を見る](../../examples/System.Net.Http/HttpContent.md#into_bytes)

```rust
pub fn into_bytes(self) -> Vec<u8>
```

`HttpContent` を消費して、内部ボディの `Vec<u8>` の所有権をそのまま取り出します。

* **引数：** なし
* **戻り値：** `Vec<u8>`

### as_str
[コード例を見る](../../examples/System.Net.Http/HttpContent.md#as_str)

```rust
pub fn as_str(&self) -> HttpResult<&str>
```

内部ボディバイト列を UTF-8 文字列スライスとして検証・参照します。

* **引数：** なし
* **戻り値：** [`HttpResult<&str>`](./types/HttpError.md)
* **エラー条件：** バイト列が有効な UTF-8 でない場合、[`HttpError::InvalidUtf8`](./types/HttpError.md) を返します。

### into_string
[コード例を見る](../../examples/System.Net.Http/HttpContent.md#into_string)

```rust
pub fn into_string(self) -> HttpResult<String>
```

`HttpContent` を消費し、内部ボディバイト列の所有権を移動して UTF-8 `String` へ変換します。

* **引数：** なし
* **戻り値：** [`HttpResult<String>`](./types/HttpError.md)
* **エラー条件：** バイト列が有効な UTF-8 でない場合、[`HttpError::InvalidUtf8`](./types/HttpError.md) を返します。

### parse_form_urlencoded
[コード例を見る](../../examples/System.Net.Http/HttpContent.md#parse_form_urlencoded)

```rust
pub fn parse_form_urlencoded(&self) -> HttpResult<QueryParams>
```

ボディを UTF-8 文字列として読み取り、[`QueryParams::parse_form_urlencoded`](../System/types/QueryParams.md#parse_form_urlencoded)（`+` をスペースとしてデコードし、パーセントデコードも実施）でフォームパラメータ集合へ解析します。

* **引数：** なし
* **戻り値：** [`HttpResult<QueryParams>`](./types/HttpError.md)
* **エラー条件：**
  * ボディが有効な UTF-8 でない場合：[`HttpError::InvalidUtf8`](./types/HttpError.md)
  * パーセントエンコーディング形式が不正な場合：[`HttpError::InvalidUri`](./types/HttpError.md)

### json_value
[コード例を見る](../../examples/System.Net.Http/HttpContent.md#json_value)

```rust
#[cfg(feature = "json")]
pub fn json_value(value: &JsonValue) -> Self
```

動的な [`JsonValue`](../System.Text.Json/JsonValue.md) をコンパクトな JSON 文字列へ変換し、`Content-Type: application/json; charset=utf-8` の `HttpContent` を生成します。

* **必要な Feature：** `json`
* **引数：**
  * `value: &JsonValue` — 変換元の JSON 値
* **戻り値：** `HttpContent`

### from_json
[コード例を見る](../../examples/System.Net.Http/HttpContent.md#from_json)

```rust
#[cfg(feature = "json")]
pub fn from_json<T: JsonSerialize + ?Sized>(value: &T) -> HttpResult<Self>
```

[`JsonSerialize`](../System.Text.Json/types/JsonTraits.md) を実装した任意の値 `value` を [`JsonSerializer::serialize`](../System.Text.Json/JsonSerializer.md#serialize) で直列化し、`Content-Type: application/json; charset=utf-8` の `HttpContent` を生成します。

* **必要な Feature：** `json`
* **引数：**
  * `value: &T` — JSON へシリアライズする値
* **戻り値：** [`HttpResult<HttpContent>`](./types/HttpError.md)
* **エラー条件：** 非有限浮動小数点数（`NaN` / `Infinity`）などのシリアライズ失敗時は [`HttpError::Json`](./types/HttpError.md) を返します。

### parse_json
[コード例を見る](../../examples/System.Net.Http/HttpContent.md#parse_json)

```rust
#[cfg(feature = "json")]
pub fn parse_json(&self) -> HttpResult<JsonValue>
```

ボディを UTF-8 文字列として検証したうえで、[`JsonValue::parse`](../System.Text.Json/JsonValue.md#parse) により動的 JSON ツリーへ解析します。

* **必要な Feature：** `json`
* **引数：** なし
* **戻り値：** [`HttpResult<JsonValue>`](./types/HttpError.md)
* **エラー条件：** UTF-8 不正時は [`HttpError::InvalidUtf8`](./types/HttpError.md)、JSON 構文エラー時は [`HttpError::Json`](./types/HttpError.md) を返します。

### deserialize_json
[コード例を見る](../../examples/System.Net.Http/HttpContent.md#deserialize_json)

```rust
#[cfg(feature = "json")]
pub fn deserialize_json<T: JsonDeserialize>(&self) -> HttpResult<T>
```

ボディを UTF-8 文字列として検証したうえで、[`JsonSerializer::deserialize`](../System.Text.Json/JsonSerializer.md#deserialize) により指定した型 `T` へデシリアライズします。

* **必要な Feature：** `json`
* **引数：** なし
* **戻り値：** [`HttpResult<T>`](./types/HttpError.md)
* **エラー条件：** UTF-8 不正時は [`HttpError::InvalidUtf8`](./types/HttpError.md)、JSON 構文不正・型不一致・必須フィールド欠落時は [`HttpError::Json`](./types/HttpError.md) を返します。
