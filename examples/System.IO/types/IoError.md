[サンプル集トップ](../../index.md) > [System.IO](../index.md) > IoError ｜ [仕様リファレンスへ戻る](../../../docs/System.IO/types/IoError.md)

# IoError コード例

`IoError`・`IoErrorKind`・`IoResult<T>` のコンパイル可能な Panic-Free コード例です。

## ioerror_new
[仕様を見る](../../../docs/System.IO/types/IoError.md#ioerror_new)

```rust
use dotrs::prelude::*;

const CUSTOM_ERR: IoError = IoError::new(IoErrorKind::InvalidInput, "入力長が 0 です");

fn validate_non_empty(data: &[u8]) -> IoResult<()> {
    if data.is_empty() {
        return Err(CUSTOM_ERR);
    }
    Ok(())
}
```

## ioerror_from_os_error
[仕様を見る](../../../docs/System.IO/types/IoError.md#ioerror_from_os_error)

```rust
use dotrs::prelude::*;

fn build_os_error(code: u32) -> IoError {
    IoError::from_os_error(code)
}
```

## ioerror_kind
[仕様を見る](../../../docs/System.IO/types/IoError.md#ioerror_kind)

```rust
use dotrs::prelude::*;

fn is_retryable(err: &IoError) -> bool {
    matches!(
        err.kind(),
        IoErrorKind::Interrupted | IoErrorKind::WouldBlock | IoErrorKind::TimedOut
    )
}
```

## ioerror_raw_os_error
[仕様を見る](../../../docs/System.IO/types/IoError.md#ioerror_raw_os_error)

```rust
use dotrs::prelude::*;

fn format_os_code(err: &IoError) -> String {
    match err.raw_os_error() {
        Some(code) => format!("OS error code: {code}"),
        None => String::from("no OS error code"),
    }
}
```

## ioerror_message
[仕様を見る](../../../docs/System.IO/types/IoError.md#ioerror_message)

```rust
use dotrs::prelude::*;

fn inspect_message() -> &'static str {
    let err = IoError::new(IoErrorKind::UnexpectedEof, "途中で終了しました");
    err.message().unwrap_or("メッセージなし")
}
```

## basic_usage
[仕様を見る](../../../docs/System.IO/types/IoError.md)

```rust
use dotrs::prelude::*;

fn read_header_byte(reader: &mut impl Read) -> IoResult<u8> {
    let mut buf = [0u8; 1];
    reader.read_exact(&mut buf)?;
    match buf.first() {
        Some(&b) => Ok(b),
        None => Err(IoError::new(IoErrorKind::UnexpectedEof, "空データ")),
    }
}

fn handle_sample() -> String {
    let mut empty: &[u8] = b"";
    match read_header_byte(&mut empty) {
        Ok(b) => format!("byte={b}"),
        Err(err) => match err.kind() {
            IoErrorKind::UnexpectedEof => format!("EOF: {err}"),
            _ => format!("Other: {err}"),
        },
    }
}
```
