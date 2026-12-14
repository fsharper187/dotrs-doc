[仕様トップ](../../index.md) > [System.Net.Http](../index.md) > HttpMethod ｜ [この型のコード例一覧へ](../../../examples/System.Net.Http/types/HttpMethod.md)

# HttpMethod

HTTP リクエストのメソッド（`GET`, `POST`, `PUT`, `DELETE`, `HEAD`, `OPTIONS`, `PATCH`, `TRACE`, `CONNECT`）を表す列挙型です。[`HttpRequestMessage`](../HttpRequestMessage.md) や [`HttpRequestHead`](./Http1Framing.md#httprequesthead) で使用されます。

* **名前空間：** `dotrs::System::Net::Http`（`dotrs::prelude::*` でも再公開）
* **対応する .NET 11 型：** `System.Net.Http.HttpMethod`
* **必要な Cargo Feature：** `net`
* **導出・実装トレイト：** `Clone`, `Copy`, `Debug`, `PartialEq`, `Eq`, `Hash`, `core::fmt::Display`

```rust
#[derive(Clone, Copy, Debug, PartialEq, Eq, Hash)]
pub enum HttpMethod {
    Get,
    Post,
    Put,
    Delete,
    Head,
    Options,
    Patch,
    Trace,
    Connect,
}
```

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点**
> * **クラスではなく `Copy` な列挙型：** .NET の `HttpMethod` は任意のメソッド文字列を保持できる参照型クラスですが、`dotrs` では標準的な 9 種の HTTP メソッドをスタック完結の `Copy` 列挙型として定義しています。これによりヒープ割り当てなしで受け渡しでき、`match` による網羅的分岐が可能です。
> * **カスタムメソッド文字列の非許容：** `HttpMethod::parse` は ASCII 大文字・小文字を区別せずに 9 種のメソッドを解析し、未知のメソッド文字列に対しては例外ではなく `Err(HttpError::InvalidProtocol("未対応の HTTP メソッドです"))` を返します。
> * **`const fn` による文字列化：** [`as_str`](#as_str) は `const fn` であり、定数文脈でも大文字の標準トークン文字列（`"GET"` 等）を取得できます。

## バリアント一覧

| バリアント | HTTP メソッド文字列 | 冪等性（[`HttpRetryPolicy`](./HttpRetryPolicy.md) 既定） | 概要 |
| :--- | :--- | :--- | :--- |
| `Get` | `"GET"` | 冪等（リトライ可） | リソースの取得 |
| `Post` | `"POST"` | 非冪等（`retry_non_idempotent` 必要） | リソースの作成・処理送信 |
| `Put` | `"PUT"` | 冪等（リトライ可） | リソースの置換・登録 |
| `Delete` | `"DELETE"` | 冪等（リトライ可） | リソースの削除 |
| `Head` | `"HEAD"` | 冪等（リトライ可・ボディなし応答） | ヘッダーのみの取得 |
| `Options` | `"OPTIONS"` | 冪等（リトライ可） | 通信オプションの照会 |
| `Patch` | `"PATCH"` | 非冪等（`retry_non_idempotent` 必要） | リソースの部分更新 |
| `Trace` | `"TRACE"` | 冪等（リトライ可） | ループバック診断 |
| `Connect` | `"CONNECT"` | 非冪等（`retry_non_idempotent` 必要） | プロキシトンネル確立 |

## 実装トレイト

| トレイト | 挙動の概要 |
| :--- | :--- |
| `Clone`, `Copy`, `PartialEq`, `Eq`, `Hash`, `Debug` | 値コピー・等値比較・ハッシュキー利用・デバッグ出力に対応します。 |
| `core::fmt::Display` | `self.as_str()` の大文字 HTTP メソッド文字列を出力します。 |

## メソッド一覧

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `as_str` | `Method` プロパティ | `&'static str` | 標準大文字メソッド名の静的文字列を取得します | [例](../../../examples/System.Net.Http/types/HttpMethod.md#as_str) |
| `parse` | `HttpMethod.Parse` | `HttpResult<Self>` | 文字列を大文字・小文字非区別で解析します | [例](../../../examples/System.Net.Http/types/HttpMethod.md#parse) |

## メソッド詳細

### as_str
[コード例を見る](../../../examples/System.Net.Http/types/HttpMethod.md#as_str)

```rust
pub const fn as_str(self) -> &'static str
```

対応する HTTP メソッドの大文字トークン（`"GET"`, `"POST"`, `"PUT"`, `"DELETE"`, `"HEAD"`, `"OPTIONS"`, `"PATCH"`, `"TRACE"`, `"CONNECT"`）を返します。

* **引数：** なし（値コピー `self`）
* **戻り値：** 静的文字列スライス `&'static str`

### parse
[コード例を見る](../../../examples/System.Net.Http/types/HttpMethod.md#parse)

```rust
pub fn parse(method: &str) -> HttpResult<Self>
```

文字列から対応する `HttpMethod` バリアントを解析します。比較には ASCII 大文字・小文字を区別しない一致判定（`eq_ignore_ascii_case`）を使用します。

* **引数：**
  * `method: &str` — 解析対象の HTTP メソッド文字列（例: `"GET"`, `"post"`）
* **戻り値：** [`HttpResult<HttpMethod>`](./HttpError.md#httpresult)
* **エラー条件：** 定義済みの 9 種類のいずれにも一致しない文字列が渡された場合は `Err(HttpError::InvalidProtocol("未対応の HTTP メソッドです"))` を返します。
