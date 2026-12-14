[サンプル集トップ](../index.md) > [System.Text.Json](./index.md) > JsonSerializer ｜ [仕様リファレンスへ戻る](../../docs/System.Text.Json/JsonSerializer.md)

# JsonSerializer コード例

`JsonSerializer` の全 19 公開メソッドおよびオブジェクトフィールド抽出ヘルパー 3 関数の、`.unwrap()` 等を使わない Panic-Free なコンパイル可能コード例です。

## serialize
[仕様を見る](../../docs/System.Text.Json/JsonSerializer.md#serialize)

```rust
use dotrs::prelude::*;

fn serialize_example() -> JsonResult<String> {
    let mut tags = Vec::new();
    tags.push(String::from("no_std"));
    tags.push(String::from("json"));
    JsonSerializer::serialize(&tags)
}
```

## serialize_pretty
[仕様を見る](../../docs/System.Text.Json/JsonSerializer.md#serialize_pretty)

```rust
use dotrs::prelude::*;

fn serialize_pretty_example() -> JsonResult<String> {
    let mut config = OrderedDictionary::new();
    config.insert(String::from("host"), String::from("127.0.0.1"));
    config.insert(String::from("env"), String::from("production"));
    JsonSerializer::serialize_pretty(&config)
}
```

## serialize_with_options
[仕様を見る](../../docs/System.Text.Json/JsonSerializer.md#serialize_with_options)

```rust
use dotrs::prelude::*;

fn serialize_with_options_example() -> JsonResult<String> {
    let mut obj = JsonObject::new();
    obj.insert("keep", 10);
    obj.insert("drop", JsonValue::Null);

    let opts = JsonOptions::new()
        .with_write_indented(true)
        .with_ignore_null_fields(true);

    JsonSerializer::serialize_with_options(&obj, &opts)
}
```

## serialize_to_vec
[仕様を見る](../../docs/System.Text.Json/JsonSerializer.md#serialize_to_vec)

```rust
use dotrs::prelude::*;

fn serialize_to_vec_example() -> JsonResult<Vec<u8>> {
    let pair = (String::from("ok"), true);
    JsonSerializer::serialize_to_vec(&pair)
}
```

## serialize_to_writer
[仕様を見る](../../docs/System.Text.Json/JsonSerializer.md#serialize_to_writer)

```rust
use dotrs::prelude::*;

fn serialize_to_writer_example() -> JsonResult<Vec<u8>> {
    let mut dict: Dictionary<String, i32> = Dictionary::new();
    dict.insert(String::from("count"), 42);

    let mut cursor = Cursor::new(Vec::new());
    JsonSerializer::serialize_to_writer(&mut cursor, &dict)?;
    Ok(cursor.into_inner())
}
```

## serialize_to_writer_with_options
[仕様を見る](../../docs/System.Text.Json/JsonSerializer.md#serialize_to_writer_with_options)

```rust
use dotrs::prelude::*;

fn serialize_to_writer_with_options_example() -> JsonResult<Vec<u8>> {
    let mut dict: OrderedDictionary<String, Option<i32>> = OrderedDictionary::new();
    dict.insert(String::from("active"), Some(1));
    dict.insert(String::from("deleted"), None);

    let opts = JsonOptions::new().with_ignore_null_fields(true);
    let mut out = Vec::new();
    JsonSerializer::serialize_to_writer_with_options(&mut out, &dict, &opts)?;
    Ok(out)
}
```

## serialize_to_writer_async
[仕様を見る](../../docs/System.Text.Json/JsonSerializer.md#serialize_to_writer_async)

```rust
use dotrs::prelude::*;

async fn serialize_to_writer_async_example() -> JsonResult<Vec<u8>> {
    let items = vec![10u32, 20u32, 30u32];
    let mut out = Vec::new();
    JsonSerializer::serialize_to_writer_async(&mut out, &items).await?;
    Ok(out)
}
```

## serialize_to_writer_with_options_async
[仕様を見る](../../docs/System.Text.Json/JsonSerializer.md#serialize_to_writer_with_options_async)

```rust
use dotrs::prelude::*;

async fn serialize_to_writer_with_options_async_example() -> JsonResult<Vec<u8>> {
    let mut obj = JsonObject::new();
    obj.insert("id", 7u64);
    obj.insert("note", JsonValue::Null);

    let opts = JsonOptions::pretty().with_ignore_null_fields(true);
    let mut out = Vec::new();
    JsonSerializer::serialize_to_writer_with_options_async(&mut out, &obj, &opts).await?;
    Ok(out)
}
```

## deserialize
[仕様を見る](../../docs/System.Text.Json/JsonSerializer.md#deserialize)

```rust
use dotrs::prelude::*;

#[derive(Debug, PartialEq, Eq)]
struct ItemConfig {
    name: String,
    retries: u32,
}

impl_json_struct!(ItemConfig {
    name: String,
    retries: u32,
});

fn deserialize_example() -> JsonResult<ItemConfig> {
    let raw = r#"{"name":"worker","retries":3}"#;
    JsonSerializer::deserialize(raw)
}
```

## deserialize_with_options
[仕様を見る](../../docs/System.Text.Json/JsonSerializer.md#deserialize_with_options)

```rust
use dotrs::prelude::*;

#[derive(Debug, PartialEq, Eq)]
struct PortConfig {
    host: String,
    port: u16,
}

impl_json_struct!(PortConfig {
    host: String = String::from("127.0.0.1"),
    port: u16,
});

fn deserialize_with_options_example() -> JsonResult<PortConfig> {
    let jsonc = r#"{
        // コメントと末尾カンマ、大文字小文字揺れを許可
        "HOST": "localhost",
        "Port": 8080,
    }"#;
    let opts = JsonOptions::new()
        .with_allow_comments(true)
        .with_allow_trailing_commas(true)
        .with_property_name_case_insensitive(true);
    JsonSerializer::deserialize_with_options(jsonc, &opts)
}
```

## deserialize_bytes
[仕様を見る](../../docs/System.Text.Json/JsonSerializer.md#deserialize_bytes)

```rust
use dotrs::prelude::*;

fn deserialize_bytes_example() -> JsonResult<Vec<i32>> {
    let utf8 = br#"[10, 20, 30]"#;
    JsonSerializer::deserialize_bytes(utf8)
}
```

## deserialize_from_reader
[仕様を見る](../../docs/System.Text.Json/JsonSerializer.md#deserialize_from_reader)

```rust
use dotrs::prelude::*;

fn deserialize_from_reader_example() -> JsonResult<Dictionary<String, i32>> {
    let payload = br#"{"alpha":1,"beta":2}"#;
    let mut cursor = Cursor::new(payload.as_slice());
    JsonSerializer::deserialize_from_reader(&mut cursor)
}
```

## deserialize_from_reader_with_options
[仕様を見る](../../docs/System.Text.Json/JsonSerializer.md#deserialize_from_reader_with_options)

```rust
use dotrs::prelude::*;

fn deserialize_from_reader_with_options_example() -> JsonResult<OrderedDictionary<String, i32>> {
    // 先頭に UTF-8 BOM が含まれていても自動除去される
    let payload = "\u{FEFF}{\"first\":1,\"second\":2,}";
    let mut cursor = Cursor::new(payload.as_bytes());
    let opts = JsonOptions::new().with_allow_trailing_commas(true);
    JsonSerializer::deserialize_from_reader_with_options(&mut cursor, &opts)
}
```

## deserialize_from_reader_async
[仕様を見る](../../docs/System.Text.Json/JsonSerializer.md#deserialize_from_reader_async)

```rust
use dotrs::prelude::*;

async fn deserialize_from_reader_async_example() -> JsonResult<(String, u32)> {
    let payload = br#"["task-a", 5]"#;
    let mut cursor = Cursor::new(payload.as_slice());
    JsonSerializer::deserialize_from_reader_async(&mut cursor).await
}
```

## deserialize_from_reader_with_options_async
[仕様を見る](../../docs/System.Text.Json/JsonSerializer.md#deserialize_from_reader_with_options_async)

```rust
use dotrs::prelude::*;

async fn deserialize_from_reader_with_options_async_example() -> JsonResult<Vec<String>> {
    let payload = b"// header comment\n[\"one\", \"two\",]";
    let mut cursor = Cursor::new(payload.as_slice());
    let opts = JsonOptions::new()
        .with_allow_comments(true)
        .with_allow_trailing_commas(true);
    JsonSerializer::deserialize_from_reader_with_options_async(&mut cursor, &opts).await
}
```

## write_line
[仕様を見る](../../docs/System.Text.Json/JsonSerializer.md#write_line)

```rust
use dotrs::prelude::*;

fn write_line_example() -> JsonResult<Vec<u8>> {
    let mut out = Vec::new();
    JsonSerializer::write_line(&mut out, &(1u32, "first"))?;
    JsonSerializer::write_line(&mut out, &(2u32, "second"))?;
    Ok(out)
}
```

## write_line_with_options
[仕様を見る](../../docs/System.Text.Json/JsonSerializer.md#write_line_with_options)

```rust
use dotrs::prelude::*;

fn write_line_with_options_example() -> JsonResult<Vec<u8>> {
    let mut obj = JsonObject::new();
    obj.insert("id", 100);
    obj.insert("remark", JsonValue::Null);

    // pretty を指定しても 1 行のコンパクト JSON + '\n' になる
    let opts = JsonOptions::pretty().with_ignore_null_fields(true);
    let mut out = Vec::new();
    JsonSerializer::write_line_with_options(&mut out, &obj, &opts)?;
    Ok(out)
}
```

## write_line_async
[仕様を見る](../../docs/System.Text.Json/JsonSerializer.md#write_line_async)

```rust
use dotrs::prelude::*;

async fn write_line_async_example() -> JsonResult<Vec<u8>> {
    let mut out = Vec::new();
    JsonSerializer::write_line_async(&mut out, &json!({ "event": "started" })).await?;
    Ok(out)
}
```

## write_line_with_options_async
[仕様を見る](../../docs/System.Text.Json/JsonSerializer.md#write_line_with_options_async)

```rust
use dotrs::prelude::*;

async fn write_line_with_options_async_example() -> JsonResult<Vec<u8>> {
    let mut obj = JsonObject::new();
    obj.insert("status", "ok");
    obj.insert("detail", JsonValue::Null);

    let opts = JsonOptions::new().with_ignore_null_fields(true);
    let mut out = Vec::new();
    JsonSerializer::write_line_with_options_async(&mut out, &obj, &opts).await?;
    Ok(out)
}
```

## extract_object_field
[仕様を見る](../../docs/System.Text.Json/JsonSerializer.md#extract_object_field)

```rust
use dotrs::prelude::*;
use dotrs::System::Text::Json::extract_object_field;

fn extract_object_field_example() -> JsonResult<(String, Option<u16>)> {
    let mut obj = JsonObject::new();
    obj.insert("name", "api-gateway");

    let name: String = extract_object_field(&obj, "name")?;
    let port: Option<u16> = extract_object_field(&obj, "port")?;
    Ok((name, port))
}
```

## extract_object_field_with_options
[仕様を見る](../../docs/System.Text.Json/JsonSerializer.md#extract_object_field_with_options)

```rust
use dotrs::prelude::*;
use dotrs::System::Text::Json::extract_object_field_with_options;

fn extract_object_field_with_options_example() -> JsonResult<u16> {
    let mut obj = JsonObject::new();
    obj.insert("LISTEN_PORT", 8443u16);

    let opts = JsonOptions::new().with_property_name_case_insensitive(true);
    extract_object_field_with_options(&obj, "listen_port", &opts)
}
```

## extract_object_field_or_else
[仕様を見る](../../docs/System.Text.Json/JsonSerializer.md#extract_object_field_or_else)

```rust
use dotrs::prelude::*;
use dotrs::System::Text::Json::extract_object_field_or_else;

fn extract_object_field_or_else_example() -> JsonResult<u32> {
    let obj = JsonObject::new();
    let opts = JsonOptions::new();
    extract_object_field_or_else(&obj, "timeoutMs", &opts, || 5_000)
}
```
