[サンプル集トップ](../../index.md) > [System.Xml](../index.md) > XmlError ｜ [仕様リファレンスへ戻る](../../../docs/System.Xml/types/XmlError.md)

# XmlError / XmlErrorKind / XmlResult コード例

すべてのサンプルは `#![no_std]` + `alloc`（`dotrs` の `features = ["xml"]`、`dotrs::prelude` 非収録のため `dotrs::System::Xml::*` を明示インポート）環境を前提とし、パニック誘発や直接添字・範囲スライスを使用しません。

## xmlresult_usage
[仕様を見る](../../../docs/System.Xml/types/XmlError.md#xmlresult)

```rust
use alloc::string::String;
use dotrs::System::IO::{IoError, IoResult};
use dotrs::System::Xml::{XDocument, XmlError, XmlErrorKind, XmlResult};

fn extract_root_value(xml: &str) -> XmlResult<String> {
    let doc = XDocument::parse(xml)?;
    let root = doc.root().ok_or_else(|| {
        XmlError::new(XmlErrorKind::MissingRootElement, "ルート要素が存在しません")
    })?;
    Ok(root.value())
}

// IoError との双方向 From 変換により、? 演算子で相互に伝播できます
fn propagate_as_io_error(xml: &str) -> IoResult<String> {
    let value = extract_root_value(xml)?;
    Ok(value)
}

fn propagate_from_io_error(io_err: IoError) -> XmlError {
    XmlError::from(io_err)
}
```

## xmlerrorkind_usage
[仕様を見る](../../../docs/System.Xml/types/XmlError.md#xmlerrorkind)

```rust
use dotrs::System::Xml::{XmlError, XmlErrorKind};

fn categorize_xml_error(err: &XmlError) -> &'static str {
    match err.kind() {
        XmlErrorKind::DtdProhibited
        | XmlErrorKind::ExternalEntityProhibited
        | XmlErrorKind::CyclicEntity
        | XmlErrorKind::QuotaExceeded => "セキュリティ・上限防御",
        XmlErrorKind::EncodingMismatch
        | XmlErrorKind::UnsupportedEncoding
        | XmlErrorKind::InvalidEncoding
        | XmlErrorKind::UnexpectedBom => "文字コード・BOM エラー",
        XmlErrorKind::InvalidPath | XmlErrorKind::PathNotFound => "パス・XPath エラー",
        XmlErrorKind::Io => "I/O エラー",
        kind => kind.as_jp(),
    }
}
```

## xmlerrorkind_as_jp
[仕様を見る](../../../docs/System.Xml/types/XmlError.md#xmlerrorkind_as_jp)

```rust
use dotrs::System::Xml::XmlErrorKind;

fn xmlerrorkind_as_jp_example() -> [&'static str; 4] {
    const DTD_LABEL: &str = XmlErrorKind::DtdProhibited.as_jp();
    const QUOTA_LABEL: &str = XmlErrorKind::QuotaExceeded.as_jp();
    [
        DTD_LABEL,                                // "DTD が禁止されています"
        QUOTA_LABEL,                              // "上限クォータ超過"
        XmlErrorKind::EncodingMismatch.as_jp(),   // "BOM と XML 宣言の文字コードが矛盾しています"
        XmlErrorKind::MismatchedEndTag.as_jp(),   // "開始・終了タグの不一致"
    ]
}
```

## xmlerror_new
[仕様を見る](../../../docs/System.Xml/types/XmlError.md#xmlerror_new)

```rust
use alloc::format;
use alloc::string::String;
use dotrs::System::Xml::{XmlError, XmlErrorKind};

fn xmlerror_new_example() -> String {
    let err = XmlError::new(XmlErrorKind::InvalidValue, "整数値が不正です");
    format!("{err}") // "XML 不正な値: 整数値が不正です"
}
```

## xmlerror_with_position
[仕様を見る](../../../docs/System.Xml/types/XmlError.md#xmlerror_with_position)

```rust
use alloc::format;
use alloc::string::String;
use dotrs::System::Xml::{XmlError, XmlErrorKind};

fn xmlerror_with_position_example() -> String {
    let err = XmlError::new(XmlErrorKind::SyntaxError, "属性値が閉じていません")
        .with_position(4, 12, 87);
    format!("{err}") // "XML 構文エラー: (4行目 12列目) [offset=87] 属性値が閉じていません"
}
```

## xmlerror_with_position_if_absent
[仕様を見る](../../../docs/System.Xml/types/XmlError.md#xmlerror_with_position_if_absent)

```rust
use dotrs::System::Xml::{XmlError, XmlErrorKind};

fn xmlerror_with_position_if_absent_example() -> (Option<usize>, Option<usize>) {
    let first = XmlError::new(XmlErrorKind::UnexpectedEof, "途中で終了しました")
        .with_position(2, 5, 20)
        .with_position_if_absent(9, 1, 100);
    let second = XmlError::new(XmlErrorKind::UnexpectedEof, "途中で終了しました")
        .with_position_if_absent(9, 1, 100);
    (first.line(), second.line()) // (Some(2), Some(9))
}
```

## xmlerror_with_path
[仕様を見る](../../../docs/System.Xml/types/XmlError.md#xmlerror_with_path)

```rust
use alloc::format;
use alloc::string::String;
use dotrs::System::Xml::{XmlError, XmlErrorKind};

fn xmlerror_with_path_example() -> String {
    let err = XmlError::new(XmlErrorKind::ValueOutOfRange, "ポート番号が範囲外です")
        .with_path("/configuration/server/port");
    format!("{err}")
    // "XML 値が表現範囲を超過しています: [パス: /configuration/server/port] ポート番号が範囲外です"
}
```

## xmlerror_with_path_if_absent
[仕様を見る](../../../docs/System.Xml/types/XmlError.md#xmlerror_with_path_if_absent)

```rust
use dotrs::System::Xml::{XmlError, XmlErrorKind};

fn xmlerror_with_path_if_absent_example() -> bool {
    let err = XmlError::new(XmlErrorKind::PathNotFound, "要素が見つかりません")
        .with_path("/root/item")
        .with_path_if_absent("/fallback");
    err.path() == Some("/root/item")
}
```

## xmlerror_with_non_empty_path_if_absent
[仕様を見る](../../../docs/System.Xml/types/XmlError.md#xmlerror_with_non_empty_path_if_absent)

```rust
use dotrs::System::Xml::{XmlError, XmlErrorKind};

fn xmlerror_with_non_empty_path_if_absent_example() -> bool {
    // 空文字列は無視されるため、後続の非空パスが設定されます
    let err = XmlError::new(XmlErrorKind::InvalidValue, "値が空です")
        .with_non_empty_path_if_absent("")
        .with_non_empty_path_if_absent("/root/name");
    err.path() == Some("/root/name")
}
```

## xmlerror_prepend_path_segment
[仕様を見る](../../../docs/System.Xml/types/XmlError.md#xmlerror_prepend_path_segment)

```rust
use dotrs::System::Xml::{XmlError, XmlErrorKind};

fn xmlerror_prepend_path_segment_example() -> bool {
    let err = XmlError::new(XmlErrorKind::InvalidValue, "数値変換に失敗しました")
        .prepend_path_segment("port")
        .prepend_path_segment("/server")
        .prepend_path_segment(""); // 空セグメントは無視
    err.path() == Some("/server/port")
}
```

## xmlerror_with_io_kind
[仕様を見る](../../../docs/System.Xml/types/XmlError.md#xmlerror_with_io_kind)

```rust
use dotrs::System::IO::{IoError, IoErrorKind};
use dotrs::System::Xml::{XmlError, XmlErrorKind};

fn xmlerror_with_io_kind_example() -> bool {
    let err = XmlError::new(XmlErrorKind::Io, "ファイルが見つかりません")
        .with_io_kind(IoErrorKind::NotFound);
    let io_err = IoError::from(err);
    io_err.kind() == IoErrorKind::NotFound
}
```

## xmlerror_kind
[仕様を見る](../../../docs/System.Xml/types/XmlError.md#xmlerror_kind)

```rust
use dotrs::System::Xml::{XDocument, XmlErrorKind};

fn xmlerror_kind_example() -> bool {
    let err = XDocument::parse("<!DOCTYPE r []><r/>").err();
    matches!(err.map(|e| e.kind()), Some(XmlErrorKind::DtdProhibited))
}
```

## xmlerror_message
[仕様を見る](../../../docs/System.Xml/types/XmlError.md#xmlerror_message)

```rust
use dotrs::System::Xml::{XmlError, XmlErrorKind};

fn xmlerror_message_example() -> bool {
    let err = XmlError::new(XmlErrorKind::DuplicateAttribute, "属性 id が重複しています");
    err.message() == "属性 id が重複しています"
}
```

## xmlerror_line
[仕様を見る](../../../docs/System.Xml/types/XmlError.md#xmlerror_line)

```rust
use dotrs::System::Xml::{XDocument, XmlErrorKind};

fn xmlerror_line_example() -> bool {
    let xml = "<configuration>\n  <system.web>\n    <compilation>\n      <bad></wrong>\n    </compilation>\n  </system.web>\n</configuration>";
    match XDocument::parse(xml) {
        Err(err) => err.kind() == XmlErrorKind::MismatchedEndTag && err.line() == Some(4),
        Ok(_) => false,
    }
}
```

## xmlerror_column
[仕様を見る](../../../docs/System.Xml/types/XmlError.md#xmlerror_column)

```rust
use dotrs::System::Xml::XDocument;

fn xmlerror_column_example() -> Option<usize> {
    match XDocument::parse("<a>\n  <b></a>") {
        Err(err) => err.column(),
        Ok(_) => None,
    }
}
```

## xmlerror_byte_offset
[仕様を見る](../../../docs/System.Xml/types/XmlError.md#xmlerror_byte_offset)

```rust
use dotrs::System::Xml::XDocument;

fn xmlerror_byte_offset_example() -> Option<usize> {
    match XDocument::parse("<root><!-- a--b --></root>") {
        Err(err) => err.byte_offset(),
        Ok(_) => None,
    }
}
```

## xmlerror_path
[仕様を見る](../../../docs/System.Xml/types/XmlError.md#xmlerror_path)

```rust
use dotrs::System::Xml::XDocument;

fn xmlerror_path_example() -> bool {
    let xml = "<configuration>\n  <system.web>\n    <compilation>\n      <bad></wrong>\n    </compilation>\n  </system.web>\n</configuration>";
    match XDocument::parse(xml) {
        Err(err) => err.path() == Some("/configuration/system.web/compilation/bad"),
        Ok(_) => false,
    }
}
```

## xmlerror_io_error_kind
[仕様を見る](../../../docs/System.Xml/types/XmlError.md#xmlerror_io_error_kind)

```rust
use dotrs::System::IO::{IoError, IoErrorKind};
use dotrs::System::Xml::{XmlError, XmlErrorKind};

fn xmlerror_io_error_kind_example() -> bool {
    let from_io = XmlError::from(IoError::new(IoErrorKind::InvalidUtf8, "不正な UTF-8"));
    from_io.kind() == XmlErrorKind::InvalidEncoding
        && from_io.io_error_kind() == Some(IoErrorKind::InvalidUtf8)
}
```
