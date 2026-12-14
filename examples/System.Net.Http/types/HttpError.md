[サンプル集トップ](../../index.md) > [System.Net.Http](../index.md) > HttpError ｜ [仕様リファレンスへ戻る](../../../docs/System.Net.Http/types/HttpError.md)

# HttpError コード例

`HttpResult<T>`、および `HttpError` の全バリアント分岐と全 6 公開メソッドに関する Panic-Free なコンパイル可能コード例です。

## httpresult_usage
[仕様を見る](../../../docs/System.Net.Http/types/HttpError.md#httpresult)

```rust
use dotrs::prelude::*;

fn build_validated_get(url: &str) -> HttpResult<HttpRequestMessage> {
    let uri = Uri::parse(url)?;
    if !uri.is_http() && !uri.is_https() {
        return Err(HttpError::UnsupportedScheme);
    }
    Ok(HttpRequestMessage::new(HttpMethod::Get, uri))
}
```

## httperror_usage
[仕様を見る](../../../docs/System.Net.Http/types/HttpError.md#httperror)

```rust
use dotrs::prelude::*;

fn describe_http_error(err: &HttpError) -> String {
    match err {
        HttpError::InvalidUri(u) => format!("URI 不正: {}", u),
        HttpError::UnsupportedScheme => String::from("http / https 以外のスキーム"),
        HttpError::InvalidHeader(msg) => format!("ヘッダー不正: {}", msg),
        HttpError::InvalidProtocol(msg) => format!("プロトコル違反: {}", msg),
        HttpError::HeadersTooLarge => String::from("ヘッダーサイズ上限超過"),
        HttpError::BodyTooLarge => String::from("ボディサイズ上限超過"),
        HttpError::TooManyRedirects => String::from("リダイレクト回数超過"),
        HttpError::InvalidUtf8 => String::from("UTF-8 変換失敗"),
        HttpError::ConnectionClosed => String::from("応答前の接続切断"),
        HttpError::StatusCode { status, reason } => {
            format!("HTTP {} {}", status.as_u16(), reason)
        }
        HttpError::Io(io_err) => format!("I/O 障害: {:?}", io_err.kind()),
        #[cfg(feature = "json")]
        HttpError::Json(json_err) => format!("JSON エラー: {}", json_err),
    }
}
```

## httperror_canceled
[仕様を見る](../../../docs/System.Net.Http/types/HttpError.md#httperror_canceled)

```rust
use dotrs::prelude::*;

fn make_canceled_result() -> HttpResult<()> {
    const ERR: HttpError = HttpError::canceled();
    Err(ERR)
}
```

## httperror_is_canceled
[仕様を見る](../../../docs/System.Net.Http/types/HttpError.md#httperror_is_canceled)

```rust
use dotrs::prelude::*;

fn check_canceled_flag() -> bool {
    let err = HttpError::canceled();
    err.is_canceled()
}
```

## httperror_is_timeout
[仕様を見る](../../../docs/System.Net.Http/types/HttpError.md#httperror_is_timeout)

```rust
use dotrs::prelude::*;

fn check_timeout_flag() -> bool {
    let io_timeout = IoError::new(IoErrorKind::TimedOut, "接続タイムアウト");
    let err = HttpError::from(io_timeout);
    err.is_timeout()
}
```

## httperror_is_connection_closed
[仕様を見る](../../../docs/System.Net.Http/types/HttpError.md#httperror_is_connection_closed)

```rust
use dotrs::prelude::*;

fn check_connection_closed_flag() -> bool {
    let err = HttpError::ConnectionClosed;
    err.is_connection_closed()
}
```

## httperror_status_code
[仕様を見る](../../../docs/System.Net.Http/types/HttpError.md#httperror_status_code)

```rust
use dotrs::prelude::*;

fn extract_error_status() -> Option<HttpStatusCode> {
    let res = HttpResponseMessage::new(HttpStatusCode::NOT_FOUND);
    match res.ensure_success_status_code() {
        Ok(_) => None,
        Err(err) => err.status_code(),
    }
}
```

## httperror_json_error
[仕様を見る](../../../docs/System.Net.Http/types/HttpError.md#httperror_json_error)

```rust
use dotrs::prelude::*;

#[cfg(feature = "json")]
fn inspect_json_error_line(err: &HttpError) -> Option<usize> {
    err.json_error().map(|je| je.line())
}
```
