[サンプル集トップ](../index.md) > [System.Text](./index.md) > KeyValueDocument ｜ [仕様リファレンスへ戻る](../../docs/System.Text/KeyValueDocument.md)

# KeyValueDocument / KeyValueText コード例

## keyvaluedocument_new

[仕様を見る](../../docs/System.Text/KeyValueDocument.md#keyvaluedocument_new)

```rust
use dotrs::prelude::*;
use dotrs::System::Text::{KeyValueDocument, KeyValueFormat};

fn create_ini() -> String {
    let mut doc = KeyValueDocument::new(KeyValueFormat::Ini);
    doc.set("app", "dotrs");
    doc.set_in_section("server", "port", "8080");
    doc.to_text()
}
```

## keyvaluedocument_parse

[仕様を見る](../../docs/System.Text/KeyValueDocument.md#keyvaluedocument_parse)

```rust
use dotrs::prelude::*;
use dotrs::System::Text::{KeyValueDocument, KeyValueError};

fn read_ini() -> Result<Option<String>, KeyValueError> {
    let doc = KeyValueDocument::parse("[server]\nhost = 127.0.0.1\n")?;
    Ok(doc.get_in_section("server", "host").map(String::from))
}
```

## keyvaluedocument_parse_with_format

[仕様を見る](../../docs/System.Text/KeyValueDocument.md#keyvaluedocument_parse_with_format)

```rust
use dotrs::prelude::*;
use dotrs::System::Text::{KeyValueDocument, KeyValueError, KeyValueFormat};

fn parse_env_sample() -> Result<String, KeyValueError> {
    let doc = KeyValueDocument::parse_with_format(
        "APP_ENV=production # 本番\n",
        KeyValueFormat::DotEnv,
    )?;
    Ok(String::from(doc.get("APP_ENV").unwrap_or("dev")))
}
```

## keyvaluedocument_format

[仕様を見る](../../docs/System.Text/KeyValueDocument.md#keyvaluedocument_format)

```rust
use dotrs::prelude::*;
use dotrs::System::Text::{KeyValueDocument, KeyValueFormat};

fn check_format() -> bool {
    let doc = KeyValueDocument::new(KeyValueFormat::Properties);
    doc.format() == KeyValueFormat::Properties
}
```

## keyvaluedocument_get

[仕様を見る](../../docs/System.Text/KeyValueDocument.md#keyvaluedocument_get)

```rust
use dotrs::prelude::*;
use dotrs::System::Text::{KeyValueDocument, KeyValueError};

fn read_global() -> Result<String, KeyValueError> {
    let doc = KeyValueDocument::parse("mode = debug\nmode = release\n")?;
    // 重複キーは後勝ち（"release"）
    Ok(String::from(doc.get("mode").unwrap_or("unknown")))
}
```

## keyvaluedocument_get_in_section

[仕様を見る](../../docs/System.Text/KeyValueDocument.md#keyvaluedocument_get_in_section)

```rust
use dotrs::prelude::*;
use dotrs::System::Text::{KeyValueDocument, KeyValueError};

fn read_port() -> Result<String, KeyValueError> {
    let doc = KeyValueDocument::parse("[http]\nport = 8080\n")?;
    Ok(String::from(doc.get_in_section("http", "port").unwrap_or("80")))
}
```

## keyvaluedocument_try_get

[仕様を見る](../../docs/System.Text/KeyValueDocument.md#keyvaluedocument_try_get)

```rust
use dotrs::prelude::*;
use dotrs::System::Text::KeyValueDocument;

fn require_app_name(text: &str) -> IoResult<String> {
    let doc = KeyValueDocument::parse(text)
        .map_err(|_| IoError::new(IoErrorKind::InvalidData, "INI 構文エラー"))?;
    let name = doc.try_get("app_name")?;
    Ok(String::from(name))
}
```

## keyvaluedocument_try_get_in_section

[仕様を見る](../../docs/System.Text/KeyValueDocument.md#keyvaluedocument_try_get_in_section)

```rust
use dotrs::prelude::*;
use dotrs::System::Text::KeyValueDocument;

fn require_db_url(doc: &KeyValueDocument) -> IoResult<String> {
    let url = doc.try_get_in_section("db", "url")?;
    Ok(String::from(url))
}
```

## keyvaluedocument_set

[仕様を見る](../../docs/System.Text/KeyValueDocument.md#keyvaluedocument_set)

```rust
use dotrs::prelude::*;
use dotrs::System::Text::{KeyValueDocument, KeyValueError};

fn update_global() -> Result<String, KeyValueError> {
    let mut doc = KeyValueDocument::parse("# 設定\napp = old\n")?;
    doc.set("app", "new");
    doc.set("env", "prod");
    Ok(doc.to_text())
}
```

## keyvaluedocument_set_in_section

[仕様を見る](../../docs/System.Text/KeyValueDocument.md#keyvaluedocument_set_in_section)

```rust
use dotrs::prelude::*;
use dotrs::System::Text::{KeyValueDocument, KeyValueError};

fn update_section() -> Result<String, KeyValueError> {
    let mut doc = KeyValueDocument::parse("; サーバー\n[server]\nport = 8080\n")?;
    doc.set_in_section("server", "port", "9090");
    doc.set_in_section("cache", "ttl", "60");
    Ok(doc.to_text())
}
```

## keyvaluedocument_remove

[仕様を見る](../../docs/System.Text/KeyValueDocument.md#keyvaluedocument_remove)

```rust
use dotrs::prelude::*;
use dotrs::System::Text::{KeyValueDocument, KeyValueError};

fn remove_global() -> Result<Option<String>, KeyValueError> {
    let mut doc = KeyValueDocument::parse("temp = 123\nkeep = true\n")?;
    Ok(doc.remove("temp"))
}
```

## keyvaluedocument_remove_in_section

[仕様を見る](../../docs/System.Text/KeyValueDocument.md#keyvaluedocument_remove_in_section)

```rust
use dotrs::prelude::*;
use dotrs::System::Text::{KeyValueDocument, KeyValueError};

fn remove_from_section() -> Result<Option<String>, KeyValueError> {
    let mut doc = KeyValueDocument::parse("[server]\nworkers = 4\n")?;
    Ok(doc.remove_in_section("server", "workers"))
}
```

## keyvaluedocument_sections

[仕様を見る](../../docs/System.Text/KeyValueDocument.md#keyvaluedocument_sections)

```rust
use dotrs::prelude::*;
use dotrs::System::Text::{KeyValueDocument, KeyValueError};

fn list_sections() -> Result<Vec<String>, KeyValueError> {
    let doc = KeyValueDocument::parse("g=1\n[server]\na=1\n[db]\nb=2\n")?;
    Ok(doc.sections().into_iter().map(String::from).collect())
}
```

## keyvaluedocument_entries

[仕様を見る](../../docs/System.Text/KeyValueDocument.md#keyvaluedocument_entries)

```rust
use dotrs::prelude::*;
use dotrs::System::Text::{KeyValueDocument, KeyValueError};

fn list_entries() -> Result<Vec<(String, String)>, KeyValueError> {
    let doc = KeyValueDocument::parse("[server]\nhost = localhost\nport = 8080\n")?;
    let pairs = doc
        .entries(Some("server"))
        .into_iter()
        .map(|(k, v)| (String::from(k), String::from(v)))
        .collect();
    Ok(pairs)
}
```

## keyvaluedocument_to_dictionary

[仕様を見る](../../docs/System.Text/KeyValueDocument.md#keyvaluedocument_to_dictionary)

```rust
use dotrs::prelude::*;
use dotrs::System::Text::{KeyValueDocument, KeyValueError};

fn as_dict() -> Result<Dictionary<String, String>, KeyValueError> {
    let doc = KeyValueDocument::parse("[server]\nhost = 127.0.0.1\nport = 8080\n")?;
    Ok(doc.to_dictionary(Some("server")))
}
```

## keyvaluedocument_to_ordered_dictionary

[仕様を見る](../../docs/System.Text/KeyValueDocument.md#keyvaluedocument_to_ordered_dictionary)

```rust
use dotrs::prelude::*;
use dotrs::System::Text::{KeyValueDocument, KeyValueError, KeyValueFormat};

fn as_ordered_dict() -> Result<OrderedDictionary<String, String>, KeyValueError> {
    let doc = KeyValueDocument::parse_with_format(
        "first=1\nsecond=2\n",
        KeyValueFormat::Properties,
    )?;
    Ok(doc.to_ordered_dictionary(None))
}
```

## keyvaluedocument_to_text

[仕様を見る](../../docs/System.Text/KeyValueDocument.md#keyvaluedocument_to_text)

```rust
use dotrs::prelude::*;
use dotrs::System::Text::{KeyValueDocument, KeyValueError};

fn roundtrip_ini() -> Result<String, KeyValueError> {
    let src = "# 先頭コメント\n[app]\nname = \"dotrs\" ; インラインコメント\n";
    let mut doc = KeyValueDocument::parse(src)?;
    doc.set_in_section("app", "name", "dotrs-v1");
    Ok(doc.to_text())
}
```

## keyvaluetext_parse_ini

[仕様を見る](../../docs/System.Text/KeyValueDocument.md#keyvaluetext_parse_ini)

```rust
use dotrs::prelude::*;
use dotrs::System::Text::{KeyValueError, KeyValueText};

fn load_ini() -> Result<Option<String>, KeyValueError> {
    let doc = KeyValueText::parse_ini("[db]\nhost = localhost\n")?;
    Ok(doc.get_in_section("db", "host").map(String::from))
}
```

## keyvaluetext_parse_dotenv

[仕様を見る](../../docs/System.Text/KeyValueDocument.md#keyvaluetext_parse_dotenv)

```rust
use dotrs::prelude::*;
use dotrs::System::Text::{KeyValueError, KeyValueText};

fn load_dotenv() -> Result<Option<String>, KeyValueError> {
    let src = "export APP_ENV=\"prod\" # 環境\nRAW='a\\nb'\n";
    let doc = KeyValueText::parse_dotenv(src)?;
    Ok(doc.get("APP_ENV").map(String::from))
}
```

## keyvaluetext_parse_properties

[仕様を見る](../../docs/System.Text/KeyValueDocument.md#keyvaluetext_parse_properties)

```rust
use dotrs::prelude::*;
use dotrs::System::Text::{KeyValueError, KeyValueText};

fn load_properties() -> Result<Option<String>, KeyValueError> {
    let src = "app.greeting : \\u3053\\u3093\\u306b\\u3061\\u306f\n";
    let doc = KeyValueText::parse_properties(src)?;
    Ok(doc.get("app.greeting").map(String::from))
}
```

## keyvaluetext_parse_to_dictionary

[仕様を見る](../../docs/System.Text/KeyValueDocument.md#keyvaluetext_parse_to_dictionary)

```rust
use dotrs::prelude::*;
use dotrs::System::Text::{KeyValueError, KeyValueFormat, KeyValueText};

fn flatten_ini_to_dict() -> Result<Dictionary<String, String>, KeyValueError> {
    let raw = "app = dotrs\n[server]\nport = 8080\n";
    // "app" と "server.port" のキーで格納される
    KeyValueText::parse_to_dictionary(raw, KeyValueFormat::Ini)
}
```
