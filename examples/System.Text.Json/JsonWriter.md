[サンプル集トップ](../index.md) > [System.Text.Json](./index.md) > JsonWriter ｜ [仕様リファレンスへ戻る](../../docs/System.Text.Json/JsonWriter.md)

# JsonWriter コード例

`JsonWriter` の全 18 公開メソッドに関する Panic-Free なコンパイル可能コード例です。

## new
[仕様を見る](../../docs/System.Text.Json/JsonWriter.md#new)

```rust
use dotrs::prelude::*;

fn writer_new_example() -> JsonResult<(String, String)> {
    let mut compact = JsonWriter::new(false);
    compact.begin_object();
    compact.write_object_field("ok", &true)?;
    compact.end_object();

    let mut pretty = JsonWriter::new(true);
    pretty.begin_object();
    pretty.write_object_field("ok", &true)?;
    pretty.end_object();

    Ok((compact.into_string(), pretty.into_string()))
}
```

## with_options
[仕様を見る](../../docs/System.Text.Json/JsonWriter.md#with_options)

```rust
use dotrs::prelude::*;

fn writer_with_options_example() -> JsonResult<String> {
    const OPTS: JsonOptions = JsonOptions::pretty().with_ignore_null_fields(true);
    let mut writer = JsonWriter::with_options(&OPTS);

    let optional_note: Option<&str> = None;
    writer.begin_object();
    writer.write_object_field("service", &"dotrs")?;
    writer.write_object_field("note", &optional_note)?;
    writer.end_object();

    Ok(writer.into_string())
}
```

## as_str
[仕様を見る](../../docs/System.Text.Json/JsonWriter.md#as_str)

```rust
use dotrs::prelude::*;

fn writer_as_str_example() -> JsonResult<bool> {
    let mut writer = JsonWriter::new(false);
    writer.begin_array();
    writer.write_array_element(&1u64)?;
    let mid = writer.as_str().len();
    writer.write_array_element(&2u64)?;
    writer.end_array();

    Ok(mid > 0 && writer.as_str() == "[1,2]")
}
```

## into_string
[仕様を見る](../../docs/System.Text.Json/JsonWriter.md#into_string)

```rust
use dotrs::prelude::*;

fn writer_into_string_example() -> JsonResult<String> {
    let mut writer = JsonWriter::new(false);
    writer.begin_object();
    writer.write_object_field("version", &1u64)?;
    writer.end_object();
    Ok(writer.into_string())
}
```

## into_bytes
[仕様を見る](../../docs/System.Text.Json/JsonWriter.md#into_bytes)

```rust
use dotrs::prelude::*;

fn writer_into_bytes_example() -> JsonResult<Vec<u8>> {
    let mut writer = JsonWriter::new(false);
    writer.begin_object();
    writer.write_object_field("status", &"ready")?;
    writer.end_object();
    Ok(writer.into_bytes())
}
```

## write_null
[仕様を見る](../../docs/System.Text.Json/JsonWriter.md#write_null)

```rust
use dotrs::prelude::*;

fn write_null_example() -> String {
    let mut writer = JsonWriter::new(false);
    writer.write_null();
    writer.into_string()
}
```

## write_bool
[仕様を見る](../../docs/System.Text.Json/JsonWriter.md#write_bool)

```rust
use dotrs::prelude::*;

fn write_bool_example() -> String {
    let mut writer = JsonWriter::new(false);
    writer.write_bool(true);
    writer.into_string()
}
```

## write_u64
[仕様を見る](../../docs/System.Text.Json/JsonWriter.md#write_u64)

```rust
use dotrs::prelude::*;

fn write_u64_example() -> String {
    let mut writer = JsonWriter::new(false);
    writer.write_u64(u64::MAX);
    writer.into_string()
}
```

## write_i64
[仕様を見る](../../docs/System.Text.Json/JsonWriter.md#write_i64)

```rust
use dotrs::prelude::*;

fn write_i64_example() -> String {
    let mut writer = JsonWriter::new(false);
    writer.write_i64(i64::MIN);
    writer.into_string()
}
```

## write_f64
[仕様を見る](../../docs/System.Text.Json/JsonWriter.md#write_f64)

```rust
use dotrs::prelude::*;

fn write_f64_example() -> JsonResult<(String, bool)> {
    let mut writer = JsonWriter::new(false);
    writer.write_f64(3.0)?;
    let valid = writer.into_string();

    let mut nan_writer = JsonWriter::new(false);
    let rejected = match nan_writer.write_f64(f64::NAN) {
        Err(err) => *err.kind() == JsonErrorKind::NonFiniteNumber,
        Ok(()) => false,
    };

    Ok((valid, rejected))
}
```

## write_number
[仕様を見る](../../docs/System.Text.Json/JsonWriter.md#write_number)

```rust
use dotrs::prelude::*;

fn write_number_example() -> String {
    let mut writer = JsonWriter::new(false);
    let num = JsonNumber::from_i64(-42);
    writer.write_number(&num);
    writer.into_string()
}
```

## write_str
[仕様を見る](../../docs/System.Text.Json/JsonWriter.md#write_str)

```rust
use dotrs::prelude::*;

fn write_str_example() -> String {
    let mut writer = JsonWriter::new(false);
    writer.write_str("行1\n\"引用\"\\パス\u{0001}");
    writer.into_string()
}
```

## begin_array
[仕様を見る](../../docs/System.Text.Json/JsonWriter.md#begin_array)

```rust
use dotrs::prelude::*;

fn begin_array_example() -> JsonResult<String> {
    let mut writer = JsonWriter::new(false);
    writer.begin_array();
    writer.write_array_element(&"alpha")?;
    writer.write_array_element(&"beta")?;
    writer.end_array();
    Ok(writer.into_string())
}
```

## write_array_element
[仕様を見る](../../docs/System.Text.Json/JsonWriter.md#write_array_element)

```rust
use dotrs::prelude::*;

fn write_array_element_example() -> JsonResult<String> {
    let mut writer = JsonWriter::new(false);
    writer.begin_array();
    writer.write_array_element(&10i32)?;
    writer.write_array_element(&JsonValue::Null)?;
    writer.write_array_element(&"done")?;
    writer.end_array();
    Ok(writer.into_string())
}
```

## end_array
[仕様を見る](../../docs/System.Text.Json/JsonWriter.md#end_array)

```rust
use dotrs::prelude::*;

fn end_array_example() -> String {
    let mut writer = JsonWriter::new(true);
    writer.begin_array();
    writer.end_array();
    writer.into_string()
}
```

## begin_object
[仕様を見る](../../docs/System.Text.Json/JsonWriter.md#begin_object)

```rust
use dotrs::prelude::*;

fn begin_object_example() -> JsonResult<String> {
    let mut writer = JsonWriter::new(false);
    writer.begin_object();
    writer.write_object_field("id", &100u64)?;
    writer.write_object_field("active", &true)?;
    writer.end_object();
    Ok(writer.into_string())
}
```

## write_object_field
[仕様を見る](../../docs/System.Text.Json/JsonWriter.md#write_object_field)

```rust
use dotrs::prelude::*;

fn write_object_field_example() -> JsonResult<String> {
    let mut writer = JsonWriter::new(true);
    writer.begin_object();
    writer.write_object_field("name", &"dotrs")?;
    writer.write_object_field("tags", &vec!["no_std", "json"])?;
    writer.end_object();
    Ok(writer.into_string())
}
```

## end_object
[仕様を見る](../../docs/System.Text.Json/JsonWriter.md#end_object)

```rust
use dotrs::prelude::*;

fn end_object_example() -> String {
    let mut writer = JsonWriter::new(true);
    writer.begin_object();
    writer.end_object();
    writer.into_string()
}
```
