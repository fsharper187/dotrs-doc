[サンプル集トップ](../../index.md) > [System.Net.Http](../index.md) > HttpStatusCode ｜ [仕様リファレンスへ戻る](../../../docs/System.Net.Http/types/HttpStatusCode.md)

# HttpStatusCode コード例

`HttpStatusCode` の全 8 公開メソッドおよび定数利用に関する Panic-Free なコンパイル可能コード例です。

## from_u16
[仕様を見る](../../../docs/System.Net.Http/types/HttpStatusCode.md#from_u16)

```rust
use dotrs::prelude::*;

fn parse_status_code(raw: u16) -> HttpResult<HttpStatusCode> {
    let status = HttpStatusCode::from_u16(raw)?;
    Ok(status)
}
```

## as_u16
[仕様を見る](../../../docs/System.Net.Http/types/HttpStatusCode.md#as_u16)

```rust
use dotrs::prelude::*;

fn status_numeric_values() -> (u16, u16) {
    const OK_NUM: u16 = HttpStatusCode::OK.as_u16();
    (OK_NUM, HttpStatusCode::TOO_MANY_REQUESTS.as_u16())
}
```

## is_informational
[仕様を見る](../../../docs/System.Net.Http/types/HttpStatusCode.md#is_informational)

```rust
use dotrs::prelude::*;

fn check_informational() -> (bool, bool) {
    (
        HttpStatusCode::CONTINUE.is_informational(),
        HttpStatusCode::OK.is_informational(),
    )
}
```

## is_success
[仕様を見る](../../../docs/System.Net.Http/types/HttpStatusCode.md#is_success)

```rust
use dotrs::prelude::*;

fn check_success() -> (bool, bool) {
    (
        HttpStatusCode::CREATED.is_success(),
        HttpStatusCode::NOT_FOUND.is_success(),
    )
}
```

## is_redirection
[仕様を見る](../../../docs/System.Net.Http/types/HttpStatusCode.md#is_redirection)

```rust
use dotrs::prelude::*;

fn check_redirection() -> (bool, bool) {
    (
        HttpStatusCode::TEMPORARY_REDIRECT.is_redirection(),
        HttpStatusCode::BAD_REQUEST.is_redirection(),
    )
}
```

## is_client_error
[仕様を見る](../../../docs/System.Net.Http/types/HttpStatusCode.md#is_client_error)

```rust
use dotrs::prelude::*;

fn check_client_error() -> (bool, bool) {
    (
        HttpStatusCode::UNPROCESSABLE_CONTENT.is_client_error(),
        HttpStatusCode::INTERNAL_SERVER_ERROR.is_client_error(),
    )
}
```

## is_server_error
[仕様を見る](../../../docs/System.Net.Http/types/HttpStatusCode.md#is_server_error)

```rust
use dotrs::prelude::*;

fn check_server_error() -> (bool, bool) {
    (
        HttpStatusCode::SERVICE_UNAVAILABLE.is_server_error(),
        HttpStatusCode::NO_CONTENT.is_server_error(),
    )
}
```

## reason_phrase
[仕様を見る](../../../docs/System.Net.Http/types/HttpStatusCode.md#reason_phrase)

```rust
use dotrs::prelude::*;

fn inspect_reason_phrases() -> HttpResult<(&'static str, &'static str)> {
    let custom = HttpStatusCode::from_u16(418)?;
    Ok((
        HttpStatusCode::GATEWAY_TIMEOUT.reason_phrase(),
        custom.reason_phrase(),
    ))
}
```
