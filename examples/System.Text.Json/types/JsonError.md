[サンプル集トップ](../../index.md) > [System.Text.Json](../index.md) > JsonError ｜ [仕様リファレンスへ戻る](../../../docs/System.Text.Json/types/JsonError.md)

# JsonError コード例

`JsonResult<T>`・`JsonErrorKind`・および `JsonError` の全 9 公開メソッドに関する Panic-Free なコンパイル可能コード例です。

## jsonresult_usage
[仕様を見る](../../../docs/System.Text.Json/types/JsonError.md#jsonresult)

```rust
use dotrs::prelude::*;

fn parse_port_from_json(text: &str) -> JsonResult<u16> {
    let val = JsonValue::parse(text)?;
    let obj = val
        .as_object()
        .ok_or_else(|| JsonError::type_mismatch("object"))?;
    extract_object_field(obj, "port")
}
```

## jsonerrorkind_usage
[仕様を見る](../../../docs/System.Text.Json/types/JsonError.md#jsonerrorkind)

```rust
use dotrs::prelude::*;

fn classify_json_error(err: &JsonError) -> &'static str {
    match err.kind() {
        JsonErrorKind::UnexpectedEof => "入力の途中終了",
        JsonErrorKind::TrailingComma => "末尾カンマ",
        JsonErrorKind::NonFiniteNumber => "非有限浮動小数点数",
        JsonErrorKind::MaxDepthExceeded => "ネスト深さ上限超過",
        JsonErrorKind::TypeMismatch { expected } => expected,
        JsonErrorKind::MissingField(field) => field,
        JsonErrorKind::InvalidValue(msg) => msg,
        JsonErrorKind::Io(_) => "I/O エラー",
        _ => "その他の JSON エラー",
    }
}
```

## jsonerror_new
[仕様を見る](../../../docs/System.Text.Json/types/JsonError.md#jsonerror_new)

```rust
use dotrs::prelude::*;

fn jsonerror_new_example() -> (usize, usize, usize) {
    const ERR: JsonError = JsonError::new(JsonErrorKind::ExpectedColon, 12, 2, 5);
    (ERR.offset(), ERR.line(), ERR.column())
}
```

## jsonerror_semantic
[仕様を見る](../../../docs/System.Text.Json/types/JsonError.md#jsonerror_semantic)

```rust
use dotrs::prelude::*;

fn jsonerror_semantic_example() -> JsonError {
    JsonError::semantic(JsonErrorKind::NonFiniteNumber)
}
```

## jsonerror_type_mismatch
[仕様を見る](../../../docs/System.Text.Json/types/JsonError.md#jsonerror_type_mismatch)

```rust
use dotrs::prelude::*;

fn expect_bool_value(val: &JsonValue) -> JsonResult<bool> {
    val.as_bool()
        .ok_or_else(|| JsonError::type_mismatch("bool"))
}
```

## jsonerror_missing_field
[仕様を見る](../../../docs/System.Text.Json/types/JsonError.md#jsonerror_missing_field)

```rust
use dotrs::prelude::*;

fn require_id(obj: &JsonObject) -> JsonResult<u64> {
    let val = obj
        .get("id")
        .ok_or_else(|| JsonError::missing_field("id"))?;
    u64::from_json_value(val)
}
```

## jsonerror_invalid_value
[仕様を見る](../../../docs/System.Text.Json/types/JsonError.md#jsonerror_invalid_value)

```rust
use dotrs::prelude::*;

fn validate_even(n: i64) -> JsonResult<i64> {
    if n % 2 == 0 {
        Ok(n)
    } else {
        Err(JsonError::invalid_value("偶数を指定してください"))
    }
}
```

## jsonerror_kind
[仕様を見る](../../../docs/System.Text.Json/types/JsonError.md#jsonerror_kind)

```rust
use dotrs::prelude::*;

fn jsonerror_kind_example() -> bool {
    match JsonValue::parse("[1, 2,]") {
        Err(err) => *err.kind() == JsonErrorKind::TrailingComma,
        Ok(_) => false,
    }
}
```

## jsonerror_offset
[仕様を見る](../../../docs/System.Text.Json/types/JsonError.md#jsonerror_offset)

```rust
use dotrs::prelude::*;

fn jsonerror_offset_example() -> Option<usize> {
    match JsonValue::parse(r#"{"a": 01}"#) {
        Err(err) => Some(err.offset()),
        Ok(_) => None,
    }
}
```

## jsonerror_line
[仕様を見る](../../../docs/System.Text.Json/types/JsonError.md#jsonerror_line)

```rust
use dotrs::prelude::*;

fn jsonerror_line_example() -> Option<usize> {
    let input = "{\n  \"ok\": true,\n  \"bad\": 01\n}";
    match JsonValue::parse(input) {
        Err(err) => Some(err.line()),
        Ok(_) => None,
    }
}
```

## jsonerror_column
[仕様を見る](../../../docs/System.Text.Json/types/JsonError.md#jsonerror_column)

```rust
use dotrs::prelude::*;

fn jsonerror_column_example() -> Option<(usize, usize)> {
    let input = "{\n  \"key\" 123\n}";
    match JsonValue::parse(input) {
        Err(err) => Some((err.line(), err.column())),
        Ok(_) => None,
    }
}
```
