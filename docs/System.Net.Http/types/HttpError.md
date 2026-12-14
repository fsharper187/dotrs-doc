[仕様トップ](../../index.md) > [System.Net.Http](../index.md) > HttpError ｜ [この型のコード例一覧へ](../../../examples/System.Net.Http/types/HttpError.md)

# HttpError

HTTP クライアント通信・URI 検証・ヘッダー検証・HTTP/1.x プロトコル解析・サイズ上限制御・ステータス確認・JSON 変換で発生するエラー型 [`HttpError`](#httperror) と結果型エイリアス [`HttpResult<T>`](#httpresult) を定義しています。

* **名前空間：** `dotrs::System::Net::Http`（`dotrs::prelude::*` でも再公開）
* **対応する .NET 11 型：** `System.Net.Http.HttpRequestException`
* **必要な Cargo Feature：** `net`（`HttpError::Json`・`json_error`・`From<JsonError>` はさらに `json` が必要）
* **導出・実装トレイト（`HttpError`）：** `Debug`, `core::fmt::Display`, `From<UriError>`, `From<IoError>`, `From<OperationCanceledError>`, `From<TimeoutError>`, `From<JsonError>`（`json` Feature 時）、および `From<HttpError> for IoError`

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点**
> * **例外スローの廃止と `HttpResult<T>` 返却：** .NET では `HttpRequestException` / `TaskCanceledException` 等がスローされますが、`dotrs` ではすべての失敗可能 API が [`HttpResult<T>`](#httpresult)（`Result<T, HttpError>`）を返します。
> * **列挙型バリアントによる原因分類：** URI 不正・未対応スキーム・ヘッダーインジェクション・プロトコル違反・サイズ超過・リダイレクト超過・UTF-8 不正・接続切断・非成功ステータス・下位 I/O・JSON エラーを網羅的に `match` で判別できます。
> * **キャンセルとタイムアウトの `IoError` 統合：** `CancellationToken` 中断は `HttpError::Io(IoError::new(IoErrorKind::OperationCanceled, ...))`、タイムアウトは `HttpError::Io(IoError::new(IoErrorKind::TimedOut, ...))` として表現され、[`is_canceled`](#httperror_is_canceled) と [`is_timeout`](#httperror_is_timeout) で簡潔に判定できます。
> * **`IoError` との双方向変換：** `From<IoError> for HttpError` に加え `From<HttpError> for IoError` も実装しているため、[`HttpResponseStream`](./HttpResponseStream.md) の `Read` / `AsyncRead` 実装（`IoResult` を返すメソッド）からプロトコルエラーやサイズ超過エラーを安全に返却できます。

## HttpResult

[コード例を見る](../../../examples/System.Net.Http/types/HttpError.md#httpresult_usage)

```rust
pub type HttpResult<T> = Result<T, HttpError>;
```

`dotrs::System::Net::Http` 名前空間全体で失敗し得る関数・メソッドが返す標準結果型エイリアスです。成功時は `Ok(T)`、失敗時は `Err(HttpError)` を返します。

## HttpError 列挙型

[コード例を見る](../../../examples/System.Net.Http/types/HttpError.md#httperror_usage)

```rust
#[derive(Debug)]
pub enum HttpError {
    InvalidUri(UriError),
    UnsupportedScheme,
    InvalidHeader(&'static str),
    InvalidProtocol(&'static str),
    HeadersTooLarge,
    BodyTooLarge,
    TooManyRedirects,
    InvalidUtf8,
    ConnectionClosed,
    StatusCode {
        status: HttpStatusCode,
        reason: String,
    },
    Io(IoError),
    #[cfg(feature = "json")]
    Json(JsonError),
}
```

### バリアント一覧

| バリアント | ペイロード | 必要な Feature | 主な発生条件 |
| :--- | :--- | :--- | :--- |
| `InvalidUri` | [`UriError`](../../System/types/UriError.md) | `net` | リクエスト先やプロキシ・リダイレクト先 URI の構文が不正 |
| `UnsupportedScheme` | なし | `net` | `http` / `https` 以外のスキームを指定（プロキシ自身は `http` 以外、また `tls` 無効時の `https` 指定も含む） |
| `InvalidHeader` | `&'static str` | `net` | ヘッダー名・値・認証情報の文字不正、CRLF インジェクション検出、矛盾する `Content-Length` 等 |
| `InvalidProtocol` | `&'static str` | `net` | HTTP ステータス行・リクエスト行・チャンク形式・メソッド・ステータス範囲外・未対応 `Transfer-Encoding`・再送不可 `StreamContent` のボディ維持リダイレクト等 |
| `HeadersTooLarge` | なし | `net` | レスポンス/リクエストヘッダーまたはチャンク終端トレーラーが `Http1Options::max_response_headers_bytes` を超過 |
| `BodyTooLarge` | なし | `net` | レスポンスボディまたは展開後ボディが `Http1Options::max_response_body_bytes` を超過 |
| `TooManyRedirects` | なし | `net` | 自動リダイレクト追跡回数が `max_automatic_redirections` を超過 |
| `InvalidUtf8` | なし | `net` | レスポンスまたはコンテンツのバイト列が有効な UTF-8 ではない |
| `ConnectionClosed` | なし | `net` | レスポンス先頭受信前にサーバー側により接続が閉じられた（プール再利用接続の再試行判定に使用） |
| `StatusCode` | `{ status: HttpStatusCode, reason: String }` | `net` | [`HttpResponseMessage`](../HttpResponseMessage.md) や [`HttpResponseStream`](./HttpResponseStream.md) の `ensure_success_status_code` で 200〜299 以外のステータスを検出 |
| `Io` | [`IoError`](../../System.IO/types/IoError.md) | `net` | 下位 TCP / TLS 入出力失敗、タイムアウト（`TimedOut`）、キャンセル（`OperationCanceled`） |
| `Json` | [`JsonError`](../../System.Text.Json/types/JsonError.md) | `net` + `json` | JSON のシリアライズまたはデシリアライズに失敗 |

### 実装トレイト

| トレイト | 変換・挙動の概要 |
| :--- | :--- |
| `Debug` | 各バリアント名と内部ペイロードを出力します。 |
| `core::fmt::Display` | バリアントごとに日本語のエラー説明文字列を出力します（`Io` は `IoErrorKind` を出力）。 |
| `From<UriError> for HttpError` | `HttpError::InvalidUri(err)` へ変換します。 |
| `From<IoError> for HttpError` | `HttpError::Io(err)` へ変換します。 |
| `From<OperationCanceledError> for HttpError` | [`OperationCanceledError`](../../System.Threading/types/OperationCanceledError.md) を `HttpError::canceled()` へ変換します。 |
| `From<TimeoutError> for HttpError` | [`TimeoutError`](../../System.Threading/types/TaskCombinatorTypes.md) を `HttpError::Io(IoError::from(err))` へ変換します。 |
| `From<JsonError> for HttpError` | `feature = "json"` 有効時に `HttpError::Json(err)` へ変換します。 |
| `From<HttpError> for IoError` | `Io` はそのまま取り出し、`ConnectionClosed` は `UnexpectedEof`、`InvalidUtf8` は `InvalidUtf8`、`InvalidUri` / `UnsupportedScheme` は `InvalidInput`、`StatusCode` は `Other`、それ以外は `InvalidData` の `IoError` へ変換します。 |

## メソッド一覧

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `httperror_canceled` (`HttpError::canceled`) | `TaskCanceledException` 生成相当 | `Self` | キャンセル状態を表す `HttpError` を生成します | [例](../../../examples/System.Net.Http/types/HttpError.md#httperror_canceled) |
| `httperror_is_canceled` (`HttpError::is_canceled`) | `OperationCanceledException` 判定 | `bool` | キャンセルによる中断かを判定します | [例](../../../examples/System.Net.Http/types/HttpError.md#httperror_is_canceled) |
| `httperror_is_timeout` (`HttpError::is_timeout`) | `TimeoutException` 判定 | `bool` | タイムアウトによる失敗かを判定します | [例](../../../examples/System.Net.Http/types/HttpError.md#httperror_is_timeout) |
| `httperror_is_connection_closed` (`HttpError::is_connection_closed`) | 独自拡張 | `bool` | レスポンス先頭受信前の接続切断かを判定します | [例](../../../examples/System.Net.Http/types/HttpError.md#httperror_is_connection_closed) |
| `httperror_status_code` (`HttpError::status_code`) | `HttpRequestException.StatusCode` | `Option<HttpStatusCode>` | `StatusCode` バリアントのステータスコードを取得します | [例](../../../examples/System.Net.Http/types/HttpError.md#httperror_status_code) |
| `httperror_json_error` (`HttpError::json_error`) | 独自拡張 | `Option<&JsonError>` | `Json` バリアントの内部 `JsonError` 参照を取得します（`json` Feature 時） | [例](../../../examples/System.Net.Http/types/HttpError.md#httperror_json_error) |

## メソッド詳細

### httperror_canceled
[コード例を見る](../../../examples/System.Net.Http/types/HttpError.md#httperror_canceled)

```rust
pub const fn canceled() -> Self
```

`IoErrorKind::OperationCanceled` を保持する `HttpError::Io` を定数文脈でも構築可能な `const fn` として生成します。

* **引数：** なし
* **戻り値：** キャンセルを表す `HttpError`

### httperror_is_canceled
[コード例を見る](../../../examples/System.Net.Http/types/HttpError.md#httperror_is_canceled)

```rust
pub const fn is_canceled(&self) -> bool
```

エラーが `HttpError::Io` かつその `IoErrorKind` が `OperationCanceled` であるかを判定します。

* **引数：** なし
* **戻り値：** キャンセルエラーなら `true`、それ以外は `false`

### httperror_is_timeout
[コード例を見る](../../../examples/System.Net.Http/types/HttpError.md#httperror_is_timeout)

```rust
pub const fn is_timeout(&self) -> bool
```

エラーが `HttpError::Io` かつその `IoErrorKind` が `TimedOut` であるかを判定します。

* **引数：** なし
* **戻り値：** タイムアウトエラーなら `true`、それ以外は `false`

### httperror_is_connection_closed
[コード例を見る](../../../examples/System.Net.Http/types/HttpError.md#httperror_is_connection_closed)

```rust
pub const fn is_connection_closed(&self) -> bool
```

エラーが `HttpError::ConnectionClosed`（レスポンスヘッダー受信前の接続切断）であるかを判定します。

* **引数：** なし
* **戻り値：** `ConnectionClosed` なら `true`、それ以外は `false`

### httperror_status_code
[コード例を見る](../../../examples/System.Net.Http/types/HttpError.md#httperror_status_code)

```rust
pub const fn status_code(&self) -> Option<HttpStatusCode>
```

エラーが `HttpError::StatusCode { status, .. }` バリアントである場合にその [`HttpStatusCode`](./HttpStatusCode.md) を返します。

* **引数：** なし
* **戻り値：** `StatusCode` バリアントなら `Some(HttpStatusCode)`、それ以外は `None`

### httperror_json_error
[コード例を見る](../../../examples/System.Net.Http/types/HttpError.md#httperror_json_error)

```rust
#[cfg(feature = "json")]
pub const fn json_error(&self) -> Option<&JsonError>
```

`json` Feature が有効な場合に、`HttpError::Json(err)` バリアントが保持する [`JsonError`](../../System.Text.Json/types/JsonError.md) への参照を返します。

* **引数：** なし
* **戻り値：** `Json` バリアントなら `Some(&JsonError)`、それ以外は `None`
