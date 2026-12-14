[サンプル集トップ](../../index.md) > [System.Text.Json](../index.md) > JsonTraits ｜ [仕様リファレンスへ戻る](../../../docs/System.Text.Json/types/JsonTraits.md)

# JsonTraits コード例

`JsonSerialize`・`JsonDeserialize` およびフィールド抽出関数群（`extract_object_field` / `extract_object_field_with_options` / `extract_object_field_or_else`）の Panic-Free なコンパイル可能コード例です。

## jsonserialize_serialize_json
[仕様を見る](../../../docs/System.Text.Json/types/JsonTraits.md#jsonserialize_serialize_json)

```rust
use dotrs::prelude::*;

struct Point2D {
    x: i64,
    y: i64,
}

impl JsonSerialize for Point2D {
    fn serialize_json(&self, writer: &mut JsonWriter) -> JsonResult<()> {
        writer.begin_object();
        writer.write_object_field("x", &self.x)?;
        writer.write_object_field("y", &self.y)?;
        writer.end_object();
        Ok(())
    }
}

fn serialize_json_example() -> JsonResult<String> {
    let pt = Point2D { x: 10, y: -20 };
    JsonSerializer::serialize(&pt)
}
```

## jsonserialize_is_json_null
[仕様を見る](../../../docs/System.Text.Json/types/JsonTraits.md#jsonserialize_is_json_null)

```rust
use dotrs::prelude::*;

fn is_json_null_example() -> bool {
    let none_val: Option<i32> = None;
    let some_val: Option<i32> = Some(5);
    let json_null = JsonValue::Null;

    none_val.is_json_null() && !some_val.is_json_null() && json_null.is_json_null()
}
```

## jsonserialize_to_json_value
[仕様を見る](../../../docs/System.Text.Json/types/JsonTraits.md#jsonserialize_to_json_value)

```rust
use dotrs::prelude::*;

fn to_json_value_example() -> JsonResult<JsonValue> {
    let pair = (String::from("dotrs"), 2026u32);
    pair.to_json_value()
}
```

## jsondeserialize_from_json_value
[仕様を見る](../../../docs/System.Text.Json/types/JsonTraits.md#jsondeserialize_from_json_value)

```rust
use dotrs::prelude::*;

#[derive(Debug, PartialEq, Eq)]
struct Point2D {
    x: i64,
    y: i64,
}

impl JsonDeserialize for Point2D {
    fn from_json_value(value: &JsonValue) -> JsonResult<Self> {
        let obj = value
            .as_object()
            .ok_or_else(|| JsonError::type_mismatch("object"))?;
        Ok(Self {
            x: extract_object_field(obj, "x")?,
            y: extract_object_field(obj, "y")?,
        })
    }
}

fn from_json_value_example() -> JsonResult<Point2D> {
    let raw = JsonValue::parse(r#"{"x":3,"y":4}"#)?;
    Point2D::from_json_value(&raw)
}
```

## jsondeserialize_from_json_value_with_options
[仕様を見る](../../../docs/System.Text.Json/types/JsonTraits.md#jsondeserialize_from_json_value_with_options)

```rust
use dotrs::prelude::*;

#[derive(Debug, PartialEq, Eq)]
struct ItemRecord {
    id: u32,
    label: String,
}

impl JsonDeserialize for ItemRecord {
    fn from_json_value(value: &JsonValue) -> JsonResult<Self> {
        Self::from_json_value_with_options(value, &JsonOptions::new())
    }

    fn from_json_value_with_options(value: &JsonValue, options: &JsonOptions) -> JsonResult<Self> {
        let obj = value
            .as_object()
            .ok_or_else(|| JsonError::type_mismatch("object"))?;
        Ok(Self {
            id: extract_object_field_with_options(obj, "id", options)?,
            label: extract_object_field_with_options(obj, "label", options)?,
        })
    }
}

fn from_json_value_with_options_example() -> JsonResult<Vec<ItemRecord>> {
    let raw = JsonValue::parse(r#"[{"ID":1,"LABEL":"alpha"}]"#)?;
    let opts = JsonOptions::new().with_property_name_case_insensitive(true);
    Vec::<ItemRecord>::from_json_value_with_options(&raw, &opts)
}
```

## jsondeserialize_missing_field_value
[仕様を見る](../../../docs/System.Text.Json/types/JsonTraits.md#jsondeserialize_missing_field_value)

```rust
use dotrs::prelude::*;

fn missing_field_value_example() -> (Option<Option<String>>, Option<u32>) {
    let opt_missing = <Option<String> as JsonDeserialize>::missing_field_value();
    let req_missing = <u32 as JsonDeserialize>::missing_field_value();
    (opt_missing, req_missing)
}
```

## extract_object_field
[仕様を見る](../../../docs/System.Text.Json/types/JsonTraits.md#extract_object_field)

```rust
use dotrs::prelude::*;

fn extract_object_field_example() -> JsonResult<(u16, Option<String>)> {
    let doc = JsonValue::parse(r#"{"port":8080}"#)?;
    let obj = doc
        .as_object()
        .ok_or_else(|| JsonError::type_mismatch("object"))?;

    let port: u16 = extract_object_field(obj, "port")?;
    let note: Option<String> = extract_object_field(obj, "note")?;
    Ok((port, note))
}
```

## extract_object_field_with_options
[仕様を見る](../../../docs/System.Text.Json/types/JsonTraits.md#extract_object_field_with_options)

```rust
use dotrs::prelude::*;

fn extract_object_field_with_options_example() -> JsonResult<String> {
    let doc = JsonValue::parse(r#"{"ServiceName":"dotrs"}"#)?;
    let obj = doc
        .as_object()
        .ok_or_else(|| JsonError::type_mismatch("object"))?;

    let opts = JsonOptions::new().with_property_name_case_insensitive(true);
    extract_object_field_with_options(obj, "servicename", &opts)
}
```

## extract_object_field_or_else
[仕様を見る](../../../docs/System.Text.Json/types/JsonTraits.md#extract_object_field_or_else)

```rust
use dotrs::prelude::*;

fn extract_object_field_or_else_example() -> JsonResult<u32> {
    let doc = JsonValue::parse(r#"{}"#)?;
    let obj = doc
        .as_object()
        .ok_or_else(|| JsonError::type_mismatch("object"))?;

    let opts = JsonOptions::new();
    extract_object_field_or_else(obj, "timeoutMs", &opts, || 5_000)
}
```
