[サンプル集トップ](../index.md) > [System.Text.Json](./index.md) > JsonMacros ｜ [仕様リファレンスへ戻る](../../docs/System.Text.Json/JsonMacros.md)

# JsonMacros コード例

`json!`・`impl_json_struct!`・`impl_json_enum!` に関する Panic-Free なコンパイル可能コード例です。クレートルート（`dotrs::*`）と `dotrs::prelude::*` 双方からの利用例を含みます。

## json
[仕様を見る](../../docs/System.Text.Json/JsonMacros.md#json)

```rust
use dotrs::prelude::*;

fn json_macro_example() -> JsonResult<String> {
    let service_name = "dotrs-api";
    let port: u16 = 8443;

    let doc = dotrs::json!({
        "service": service_name,
        "port": port,
        "features": ["tls", "json", null],
        "emptyList": [],
        "limits": {
            "maxConnections": 1024,
            "graceful": true,
        },
        "extra": {},
    });

    JsonSerializer::serialize_pretty(&doc)
}
```

## impl_json_struct
[仕様を見る](../../docs/System.Text.Json/JsonMacros.md#impl_json_struct)

```rust
use dotrs::prelude::*;

#[derive(Clone, Debug, PartialEq, Eq)]
struct AppConfig {
    host: String,
    listen_port: u16,
    tls_enabled: bool,
    remark: Option<String>,
}

dotrs::impl_json_struct!(AppConfig {
    host: String = String::from("127.0.0.1"),
    listen_port => "listenPort": u16 = 8080,
    tls_enabled => "tlsEnabled": bool,
    remark: Option<String>,
});

fn impl_json_struct_example() -> JsonResult<(AppConfig, String)> {
    let input = r#"{"tlsEnabled":true}"#;
    let cfg: AppConfig = JsonSerializer::deserialize(input)?;

    let no_null_opts = JsonOptions::new().with_ignore_null_fields(true);
    let encoded = JsonSerializer::serialize_with_options(&cfg, &no_null_opts)?;
    Ok((cfg, encoded))
}
```

## impl_json_enum
[仕様を見る](../../docs/System.Text.Json/JsonMacros.md#impl_json_enum)

```rust
use dotrs::prelude::*;

#[derive(Clone, Copy, Debug, PartialEq, Eq)]
enum TaskState {
    Queued,
    InProgress,
    Done,
}

impl_json_enum!(TaskState {
    Queued => "queued",
    InProgress => "in_progress",
    Done,
});

fn impl_json_enum_example() -> JsonResult<(TaskState, JsonValue)> {
    let ci_opts = JsonOptions::new().with_property_name_case_insensitive(true);
    let parsed: TaskState = JsonSerializer::deserialize_with_options(r#""IN_PROGRESS""#, &ci_opts)?;

    let payload = json!({
        "state": TaskState::Done,
        "next": parsed,
    });
    Ok((parsed, payload))
}
```
