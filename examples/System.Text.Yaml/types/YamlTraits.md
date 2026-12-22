[サンプル集トップ](../../index.md) > [System.Text.Yaml](../index.md) > YamlTraits ｜ [仕様リファレンスへ戻る](../../../docs/System.Text.Yaml/types/YamlTraits.md)

# YamlTraits コード例

`FromYaml`・`ToYaml` および `YamlMappingDecoder<'a>` の全 9 公開メソッドについて、`#![no_std]` + `alloc` 環境でパニック・直接添字・範囲スライスを使わずに記述したコード例です。

## fromyaml_from_yaml
[仕様を見る](../../../docs/System.Text.Yaml/types/YamlTraits.md#fromyaml_from_yaml)

```rust
use alloc::collections::BTreeMap;
use alloc::string::String;
use alloc::vec::Vec;
use dotrs::System::Collections::{Dictionary, OrderedDictionary};
use dotrs::System::DateOnly;
use dotrs::System::Text::Yaml::{
    FromYaml, YamlMappingDecoder, YamlResult, YamlValue, from_str,
};

struct AppConfig {
    name: String,
    ports: Vec<u16>,
    release_date: DateOnly,
    note: Option<String>,
    ordered_labels: OrderedDictionary<String, String>,
    hash_flags: Dictionary<String, bool>,
    sorted_limits: BTreeMap<String, u64>,
}

impl FromYaml for AppConfig {
    fn from_yaml(value: &YamlValue) -> YamlResult<Self> {
        let mut dec = YamlMappingDecoder::from_value(value)?;
        let cfg = Self {
            name: dec.require("name")?,
            ports: dec.require("ports")?,
            release_date: dec.require("release_date")?,
            note: dec.optional("note")?,
            ordered_labels: dec.optional_or("ordered_labels", OrderedDictionary::new())?,
            hash_flags: dec.optional_or("hash_flags", Dictionary::new())?,
            sorted_limits: dec.optional_or("sorted_limits", BTreeMap::new())?,
        };
        dec.finish_strict()?;
        Ok(cfg)
    }
}

fn from_yaml_example() -> YamlResult<AppConfig> {
    let src = "\
name: api
ports: [80, 443]
release_date: 2026-12-21
note: null
ordered_labels:
  team: core
  tier: backend
hash_flags:
  debug: false
sorted_limits:
  max_bytes: 18446744073709551615
";
    from_str::<AppConfig>(src)
}
```

## toyaml_to_yaml
[仕様を見る](../../../docs/System.Text.Yaml/types/YamlTraits.md#toyaml_to_yaml)

```rust
use alloc::collections::BTreeMap;
use alloc::string::String;
use alloc::vec;
use alloc::vec::Vec;
use dotrs::System::Text::Yaml::{ToYaml, YamlMapping, YamlResult, YamlValue, to_yaml_string};

struct ServerSpec {
    host: String,
    port: u16,
    note: Option<String>,
    tags: Vec<String>,
    max_bytes: u64,
    labels: BTreeMap<String, String>,
}

impl ToYaml for ServerSpec {
    fn to_yaml(&self) -> YamlValue {
        let mut map = YamlMapping::new();
        let _ = map.insert("host", self.host.as_str());
        let _ = map.insert("port", self.port.to_yaml());
        // Option<T> は ToYaml を実装しているため None は null として出力されます
        let _ = map.insert("note", self.note.to_yaml());
        let _ = map.insert("tags", self.tags.to_yaml());
        // u64 も ToYaml を実装しており i64::MAX 超は UnsignedInteger として保持されます
        let _ = map.insert("max_bytes", self.max_bytes.to_yaml());
        let _ = map.insert("labels", self.labels.to_yaml());
        YamlValue::Mapping(map)
    }
}

fn to_yaml_example() -> YamlResult<String> {
    let mut labels = BTreeMap::new();
    labels.insert(String::from("env"), String::from("prod"));
    let spec = ServerSpec {
        host: String::from("127.0.0.1"),
        port: 8080,
        note: None,
        tags: vec![String::from("http")],
        max_bytes: 1_048_576,
        labels,
    };
    to_yaml_string(&spec)
}
```

## yamlmappingdecoder_from_value
[仕様を見る](../../../docs/System.Text.Yaml/types/YamlTraits.md#yamlmappingdecoder_from_value)

```rust
use dotrs::System::Text::Yaml::{YamlErrorKind, YamlMappingDecoder, YamlValue};

fn yamlmappingdecoder_from_value_example() -> bool {
    let scalar = YamlValue::Integer(42);
    match YamlMappingDecoder::from_value(&scalar) {
        Err(e) => e.kind() == YamlErrorKind::TypeMismatch,
        Ok(_) => false,
    }
}
```

## yamlmappingdecoder_new
[仕様を見る](../../../docs/System.Text.Yaml/types/YamlTraits.md#yamlmappingdecoder_new)

```rust
use alloc::string::String;
use dotrs::System::Text::Yaml::{YamlMapping, YamlMappingDecoder, YamlResult};

fn yamlmappingdecoder_new_example() -> YamlResult<String> {
    let mut map = YamlMapping::new();
    let _ = map.insert("name", "dotrs");
    let mut dec = YamlMappingDecoder::new(&map);
    let name: String = dec.require("name")?;
    dec.finish_strict()?;
    Ok(name)
}
```

## yamlmappingdecoder_require
[仕様を見る](../../../docs/System.Text.Yaml/types/YamlTraits.md#yamlmappingdecoder_require)

```rust
use alloc::string::String;
use dotrs::System::Text::Yaml::{YamlErrorKind, YamlMappingDecoder, YamlResult, parse};

fn yamlmappingdecoder_require_example() -> YamlResult<(String, bool)> {
    let doc = parse("name: api\n")?;
    let mut dec = YamlMappingDecoder::from_value(&doc)?;
    let name: String = dec.require("name")?;
    let missing_is_err = match dec.require::<u16>("port") {
        Err(e) => e.kind() == YamlErrorKind::KeyNotFound && e.key_path() == Some("port"),
        Ok(_) => false,
    };
    Ok((name, missing_is_err))
}
```

## yamlmappingdecoder_optional
[仕様を見る](../../../docs/System.Text.Yaml/types/YamlTraits.md#yamlmappingdecoder_optional)

```rust
use alloc::string::String;
use dotrs::System::Text::Yaml::{YamlMappingDecoder, YamlResult, parse};

fn yamlmappingdecoder_optional_example() -> YamlResult<(Option<String>, Option<u32>)> {
    let doc = parse("desc: null\n")?;
    let mut dec = YamlMappingDecoder::from_value(&doc)?;
    // 値が null の場合もキー不在の場合も Ok(None) を返します
    let desc: Option<String> = dec.optional("desc")?;
    let workers: Option<u32> = dec.optional("workers")?;
    dec.finish_strict()?;
    Ok((desc, workers))
}
```

## yamlmappingdecoder_optional_or
[仕様を見る](../../../docs/System.Text.Yaml/types/YamlTraits.md#yamlmappingdecoder_optional_or)

```rust
use dotrs::System::Text::Yaml::{YamlMappingDecoder, YamlResult, parse};

fn yamlmappingdecoder_optional_or_example() -> YamlResult<(bool, u16)> {
    let doc = parse("port: null\n")?;
    let mut dec = YamlMappingDecoder::from_value(&doc)?;
    let enabled: bool = dec.optional_or("enabled", true)?;
    let port: u16 = dec.optional_or("port", 8080)?;
    dec.finish_strict()?;
    Ok((enabled, port))
}
```

## yamlmappingdecoder_submapping
[仕様を見る](../../../docs/System.Text.Yaml/types/YamlTraits.md#yamlmappingdecoder_submapping)

```rust
use alloc::vec::Vec;
use dotrs::System::Text::Yaml::{YamlErrorKind, YamlMappingDecoder, YamlResult, parse};

fn yamlmappingdecoder_submapping_example() -> YamlResult<bool> {
    let bad = "services:\n  web:\n    ports: [not_a_port, 443]\n";
    let doc = parse(bad)?;
    let mut root = YamlMappingDecoder::from_value(&doc)?;
    let mut svcs = root.submapping("services")?;
    let mut web = svcs.submapping("web")?;

    // 親キーパスが自動継承され "services.web.ports.0" が得られます
    let path_ok = match web.require::<Vec<u16>>("ports") {
        Err(e) => {
            e.kind() == YamlErrorKind::TypeMismatch
                && e.key_path() == Some("services.web.ports.0")
        }
        Ok(_) => false,
    };
    Ok(path_ok)
}
```

## yamlmappingdecoder_finish_strict
[仕様を見る](../../../docs/System.Text.Yaml/types/YamlTraits.md#yamlmappingdecoder_finish_strict)

```rust
use alloc::string::String;
use dotrs::System::Text::Yaml::{YamlErrorKind, YamlMappingDecoder, YamlResult, parse};

fn yamlmappingdecoder_finish_strict_example() -> YamlResult<(bool, bool)> {
    let doc_unknown = parse("name: api\nextra: 1\n")?;
    let mut dec1 = YamlMappingDecoder::from_value(&doc_unknown)?;
    let _name: String = dec1.require("name")?;
    let unknown_str = match dec1.finish_strict() {
        Err(e) => e.kind() == YamlErrorKind::UnknownKey && e.key_path() == Some("extra"),
        Ok(_) => false,
    };

    let doc_non_str = parse("name: api\n404: missing\n")?;
    let mut dec2 = YamlMappingDecoder::from_value(&doc_non_str)?;
    let _name2: String = dec2.require("name")?;
    let unknown_non_str = match dec2.finish_strict() {
        Err(e) => e.kind() == YamlErrorKind::UnknownKey,
        Ok(_) => false,
    };

    Ok((unknown_str, unknown_non_str))
}
```
