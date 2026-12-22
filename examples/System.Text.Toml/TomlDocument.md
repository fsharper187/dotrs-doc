[サンプル集トップ](../index.md) > [System.Text.Toml](./index.md) > TomlDocument ｜ [仕様リファレンスへ戻る](../../docs/System.Text.Toml/TomlDocument.md)

# TomlDocument コード例

すべてのサンプルは `#![no_std]` + `alloc`（`dotrs` の `features = ["toml"]`）環境を前提とし、パニック誘発や直接添字・範囲スライスを使用しません。

## new

[仕様を見る](../../docs/System.Text.Toml/TomlDocument.md#new)

```rust
use dotrs::System::Text::Toml::{TomlDocument, TomlResult};

fn build_new_document() -> TomlResult<TomlDocument> {
    let mut doc = TomlDocument::new();
    doc.set_path("app.name", "dotrs-service")?;
    doc.set_path("app.port", 8080)?;
    Ok(doc)
}
```

## parse

[仕様を見る](../../docs/System.Text.Toml/TomlDocument.md#parse)

```rust
use dotrs::System::Text::Toml::{TomlDocument, TomlResult};

fn parse_lossless() -> TomlResult<bool> {
    let src = concat!(
        "# 先頭コメント\n",
        "mask = 0xFF_00 # 16進表記を保持\n",
        "raw = 'data\\config'\n",
        "\n",
        "[server]\n",
        "host  =  \"127.0.0.1\"\n",
    );
    let doc = TomlDocument::parse(src)?;
    Ok(doc.to_toml_string() == src)
}
```

## parse_with

[仕様を見る](../../docs/System.Text.Toml/TomlDocument.md#parse_with)

```rust
use dotrs::System::Text::Toml::{
    BomPolicy, ParseOptions, TomlDocument, TomlQuota, TomlResult, TomlVersion,
};

fn parse_v1_1_with_options() -> TomlResult<TomlDocument> {
    let src = "cfg = {\n  host = 'localhost',\n  port = 8080,\n}\n";
    let opts = ParseOptions::v1_1()
        .with_version(TomlVersion::V1_1)
        .with_bom_policy(BomPolicy::Reject)
        .with_quota(TomlQuota::new().with_max_bytes(64 * 1024));
    TomlDocument::parse_with(src, &opts)
}
```

## had_bom

[仕様を見る](../../docs/System.Text.Toml/TomlDocument.md#had_bom)

```rust
use dotrs::prelude::*;
use dotrs::System::Text::Toml::{TomlDocument, TomlResult};

fn restore_with_bom() -> TomlResult<String> {
    let input = "\u{FEFF}title = \"bom-sample\"\n";
    let doc = TomlDocument::parse(input)?;
    let body = doc.to_toml_string();
    if doc.had_bom() {
        Ok(format!("\u{FEFF}{body}"))
    } else {
        Ok(body)
    }
}
```

## to_toml_string

[仕様を見る](../../docs/System.Text.Toml/TomlDocument.md#to_toml_string)

```rust
use dotrs::prelude::*;
use dotrs::System::Text::Toml::{TomlDocument, TomlResult};

fn roundtrip_crlf() -> TomlResult<String> {
    let src = "# CRLF 保持\r\n[app]\r\nname = \"dotrs\"\r\nnum = 0b1010_0101\r\n";
    let doc = TomlDocument::parse(src)?;
    let output = doc.to_toml_string();
    let _displayed = format!("{doc}");
    Ok(output)
}
```

## read_from_reader

[仕様を見る](../../docs/System.Text.Toml/TomlDocument.md#read_from_reader)

```rust
use dotrs::prelude::*;
use dotrs::System::Text::Toml::{TomlDocument, TomlResult};

fn load_from_slice() -> TomlResult<TomlDocument> {
    let raw = "[app]\nname = \"worker\"\n";
    let mut reader = SliceCursor::new(raw.as_bytes());
    TomlDocument::read_from_reader(&mut reader)
}
```

## read_from_reader_with

[仕様を見る](../../docs/System.Text.Toml/TomlDocument.md#read_from_reader_with)

```rust
use dotrs::prelude::*;
use dotrs::System::Text::Toml::{ParseOptions, TomlDocument, TomlQuota, TomlResult};

fn load_bounded() -> TomlResult<TomlDocument> {
    let raw = "limit = 100\n";
    let mut reader = SliceCursor::new(raw.as_bytes());
    let opts = ParseOptions::default().with_quota(TomlQuota::new().with_max_bytes(4096));
    TomlDocument::read_from_reader_with(&mut reader, &opts)
}
```

## write_to_writer

[仕様を見る](../../docs/System.Text.Toml/TomlDocument.md#write_to_writer)

```rust
use dotrs::prelude::*;
use dotrs::System::Text::Toml::{TomlDocument, TomlResult};

fn save_to_memory() -> TomlResult<Vec<u8>> {
    let mut doc = TomlDocument::parse("port = 8080 # HTTP\n")?;
    doc.set_path("port", 9090)?;
    let mut cursor = Cursor::new(Vec::new());
    doc.write_to_writer(&mut cursor)?;
    Ok(cursor.into_inner())
}
```

## read_from_file

[仕様を見る](../../docs/System.Text.Toml/TomlDocument.md#read_from_file)

```rust
use dotrs::System::Text::Toml::{TomlDocument, TomlResult};

fn load_config_file() -> TomlResult<TomlDocument> {
    TomlDocument::read_from_file("config.toml")
}
```

## read_from_file_with

[仕様を見る](../../docs/System.Text.Toml/TomlDocument.md#read_from_file_with)

```rust
use dotrs::System::Text::Toml::{BomPolicy, ParseOptions, TomlDocument, TomlQuota, TomlResult};

fn load_config_strict() -> TomlResult<TomlDocument> {
    let opts = ParseOptions::v1_0()
        .with_bom_policy(BomPolicy::Reject)
        .with_quota(TomlQuota::new().with_max_bytes(256 * 1024));
    TomlDocument::read_from_file_with("config.toml", &opts)
}
```

## write_to_file

[仕様を見る](../../docs/System.Text.Toml/TomlDocument.md#write_to_file)

```rust
use dotrs::System::Text::Toml::{TomlDocument, TomlResult};

fn save_config_file(doc: &TomlDocument) -> TomlResult<()> {
    doc.write_to_file("config.toml")
}
```

## write_atomic_to_file

[仕様を見る](../../docs/System.Text.Toml/TomlDocument.md#write_atomic_to_file)

```rust
use dotrs::System::Text::Toml::{TomlDocument, TomlResult};

fn update_config_safely() -> TomlResult<()> {
    let mut doc = TomlDocument::read_from_file("config.toml")?;
    doc.set_path("server.workers", 4)?;
    doc.write_atomic_to_file("config.toml")
}
```

## get_path

[仕様を見る](../../docs/System.Text.Toml/TomlDocument.md#get_path)

```rust
use dotrs::System::Text::Toml::{TomlDocument, TomlResult};

fn read_port() -> TomlResult<Option<i64>> {
    let doc = TomlDocument::parse("[server]\nport = 8080\n")?;
    let port = doc.get_path("server.port").and_then(|v| v.as_integer());
    Ok(port)
}
```

## try_get_path

[仕様を見る](../../docs/System.Text.Toml/TomlDocument.md#try_get_path)

```rust
use dotrs::System::Text::Toml::{TomlDocument, TomlErrorKind, TomlResult};

fn require_host() -> TomlResult<bool> {
    let doc = TomlDocument::parse("[server]\nhost = \"127.0.0.1\"\n")?;
    let _host = doc.try_get_path("server.host")?;
    let is_not_found = match doc.try_get_path("server.missing") {
        Err(err) => err.kind() == TomlErrorKind::KeyNotFound,
        Ok(_) => false,
    };
    Ok(is_not_found)
}
```

## contains_path

[仕様を見る](../../docs/System.Text.Toml/TomlDocument.md#contains_path)

```rust
use dotrs::System::Text::Toml::{TomlDocument, TomlResult};

fn check_exists() -> TomlResult<(bool, bool)> {
    let doc = TomlDocument::parse("[http.\"api.v1\"]\ntimeout = 30\n")?;
    let has_timeout = doc.contains_path("http.\"api.v1\".timeout");
    let has_proxy = doc.contains_path("http.proxy");
    Ok((has_timeout, has_proxy))
}
```

## set_path

[仕様を見る](../../docs/System.Text.Toml/TomlDocument.md#set_path)

```rust
use dotrs::prelude::*;
use dotrs::System::Text::Toml::{TomlDocument, TomlResult};

fn edit_preserving_comments() -> TomlResult<String> {
    let src = concat!(
        "mask = 0xFF_00\n",
        "\n",
        "# section_a 説明\n",
        "[section_a]\n",
        "port = 8080 # ポート番号\n",
        "\n",
        "# section_b 用コメント\n",
        "[section_b]\n",
        "name = \"worker\"\n",
    );
    let mut doc = TomlDocument::parse(src)?;
    doc.set_path("section_a.port", 9090)?;
    doc.set_path("section_a.timeout", 30)?;
    doc.set_path("new_sec.enabled", true)?;
    Ok(doc.to_toml_string())
}
```

## remove_path

[仕様を見る](../../docs/System.Text.Toml/TomlDocument.md#remove_path)

```rust
use dotrs::prelude::*;
use dotrs::System::Text::Toml::{TomlDocument, TomlResult, TomlValue};

fn remove_inline_and_key() -> TomlResult<(Option<TomlValue>, String)> {
    let src = "server = { host = 'localhost', port = 8080 }\ndebug = true\n";
    let mut doc = TomlDocument::parse(src)?;
    let removed_host = doc.remove_path("server.host")?;
    let _removed_debug = doc.remove_path("debug")?;
    Ok((removed_host, doc.to_toml_string()))
}
```

## add_section

[仕様を見る](../../docs/System.Text.Toml/TomlDocument.md#add_section)

```rust
use dotrs::System::Text::Toml::{TomlDocument, TomlResult};

fn ensure_logging_section() -> TomlResult<(bool, bool)> {
    let mut doc = TomlDocument::parse("[app]\nname = \"dotrs\"\n")?;
    let added = doc.add_section("logging")?;
    let duplicate = doc.add_section("logging")?;
    doc.set_path("logging.level", "info")?;
    Ok((added, duplicate))
}
```

## leading_comment

[仕様を見る](../../docs/System.Text.Toml/TomlDocument.md#leading_comment)

```rust
use dotrs::prelude::*;
use dotrs::System::Text::Toml::{TomlDocument, TomlResult};

fn read_comments() -> TomlResult<(Option<String>, Option<String>)> {
    let src = "# アプリ設定\n[app]\n# 表示名\nname = \"dotrs\"\n";
    let doc = TomlDocument::parse(src)?;
    let sec_comment = doc.leading_comment("app")?;
    let key_comment = doc.leading_comment("app.name")?;
    Ok((sec_comment, key_comment))
}
```

## set_leading_comment

[仕様を見る](../../docs/System.Text.Toml/TomlDocument.md#set_leading_comment)

```rust
use dotrs::prelude::*;
use dotrs::System::Text::Toml::{TomlDocument, TomlResult};

fn update_leading_comments() -> TomlResult<String> {
    let src = "\n# 古い説明\n[app]\n# 古いキー説明\nname = \"dotrs\"\n";
    let mut doc = TomlDocument::parse(src)?;
    doc.set_leading_comment("app", Some("新しいセクション説明"))?;
    doc.set_leading_comment("app.name", None)?;
    Ok(doc.to_toml_string())
}
```

## inline_comment

[仕様を見る](../../docs/System.Text.Toml/TomlDocument.md#inline_comment)

```rust
use dotrs::prelude::*;
use dotrs::System::Text::Toml::{TomlDocument, TomlResult};

fn read_inline_comment() -> TomlResult<Option<String>> {
    let doc = TomlDocument::parse("port = 8080 # リッスンポート\n")?;
    doc.inline_comment("port")
}
```

## set_inline_comment

[仕様を見る](../../docs/System.Text.Toml/TomlDocument.md#set_inline_comment)

```rust
use dotrs::System::Text::Toml::{TomlDocument, TomlErrorKind, TomlResult};

fn update_inline_comment() -> TomlResult<bool> {
    let mut doc = TomlDocument::parse("port = 8080\n")?;
    doc.set_inline_comment("port", Some("更新済み"))?;
    let rejected = match doc.set_inline_comment("port", Some("改行\n禁止")) {
        Err(err) => err.kind() == TomlErrorKind::InvalidControlChar,
        Ok(()) => false,
    };
    Ok(rejected)
}
```

## leading_decor

[仕様を見る](../../docs/System.Text.Toml/TomlDocument.md#leading_decor)

```rust
use dotrs::prelude::*;
use dotrs::System::Text::Toml::{TomlDocument, TomlResult};

fn inspect_raw_decor() -> TomlResult<Option<String>> {
    let src = "\n  # インデント付きコメント\nkey = 1\n";
    let doc = TomlDocument::parse(src)?;
    Ok(doc.leading_decor("key")?.map(String::from))
}
```

## set_leading_decor

[仕様を見る](../../docs/System.Text.Toml/TomlDocument.md#set_leading_decor)

```rust
use dotrs::prelude::*;
use dotrs::System::Text::Toml::{TomlDocument, TomlResult};

fn replace_raw_decor() -> TomlResult<String> {
    let mut doc = TomlDocument::parse("port = 8080\n")?;
    doc.set_leading_decor("port", "\n# 待機ポート\n")?;
    Ok(doc.to_toml_string())
}
```

## trailing_decor

[仕様を見る](../../docs/System.Text.Toml/TomlDocument.md#trailing_decor)

```rust
use dotrs::prelude::*;
use dotrs::System::Text::Toml::{TomlDocument, TomlResult};

fn read_eof_trivia() -> TomlResult<String> {
    let src = "enabled = true\n\n# ファイル末尾コメント\n";
    let doc = TomlDocument::parse(src)?;
    Ok(String::from(doc.trailing_decor()))
}
```

## set_trailing_decor

[仕様を見る](../../docs/System.Text.Toml/TomlDocument.md#set_trailing_decor)

```rust
use dotrs::System::Text::Toml::{TomlDocument, TomlErrorKind, TomlResult};

fn update_eof_trivia() -> TomlResult<bool> {
    let mut doc = TomlDocument::parse("enabled = true\n")?;
    doc.set_trailing_decor("\n# EOF tail\n")?;
    let rejected = match doc.set_trailing_decor("x = 2\n") {
        Err(err) => err.kind() == TomlErrorKind::SyntaxError,
        Ok(()) => false,
    };
    Ok(rejected)
}
```

## to_table

[仕様を見る](../../docs/System.Text.Toml/TomlDocument.md#to_table)

```rust
use dotrs::System::Text::Toml::{TomlDocument, TomlResult, TomlTable};

fn extract_table() -> TomlResult<TomlTable> {
    let doc = TomlDocument::parse("# comment\nname = \"dotrs\"\ncount = 10\n")?;
    Ok(doc.to_table())
}
```

## from_table

[仕様を見る](../../docs/System.Text.Toml/TomlDocument.md#from_table)

```rust
use dotrs::System::Text::Toml::{TomlDocument, TomlResult, TomlTable};

fn build_from_table() -> TomlResult<TomlDocument> {
    let mut table = TomlTable::new();
    table.insert("name", "dotrs");
    table.insert("count", 10);
    TomlDocument::from_table(&table)
}
```

## from_table_with

[仕様を見る](../../docs/System.Text.Toml/TomlDocument.md#from_table_with)

```rust
use dotrs::prelude::*;
use dotrs::System::Text::Toml::{
    LineEnding, SerializeOptions, TomlDocument, TomlResult, TomlTable,
};

fn build_from_table_crlf() -> TomlResult<String> {
    let mut table = TomlTable::new();
    table.insert("name", "dotrs");
    let opts = SerializeOptions::new()
        .with_line_ending(LineEnding::Crlf)
        .with_omit_empty_parent_tables(false);
    let doc = TomlDocument::from_table_with(&table, &opts)?;
    Ok(doc.to_toml_string())
}
```
