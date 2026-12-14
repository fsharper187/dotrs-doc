[サンプル集トップ](../../index.md) > [System.Text.Csv](../index.md) > CsvOptions ｜ [仕様リファレンスへ戻る](../../../docs/System.Text.Csv/types/CsvOptions.md)

# CsvOptions コード例

`CsvOptions` のコンパイル可能な Panic-Free コード例です。

## new
[仕様を見る](../../../docs/System.Text.Csv/types/CsvOptions.md#new)

```rust
use dotrs::System::Text::Csv::CsvOptions;

const DEFAULT_CSV: CsvOptions = CsvOptions::new();

fn default_delimiter() -> u8 {
    DEFAULT_CSV.delimiter // b','
}
```

## tsv
[仕様を見る](../../../docs/System.Text.Csv/types/CsvOptions.md#tsv)

```rust
use dotrs::System::Text::Csv::{CsvError, CsvOptions, CsvReader, CsvRecord};

fn parse_tsv(tsv_text: &str) -> Result<Vec<CsvRecord>, CsvError> {
    let mut reader = CsvReader::from_str_slice(tsv_text, CsvOptions::tsv());
    reader.read_all()
}
```

## with_delimiter
[仕様を見る](../../../docs/System.Text.Csv/types/CsvOptions.md#with_delimiter)

```rust
use dotrs::System::Text::Csv::{CsvError, CsvOptions, CsvReader, CsvRecord};

fn parse_semicolon_csv(text: &str) -> Result<Vec<CsvRecord>, CsvError> {
    let opts = CsvOptions::new().with_delimiter(b';');
    let mut reader = CsvReader::from_str_slice(text, opts);
    reader.read_all()
}
```

## with_has_headers
[仕様を見る](../../../docs/System.Text.Csv/types/CsvOptions.md#with_has_headers)

```rust
use dotrs::System::Text::Csv::{CsvError, CsvOptions, CsvReader, CsvRecord};

fn parse_without_headers(text: &str) -> Result<Vec<CsvRecord>, CsvError> {
    let opts = CsvOptions::new().with_has_headers(false);
    let mut reader = CsvReader::from_str_slice(text, opts);
    reader.read_all()
}
```

## with_trim_whitespace
[仕様を見る](../../../docs/System.Text.Csv/types/CsvOptions.md#with_trim_whitespace)

```rust
use dotrs::System::Text::Csv::{CsvError, CsvOptions, CsvReader, CsvRecord};

fn parse_trimmed_csv(text: &str) -> Result<Vec<CsvRecord>, CsvError> {
    let opts = CsvOptions::new()
        .with_has_headers(false)
        .with_trim_whitespace(true);
    let mut reader = CsvReader::from_str_slice(text, opts);
    reader.read_all()
}
```

## with_flexible_column_count
[仕様を見る](../../../docs/System.Text.Csv/types/CsvOptions.md#with_flexible_column_count)

```rust
use dotrs::System::Text::Csv::{CsvError, CsvOptions, CsvReader, CsvRecord};

fn parse_jagged_rows(text: &str) -> Result<Vec<CsvRecord>, CsvError> {
    let opts = CsvOptions::new().with_flexible_column_count(true);
    let mut reader = CsvReader::from_str_slice(text, opts);
    reader.read_all()
}
```

## with_write_crlf
[仕様を見る](../../../docs/System.Text.Csv/types/CsvOptions.md#with_write_crlf)

```rust
use dotrs::prelude::*;
use dotrs::System::Text::Csv::{CsvError, CsvOptions, CsvWriter};

fn write_unix_lf_csv(rows: &[&[&str]]) -> Result<String, CsvError> {
    let opts = CsvOptions::new().with_write_crlf(false);
    CsvWriter::write_to_string(opts, None, rows)
}
```

## with_write_utf8_bom
[仕様を見る](../../../docs/System.Text.Csv/types/CsvOptions.md#with_write_utf8_bom)

```rust
use dotrs::prelude::*;
use dotrs::System::Text::Csv::{CsvError, CsvOptions, CsvWriter};

fn write_excel_utf8_csv(headers: &[&str], rows: &[&[&str]]) -> Result<String, CsvError> {
    let opts = CsvOptions::new().with_write_utf8_bom(true);
    CsvWriter::write_to_string(opts, Some(headers), rows)
}
```
