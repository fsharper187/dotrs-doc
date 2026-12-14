[サンプル集トップ](../../index.md) > [System.Text.Json](../index.md) > JsonOptions ｜ [仕様リファレンスへ戻る](../../../docs/System.Text.Json/types/JsonOptions.md)

# JsonOptions コード例

`JsonOptions` の全 8 公開メソッドに関する Panic-Free なコンパイル可能コード例です。

## new
[仕様を見る](../../../docs/System.Text.Json/types/JsonOptions.md#new)

```rust
use dotrs::prelude::*;

fn options_new_example() -> bool {
    const DEFAULT_OPTS: JsonOptions = JsonOptions::new();
    !DEFAULT_OPTS.write_indented
        && !DEFAULT_OPTS.allow_comments
        && !DEFAULT_OPTS.allow_trailing_commas
        && DEFAULT_OPTS.max_depth == 64
        && !DEFAULT_OPTS.property_name_case_insensitive
        && !DEFAULT_OPTS.ignore_null_fields
}
```

## pretty
[仕様を見る](../../../docs/System.Text.Json/types/JsonOptions.md#pretty)

```rust
use dotrs::prelude::*;

fn options_pretty_example() -> JsonResult<String> {
    let val = json!({ "name": "dotrs", "items": [1, 2] });
    JsonSerializer::serialize_with_options(&val, &JsonOptions::pretty())
}
```

## with_write_indented
[仕様を見る](../../../docs/System.Text.Json/types/JsonOptions.md#with_write_indented)

```rust
use dotrs::prelude::*;

fn options_with_write_indented_example() -> JsonResult<String> {
    let opts = JsonOptions::pretty().with_write_indented(false);
    let val = json!({ "compact": true });
    JsonSerializer::serialize_with_options(&val, &opts)
}
```

## with_allow_trailing_commas
[仕様を見る](../../../docs/System.Text.Json/types/JsonOptions.md#with_allow_trailing_commas)

```rust
use dotrs::prelude::*;

fn options_with_allow_trailing_commas_example() -> JsonResult<Vec<i32>> {
    let opts = JsonOptions::new().with_allow_trailing_commas(true);
    JsonSerializer::deserialize_with_options("[10, 20, 30,]", &opts)
}
```

## with_allow_comments
[仕様を見る](../../../docs/System.Text.Json/types/JsonOptions.md#with_allow_comments)

```rust
use dotrs::prelude::*;

fn options_with_allow_comments_example() -> JsonResult<JsonValue> {
    let jsonc = r#"{
        // 単一行コメント
        "port": 8080, /* ブロックコメント */
        "tls": true,
    }"#;
    let opts = JsonOptions::new()
        .with_allow_comments(true)
        .with_allow_trailing_commas(true);
    JsonValue::parse_with_options(jsonc, &opts)
}
```

## with_max_depth
[仕様を見る](../../../docs/System.Text.Json/types/JsonOptions.md#with_max_depth)

```rust
use dotrs::prelude::*;

fn options_with_max_depth_example() -> bool {
    let opts = JsonOptions::new().with_max_depth(2);
    let ok_val = JsonValue::parse_with_options("[[1]]", &opts);
    let too_deep = JsonValue::parse_with_options("[[[1]]]", &opts);

    ok_val.is_ok()
        && matches!(
            too_deep,
            Err(ref err) if *err.kind() == JsonErrorKind::MaxDepthExceeded
        )
}
```

## with_property_name_case_insensitive
[仕様を見る](../../../docs/System.Text.Json/types/JsonOptions.md#with_property_name_case_insensitive)

```rust
use dotrs::prelude::*;

#[derive(Debug, PartialEq, Eq)]
struct Endpoint {
    host: String,
    port: u16,
}

impl_json_struct!(Endpoint {
    host: String,
    port: u16,
});

fn options_with_case_insensitive_example() -> JsonResult<Endpoint> {
    let opts = JsonOptions::new().with_property_name_case_insensitive(true);
    JsonSerializer::deserialize_with_options(r#"{"HOST":"localhost","PORT":443}"#, &opts)
}
```

## with_ignore_null_fields
[仕様を見る](../../../docs/System.Text.Json/types/JsonOptions.md#with_ignore_null_fields)

```rust
use dotrs::prelude::*;

struct Profile {
    name: String,
    bio: Option<String>,
}

impl_json_struct!(Profile {
    name: String,
    bio: Option<String>,
});

fn options_with_ignore_null_fields_example() -> JsonResult<String> {
    let profile = Profile {
        name: String::from("Alice"),
        bio: None,
    };
    let opts = JsonOptions::new().with_ignore_null_fields(true);
    JsonSerializer::serialize_with_options(&profile, &opts)
}
```
