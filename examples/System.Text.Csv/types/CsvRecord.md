[サンプル集トップ](../../index.md) > [System.Text.Csv](../index.md) > CsvRecord ｜ [仕様リファレンスへ戻る](../../../docs/System.Text.Csv/types/CsvRecord.md)

# CsvRecord コード例

`CsvRecord` のコンパイル可能な Panic-Free コード例です。

## new
[仕様を見る](../../../docs/System.Text.Csv/types/CsvRecord.md#new)

```rust
use dotrs::System::Text::Csv::CsvRecord;

fn create_reusable_buffer() -> CsvRecord {
    const EMPTY: CsvRecord = CsvRecord::new();
    EMPTY
}
```

## len
[仕様を見る](../../../docs/System.Text.Csv/types/CsvRecord.md#len)

```rust
use dotrs::System::Text::Csv::{CsvError, CsvOptions, CsvReader};

fn first_row_column_count(csv_text: &str) -> Result<usize, CsvError> {
    let mut reader = CsvReader::from_str_slice(csv_text, CsvOptions::new().with_has_headers(false));
    Ok(reader.read_record()?.map_or(0, |r| r.len()))
}
```

## is_empty
[仕様を見る](../../../docs/System.Text.Csv/types/CsvRecord.md#is_empty)

```rust
use dotrs::System::Text::Csv::CsvRecord;

fn has_fields(record: &CsvRecord) -> bool {
    !record.is_empty()
}
```

## get
[仕様を見る](../../../docs/System.Text.Csv/types/CsvRecord.md#get)

```rust
use dotrs::System::Text::Csv::CsvRecord;

fn get_second_field(record: &CsvRecord) -> &str {
    record.get(1).unwrap_or("")
}
```

## try_get
[仕様を見る](../../../docs/System.Text.Csv/types/CsvRecord.md#try_get)

```rust
use dotrs::prelude::*;
use dotrs::System::Text::Csv::CsvRecord;

fn extract_pair(record: &CsvRecord) -> IoResult<(String, String)> {
    let first = record.try_get(0)?;
    let second = record.try_get(1)?;
    Ok((String::from(first), String::from(second)))
}
```

## get_by_header
[仕様を見る](../../../docs/System.Text.Csv/types/CsvRecord.md#get_by_header)

```rust
use dotrs::System::Text::Csv::CsvRecord;

fn read_email_field<'a>(row: &'a CsvRecord, headers: &CsvRecord) -> Option<&'a str> {
    row.get_by_header(headers, "email")
}
```

## as_slice
[仕様を見る](../../../docs/System.Text.Csv/types/CsvRecord.md#as_slice)

```rust
use dotrs::System::Text::Csv::CsvRecord;

fn is_expected_header(headers: &CsvRecord) -> bool {
    headers.as_slice() == ["id", "name", "email"]
}
```

## iter
[仕様を見る](../../../docs/System.Text.Csv/types/CsvRecord.md#iter)

```rust
use dotrs::prelude::*;
use dotrs::System::Text::Csv::CsvRecord;

fn join_with_pipe(record: &CsvRecord) -> String {
    let mut out = String::new();
    for (idx, field) in record.iter().enumerate() {
        if idx > 0 {
            out.push('|');
        }
        out.push_str(field);
    }
    out
}
```

## into_vec
[仕様を見る](../../../docs/System.Text.Csv/types/CsvRecord.md#into_vec)

```rust
use dotrs::prelude::*;
use dotrs::System::Text::Csv::CsvRecord;

fn record_to_vec(record: CsvRecord) -> Vec<String> {
    record.into_vec()
}
```

## clear
[仕様を見る](../../../docs/System.Text.Csv/types/CsvRecord.md#clear)

```rust
use dotrs::System::Text::Csv::{CsvError, CsvOptions, CsvReader, CsvRecord};

fn reuse_after_clear(csv_text: &str) -> Result<usize, CsvError> {
    let mut reader = CsvReader::from_str_slice(csv_text, CsvOptions::new());
    let mut buf = CsvRecord::new();
    let _ = reader.read_record_into(&mut buf)?;
    buf.clear();
    Ok(buf.len()) // 0
}
```
