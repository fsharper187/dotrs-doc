[サンプル集トップ](../../index.md) > [runtime](../index.md) > RuntimeError ｜ [仕様リファレンスへ戻る](../../../docs/runtime/types/RuntimeError.md)

# RuntimeError コード例

## new

[仕様を見る](../../../docs/runtime/types/RuntimeError.md#new)

```rust
use dotrs::runtime::{RuntimeError, RuntimeErrorKind};

pub fn make_not_found_error() -> RuntimeError {
    RuntimeError::new(RuntimeErrorKind::NotFound)
}
```

## kind

[仕様を見る](../../../docs/runtime/types/RuntimeError.md#kind)

```rust
use dotrs::runtime::{RuntimeError, RuntimeErrorKind};

pub fn is_retryable(err: RuntimeError) -> bool {
    match err.kind() {
        RuntimeErrorKind::WouldBlock | RuntimeErrorKind::TimedOut => true,
        RuntimeErrorKind::UnsupportedPlatform
        | RuntimeErrorKind::AlreadyInitialized
        | RuntimeErrorKind::NotInitialized
        | RuntimeErrorKind::InvalidInput
        | RuntimeErrorKind::NotFound
        | RuntimeErrorKind::PermissionDenied
        | RuntimeErrorKind::AlreadyExists
        | RuntimeErrorKind::ConnectionRefused
        | RuntimeErrorKind::ConnectionReset
        | RuntimeErrorKind::AddrInUse
        | RuntimeErrorKind::IoError => false,
    }
}
```

## message

[仕様を見る](../../../docs/runtime/types/RuntimeError.md#message)

```rust
use dotrs::runtime::{RuntimeError, RuntimeErrorKind};

pub fn error_text() -> &'static str {
    let err = RuntimeError::new(RuntimeErrorKind::UnsupportedPlatform);
    err.message()
}
```
