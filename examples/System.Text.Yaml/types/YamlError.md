[サンプル集トップ](../../index.md) > [System.Text.Yaml](../index.md) > YamlError ｜ [仕様リファレンスへ戻る](../../../docs/System.Text.Yaml/types/YamlError.md)

# YamlError / YamlErrorKind / YamlResult コード例

`YamlError`、`YamlErrorKind`、`YamlResult<T>` の生成・位置情報およびキーパス付与・情報取得・`IoError` 双方向変換の例です（要 `feature = "yaml"`）。

## yamlerror_new

[仕様を見る](../../../docs/System.Text.Yaml/types/YamlError.md#yamlerror_new)

```rust
use dotrs::System::Text::Yaml::{YamlError, YamlErrorKind, YamlResult};

fn require_non_negative(val: i64) -> YamlResult<u64> {
    if val < 0 {
        return Err(YamlError::new(
            YamlErrorKind::ValueOutOfRange,
            "負の整数は指定できません",
        ));
    }
    Ok(val as u64)
}
```

## yamlerror_with_position

[仕様を見る](../../../docs/System.Text.Yaml/types/YamlError.md#yamlerror_with_position)

```rust
use alloc::format;
use dotrs::System::Text::Yaml::{YamlError, YamlErrorKind};

fn demo_with_position() -> bool {
    let err = YamlError::new(
        YamlErrorKind::InvalidTabIndentation,
        "字下げにタブは使えません",
    )
    .with_position(2, 1, 3);
    let text = format!("{err}");
    text == "YAML 字下げ領域のタブ文字: (2行目 1列目) 字下げにタブは使えません"
}
```

## yamlerror_with_position_if_absent

[仕様を見る](../../../docs/System.Text.Yaml/types/YamlError.md#yamlerror_with_position_if_absent)

```rust
use dotrs::System::Text::Yaml::{YamlError, YamlErrorKind};

fn demo_with_position_if_absent() -> bool {
    let already_set = YamlError::new(YamlErrorKind::SyntaxError, "構文エラー")
        .with_position(2, 1, 10)
        .with_position_if_absent(9, 9, 99);
    let initially_empty = YamlError::new(YamlErrorKind::InvalidDirective, "不正なディレクティブ")
        .with_position_if_absent(1, 1, 0);

    already_set.line() == Some(2)
        && already_set.column() == Some(1)
        && initially_empty.line() == Some(1)
        && initially_empty.byte_offset() == Some(0)
}
```

## yamlerror_with_key_path

[仕様を見る](../../../docs/System.Text.Yaml/types/YamlError.md#yamlerror_with_key_path)

```rust
use dotrs::System::Text::Yaml::{YamlError, YamlErrorKind};

fn demo_with_key_path() -> bool {
    let err = YamlError::new(YamlErrorKind::TypeMismatch, "整数が必要です")
        .with_key_path("server.port");
    err.key_path() == Some("server.port")
}
```

## yamlerror_prepend_key_segment

[仕様を見る](../../../docs/System.Text.Yaml/types/YamlError.md#yamlerror_prepend_key_segment)

```rust
use dotrs::System::Text::Yaml::{YamlError, YamlErrorKind};

fn demo_prepend_key_segment() -> bool {
    let nested = YamlError::new(YamlErrorKind::KeyNotFound, "必須キーが不足しています")
        .with_key_path("timeout")
        .prepend_key_segment("client");
    let quoted = YamlError::new(YamlErrorKind::KeyNotFound, "必須キーが不足しています")
        .with_key_path("host")
        .prepend_key_segment("api.v1");
    nested.key_path() == Some("client.timeout") && quoted.key_path() == Some("\"api.v1\".host")
}
```

## yamlerror_with_io_kind

[仕様を見る](../../../docs/System.Text.Yaml/types/YamlError.md#yamlerror_with_io_kind)

```rust
use dotrs::System::IO::{IoError, IoErrorKind};
use dotrs::System::Text::Yaml::{YamlError, YamlErrorKind};

fn demo_with_io_kind() -> bool {
    let err = YamlError::new(YamlErrorKind::Io, "対象ファイルが見つかりません")
        .with_io_kind(IoErrorKind::NotFound);
    let io_err = IoError::from(err);
    io_err.kind() == IoErrorKind::NotFound
}
```

## yamlerror_kind

[仕様を見る](../../../docs/System.Text.Yaml/types/YamlError.md#yamlerror_kind)

```rust
use dotrs::System::Text::Yaml::{YamlErrorKind, parse};

fn is_cyclic_alias(input: &str) -> bool {
    match parse(input) {
        Err(err) => err.kind() == YamlErrorKind::CyclicAlias,
        Ok(_) => false,
    }
}
```

## yamlerror_message

[仕様を見る](../../../docs/System.Text.Yaml/types/YamlError.md#yamlerror_message)

```rust
use dotrs::System::Text::Yaml::{YamlError, YamlErrorKind};

fn demo_message() -> bool {
    let err = YamlError::new(YamlErrorKind::InvalidPath, "空の探索パスは指定できません");
    err.message() == "空の探索パスは指定できません"
}
```

## yamlerror_line

[仕様を見る](../../../docs/System.Text.Yaml/types/YamlError.md#yamlerror_line)

```rust
use dotrs::System::Text::Yaml::parse;

fn error_line(input: &str) -> Option<usize> {
    match parse(input) {
        Err(err) => err.line(),
        Ok(_) => None,
    }
}
```

## yamlerror_column

[仕様を見る](../../../docs/System.Text.Yaml/types/YamlError.md#yamlerror_column)

```rust
use dotrs::System::Text::Yaml::parse;

fn error_column(input: &str) -> Option<usize> {
    match parse(input) {
        Err(err) => err.column(),
        Ok(_) => None,
    }
}
```

## yamlerror_byte_offset

[仕様を見る](../../../docs/System.Text.Yaml/types/YamlError.md#yamlerror_byte_offset)

```rust
use dotrs::System::Text::Yaml::{YamlError, YamlErrorKind};

fn demo_byte_offset() -> bool {
    let err = YamlError::new(YamlErrorKind::InvalidEscape, "不正なエスケープ")
        .with_position(1, 7, 6);
    err.byte_offset() == Some(6)
}
```

## yamlerror_key_path

[仕様を見る](../../../docs/System.Text.Yaml/types/YamlError.md#yamlerror_key_path)

```rust
use dotrs::System::Text::Yaml::{YamlError, YamlErrorKind};

fn has_target_key_path(err: &YamlError) -> bool {
    match err.kind() {
        YamlErrorKind::KeyNotFound | YamlErrorKind::UnknownKey => err.key_path().is_some(),
        _ => false,
    }
}
```

## yamlerror_io_error_kind

[仕様を見る](../../../docs/System.Text.Yaml/types/YamlError.md#yamlerror_io_error_kind)

```rust
use dotrs::System::IO::{IoError, IoErrorKind};
use dotrs::System::Text::Yaml::{YamlError, YamlErrorKind};

fn demo_io_roundtrip() -> bool {
    let src_io = IoError::new(IoErrorKind::UnexpectedEof, "途中で終了しました");
    let yaml_err = YamlError::from(src_io);
    let kind_ok = yaml_err.kind() == YamlErrorKind::UnexpectedEof
        && yaml_err.io_error_kind() == Some(IoErrorKind::UnexpectedEof);
    let back_io = IoError::from(yaml_err);
    kind_ok && back_io.kind() == IoErrorKind::UnexpectedEof
}
```

## yamlerrorkind_as_jp

[仕様を見る](../../../docs/System.Text.Yaml/types/YamlError.md#yamlerrorkind_as_jp)

```rust
use dotrs::System::Text::Yaml::YamlErrorKind;

const QUOTA_LABEL: &str = YamlErrorKind::QuotaExceeded.as_jp();

fn demo_as_jp() -> bool {
    QUOTA_LABEL == "上限クォータ超過"
        && YamlErrorKind::CyclicAlias.as_jp() == "循環エイリアス参照"
        && YamlErrorKind::InvalidTabIndentation.as_jp() == "字下げ領域のタブ文字"
}
```
