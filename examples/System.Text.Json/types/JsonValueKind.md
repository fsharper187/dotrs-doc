[サンプル集トップ](../../index.md) > [System.Text.Json](../index.md) > JsonValueKind ｜ [仕様リファレンスへ戻る](../../../docs/System.Text.Json/types/JsonValueKind.md)

# JsonValueKind コード例

`JsonValueKind` を用いて動的な [`JsonValue`](../../../docs/System.Text.Json/JsonValue.md) の型を分岐・集計するコンパイル可能なコード例です。

## basic_usage

[仕様を見る](../../../docs/System.Text.Json/types/JsonValueKind.md)

```rust
use dotrs::prelude::*;

fn describe_json_kind(value: &JsonValue) -> &'static str {
    match value.kind() {
        JsonValueKind::Null => "null",
        JsonValueKind::Bool => "boolean",
        JsonValueKind::Number => "number",
        JsonValueKind::String => "string",
        JsonValueKind::Array => "array",
        JsonValueKind::Object => "object",
    }
}

fn demo() -> JsonResult<bool> {
    let doc = JsonValue::parse(r#"{"flag":true,"count":42,"items":[1,null,"ok"]}"#)?;
    let is_obj = doc.kind() == JsonValueKind::Object;
    let is_bool = doc["flag"].kind() == JsonValueKind::Bool;
    let is_num = doc["count"].kind() == JsonValueKind::Number;
    let is_arr = doc["items"].kind() == JsonValueKind::Array;
    let is_null = doc["items"][1].kind() == JsonValueKind::Null;
    let is_str = doc["items"][2].kind() == JsonValueKind::String;

    Ok(is_obj
        && is_bool
        && is_num
        && is_arr
        && is_null
        && is_str
        && describe_json_kind(&doc) == "object")
}
```
