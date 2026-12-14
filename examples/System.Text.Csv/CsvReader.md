[サンプル集トップ](../index.md) > [System.Text.Csv](./index.md) > CsvReader ｜ [仕様リファレンスへ戻る](../../docs/System.Text.Csv/CsvReader.md)

# CsvReader コード例

`CsvReader<R>` のコンパイル可能な Panic-Free コード例です。

## new
[仕様を見る](../../docs/System.Text.Csv/CsvReader.md#new)

```rust
use dotrs::prelude::*;
use dotrs::System::Text::Csv::{CsvError, CsvReader};

fn sum_second_column(csv_bytes: &[u8]) -> Result<i64, CsvError> {
    let mut reader = CsvReader::new(Cursor::new(csv_bytes));
    let mut total = 0i64;
    while let Some(rec) = reader.read_record()? {
        if let Some(val) = rec.get(1)
            && let Ok(n) = val.parse::<i64>()
        {
            total = total.saturating_add(n);
        }
    }
    Ok(total)
}
```

## with_options
[仕様を見る](../../docs/System.Text.Csv/CsvReader.md#with_options)

```rust
use dotrs::prelude::*;
use dotrs::System::Text::Csv::{CsvError, CsvOptions, CsvReader, CsvRecord};

fn read_headerless_tsv(tsv_bytes: &[u8]) -> Result<Vec<CsvRecord>, CsvError> {
    let opts = CsvOptions::tsv()
        .with_has_headers(false)
        .with_trim_whitespace(true)
        .with_flexible_column_count(true);
    let mut reader = CsvReader::with_options(tsv_bytes, opts);
    reader.read_all()
}
```

## from_str_slice
[仕様を見る](../../docs/System.Text.Csv/CsvReader.md#from_str_slice)

```rust
use dotrs::prelude::*;
use dotrs::System::Text::Csv::{CsvError, CsvOptions, CsvReader};

fn parse_csv_str(text: &str) -> Result<Vec<String>, CsvError> {
    let mut reader = CsvReader::from_str_slice(text, CsvOptions::new());
    let mut names = Vec::new();
    while let Some(rec) = reader.read_record()? {
        if let Some(name) = rec.get(0) {
            names.push(String::from(name));
        }
    }
    Ok(names)
}
```

## headers
[仕様を見る](../../docs/System.Text.Csv/CsvReader.md#headers)

```rust
use dotrs::prelude::*;
use dotrs::System::Text::Csv::{CsvError, CsvOptions, CsvReader};

fn lookup_by_header_name(csv_text: &str, col_name: &str) -> Result<Vec<String>, CsvError> {
    let mut reader = CsvReader::from_str_slice(csv_text, CsvOptions::new());
    let Some(hdr) = reader.headers()?.cloned() else {
        return Ok(Vec::new());
    };
    let mut values = Vec::new();
    while let Some(rec) = reader.read_record()? {
        if let Some(v) = rec.get_by_header(&hdr, col_name) {
            values.push(String::from(v));
        }
    }
    Ok(values)
}
```

## read_record
[仕様を見る](../../docs/System.Text.Csv/CsvReader.md#read_record)

```rust
use dotrs::prelude::*;
use dotrs::System::Text::Csv::{CsvError, CsvOptions, CsvReader};

fn find_first_user(csv_text: &str, target_id: &str) -> Result<Option<String>, CsvError> {
    let mut reader = CsvReader::from_str_slice(csv_text, CsvOptions::new());
    while let Some(rec) = reader.read_record()? {
        if rec.get(0) == Some(target_id) {
            return Ok(rec.get(1).map(String::from));
        }
    }
    Ok(None)
}
```

## read_record_into
[仕様を見る](../../docs/System.Text.Csv/CsvReader.md#read_record_into)

```rust
use dotrs::System::Text::Csv::{CsvError, CsvOptions, CsvReader, CsvRecord};

fn count_matching_rows(csv_text: &str, keyword: &str) -> Result<usize, CsvError> {
    let mut reader = CsvReader::from_str_slice(csv_text, CsvOptions::new());
    let mut rec = CsvRecord::new();
    let mut matched = 0usize;
    while reader.read_record_into(&mut rec)? {
        if rec.iter().any(|field| field.contains(keyword)) {
            matched = matched.saturating_add(1);
        }
    }
    Ok(matched)
}
```

## read_all
[仕様を見る](../../docs/System.Text.Csv/CsvReader.md#read_all)

```rust
use dotrs::prelude::*;
use dotrs::System::Text::Csv::{CsvError, CsvOptions, CsvReader, CsvRecord};

fn load_all_rows(csv_text: &str) -> Result<Vec<CsvRecord>, CsvError> {
    let mut reader = CsvReader::from_str_slice(csv_text, CsvOptions::new());
    let _headers = reader.headers()?;
    reader.read_all()
}
```

## into_inner
[仕様を見る](../../docs/System.Text.Csv/CsvReader.md#into_inner)

```rust
use dotrs::prelude::*;
use dotrs::System::Text::Csv::{CsvError, CsvReader};

fn read_and_recover_cursor(data: &[u8]) -> Result<u64, CsvError> {
    let mut reader = CsvReader::new(Cursor::new(data));
    let _ = reader.read_all()?;
    let cursor = reader.into_inner();
    Ok(cursor.position())
}
```
