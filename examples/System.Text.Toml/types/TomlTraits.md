[サンプル集トップ](../../index.md) > [System.Text.Toml](../index.md) > TomlTraits ｜ [仕様リファレンスへ戻る](../../../docs/System.Text.Toml/types/TomlTraits.md)

# TomlTraits コード例

`FromToml`・`ToToml` および `TomlTableDecoder<'a>` の全 9 公開メソッドについて、`#![no_std]` + `alloc` 環境でパニック・直接添字・範囲スライスを使わずに記述したコード例です。

## fromtoml_from_toml
[仕様を見る](../../../docs/System.Text.Toml/types/TomlTraits.md#fromtoml_from_toml)

```rust
use alloc::string::String;
use alloc::vec::Vec;
use dotrs::System::Collections::OrderedDictionary;
use dotrs::System::Text::Toml::{FromToml, TomlResult, TomlTableDecoder, TomlValue, from_str};

#[derive(Debug, PartialEq)]
struct PoolConfig {
    max_connections: u32,
    timeout_secs: u64,
}

impl FromToml for PoolConfig {
    fn from_toml(value: &TomlValue) -> TomlResult<Self> {
        let mut d = TomlTableDecoder::from_value(value)?;
        let cfg = Self {
            max_connections: d.require("max_connections")?,
            timeout_secs: d.optional_or("timeout_secs", 30)?,
        };
        d.finish_strict()?;
        Ok(cfg)
    }
}

#[derive(Debug, PartialEq)]
struct AppConfig {
    name: String,
    pool: PoolConfig,
    tags: Vec<String>,
    labels: OrderedDictionary<String, String>,
}

impl FromToml for AppConfig {
    fn from_toml(value: &TomlValue) -> TomlResult<Self> {
        let mut d = TomlTableDecoder::from_value(value)?;
        let pool_val = d.require::<TomlValue>("pool")?;
        let pool = PoolConfig::from_toml(&pool_val).map_err(|e| e.prepend_key_segment("pool"))?;
        let cfg = Self {
            name: d.require("name")?,
            pool,
            tags: d.optional_or("tags", Vec::new())?,
            labels: d.optional_or("labels", OrderedDictionary::new())?,
        };
        d.finish_strict()?;
        Ok(cfg)
    }
}

fn from_toml_example() -> TomlResult<AppConfig> {
    let src = "name = \"api\"\ntags = [\"prod\"]\n[pool]\nmax_connections = 64\n[labels]\nteam = \"core\"\n";
    from_str::<AppConfig>(src)
}
```

## totoml_to_toml
[仕様を見る](../../../docs/System.Text.Toml/types/TomlTraits.md#totoml_to_toml)

```rust
use alloc::string::String;
use alloc::vec;
use alloc::vec::Vec;
use dotrs::System::Text::Toml::{ToToml, TomlResult, TomlTable, TomlValue, to_toml_string};

struct ServerSpec {
    host: String,
    port: u16,
    note: Option<String>,
    tags: Vec<String>,
    max_body_bytes: u64,
}

impl ToToml for ServerSpec {
    fn to_toml(&self) -> TomlValue {
        let mut t = TomlTable::new();
        t.insert("host", self.host.clone());
        t.insert("port", self.port);
        // Option<T> は ToToml 非実装のため、Some の場合のみキーを挿入します
        if let Some(note) = &self.note {
            t.insert("note", note.clone());
        }
        t.insert("tags", self.tags.to_toml());
        // u64 は ToToml 非実装のため、i64 範囲内に収まる場合のみ挿入します
        if let Ok(bytes) = i64::try_from(self.max_body_bytes) {
            t.insert("max_body_bytes", bytes);
        }
        TomlValue::Table(t)
    }
}

fn to_toml_example() -> TomlResult<String> {
    let spec = ServerSpec {
        host: String::from("127.0.0.1"),
        port: 8080,
        note: None,
        tags: vec![String::from("http")],
        max_body_bytes: 1_048_576,
    };
    to_toml_string(&spec)
}
```

## tomltabledecoder_from_value
[仕様を見る](../../../docs/System.Text.Toml/types/TomlTraits.md#tomltabledecoder_from_value)

```rust
use dotrs::System::Text::Toml::{TomlErrorKind, TomlTableDecoder, TomlValue};

fn tomltabledecoder_from_value_example() -> bool {
    let scalar = TomlValue::Integer(42);
    match TomlTableDecoder::from_value(&scalar) {
        Err(e) => e.kind() == TomlErrorKind::TypeMismatch,
        Ok(_) => false,
    }
}
```

## tomltabledecoder_new
[仕様を見る](../../../docs/System.Text.Toml/types/TomlTraits.md#tomltabledecoder_new)

```rust
use alloc::string::String;
use dotrs::System::Text::Toml::{TomlResult, TomlTable, TomlTableDecoder};

fn tomltabledecoder_new_example() -> TomlResult<(String, u16)> {
    let mut table = TomlTable::new();
    table.insert("host", "localhost");
    table.insert("port", 5432);

    let mut decoder = TomlTableDecoder::new(&table);
    let host: String = decoder.require("host")?;
    let port: u16 = decoder.require("port")?;
    decoder.finish_strict()?;
    Ok((host, port))
}
```

## tomltabledecoder_require
[仕様を見る](../../../docs/System.Text.Toml/types/TomlTraits.md#tomltabledecoder_require)

```rust
use alloc::string::String;
use dotrs::System::Text::Toml::{TomlErrorKind, TomlResult, TomlTableDecoder, parse};

fn tomltabledecoder_require_example() -> TomlResult<bool> {
    let table = parse("name = \"worker\"\n")?;
    let mut decoder = TomlTableDecoder::new(&table);
    let _name: String = decoder.require("name")?;

    match decoder.require::<u16>("port") {
        Err(e) => Ok(e.kind() == TomlErrorKind::KeyNotFound && e.key_path() == Some("port")),
        Ok(_) => Ok(false),
    }
}
```

## tomltabledecoder_optional
[仕様を見る](../../../docs/System.Text.Toml/types/TomlTraits.md#tomltabledecoder_optional)

```rust
use alloc::string::String;
use dotrs::System::Text::Toml::{TomlResult, TomlTableDecoder, parse};

fn tomltabledecoder_optional_example() -> TomlResult<(Option<String>, Option<u32>)> {
    let table = parse("retries = 3\n")?;
    let mut decoder = TomlTableDecoder::new(&table);
    let description: Option<String> = decoder.optional("description")?;
    let retries: Option<u32> = decoder.optional("retries")?;
    decoder.finish_strict()?;
    Ok((description, retries))
}
```

## tomltabledecoder_optional_or
[仕様を見る](../../../docs/System.Text.Toml/types/TomlTraits.md#tomltabledecoder_optional_or)

```rust
use dotrs::System::Text::Toml::{TomlResult, TomlTableDecoder, parse};

fn tomltabledecoder_optional_or_example() -> TomlResult<u64> {
    let table = parse("max_connections = 16\n")?;
    let mut decoder = TomlTableDecoder::new(&table);
    let _max_connections: u32 = decoder.require("max_connections")?;
    let timeout_secs: u64 = decoder.optional_or("timeout_secs", 30)?;
    decoder.finish_strict()?;
    Ok(timeout_secs)
}
```

## tomltabledecoder_subtable
[仕様を見る](../../../docs/System.Text.Toml/types/TomlTraits.md#tomltabledecoder_subtable)

```rust
use alloc::string::String;
use dotrs::System::Text::Toml::{TomlResult, TomlTableDecoder, parse};

fn tomltabledecoder_subtable_example() -> TomlResult<(String, u16)> {
    let table = parse("[db]\nhost = \"127.0.0.1\"\nport = 5432\n")?;
    let mut root = TomlTableDecoder::new(&table);
    let mut db = root.subtable("db")?;

    let host: String = db
        .require("host")
        .map_err(|e| e.prepend_key_segment("db"))?;
    let port: u16 = db
        .require("port")
        .map_err(|e| e.prepend_key_segment("db"))?;
    db.finish_strict()
        .map_err(|e| e.prepend_key_segment("db"))?;
    root.finish_strict()?;

    Ok((host, port))
}
```

## tomltabledecoder_finish_strict
[仕様を見る](../../../docs/System.Text.Toml/types/TomlTraits.md#tomltabledecoder_finish_strict)

```rust
use alloc::string::String;
use dotrs::System::Text::Toml::{TomlErrorKind, TomlResult, TomlTableDecoder, parse};

fn tomltabledecoder_finish_strict_example() -> TomlResult<bool> {
    let table = parse("name = \"api\"\nextra = true\n")?;
    let mut decoder = TomlTableDecoder::new(&table);
    let _name: String = decoder.require("name")?;

    match decoder.finish_strict() {
        Err(e) => Ok(e.kind() == TomlErrorKind::UnknownKey && e.key_path() == Some("extra")),
        Ok(()) => Ok(false),
    }
}
```
