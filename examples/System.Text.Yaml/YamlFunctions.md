[サンプル集トップ](../index.md) > [System.Text.Yaml](./index.md) > YamlFunctions ｜ [仕様リファレンスへ戻る](../../docs/System.Text.Yaml/YamlFunctions.md)

# YamlFunctions コード例

`dotrs::System::Text::Yaml` モジュール直下の全 29 公開関数について、`#![no_std]` + `alloc` 環境でパニック・直接添字・範囲スライスを使わずに記述したコード例です。

## parse
[仕様を見る](../../docs/System.Text.Yaml/YamlFunctions.md#parse)

```rust
use dotrs::System::Text::Yaml::{YamlResult, YamlValue, parse};

fn parse_example() -> YamlResult<(Option<i64>, bool)> {
    let src = "\
servers:
- host: 127.0.0.1
  port: 8080
enabled: true
";
    let val: YamlValue = parse(src)?;
    let port = val.get_path_i64("servers.0.port");
    let empty_is_null = parse("# コメントのみ\n")?.is_null();
    Ok((port, empty_is_null))
}
```

## parse_with_options
[仕様を見る](../../docs/System.Text.Yaml/YamlFunctions.md#parse_with_options)

```rust
use dotrs::System::Text::Yaml::{
    BomPolicy, DuplicateKeyPolicy, MergeKeyPolicy, UnknownTagPolicy, YamlParseOptions,
    YamlQuota, YamlResult, YamlSchema, YamlValue, parse_with_options,
};

fn parse_with_options_example() -> YamlResult<YamlValue> {
    let src = "d: 2024-02-29\nt: 12:34:56\nq: \"2026-12-21\"\n";
    let opts = YamlParseOptions::new()
        .with_schema(YamlSchema::CoreWithTimestamp)
        .with_bom_policy(BomPolicy::Reject)
        .with_duplicate_key_policy(DuplicateKeyPolicy::Reject)
        .with_merge_key_policy(MergeKeyPolicy::Enabled)
        .with_unknown_tag_policy(UnknownTagPolicy::Reject)
        .with_quota(
            YamlQuota::new()
                .with_max_input_bytes(65_536)
                .with_max_depth(32)
                .with_max_nodes(4_096),
        );
    parse_with_options(src, &opts)
}
```

## parse_all
[仕様を見る](../../docs/System.Text.Yaml/YamlFunctions.md#parse_all)

```rust
use alloc::vec::Vec;
use dotrs::System::Text::Yaml::{YamlResult, YamlValue, parse_all};

fn parse_all_example() -> YamlResult<(usize, Option<i64>)> {
    let stream = "---\na: 1\n...\n---\nb: 2\n---\n- x\n- y\n";
    let docs: Vec<YamlValue> = parse_all(stream)?;
    let second_b = docs.get(1).and_then(|d| d.get_path_i64("b"));
    Ok((docs.len(), second_b))
}
```

## parse_all_with_options
[仕様を見る](../../docs/System.Text.Yaml/YamlFunctions.md#parse_all_with_options)

```rust
use alloc::vec::Vec;
use dotrs::System::Text::Yaml::{
    DuplicateKeyPolicy, YamlParseOptions, YamlQuota, YamlResult, YamlValue,
    parse_all_with_options,
};

fn parse_all_with_options_example() -> YamlResult<Vec<YamlValue>> {
    let stream = "---\nname: first\n---\nname: second\nname: overridden\n";
    let opts = YamlParseOptions::new()
        .with_duplicate_key_policy(DuplicateKeyPolicy::Overwrite)
        .with_quota(YamlQuota::new().with_max_documents(16));
    parse_all_with_options(stream, &opts)
}
```

## to_string
[仕様を見る](../../docs/System.Text.Yaml/YamlFunctions.md#to_string)

```rust
use alloc::string::String;
use dotrs::System::Text::Yaml::{YamlMapping, YamlResult, YamlValue, to_string};

fn to_string_example() -> YamlResult<String> {
    let mut map = YamlMapping::new();
    let _ = map.insert("country", "NO");
    let _ = map.insert("zip", "0123");
    let _ = map.insert("port", 8080i64);
    // 既定の Yaml11CompatSafe により "NO" や "0123" は二重引用符付きで出力されます
    to_string(&YamlValue::Mapping(map))
}
```

## to_string_with_options
[仕様を見る](../../docs/System.Text.Yaml/YamlFunctions.md#to_string_with_options)

```rust
use alloc::string::String;
use dotrs::System::Text::Yaml::{
    LineEnding, QuotePolicy, YamlEmitOptions, YamlMapping, YamlResult, YamlValue,
    to_string_with_options,
};

fn to_string_with_options_example() -> YamlResult<String> {
    let mut map = YamlMapping::new();
    let _ = map.insert("title", "demo");
    let _ = map.insert("note", "line1\nline2\n");

    let opts = YamlEmitOptions::new()
        .with_quote_policy(QuotePolicy::MinimalYaml12)
        .with_indent(4)
        .with_line_ending(LineEnding::Crlf)
        .with_literal_block_strings(true)
        .with_explicit_start(true)
        .with_max_depth(64);
    to_string_with_options(&YamlValue::Mapping(map), &opts)
}
```

## to_string_all
[仕様を見る](../../docs/System.Text.Yaml/YamlFunctions.md#to_string_all)

```rust
use alloc::string::String;
use alloc::vec;
use dotrs::System::Text::Yaml::{YamlResult, YamlValue, to_string_all};

fn to_string_all_example() -> YamlResult<String> {
    let docs = vec![YamlValue::from("alpha"), YamlValue::from(2i64)];
    to_string_all(&docs)
}
```

## to_string_all_with_options
[仕様を見る](../../docs/System.Text.Yaml/YamlFunctions.md#to_string_all_with_options)

```rust
use alloc::string::String;
use alloc::vec;
use dotrs::System::Text::Yaml::{
    LineEnding, YamlEmitOptions, YamlResult, YamlValue, to_string_all_with_options,
};

fn to_string_all_with_options_example() -> YamlResult<String> {
    let docs = vec![YamlValue::from(true), YamlValue::from(42i64)];
    let opts = YamlEmitOptions::new()
        .with_explicit_start(true)
        .with_line_ending(LineEnding::Lf);
    to_string_all_with_options(&docs, &opts)
}
```

## from_str
[仕様を見る](../../docs/System.Text.Yaml/YamlFunctions.md#from_str)

```rust
use alloc::string::String;
use alloc::vec::Vec;
use dotrs::System::Text::Yaml::{
    FromYaml, YamlMappingDecoder, YamlResult, YamlValue, from_str,
};

struct ServiceCfg {
    name: String,
    ports: Vec<u16>,
    enabled: bool,
}

impl FromYaml for ServiceCfg {
    fn from_yaml(value: &YamlValue) -> YamlResult<Self> {
        let mut dec = YamlMappingDecoder::from_value(value)?;
        let cfg = Self {
            name: dec.require("name")?,
            ports: dec.require("ports")?,
            enabled: dec.optional_or("enabled", true)?,
        };
        dec.finish_strict()?;
        Ok(cfg)
    }
}

fn from_str_example() -> YamlResult<ServiceCfg> {
    from_str::<ServiceCfg>("name: api\nports: [80, 443]\n")
}
```

## from_str_with_options
[仕様を見る](../../docs/System.Text.Yaml/YamlFunctions.md#from_str_with_options)

```rust
use dotrs::System::DateOnly;
use dotrs::System::Text::Yaml::{YamlParseOptions, YamlResult, YamlSchema, from_str_with_options};

fn from_str_with_options_example() -> YamlResult<DateOnly> {
    let opts = YamlParseOptions::new().with_schema(YamlSchema::CoreWithTimestamp);
    from_str_with_options::<DateOnly>("2026-12-21\n", &opts)
}
```

## to_yaml_string
[仕様を見る](../../docs/System.Text.Yaml/YamlFunctions.md#to_yaml_string)

```rust
use alloc::string::String;
use alloc::vec;
use alloc::vec::Vec;
use dotrs::System::Text::Yaml::{ToYaml, YamlMapping, YamlResult, YamlValue, to_yaml_string};

struct WorkerCfg {
    name: String,
    ports: Vec<u16>,
}

impl ToYaml for WorkerCfg {
    fn to_yaml(&self) -> YamlValue {
        let mut map = YamlMapping::new();
        let _ = map.insert("name", self.name.as_str());
        let _ = map.insert("ports", self.ports.to_yaml());
        YamlValue::Mapping(map)
    }
}

fn to_yaml_string_example() -> YamlResult<String> {
    let cfg = WorkerCfg {
        name: String::from("worker"),
        ports: vec![8080, 8081],
    };
    to_yaml_string(&cfg)
}
```

## to_yaml_string_with_options
[仕様を見る](../../docs/System.Text.Yaml/YamlFunctions.md#to_yaml_string_with_options)

```rust
use alloc::string::String;
use alloc::vec;
use dotrs::System::Text::Yaml::{
    QuotePolicy, YamlEmitOptions, YamlResult, to_yaml_string_with_options,
};

fn to_yaml_string_with_options_example() -> YamlResult<String> {
    let items = vec!["alpha", "beta"];
    let opts = YamlEmitOptions::new()
        .with_flow_style(true)
        .with_quote_policy(QuotePolicy::AlwaysDouble);
    to_yaml_string_with_options(&items, &opts)
}
```

## read_from
[仕様を見る](../../docs/System.Text.Yaml/YamlFunctions.md#read_from)

```rust
use dotrs::System::IO::Cursor;
use dotrs::System::Text::Yaml::{YamlResult, YamlValue, read_from};

fn read_from_example() -> YamlResult<YamlValue> {
    let mut reader = Cursor::new(b"app: dotrs\nver: 1\n".to_vec());
    read_from(&mut reader)
}
```

## read_from_with_options
[仕様を見る](../../docs/System.Text.Yaml/YamlFunctions.md#read_from_with_options)

```rust
use dotrs::System::IO::Cursor;
use dotrs::System::Text::Yaml::{
    BomPolicy, YamlParseOptions, YamlQuota, YamlResult, YamlValue, read_from_with_options,
};

fn read_from_with_options_example() -> YamlResult<YamlValue> {
    let mut reader = Cursor::new(b"mode: safe\n".to_vec());
    let opts = YamlParseOptions::new()
        .with_bom_policy(BomPolicy::Reject)
        .with_quota(YamlQuota::new().with_max_input_bytes(4_096));
    read_from_with_options(&mut reader, &opts)
}
```

## read_all_from
[仕様を見る](../../docs/System.Text.Yaml/YamlFunctions.md#read_all_from)

```rust
use alloc::vec::Vec;
use dotrs::System::IO::Cursor;
use dotrs::System::Text::Yaml::{YamlResult, YamlValue, read_all_from};

fn read_all_from_example() -> YamlResult<Vec<YamlValue>> {
    let mut reader = Cursor::new(b"---\nseq: 1\n---\nseq: 2\n".to_vec());
    read_all_from(&mut reader)
}
```

## read_all_from_with_options
[仕様を見る](../../docs/System.Text.Yaml/YamlFunctions.md#read_all_from_with_options)

```rust
use alloc::vec::Vec;
use dotrs::System::IO::Cursor;
use dotrs::System::Text::Yaml::{
    YamlParseOptions, YamlQuota, YamlResult, YamlValue, read_all_from_with_options,
};

fn read_all_from_with_options_example() -> YamlResult<Vec<YamlValue>> {
    let mut reader = Cursor::new(b"---\nid: 1\n---\nid: 2\n".to_vec());
    let opts = YamlParseOptions::new().with_quota(
        YamlQuota::new()
            .with_max_input_bytes(8_192)
            .with_max_documents(8),
    );
    read_all_from_with_options(&mut reader, &opts)
}
```

## write_to
[仕様を見る](../../docs/System.Text.Yaml/YamlFunctions.md#write_to)

```rust
use alloc::vec::Vec;
use dotrs::System::IO::Cursor;
use dotrs::System::Text::Yaml::{YamlMapping, YamlResult, YamlValue, write_to};

fn write_to_example() -> YamlResult<Vec<u8>> {
    let mut map = YamlMapping::new();
    let _ = map.insert("app", "dotrs");
    let _ = map.insert("ok", true);

    let mut out = Cursor::new(Vec::<u8>::new());
    write_to(&mut out, &YamlValue::Mapping(map))?;
    Ok(out.into_inner())
}
```

## write_to_with_options
[仕様を見る](../../docs/System.Text.Yaml/YamlFunctions.md#write_to_with_options)

```rust
use alloc::vec::Vec;
use dotrs::System::IO::Cursor;
use dotrs::System::Text::Yaml::{
    YamlEmitOptions, YamlMapping, YamlResult, YamlValue, write_to_with_options,
};

fn write_to_with_options_example() -> YamlResult<Vec<u8>> {
    let mut map = YamlMapping::new();
    let _ = map.insert("host", "localhost");
    let _ = map.insert("port", 8080i64);

    let opts = YamlEmitOptions::new().with_flow_style(true);
    let mut out = Cursor::new(Vec::<u8>::new());
    write_to_with_options(&mut out, &YamlValue::Mapping(map), &opts)?;
    Ok(out.into_inner())
}
```

## write_all_to
[仕様を見る](../../docs/System.Text.Yaml/YamlFunctions.md#write_all_to)

```rust
use alloc::vec;
use alloc::vec::Vec;
use dotrs::System::IO::Cursor;
use dotrs::System::Text::Yaml::{YamlResult, YamlValue, write_all_to};

fn write_all_to_example() -> YamlResult<Vec<u8>> {
    let docs = vec![YamlValue::from(1i64), YamlValue::from("two")];
    let mut out = Cursor::new(Vec::<u8>::new());
    write_all_to(&mut out, &docs)?;
    Ok(out.into_inner())
}
```

## write_all_to_with_options
[仕様を見る](../../docs/System.Text.Yaml/YamlFunctions.md#write_all_to_with_options)

```rust
use alloc::vec;
use alloc::vec::Vec;
use dotrs::System::IO::Cursor;
use dotrs::System::Text::Yaml::{
    LineEnding, YamlEmitOptions, YamlResult, YamlValue, write_all_to_with_options,
};

fn write_all_to_with_options_example() -> YamlResult<Vec<u8>> {
    let docs = vec![YamlValue::from("first"), YamlValue::from("second")];
    let opts = YamlEmitOptions::new()
        .with_explicit_start(true)
        .with_line_ending(LineEnding::Crlf);
    let mut out = Cursor::new(Vec::<u8>::new());
    write_all_to_with_options(&mut out, &docs, &opts)?;
    Ok(out.into_inner())
}
```

## load_file
[仕様を見る](../../docs/System.Text.Yaml/YamlFunctions.md#load_file)

```rust
use dotrs::System::IO::TempDirectory;
use dotrs::System::Text::Yaml::{YamlResult, YamlValue, load_file, save_file};

fn load_file_example() -> YamlResult<YamlValue> {
    let tmp = TempDirectory::create()?;
    let path = tmp.path().join("single.yaml");
    save_file(&path, &YamlValue::from("hello"))?;
    load_file(&path)
}
```

## load_file_with_options
[仕様を見る](../../docs/System.Text.Yaml/YamlFunctions.md#load_file_with_options)

```rust
use dotrs::System::IO::TempDirectory;
use dotrs::System::Text::Yaml::{
    YamlParseOptions, YamlQuota, YamlResult, YamlValue, load_file_with_options, save_file,
};

fn load_file_with_options_example() -> YamlResult<YamlValue> {
    let tmp = TempDirectory::create()?;
    let path = tmp.path().join("bounded.yaml");
    save_file(&path, &YamlValue::from(7i64))?;

    let opts = YamlParseOptions::new().with_quota(YamlQuota::new().with_max_input_bytes(1_024));
    load_file_with_options(&path, &opts)
}
```

## load_all_file
[仕様を見る](../../docs/System.Text.Yaml/YamlFunctions.md#load_all_file)

```rust
use alloc::vec;
use alloc::vec::Vec;
use dotrs::System::IO::TempDirectory;
use dotrs::System::Text::Yaml::{YamlResult, YamlValue, load_all_file, save_all_file};

fn load_all_file_example() -> YamlResult<Vec<YamlValue>> {
    let tmp = TempDirectory::create()?;
    let path = tmp.path().join("multi.yaml");
    let docs = vec![YamlValue::from(1i64), YamlValue::from("two")];
    save_all_file(&path, &docs)?;
    load_all_file(&path)
}
```

## load_all_file_with_options
[仕様を見る](../../docs/System.Text.Yaml/YamlFunctions.md#load_all_file_with_options)

```rust
use alloc::vec;
use alloc::vec::Vec;
use dotrs::System::IO::TempDirectory;
use dotrs::System::Text::Yaml::{
    YamlParseOptions, YamlQuota, YamlResult, YamlValue, load_all_file_with_options, save_all_file,
};

fn load_all_file_with_options_example() -> YamlResult<Vec<YamlValue>> {
    let tmp = TempDirectory::create()?;
    let path = tmp.path().join("multi_opts.yaml");
    let docs = vec![YamlValue::from(true), YamlValue::from(false)];
    save_all_file(&path, &docs)?;

    let opts = YamlParseOptions::new().with_quota(
        YamlQuota::new()
            .with_max_input_bytes(4_096)
            .with_max_documents(16),
    );
    load_all_file_with_options(&path, &opts)
}
```

## save_file
[仕様を見る](../../docs/System.Text.Yaml/YamlFunctions.md#save_file)

```rust
use dotrs::System::IO::TempDirectory;
use dotrs::System::Text::Yaml::{YamlMapping, YamlResult, YamlValue, save_file};

fn save_file_example() -> YamlResult<()> {
    let tmp = TempDirectory::create()?;
    let path = tmp.path().join("config.yaml");
    let mut map = YamlMapping::new();
    let _ = map.insert("service", "api");
    let _ = map.insert("port", 8080i64);
    save_file(&path, &YamlValue::Mapping(map))
}
```

## save_file_with_options
[仕様を見る](../../docs/System.Text.Yaml/YamlFunctions.md#save_file_with_options)

```rust
use dotrs::System::IO::TempDirectory;
use dotrs::System::Text::Yaml::{
    LineEnding, YamlEmitOptions, YamlMapping, YamlResult, YamlValue, save_file_with_options,
};

fn save_file_with_options_example() -> YamlResult<()> {
    let tmp = TempDirectory::create()?;
    let path = tmp.path().join("config_opts.yaml");
    let mut map = YamlMapping::new();
    let _ = map.insert("env", "prod");

    let opts = YamlEmitOptions::new()
        .with_explicit_start(true)
        .with_line_ending(LineEnding::Lf);
    save_file_with_options(&path, &YamlValue::Mapping(map), &opts)
}
```

## save_all_file
[仕様を見る](../../docs/System.Text.Yaml/YamlFunctions.md#save_all_file)

```rust
use alloc::vec;
use dotrs::System::IO::TempDirectory;
use dotrs::System::Text::Yaml::{YamlResult, YamlValue, save_all_file};

fn save_all_file_example() -> YamlResult<()> {
    let tmp = TempDirectory::create()?;
    let path = tmp.path().join("stream.yaml");
    let docs = vec![YamlValue::from("doc1"), YamlValue::from("doc2")];
    save_all_file(&path, &docs)
}
```

## save_all_file_with_options
[仕様を見る](../../docs/System.Text.Yaml/YamlFunctions.md#save_all_file_with_options)

```rust
use alloc::vec;
use dotrs::System::IO::TempDirectory;
use dotrs::System::Text::Yaml::{
    YamlEmitOptions, YamlResult, YamlValue, save_all_file_with_options,
};

fn save_all_file_with_options_example() -> YamlResult<()> {
    let tmp = TempDirectory::create()?;
    let path = tmp.path().join("stream_opts.yaml");
    let docs = vec![YamlValue::from(10i64), YamlValue::from(20i64)];
    let opts = YamlEmitOptions::new().with_flow_style(true);
    save_all_file_with_options(&path, &docs, &opts)
}
```

## save_atomic_file
[仕様を見る](../../docs/System.Text.Yaml/YamlFunctions.md#save_atomic_file)

```rust
use dotrs::System::IO::TempDirectory;
use dotrs::System::Text::Yaml::{YamlMapping, YamlResult, YamlValue, load_file, save_atomic_file};

fn save_atomic_file_example() -> YamlResult<bool> {
    let tmp = TempDirectory::create()?;
    let path = tmp.path().join("settings.yaml");
    let mut map = YamlMapping::new();
    let _ = map.insert("k", "v");
    let _ = map.insert("n", 7i64);
    let val = YamlValue::Mapping(map);

    save_atomic_file(&path, &val)?;
    let reloaded = load_file(&path)?;
    Ok(reloaded.structural_eq(&val))
}
```
