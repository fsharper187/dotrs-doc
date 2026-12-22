[サンプル集トップ](../../index.md) > [System.Text.Toml](../index.md) > TomlError ｜ [仕様リファレンスへ戻る](../../../docs/System.Text.Toml/types/TomlError.md)

# TomlError / TomlErrorKind / TomlResult コード例

`TomlError`、`TomlErrorKind`、`TomlResult<T>` の生成・位置情報およびキーパス付与・情報取得・`IoError` 双方向変換の例です（要 `feature = "toml"`）。

## tomlerror_new

[仕様を見る](../../../docs/System.Text.Toml/types/TomlError.md#tomlerror_new)

```rust
use dotrs::System::Text::Toml::{TomlError, TomlErrorKind, TomlResult};

fn require_positive(val: i64) -> TomlResult<u64> {
    if val < 0 {
        return Err(TomlError::new(
            TomlErrorKind::ValueOutOfRange,
            "負の整数は指定できません",
        ));
    }
    Ok(val as u64)
}
```

## tomlerror_with_position

[仕様を見る](../../../docs/System.Text.Toml/types/TomlError.md#tomlerror_with_position)

```rust
use alloc::format;
use dotrs::System::Text::Toml::{TomlError, TomlErrorKind};

fn demo_with_position() -> bool {
    let err = TomlError::new(TomlErrorKind::SyntaxError, "キーの後に '=' が必要です")
        .with_position(3, 5, 24);
    let text = format!("{err}");
    text == "TOML 構文エラー: (3行目 5列目) キーの後に '=' が必要です"
}
```

## tomlerror_with_key_path

[仕様を見る](../../../docs/System.Text.Toml/types/TomlError.md#tomlerror_with_key_path)

```rust
use dotrs::System::Text::Toml::{TomlError, TomlErrorKind};

fn demo_with_key_path() -> bool {
    let err = TomlError::new(TomlErrorKind::TypeMismatch, "整数が必要です")
        .with_key_path("server.port");
    err.key_path() == Some("server.port")
}
```

## tomlerror_prepend_key_segment

[仕様を見る](../../../docs/System.Text.Toml/types/TomlError.md#tomlerror_prepend_key_segment)

```rust
use dotrs::System::Text::Toml::{TomlError, TomlErrorKind};

fn demo_prepend_key_segment() -> bool {
    let nested = TomlError::new(TomlErrorKind::KeyNotFound, "必須キーが不足しています")
        .with_key_path("max_connections")
        .prepend_key_segment("pool");
    let quoted = TomlError::new(TomlErrorKind::KeyNotFound, "必須キーが不足しています")
        .with_key_path("host")
        .prepend_key_segment("api.v1");
    nested.key_path() == Some("pool.max_connections")
        && quoted.key_path() == Some("\"api.v1\".host")
}
```

## tomlerror_with_position_if_absent

[仕様を見る](../../../docs/System.Text.Toml/types/TomlError.md#tomlerror_with_position_if_absent)

```rust
use dotrs::System::Text::Toml::{TomlError, TomlErrorKind};

fn demo_with_position_if_absent() -> bool {
    let already_set = TomlError::new(TomlErrorKind::SyntaxError, "構文エラー")
        .with_position(2, 1, 10)
        .with_position_if_absent(9, 9, 99);
    let initially_empty = TomlError::new(TomlErrorKind::InvalidDateTime, "不正な日時")
        .with_position_if_absent(4, 8, 42);

    already_set.line() == Some(2)
        && already_set.column() == Some(1)
        && initially_empty.line() == Some(4)
        && initially_empty.byte_offset() == Some(42)
}
```

## tomlerror_with_io_kind

[仕様を見る](../../../docs/System.Text.Toml/types/TomlError.md#tomlerror_with_io_kind)

```rust
use dotrs::System::IO::{IoError, IoErrorKind};
use dotrs::System::Text::Toml::{TomlError, TomlErrorKind};

fn demo_with_io_kind() -> bool {
    let err = TomlError::new(TomlErrorKind::Io, "対象ファイルが見つかりません")
        .with_io_kind(IoErrorKind::NotFound);
    let io_err = IoError::from(err);
    io_err.kind() == IoErrorKind::NotFound
}
```

## tomlerror_kind

[仕様を見る](../../../docs/System.Text.Toml/types/TomlError.md#tomlerror_kind)

```rust
use dotrs::System::Text::Toml::{TomlErrorKind, parse};

fn is_duplicate_key(input: &str) -> bool {
    match parse(input) {
        Err(err) => err.kind() == TomlErrorKind::DuplicateKey,
        Ok(_) => false,
    }
}
```

## tomlerror_message

[仕様を見る](../../../docs/System.Text.Toml/types/TomlError.md#tomlerror_message)

```rust
use dotrs::System::Text::Toml::{TomlError, TomlErrorKind};

fn demo_message() -> bool {
    let err = TomlError::new(TomlErrorKind::InvalidPath, "空のドットパスは指定できません");
    err.message() == "空のドットパスは指定できません"
}
```

## tomlerror_line

[仕様を見る](../../../docs/System.Text.Toml/types/TomlError.md#tomlerror_line)

```rust
use dotrs::System::Text::Toml::parse;

fn error_line(input: &str) -> Option<usize> {
    match parse(input) {
        Err(err) => err.line(),
        Ok(_) => None,
    }
}
```

## tomlerror_column

[仕様を見る](../../../docs/System.Text.Toml/types/TomlError.md#tomlerror_column)

```rust
use dotrs::System::Text::Toml::parse;

fn error_column(input: &str) -> Option<usize> {
    match parse(input) {
        Err(err) => err.column(),
        Ok(_) => None,
    }
}
```

## tomlerror_byte_offset

[仕様を見る](../../../docs/System.Text.Toml/types/TomlError.md#tomlerror_byte_offset)

```rust
use dotrs::System::Text::Toml::{TomlError, TomlErrorKind};

fn demo_byte_offset() -> bool {
    let err = TomlError::new(TomlErrorKind::InvalidEscape, "不正なエスケープ")
        .with_position(1, 7, 6);
    err.byte_offset() == Some(6)
}
```

## tomlerror_key_path

[仕様を見る](../../../docs/System.Text.Toml/types/TomlError.md#tomlerror_key_path)

```rust
use dotrs::System::Text::Toml::{TomlError, TomlErrorKind};

fn demo_key_path(err: &TomlError) -> bool {
    match err.kind() {
        TomlErrorKind::KeyNotFound | TomlErrorKind::UnknownKey => err.key_path().is_some(),
        _ => false,
    }
}
```

## tomlerror_io_error_kind

[仕様を見る](../../../docs/System.Text.Toml/types/TomlError.md#tomlerror_io_error_kind)

```rust
use dotrs::System::IO::{IoError, IoErrorKind};
use dotrs::System::Text::Toml::{TomlError, TomlErrorKind};

fn demo_io_roundtrip() -> bool {
    let src_io = IoError::new(IoErrorKind::UnexpectedEof, "途中で終了しました");
    let toml_err = TomlError::from(src_io);
    let kind_ok = toml_err.kind() == TomlErrorKind::UnexpectedEof
        && toml_err.io_error_kind() == Some(IoErrorKind::UnexpectedEof);
    let back_io = IoError::from(toml_err);
    kind_ok && back_io.kind() == IoErrorKind::UnexpectedEof
}
```

## tomlerrorkind_as_jp

[仕様を見る](../../../docs/System.Text.Toml/types/TomlError.md#tomlerrorkind_as_jp)

```rust
use dotrs::System::Text::Toml::TomlErrorKind;

const QUOTA_LABEL: &str = TomlErrorKind::QuotaExceeded.as_jp();

fn demo_as_jp() -> bool {
    QUOTA_LABEL == "上限クォータ超過"
        && TomlErrorKind::DuplicateKey.as_jp() == "キーの重複定義"
        && TomlErrorKind::UnknownKey.as_jp() == "未知のキー"
}
```
