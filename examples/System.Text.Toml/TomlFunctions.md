[サンプル集トップ](../index.md) > [System.Text.Toml](./index.md) > TomlFunctions ｜ [仕様リファレンスへ戻る](../../docs/System.Text.Toml/TomlFunctions.md)

# TomlFunctions コード例

`dotrs::System::Text::Toml` モジュール直下の全 29 公開関数について、`#![no_std]` + `alloc` 環境でパニック・直接添字・範囲スライスを使わずに記述したコード例です。

## parse
[仕様を見る](../../docs/System.Text.Toml/TomlFunctions.md#parse)

```rust
use dotrs::System::Text::Toml::{TomlResult, TomlTable, parse};

fn parse_example() -> TomlResult<Option<i64>> {
    let src = "[server]\nhost = \"127.0.0.1\"\nport = 8080\n";
    let table: TomlTable = parse(src)?;
    let port = table.get_path("server.port").and_then(|v| v.as_integer());
    Ok(port)
}
```

## parse_with
[仕様を見る](../../docs/System.Text.Toml/TomlFunctions.md#parse_with)

```rust
use dotrs::System::Text::Toml::{
    BomPolicy, LeapSecondPolicy, ParseOptions, TomlQuota, TomlResult, TomlTable, parse_with,
};

fn parse_with_example() -> TomlResult<TomlTable> {
    let src = "point = { x = 1,\n  y = 2, # v1.1 末尾カンマと改行を許可\n}\n";
    let opts = ParseOptions::v1_1()
        .with_bom_policy(BomPolicy::Reject)
        .with_leap_second_policy(LeapSecondPolicy::ClampTo59)
        .with_quota(TomlQuota::new().with_max_keys(1024));
    parse_with(src, &opts)
}
```

## to_string
[仕様を見る](../../docs/System.Text.Toml/TomlFunctions.md#to_string)

```rust
use alloc::string::String;
use dotrs::System::Text::Toml::{TomlResult, TomlTable, to_string};

fn to_string_example() -> TomlResult<String> {
    let mut root = TomlTable::new();
    let mut sub = TomlTable::new();
    sub.insert("enabled", true);
    root.insert("feature", sub);
    // サブテーブルの後に追加した親キーも正規出力では先頭へ整列されます
    root.insert("name", "demo");
    to_string(&root)
}
```

## to_string_with
[仕様を見る](../../docs/System.Text.Toml/TomlFunctions.md#to_string_with)

```rust
use alloc::string::String;
use dotrs::System::Text::Toml::{LineEnding, SerializeOptions, TomlResult, TomlTable, to_string_with};

fn to_string_with_example() -> TomlResult<String> {
    let mut root = TomlTable::new();
    let mut a = TomlTable::new();
    let mut b = TomlTable::new();
    b.insert("value", 42);
    a.insert("b", b);
    root.insert("a", a);

    let opts = SerializeOptions::new()
        .with_omit_empty_parent_tables(false)
        .with_line_ending(LineEnding::Crlf)
        .with_max_depth(32);
    to_string_with(&root, &opts)
}
```

## from_str
[仕様を見る](../../docs/System.Text.Toml/TomlFunctions.md#from_str)

```rust
use alloc::string::String;
use dotrs::System::Text::Toml::{
    FromToml, TomlResult, TomlTableDecoder, TomlValue, from_str,
};

#[derive(Debug, PartialEq, Eq)]
struct ServiceConfig {
    name: String,
    port: u16,
}

impl FromToml for ServiceConfig {
    fn from_toml(value: &TomlValue) -> TomlResult<Self> {
        let mut d = TomlTableDecoder::from_value(value)?;
        let cfg = Self {
            name: d.require("name")?,
            port: d.optional_or("port", 8080)?,
        };
        d.finish_strict()?;
        Ok(cfg)
    }
}

fn from_str_example() -> TomlResult<ServiceConfig> {
    from_str::<ServiceConfig>("name = \"api\"\nport = 3000\n")
}
```

## from_str_with
[仕様を見る](../../docs/System.Text.Toml/TomlFunctions.md#from_str_with)

```rust
use alloc::string::String;
use dotrs::System::Text::Toml::{
    FromToml, ParseOptions, TomlResult, TomlTableDecoder, TomlValue, from_str_with,
};

#[derive(Debug, PartialEq, Eq)]
struct Endpoint {
    host: String,
    port: u16,
}

impl FromToml for Endpoint {
    fn from_toml(value: &TomlValue) -> TomlResult<Self> {
        let mut d = TomlTableDecoder::from_value(value)?;
        let mut server = d.subtable("server")?;
        let endpoint = Self {
            host: server.require("host").map_err(|e| e.prepend_key_segment("server"))?,
            port: server.require("port").map_err(|e| e.prepend_key_segment("server"))?,
        };
        server.finish_strict().map_err(|e| e.prepend_key_segment("server"))?;
        d.finish_strict()?;
        Ok(endpoint)
    }
}

fn from_str_with_example() -> TomlResult<Endpoint> {
    let src = "server = {\n  host = \"localhost\",\n  port = 8443,\n}\n";
    let opts = ParseOptions::v1_1();
    from_str_with::<Endpoint>(src, &opts)
}
```

## to_toml_string
[仕様を見る](../../docs/System.Text.Toml/TomlFunctions.md#to_toml_string)

```rust
use alloc::string::String;
use dotrs::System::Text::Toml::{ToToml, TomlResult, TomlTable, TomlValue, to_toml_string};

struct AppMeta {
    name: String,
    version: u32,
}

impl ToToml for AppMeta {
    fn to_toml(&self) -> TomlValue {
        let mut t = TomlTable::new();
        t.insert("name", self.name.clone());
        t.insert("version", self.version);
        TomlValue::Table(t)
    }
}

fn to_toml_string_example() -> TomlResult<String> {
    let meta = AppMeta {
        name: String::from("worker"),
        version: 2,
    };
    to_toml_string(&meta)
}
```

## read_table_from_reader
[仕様を見る](../../docs/System.Text.Toml/TomlFunctions.md#read_table_from_reader)

```rust
use dotrs::System::Text::Toml::{TomlResult, TomlTable, read_table_from_reader};

fn read_table_from_reader_example() -> TomlResult<TomlTable> {
    let bytes = b"title = \"hello\"\ncount = 3\n";
    let mut reader = bytes.as_slice();
    read_table_from_reader(&mut reader)
}
```

## read_table_from_reader_with
[仕様を見る](../../docs/System.Text.Toml/TomlFunctions.md#read_table_from_reader_with)

```rust
use dotrs::System::IO::{IoResult, Read};
use dotrs::System::Text::Toml::{
    ParseOptions, TomlErrorKind, TomlQuota, read_table_from_reader_with,
};

struct InfiniteReader {
    calls: usize,
}

impl Read for InfiniteReader {
    fn read(&mut self, buf: &mut [u8]) -> IoResult<usize> {
        self.calls = self.calls.saturating_add(1);
        buf.fill(b'a');
        Ok(buf.len())
    }
}

fn read_table_from_reader_with_example() -> bool {
    let mut inf = InfiniteReader { calls: 0 };
    let opts = ParseOptions::default().with_quota(TomlQuota::new().with_max_bytes(4096));
    match read_table_from_reader_with(&mut inf, &opts) {
        Err(e) => e.kind() == TomlErrorKind::QuotaExceeded && inf.calls <= 3,
        Ok(_) => false,
    }
}
```

## write_table_to_writer
[仕様を見る](../../docs/System.Text.Toml/TomlFunctions.md#write_table_to_writer)

```rust
use alloc::vec::Vec;
use dotrs::System::Text::Toml::{TomlResult, TomlTable, write_table_to_writer};

fn write_table_to_writer_example() -> TomlResult<Vec<u8>> {
    let mut table = TomlTable::new();
    table.insert("host", "127.0.0.1");
    table.insert("port", 8080);

    let mut out = Vec::new();
    write_table_to_writer(&mut out, &table)?;
    Ok(out)
}
```

## write_table_to_writer_with
[仕様を見る](../../docs/System.Text.Toml/TomlFunctions.md#write_table_to_writer_with)

```rust
use alloc::vec::Vec;
use dotrs::System::Text::Toml::{
    LineEnding, SerializeOptions, TomlResult, TomlTable, write_table_to_writer_with,
};

fn write_table_to_writer_with_example() -> TomlResult<Vec<u8>> {
    let mut table = TomlTable::new();
    table.insert("mode", "release");

    let opts = SerializeOptions::new().with_line_ending(LineEnding::Crlf);
    let mut out = Vec::new();
    write_table_to_writer_with(&mut out, &table, &opts)?;
    Ok(out)
}
```

## read_document_from_reader
[仕様を見る](../../docs/System.Text.Toml/TomlFunctions.md#read_document_from_reader)

```rust
use alloc::string::String;
use dotrs::System::Text::Toml::{TomlResult, read_document_from_reader};

fn read_document_from_reader_example() -> TomlResult<String> {
    let bytes = b"# keep comment\nname = \"dotrs\"\n";
    let mut reader = bytes.as_slice();
    let doc = read_document_from_reader(&mut reader)?;
    Ok(doc.to_toml_string())
}
```

## read_document_from_reader_with
[仕様を見る](../../docs/System.Text.Toml/TomlFunctions.md#read_document_from_reader_with)

```rust
use dotrs::System::Text::Toml::{
    BomPolicy, ParseOptions, TomlDocument, TomlResult, read_document_from_reader_with,
};

fn read_document_from_reader_with_example() -> TomlResult<TomlDocument> {
    let bytes = b"k = { a = 1, }\n";
    let mut reader = bytes.as_slice();
    let opts = ParseOptions::v1_1().with_bom_policy(BomPolicy::Skip);
    read_document_from_reader_with(&mut reader, &opts)
}
```

## write_document_to_writer
[仕様を見る](../../docs/System.Text.Toml/TomlFunctions.md#write_document_to_writer)

```rust
use alloc::vec::Vec;
use dotrs::System::Text::Toml::{TomlDocument, TomlResult, write_document_to_writer};

fn write_document_to_writer_example() -> TomlResult<Vec<u8>> {
    let src = "# header\n[app]\nport = 8080 # HTTP\n";
    let mut doc = TomlDocument::parse(src)?;
    doc.set_path("app.port", 9000)?;

    let mut out = Vec::new();
    write_document_to_writer(&mut out, &doc)?;
    Ok(out)
}
```

## read_from_reader
[仕様を見る](../../docs/System.Text.Toml/TomlFunctions.md#read_from_reader)

```rust
use alloc::string::String;
use dotrs::System::Text::Toml::{FromToml, TomlResult, TomlTableDecoder, TomlValue, read_from_reader};

struct User {
    name: String,
    active: bool,
}

impl FromToml for User {
    fn from_toml(value: &TomlValue) -> TomlResult<Self> {
        let mut d = TomlTableDecoder::from_value(value)?;
        let user = Self {
            name: d.require("name")?,
            active: d.optional_or("active", true)?,
        };
        d.finish_strict()?;
        Ok(user)
    }
}

fn read_from_reader_example() -> TomlResult<User> {
    let bytes = b"name = \"alice\"\nactive = false\n";
    let mut reader = bytes.as_slice();
    read_from_reader::<User, _>(&mut reader)
}
```

## read_from_reader_with
[仕様を見る](../../docs/System.Text.Toml/TomlFunctions.md#read_from_reader_with)

```rust
use alloc::string::String;
use dotrs::System::Text::Toml::{
    FromToml, ParseOptions, TomlQuota, TomlResult, TomlTableDecoder, TomlValue,
    read_from_reader_with,
};

struct Banner {
    text: String,
}

impl FromToml for Banner {
    fn from_toml(value: &TomlValue) -> TomlResult<Self> {
        let mut d = TomlTableDecoder::from_value(value)?;
        let text = d.require("text")?;
        d.finish_strict()?;
        Ok(Self { text })
    }
}

fn read_from_reader_with_example() -> TomlResult<Banner> {
    let bytes = b"text = \"ready\"\n";
    let mut reader = bytes.as_slice();
    let opts = ParseOptions::default().with_quota(TomlQuota::new().with_max_bytes(4096));
    read_from_reader_with::<Banner, _>(&mut reader, &opts)
}
```

## write_to_writer
[仕様を見る](../../docs/System.Text.Toml/TomlFunctions.md#write_to_writer)

```rust
use alloc::vec::Vec;
use dotrs::System::Text::Toml::{ToToml, TomlResult, TomlTable, TomlValue, write_to_writer};

struct Metric {
    name: &'static str,
    count: i64,
}

impl ToToml for Metric {
    fn to_toml(&self) -> TomlValue {
        let mut t = TomlTable::new();
        t.insert("name", self.name);
        t.insert("count", self.count);
        TomlValue::Table(t)
    }
}

fn write_to_writer_example() -> TomlResult<Vec<u8>> {
    let metric = Metric {
        name: "requests",
        count: 120,
    };
    let mut out = Vec::new();
    write_to_writer(&mut out, &metric)?;
    Ok(out)
}
```

## read_table_from_file
[仕様を見る](../../docs/System.Text.Toml/TomlFunctions.md#read_table_from_file)

```rust
use dotrs::System::IO::TempDirectory;
use dotrs::System::Text::Toml::{
    TomlResult, TomlTable, read_table_from_file, write_table_to_file,
};

fn read_table_from_file_example() -> TomlResult<TomlTable> {
    let tmp = TempDirectory::create()?;
    let path = tmp.path().join("settings.toml");

    let mut initial = TomlTable::new();
    initial.insert("port", 8080);
    write_table_to_file(&path, &initial)?;

    read_table_from_file(&path)
}
```

## read_table_from_file_with
[仕様を見る](../../docs/System.Text.Toml/TomlFunctions.md#read_table_from_file_with)

```rust
use dotrs::System::IO::TempDirectory;
use dotrs::System::Text::Toml::{
    ParseOptions, TomlQuota, TomlResult, TomlTable, read_table_from_file_with, write_table_to_file,
};

fn read_table_from_file_with_example() -> TomlResult<TomlTable> {
    let tmp = TempDirectory::create()?;
    let path = tmp.path().join("bounded.toml");

    let mut initial = TomlTable::new();
    initial.insert("enabled", true);
    write_table_to_file(&path, &initial)?;

    let opts = ParseOptions::default().with_quota(TomlQuota::new().with_max_bytes(8192));
    read_table_from_file_with(&path, &opts)
}
```

## write_table_to_file
[仕様を見る](../../docs/System.Text.Toml/TomlFunctions.md#write_table_to_file)

```rust
use dotrs::System::IO::TempFile;
use dotrs::System::Text::Toml::{TomlResult, TomlTable, write_table_to_file};

fn write_table_to_file_example() -> TomlResult<()> {
    let tmp_file = TempFile::create()?;
    let mut table = TomlTable::new();
    table.insert("env", "production");
    table.insert("workers", 4);
    write_table_to_file(tmp_file.path(), &table)
}
```

## write_table_to_file_with
[仕様を見る](../../docs/System.Text.Toml/TomlFunctions.md#write_table_to_file_with)

```rust
use dotrs::System::IO::TempFile;
use dotrs::System::Text::Toml::{
    LineEnding, SerializeOptions, TomlResult, TomlTable, write_table_to_file_with,
};

fn write_table_to_file_with_example() -> TomlResult<()> {
    let tmp_file = TempFile::create()?;
    let mut table = TomlTable::new();
    table.insert("name", "service");

    let opts = SerializeOptions::new().with_line_ending(LineEnding::Crlf);
    write_table_to_file_with(tmp_file.path(), &table, &opts)
}
```

## write_table_atomic_to_file
[仕様を見る](../../docs/System.Text.Toml/TomlFunctions.md#write_table_atomic_to_file)

```rust
use dotrs::System::IO::TempDirectory;
use dotrs::System::Text::Toml::{TomlResult, TomlTable, write_table_atomic_to_file};

fn write_table_atomic_to_file_example() -> TomlResult<()> {
    let tmp_dir = TempDirectory::create()?;
    let path = tmp_dir.path().join("config.toml");

    let mut table = TomlTable::new();
    table.insert("host", "0.0.0.0");
    table.insert("port", 8080);
    write_table_atomic_to_file(&path, &table)
}
```

## read_document_from_file
[仕様を見る](../../docs/System.Text.Toml/TomlFunctions.md#read_document_from_file)

```rust
use dotrs::System::IO::TempDirectory;
use dotrs::System::Text::Toml::{
    TomlDocument, TomlResult, read_document_from_file, write_document_to_file,
};

fn read_document_from_file_example() -> TomlResult<TomlDocument> {
    let tmp_dir = TempDirectory::create()?;
    let path = tmp_dir.path().join("config.toml");

    let doc = TomlDocument::parse("# comment\nport = 8080\n")?;
    write_document_to_file(&path, &doc)?;

    read_document_from_file(&path)
}
```

## read_document_from_file_with
[仕様を見る](../../docs/System.Text.Toml/TomlFunctions.md#read_document_from_file_with)

```rust
use dotrs::System::IO::TempDirectory;
use dotrs::System::Text::Toml::{
    BomPolicy, ParseOptions, TomlDocument, TomlResult, read_document_from_file_with,
    write_document_to_file,
};

fn read_document_from_file_with_example() -> TomlResult<TomlDocument> {
    let tmp_dir = TempDirectory::create()?;
    let path = tmp_dir.path().join("doc.toml");

    let doc = TomlDocument::parse("port = 8080\n")?;
    write_document_to_file(&path, &doc)?;

    let opts = ParseOptions::v1_0().with_bom_policy(BomPolicy::Reject);
    read_document_from_file_with(&path, &opts)
}
```

## write_document_to_file
[仕様を見る](../../docs/System.Text.Toml/TomlFunctions.md#write_document_to_file)

```rust
use dotrs::System::IO::TempFile;
use dotrs::System::Text::Toml::{TomlDocument, TomlResult, write_document_to_file};

fn write_document_to_file_example() -> TomlResult<()> {
    let tmp_file = TempFile::create()?;
    let doc = TomlDocument::parse("# keep me\nmode = \"strict\"\n")?;
    write_document_to_file(tmp_file.path(), &doc)
}
```

## write_document_atomic_to_file
[仕様を見る](../../docs/System.Text.Toml/TomlFunctions.md#write_document_atomic_to_file)

```rust
use dotrs::System::IO::TempDirectory;
use dotrs::System::Text::Toml::{
    TomlDocument, TomlResult, read_document_from_file, write_document_atomic_to_file,
};

fn write_document_atomic_to_file_example() -> TomlResult<bool> {
    let tmp_dir = TempDirectory::create()?;
    let path = tmp_dir.path().join("config.toml");

    let src = "# file test\n[server]\nport = 8080\n";
    let doc = TomlDocument::parse(src)?;
    write_document_atomic_to_file(&path, &doc)?;

    let loaded = read_document_from_file(&path)?;
    Ok(loaded.to_toml_string() == src)
}
```

## read_from_file
[仕様を見る](../../docs/System.Text.Toml/TomlFunctions.md#read_from_file)

```rust
use alloc::string::String;
use dotrs::System::IO::TempDirectory;
use dotrs::System::Text::Toml::{
    FromToml, ToToml, TomlResult, TomlTable, TomlTableDecoder, TomlValue, read_from_file,
    write_to_file,
};

struct RuntimeConfig {
    name: String,
    threads: u16,
}

impl ToToml for RuntimeConfig {
    fn to_toml(&self) -> TomlValue {
        let mut t = TomlTable::new();
        t.insert("name", self.name.clone());
        t.insert("threads", self.threads);
        TomlValue::Table(t)
    }
}

impl FromToml for RuntimeConfig {
    fn from_toml(value: &TomlValue) -> TomlResult<Self> {
        let mut d = TomlTableDecoder::from_value(value)?;
        let cfg = Self {
            name: d.require("name")?,
            threads: d.optional_or("threads", 4)?,
        };
        d.finish_strict()?;
        Ok(cfg)
    }
}

fn read_from_file_example() -> TomlResult<RuntimeConfig> {
    let tmp_dir = TempDirectory::create()?;
    let path = tmp_dir.path().join("runtime.toml");

    let orig = RuntimeConfig {
        name: String::from("batch"),
        threads: 2,
    };
    write_to_file(&path, &orig)?;
    read_from_file::<RuntimeConfig>(&path)
}
```

## read_from_file_with
[仕様を見る](../../docs/System.Text.Toml/TomlFunctions.md#read_from_file_with)

```rust
use alloc::string::String;
use dotrs::System::IO::TempDirectory;
use dotrs::System::Text::Toml::{
    FromToml, ParseOptions, ToToml, TomlQuota, TomlResult, TomlTable, TomlTableDecoder, TomlValue,
    read_from_file_with, write_to_file,
};

struct Profile {
    label: String,
}

impl ToToml for Profile {
    fn to_toml(&self) -> TomlValue {
        let mut t = TomlTable::new();
        t.insert("label", self.label.clone());
        TomlValue::Table(t)
    }
}

impl FromToml for Profile {
    fn from_toml(value: &TomlValue) -> TomlResult<Self> {
        let mut d = TomlTableDecoder::from_value(value)?;
        let label = d.require("label")?;
        d.finish_strict()?;
        Ok(Self { label })
    }
}

fn read_from_file_with_example() -> TomlResult<Profile> {
    let tmp_dir = TempDirectory::create()?;
    let path = tmp_dir.path().join("profile.toml");

    let orig = Profile {
        label: String::from("default"),
    };
    write_to_file(&path, &orig)?;

    let opts = ParseOptions::default().with_quota(TomlQuota::new().with_max_bytes(4096));
    read_from_file_with::<Profile>(&path, &opts)
}
```

## write_to_file
[仕様を見る](../../docs/System.Text.Toml/TomlFunctions.md#write_to_file)

```rust
use dotrs::System::IO::TempFile;
use dotrs::System::Text::Toml::{ToToml, TomlResult, TomlTable, TomlValue, write_to_file};

struct BuildInfo {
    target: &'static str,
    opt_level: u8,
}

impl ToToml for BuildInfo {
    fn to_toml(&self) -> TomlValue {
        let mut t = TomlTable::new();
        t.insert("target", self.target);
        t.insert("opt_level", self.opt_level);
        TomlValue::Table(t)
    }
}

fn write_to_file_example() -> TomlResult<()> {
    let tmp_file = TempFile::create()?;
    let info = BuildInfo {
        target: "release",
        opt_level: 3,
    };
    write_to_file(tmp_file.path(), &info)
}
```
