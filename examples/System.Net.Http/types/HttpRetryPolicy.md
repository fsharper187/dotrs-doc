[サンプル集トップ](../../index.md) > [System.Net.Http](../index.md) > HttpRetryPolicy ｜ [仕様リファレンスへ戻る](../../../docs/System.Net.Http/types/HttpRetryPolicy.md)

# HttpRetryPolicy コード例

`HttpRetryPolicy` の全 7 公開メソッドに関する Panic-Free なコンパイル可能コード例です。

## none
[仕様を見る](../../../docs/System.Net.Http/types/HttpRetryPolicy.md#none)

```rust
use dotrs::prelude::*;

fn build_no_retry_client() -> HttpClient {
    let policy = HttpRetryPolicy::none();
    HttpClient::builder().retry_policy(policy).build()
}
```

## standard
[仕様を見る](../../../docs/System.Net.Http/types/HttpRetryPolicy.md#standard)

```rust
use dotrs::prelude::*;

fn build_standard_retry_client() -> HttpClient {
    const POLICY: HttpRetryPolicy = HttpRetryPolicy::standard();
    HttpClient::builder().retry_policy(POLICY).build()
}
```

## with_max_retries
[仕様を見る](../../../docs/System.Net.Http/types/HttpRetryPolicy.md#with_max_retries)

```rust
use dotrs::prelude::*;

fn custom_retry_count() -> HttpRetryPolicy {
    HttpRetryPolicy::standard().with_max_retries(5)
}
```

## with_initial_backoff
[仕様を見る](../../../docs/System.Net.Http/types/HttpRetryPolicy.md#with_initial_backoff)

```rust
use core::time::Duration;
use dotrs::prelude::*;

fn custom_initial_backoff() -> HttpRetryPolicy {
    HttpRetryPolicy::standard().with_initial_backoff(Duration::from_millis(50))
}
```

## with_max_backoff
[仕様を見る](../../../docs/System.Net.Http/types/HttpRetryPolicy.md#with_max_backoff)

```rust
use core::time::Duration;
use dotrs::prelude::*;

fn custom_max_backoff() -> HttpRetryPolicy {
    HttpRetryPolicy::standard().with_max_backoff(Duration::from_secs(2))
}
```

## with_retry_non_idempotent
[仕様を見る](../../../docs/System.Net.Http/types/HttpRetryPolicy.md#with_retry_non_idempotent)

```rust
use dotrs::prelude::*;

fn enable_post_retry() -> HttpRetryPolicy {
    HttpRetryPolicy::standard().with_retry_non_idempotent(true)
}
```

## with_respect_retry_after
[仕様を見る](../../../docs/System.Net.Http/types/HttpRetryPolicy.md#with_respect_retry_after)

```rust
use dotrs::prelude::*;

fn ignore_retry_after_header() -> HttpRetryPolicy {
    HttpRetryPolicy::standard().with_respect_retry_after(false)
}
```
