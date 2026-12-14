[サンプル集トップ](../index.md) > [System.Text.Csv](./index.md) > CsvWriter ｜ [仕様リファレンスへ戻る](../../docs/System.Text.Csv/CsvWriter.md)

# CsvWriter コード例

`CsvWriter<W>` のコンパイル可能な Panic-Free コード例です。

## new
[仕様を見る](../../docs/System.Text.Csv/CsvWriter.md#new)

```rust
use dotrs::prelude::*;
use dotrs::System::Text::Csv::{CsvError, CsvWriter};

fn write_basic_csv() -> Result<Vec<u8>, CsvError> {
    let mut writer = CsvWriter::new(Vec::new());
    writer.write_record(["id", "name"])?;
    writer.write_record(["1", "Alice, Bob"])?;
    writer.flush()?;
    Ok(writer.into_inner())
}
```

## with_options
[仕様を見る](../../docs/System.Text.Csv/CsvWriter.md#with_options)

```rust
use dotrs::prelude::*;
use dotrs::System::Text::Csv::{CsvError, CsvOptions, CsvWriter};

fn write_tsv_with_lf() -> Result<Vec<u8>, CsvError> {
    let opts = CsvOptions::tsv().with_write_crlf(false);
    let mut writer = CsvWriter::with_options(Vec::new(), opts);
    writer.write_record(["key", "value"])?;
    writer.write_record(["note", "tab\there"])?;
    Ok(writer.into_inner())
}
```

## write_record
[仕様を見る](../../docs/System.Text.Csv/CsvWriter.md#write_record)

```rust
use dotrs::prelude::*;
use dotrs::System::Text::Csv::{CsvError, CsvOptions, CsvWriter};

fn stream_records_with_bom() -> Result<Vec<u8>, CsvError> {
    let opts = CsvOptions::new().with_write_utf8_bom(true);
    let mut writer = CsvWriter::with_options(Vec::new(), opts);
    let header = [String::from("code"), String::from("label")];
    writer.write_record(&header)?;
    writer.write_record(["A01", "先頭 \"引用\" テスト\n2行目"])?;
    Ok(writer.into_inner())
}
```

## flush
[仕様を見る](../../docs/System.Text.Csv/CsvWriter.md#flush)

```rust
use dotrs::prelude::*;
use dotrs::System::Text::Csv::{CsvError, CsvWriter};

fn write_and_flush_to_buf<W: Write>(out: W) -> Result<W, CsvError> {
    let mut buf = BufWriter::new(out);
    let mut writer = CsvWriter::new(&mut buf);
    writer.write_record(["col1", "col2"])?;
    writer.flush()?;
    Ok(buf.into_inner())
}
```

## into_inner
[仕様を見る](../../docs/System.Text.Csv/CsvWriter.md#into_inner)

```rust
use dotrs::prelude::*;
use dotrs::System::Text::Csv::{CsvError, CsvWriter};

fn extract_written_bytes() -> Result<Vec<u8>, CsvError> {
    let mut writer = CsvWriter::new(Vec::new());
    writer.write_record(["x", "y"])?;
    let raw = writer.into_inner();
    Ok(raw)
}
```

## write_to_string
[仕様を見る](../../docs/System.Text.Csv/CsvWriter.md#write_to_string)

```rust
use dotrs::prelude::*;
use dotrs::System::Text::Csv::{CsvError, CsvOptions, CsvWriter};

fn build_csv_report() -> Result<String, CsvError> {
    CsvWriter::write_to_string(
        CsvOptions::new().with_write_crlf(false),
        Some(&["id", "title"]),
        &[&["1", "hello, world"], &["2", " leading space"]],
    )
}
```
