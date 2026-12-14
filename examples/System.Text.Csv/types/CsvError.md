[サンプル集トップ](../../index.md) > [System.Text.Csv](../index.md) > CsvError ｜ [仕様リファレンスへ戻る](../../../docs/System.Text.Csv/types/CsvError.md)

# CsvError コード例

`CsvError` および `CsvErrorKind` のコンパイル可能な Panic-Free コード例です。

## csverror_new
[仕様を見る](../../../docs/System.Text.Csv/types/CsvError.md#csverror_new)

```rust
use dotrs::System::Text::Csv::{CsvError, CsvErrorKind};

const SAMPLE_CSV_ERR: CsvError = CsvError::new(
    CsvErrorKind::ColumnCountMismatch {
        expected: 3,
        actual: 2,
    },
    4,
    5,
);

fn build_mismatch_error() -> CsvError {
    SAMPLE_CSV_ERR
}
```

## csverror_kind
[仕様を見る](../../../docs/System.Text.Csv/types/CsvError.md#csverror_kind)

```rust
use dotrs::System::Text::Csv::{CsvErrorKind, CsvOptions, CsvReader};

fn describe_csv_failure(csv_text: &str) -> &'static str {
    let mut reader = CsvReader::from_str_slice(csv_text, CsvOptions::new());
    match reader.read_all() {
        Ok(_) => "ok",
        Err(err) => match err.kind() {
            CsvErrorKind::UnexpectedEofInQuote => "unclosed quote at EOF",
            CsvErrorKind::InvalidQuote => "invalid quote syntax",
            CsvErrorKind::ColumnCountMismatch { .. } => "column count mismatch",
            CsvErrorKind::InvalidUtf8 => "invalid UTF-8 bytes",
            CsvErrorKind::Io(_) => "I/O error",
        },
    }
}
```

## csverror_record_number
[仕様を見る](../../../docs/System.Text.Csv/types/CsvError.md#csverror_record_number)

```rust
use dotrs::System::Text::Csv::{CsvOptions, CsvReader};

fn error_record_index(csv_text: &str) -> Option<usize> {
    let mut reader = CsvReader::from_str_slice(csv_text, CsvOptions::new());
    reader.read_all().err().map(|e| e.record_number())
}
```

## csverror_line
[仕様を見る](../../../docs/System.Text.Csv/types/CsvError.md#csverror_line)

```rust
use dotrs::prelude::*;
use dotrs::System::Text::Csv::{CsvOptions, CsvReader};

fn format_csv_error(csv_text: &str) -> String {
    let mut reader = CsvReader::from_str_slice(csv_text, CsvOptions::new());
    match reader.read_all() {
        Ok(rows) => format!("loaded {} rows", rows.len()),
        Err(err) => format!("line {}: {}", err.line(), err),
    }
}
```
