[サンプル集トップ](../index.md) > [System.Text.Json](./index.md) > JsonValue ｜ [仕様リファレンスへ戻る](../../docs/System.Text.Json/JsonValue.md)

# JsonValue コード例

`JsonValue` の全 27 公開メソッドおよび `Index` 実装の、`.unwrap()` 等を使わない Panic-Free なコンパイル可能コード例です。

## parse
[仕様を見る](../../docs/System.Text.Json/JsonValue.md#parse)

```rust
use dotrs::prelude::*;

fn parse_example() -> JsonResult<Option<String>> {
    let raw = r#"{"title":"dotrs","rocket":"\uD83D\uDE80"}"#;
    let doc = JsonValue::parse(raw)?;
    Ok(doc.get("rocket").and_then(JsonValue::as_str).map(String::from))
}
```

## parse_with_options
[仕様を見る](../../docs/System.Text.Json/JsonValue.md#parse_with_options)

```rust
use dotrs::prelude::*;

fn parse_with_options_example() -> JsonResult<Option<u64>> {
    let jsonc = r#"{
        // 単一行コメント
        "port": 8080, /* ブロックコメント */
        "tags": ["tls", "json",],
    }"#;
    let opts = JsonOptions::new()
        .with_allow_comments(true)
        .with_allow_trailing_commas(true)
        .with_max_depth(32);
    let doc = JsonValue::parse_with_options(jsonc, &opts)?;
    Ok(doc.get("port").and_then(JsonValue::as_u64))
}
```

## parse_bytes
[仕様を見る](../../docs/System.Text.Json/JsonValue.md#parse_bytes)

```rust
use dotrs::prelude::*;

fn parse_bytes_example() -> JsonResult<bool> {
    let payload = br#"{"ready":true}"#;
    let doc = JsonValue::parse_bytes(payload)?;
    Ok(doc.get("ready").and_then(JsonValue::as_bool) == Some(true))
}
```

## kind
[仕様を見る](../../docs/System.Text.Json/JsonValue.md#kind)

```rust
use dotrs::prelude::*;

fn kind_example(val: &JsonValue) -> &'static str {
    match val.kind() {
        JsonValueKind::Null => "null",
        JsonValueKind::Bool => "bool",
        JsonValueKind::Number => "number",
        JsonValueKind::String => "string",
        JsonValueKind::Array => "array",
        JsonValueKind::Object => "object",
    }
}
```

## is_null
[仕様を見る](../../docs/System.Text.Json/JsonValue.md#is_null)

```rust
use dotrs::prelude::*;

fn is_null_example() -> bool {
    let v = JsonValue::Null;
    v.is_null()
}
```

## is_bool
[仕様を見る](../../docs/System.Text.Json/JsonValue.md#is_bool)

```rust
use dotrs::prelude::*;

fn is_bool_example() -> bool {
    let v = JsonValue::from(true);
    v.is_bool()
}
```

## is_number
[仕様を見る](../../docs/System.Text.Json/JsonValue.md#is_number)

```rust
use dotrs::prelude::*;

fn is_number_example() -> bool {
    let v = JsonValue::from(42i32);
    v.is_number()
}
```

## is_string
[仕様を見る](../../docs/System.Text.Json/JsonValue.md#is_string)

```rust
use dotrs::prelude::*;

fn is_string_example() -> bool {
    let v = JsonValue::from("hello");
    v.is_string()
}
```

## is_array
[仕様を見る](../../docs/System.Text.Json/JsonValue.md#is_array)

```rust
use dotrs::prelude::*;

fn is_array_example() -> bool {
    let v = json!([1, 2, 3]);
    v.is_array()
}
```

## is_object
[仕様を見る](../../docs/System.Text.Json/JsonValue.md#is_object)

```rust
use dotrs::prelude::*;

fn is_object_example() -> bool {
    let v = json!({ "k": "v" });
    v.is_object()
}
```

## as_bool
[仕様を見る](../../docs/System.Text.Json/JsonValue.md#as_bool)

```rust
use dotrs::prelude::*;

fn as_bool_example() -> Option<bool> {
    let v = JsonValue::from(false);
    v.as_bool()
}
```

## as_number
[仕様を見る](../../docs/System.Text.Json/JsonValue.md#as_number)

```rust
use dotrs::prelude::*;

fn as_number_example() -> Option<u64> {
    let v = JsonValue::from(18_446_744_073_709_551_615u64);
    v.as_number().and_then(JsonNumber::as_u64)
}
```

## as_i64
[仕様を見る](../../docs/System.Text.Json/JsonValue.md#as_i64)

```rust
use dotrs::prelude::*;

fn as_i64_example() -> Option<i64> {
    let v = JsonValue::from(-12345i64);
    v.as_i64()
}
```

## as_u64
[仕様を見る](../../docs/System.Text.Json/JsonValue.md#as_u64)

```rust
use dotrs::prelude::*;

fn as_u64_example() -> Option<u64> {
    let v = JsonValue::from(999u64);
    v.as_u64()
}
```

## as_f64
[仕様を見る](../../docs/System.Text.Json/JsonValue.md#as_f64)

```rust
use dotrs::prelude::*;

fn as_f64_example() -> Option<f64> {
    let v = JsonValue::from(2.5f64);
    v.as_f64()
}
```

## as_str
[仕様を見る](../../docs/System.Text.Json/JsonValue.md#as_str)

```rust
use dotrs::prelude::*;

fn as_str_example() -> Option<&'static str> {
    let static_check = JsonValue::from("text");
    if static_check.as_str() == Some("text") {
        Some("matched")
    } else {
        None
    }
}
```

## as_array
[仕様を見る](../../docs/System.Text.Json/JsonValue.md#as_array)

```rust
use dotrs::prelude::*;

fn as_array_example() -> usize {
    let doc = json!([10, 20, 30]);
    doc.as_array().map_or(0, <[JsonValue]>::len)
}
```

## as_array_mut
[仕様を見る](../../docs/System.Text.Json/JsonValue.md#as_array_mut)

```rust
use dotrs::prelude::*;

fn as_array_mut_example() -> usize {
    let mut doc = json!([10, 20]);
    if let Some(arr) = doc.as_array_mut() {
        arr.push(JsonValue::from(30));
    }
    doc.as_array().map_or(0, <[JsonValue]>::len)
}
```

## as_object
[仕様を見る](../../docs/System.Text.Json/JsonValue.md#as_object)

```rust
use dotrs::prelude::*;

fn as_object_example() -> bool {
    let doc = json!({ "enabled": true });
    doc.as_object().is_some_and(|obj| obj.contains_key("enabled"))
}
```

## as_object_mut
[仕様を見る](../../docs/System.Text.Json/JsonValue.md#as_object_mut)

```rust
use dotrs::prelude::*;

fn as_object_mut_example() -> JsonValue {
    let mut doc = json!({ "mode": "draft" });
    if let Some(obj) = doc.as_object_mut() {
        obj.insert("saved", true);
    }
    doc
}
```

## get
[仕様を見る](../../docs/System.Text.Json/JsonValue.md#get)

```rust
use dotrs::prelude::*;

fn get_example() -> Option<u64> {
    let doc = json!({ "retries": 3u64 });
    doc.get("retries").and_then(JsonValue::as_u64)
}
```

## get_index
[仕様を見る](../../docs/System.Text.Json/JsonValue.md#get_index)

```rust
use dotrs::prelude::*;

fn get_index_example() -> Option<i64> {
    let doc = json!([100, 200, 300]);
    doc.get_index(1).and_then(JsonValue::as_i64)
}
```

## to_json_string
[仕様を見る](../../docs/System.Text.Json/JsonValue.md#to_json_string)

```rust
use dotrs::prelude::*;

fn to_json_string_example() -> String {
    let doc = json!({ "service": "dotrs", "version": 1 });
    doc.to_json_string()
}
```

## to_string_pretty
[仕様を見る](../../docs/System.Text.Json/JsonValue.md#to_string_pretty)

```rust
use dotrs::prelude::*;

fn to_string_pretty_example() -> String {
    let doc = json!({
        "service": "dotrs",
        "items": [1, 2],
    });
    doc.to_string_pretty()
}
```

## pointer
[仕様を見る](../../docs/System.Text.Json/JsonValue.md#pointer)

```rust
use dotrs::prelude::*;

fn pointer_example() -> bool {
    let doc = json!({
        "items": [
            { "name": "alpha" },
            { "name": "beta" }
        ],
        "~/": "slash-tilde",
        "": "empty-key"
    });

    doc.pointer("") == Some(&doc)
        && doc.pointer("/items/1/name").and_then(JsonValue::as_str) == Some("beta")
        && doc.pointer("/~0~1").and_then(JsonValue::as_str) == Some("slash-tilde")
        && doc.pointer("/").and_then(JsonValue::as_str) == Some("empty-key")
        && doc.pointer("/items/01/name").is_none()
}
```

## pointer_mut
[仕様を見る](../../docs/System.Text.Json/JsonValue.md#pointer_mut)

```rust
use dotrs::prelude::*;

fn pointer_mut_example() -> Option<i64> {
    let mut doc = json!({
        "a": [
            { "b": 123 },
            { "b": 456 }
        ]
    });

    if let Some(target) = doc.pointer_mut("/a/1/b") {
        *target = JsonValue::from(999);
    }
    doc.pointer("/a/1/b").and_then(JsonValue::as_i64)
}
```

## merge_patch
[仕様を見る](../../docs/System.Text.Json/JsonValue.md#merge_patch)

```rust
use dotrs::prelude::*;

fn merge_patch_example() -> bool {
    let mut doc = json!({
        "title": "Old",
        "author": {
            "givenName": "Taro",
            "familyName": "Yamada"
        },
        "tags": ["a", "b"]
    });
    let patch = json!({
        "title": "New",
        "author": {
            "familyName": null
        },
        "tags": ["c"]
    });

    doc.merge_patch(&patch);

    doc.pointer("/title").and_then(JsonValue::as_str) == Some("New")
        && doc.pointer("/author/givenName").and_then(JsonValue::as_str) == Some("Taro")
        && doc.pointer("/author/familyName").is_none()
}
```

## index_str
[仕様を見る](../../docs/System.Text.Json/JsonValue.md#index_str)

```rust
use dotrs::prelude::*;

fn index_str_example() -> bool {
    let doc = json!({ "cfg": { "enabled": true } });
    // 不在キーのチェーン参照もパニックせず &JsonValue::Null を返す
    doc["cfg"]["enabled"].as_bool() == Some(true)
        && doc["missing"]["deep"].is_null()
}
```

## index_usize
[仕様を見る](../../docs/System.Text.Json/JsonValue.md#index_usize)

```rust
use dotrs::prelude::*;

fn index_usize_example() -> bool {
    let doc = json!({ "flags": [true, false] });
    // 範囲外やスカラー値への添字もパニックせず &JsonValue::Null を返す
    doc["flags"][0].as_bool() == Some(true)
        && doc["flags"][99].is_null()
        && doc["flags"][0][0].is_null()
}
```
