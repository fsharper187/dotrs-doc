[サンプル集トップ](../index.md) > [System.Text.Yaml](./index.md) > YamlDocument ｜ [仕様リファレンスへ戻る](../../docs/System.Text.Yaml/YamlDocument.md)

# YamlDocument コード例

すべてのサンプルは `#![no_std]` + `alloc`（`dotrs` の `features = ["yaml"]`）環境を前提とし、パニック誘発や直接添字・範囲スライスを使用しません。`YamlDocument` は `dotrs::prelude` には含まれないため、`dotrs::System::Text::Yaml` から明示的にインポートします。

## new

[仕様を見る](../../docs/System.Text.Yaml/YamlDocument.md#new)

```rust
use dotrs::prelude::*;
use dotrs::System::Text::Yaml::{LineEnding, YamlDocument, YamlResult};

fn build_from_empty() -> YamlResult<(String, bool, bool)> {
    let mut doc = YamlDocument::new();
    let initial_empty = doc.to_yaml_string().is_empty();
    let is_lf = doc.default_line_ending() == LineEnding::Lf;
    doc.set_path("app.name", "demo")?;
    doc.set_path("app.port", 8080)?;
    Ok((doc.to_yaml_string(), initial_empty, is_lf))
}
```

## had_bom

[仕様を見る](../../docs/System.Text.Yaml/YamlDocument.md#had_bom)

```rust
use dotrs::prelude::*;
use dotrs::System::Text::Yaml::{YamlDocument, YamlResult};

fn preserve_bom_if_present(input: &str) -> YamlResult<(bool, String)> {
    let doc = YamlDocument::parse(input)?;
    let body = doc.to_yaml_string();
    if doc.had_bom() {
        let mut restored = String::from("\u{FEFF}");
        restored.push_str(&body);
        Ok((true, restored))
    } else {
        Ok((false, body))
    }
}
```

## default_line_ending

[仕様を見る](../../docs/System.Text.Yaml/YamlDocument.md#default_line_ending)

```rust
use dotrs::prelude::*;
use dotrs::System::Text::Yaml::{LineEnding, YamlDocument, YamlResult};

fn detect_and_keep_crlf() -> YamlResult<(bool, String)> {
    let crlf_input = "server:\r\n  port: 8080\r\n";
    let mut doc = YamlDocument::parse(crlf_input)?;
    let is_crlf = doc.default_line_ending() == LineEnding::Crlf;
    doc.set_path("server.workers", 4)?;
    Ok((is_crlf, doc.to_yaml_string()))
}
```

## parse

[仕様を見る](../../docs/System.Text.Yaml/YamlDocument.md#parse)

```rust
use dotrs::System::Text::Yaml::{YamlDocument, YamlErrorKind};

fn parse_single_document() -> (bool, bool) {
    let src = "%YAML 1.2\n# 設定\n---\nhost: 127.0.0.1 # ローカル\nport: 8080\n...\n";
    let single_ok = YamlDocument::parse(src).is_ok_and(|doc| doc.to_yaml_string() == src);

    let multi_src = "---\na: 1\n---\nb: 2\n";
    let multi_rejected = match YamlDocument::parse(multi_src) {
        Err(err) => err.kind() == YamlErrorKind::MultipleDocuments,
        Ok(_) => false,
    };
    (single_ok, multi_rejected)
}
```

## parse_with_options

[仕様を見る](../../docs/System.Text.Yaml/YamlDocument.md#parse_with_options)

```rust
use dotrs::System::Text::Yaml::{BomPolicy, YamlDocument, YamlErrorKind, YamlParseOptions};

fn reject_bom_with_options() -> bool {
    let opts = YamlParseOptions::new().with_bom_policy(BomPolicy::Reject);
    match YamlDocument::parse_with_options("\u{FEFF}a: 1\n", &opts) {
        Err(err) => err.kind() == YamlErrorKind::UnexpectedBom,
        Ok(_) => false,
    }
}
```

## to_yaml_string

[仕様を見る](../../docs/System.Text.Yaml/YamlDocument.md#to_yaml_string)

```rust
use dotrs::System::Text::Yaml::{YamlDocument, YamlResult};

fn exact_roundtrip() -> YamlResult<bool> {
    let raw = "\
defaults: &def
  timeout: 30 # 秒単位
server:
  <<: *def
  script: |
    echo start
    echo ready
# 末尾コメント
";
    let doc = YamlDocument::parse(raw)?;
    Ok(doc.to_yaml_string() == raw)
}
```

## read_from

[仕様を見る](../../docs/System.Text.Yaml/YamlDocument.md#read_from)

```rust
use dotrs::prelude::*;
use dotrs::System::IO::Cursor;
use dotrs::System::Text::Yaml::{YamlDocument, YamlResult};

fn read_document_from_cursor() -> YamlResult<String> {
    let bytes = Vec::from("# ヘッダ\nname: dotrs\n".as_bytes());
    let mut reader = Cursor::new(bytes);
    let doc = YamlDocument::read_from(&mut reader)?;
    Ok(doc.to_yaml_string())
}
```

## read_from_with_options

[仕様を見る](../../docs/System.Text.Yaml/YamlDocument.md#read_from_with_options)

```rust
use dotrs::prelude::*;
use dotrs::System::IO::Cursor;
use dotrs::System::Text::Yaml::{YamlDocument, YamlErrorKind, YamlParseOptions, YamlQuota};

fn read_with_size_quota() -> bool {
    let opts = YamlParseOptions::new().with_quota(YamlQuota::new().with_max_input_bytes(8));
    let mut reader = Cursor::new(Vec::from("key: value_exceeding_limit\n".as_bytes()));
    match YamlDocument::read_from_with_options(&mut reader, &opts) {
        Err(err) => err.kind() == YamlErrorKind::QuotaExceeded,
        Ok(_) => false,
    }
}
```

## write_to

[仕様を見る](../../docs/System.Text.Yaml/YamlDocument.md#write_to)

```rust
use dotrs::prelude::*;
use dotrs::System::IO::Cursor;
use dotrs::System::Text::Yaml::{YamlDocument, YamlResult};

fn write_document_to_cursor() -> YamlResult<Vec<u8>> {
    let mut doc = YamlDocument::parse("# 設定\nport: 8080 # HTTP\n")?;
    doc.set_path("port", 9090)?;
    let mut writer = Cursor::new(Vec::<u8>::new());
    doc.write_to(&mut writer)?;
    Ok(writer.into_inner())
}
```

## load_file

[仕様を見る](../../docs/System.Text.Yaml/YamlDocument.md#load_file)

```rust
use dotrs::System::IO::TempDirectory;
use dotrs::System::Text::Yaml::{YamlDocument, YamlError, YamlResult};

fn load_saved_document() -> YamlResult<bool> {
    let tmp = TempDirectory::create().map_err(YamlError::from)?;
    let path = tmp.path().join("app.yaml");
    let raw = "# ヘッダ\napp: demo # コメント\n";
    let doc = YamlDocument::parse(raw)?;
    doc.save_file(&path)?;

    let loaded = YamlDocument::load_file(&path)?;
    Ok(loaded.to_yaml_string() == raw)
}
```

## load_file_with_options

[仕様を見る](../../docs/System.Text.Yaml/YamlDocument.md#load_file_with_options)

```rust
use dotrs::prelude::*;
use dotrs::System::IO::TempDirectory;
use dotrs::System::Text::Yaml::{
    BomPolicy, YamlDocument, YamlError, YamlParseOptions, YamlResult,
};

fn load_strict_file() -> YamlResult<String> {
    let tmp = TempDirectory::create().map_err(YamlError::from)?;
    let path = tmp.path().join("strict.yaml");
    let doc = YamlDocument::parse("mode: prod\n")?;
    doc.save_file(&path)?;

    let opts = YamlParseOptions::new().with_bom_policy(BomPolicy::Reject);
    let loaded = YamlDocument::load_file_with_options(&path, &opts)?;
    Ok(loaded.to_yaml_string())
}
```

## save_file

[仕様を見る](../../docs/System.Text.Yaml/YamlDocument.md#save_file)

```rust
use dotrs::System::IO::TempDirectory;
use dotrs::System::Text::Yaml::{YamlDocument, YamlError, YamlResult};

fn save_document_file() -> YamlResult<()> {
    let tmp = TempDirectory::create().map_err(YamlError::from)?;
    let path = tmp.path().join("config.yaml");
    let mut doc = YamlDocument::parse("host: localhost\nport: 8080\n")?;
    doc.set_path("port", 8443)?;
    doc.save_file(&path)
}
```

## save_atomic_file

[仕様を見る](../../docs/System.Text.Yaml/YamlDocument.md#save_atomic_file)

```rust
use dotrs::System::IO::TempDirectory;
use dotrs::System::Text::Yaml::{YamlDocument, YamlError, YamlResult};

fn save_atomic_document() -> YamlResult<bool> {
    let tmp = TempDirectory::create().map_err(YamlError::from)?;
    let path = tmp.path().join("doc.yaml");
    let raw = "# 運用設定\napp: demo # コメント\n";
    let doc = YamlDocument::parse(raw)?;
    doc.save_atomic_file(&path)?;
    let reloaded = YamlDocument::load_file(&path)?;
    Ok(reloaded.to_yaml_string() == raw)
}
```

## to_value

[仕様を見る](../../docs/System.Text.Yaml/YamlDocument.md#to_value)

```rust
use dotrs::prelude::*;
use dotrs::System::Text::Yaml::{YamlDocument, YamlResult};

fn resolve_after_anchor_edit() -> YamlResult<(Option<i64>, String)> {
    let mut doc = YamlDocument::parse("base: &b\n  k: 1\nref: *b\n")?;
    doc.set_path("base.k", 99)?;
    let resolved = doc.to_value()?;
    Ok((resolved.get_path_i64("ref.k"), doc.to_yaml_string())) // (Some(99), "base: &b\n  k: 99\nref: *b\n")
}
```

## to_value_with_options

[仕様を見る](../../docs/System.Text.Yaml/YamlDocument.md#to_value_with_options)

```rust
use dotrs::System::Text::Yaml::{YamlDocument, YamlParseOptions, YamlResult, YamlSchema};

fn resolve_with_timestamp_schema() -> YamlResult<bool> {
    let doc = YamlDocument::parse("release_date: 2026-12-21\n")?;
    let opts = YamlParseOptions::new().with_schema(YamlSchema::CoreWithTimestamp);
    let val = doc.to_value_with_options(&opts)?;
    Ok(val.get("release_date").is_some_and(|v| v.is_datetime()))
}
```

## get_path

[仕様を見る](../../docs/System.Text.Yaml/YamlDocument.md#get_path)

```rust
use dotrs::System::Text::Yaml::{YamlDocument, YamlResult};

fn read_by_path() -> YamlResult<Option<i64>> {
    let doc = YamlDocument::parse("defaults: &d\n  timeout: 30\nserver:\n  <<: *d\n")?;
    Ok(doc.get_path("server.timeout").and_then(|v| v.as_i64())) // Some(30)
}
```

## contains_path

[仕様を見る](../../docs/System.Text.Yaml/YamlDocument.md#contains_path)

```rust
use dotrs::System::Text::Yaml::{YamlDocument, YamlResult};

fn check_path_existence() -> YamlResult<(bool, bool)> {
    let doc = YamlDocument::parse("server:\n  host: 127.0.0.1\n")?;
    Ok((
        doc.contains_path("server.host"),
        doc.contains_path("server.port"),
    )) // (true, false)
}
```

## set_path

[仕様を見る](../../docs/System.Text.Yaml/YamlDocument.md#set_path)

```rust
use dotrs::prelude::*;
use dotrs::System::Text::Yaml::{YamlDocument, YamlResult};

fn edit_block_and_flow_losslessly() -> YamlResult<String> {
    let src = "\
# 全体設定
server:
  host: 127.0.0.1 # バインド先
  port: 8080
cfg: {a: 1, b: 2}
list: [x, y]
";
    let mut doc = YamlDocument::parse(src)?;
    doc.set_path("server.port", 9090)?;
    doc.set_path("server.workers", 4)?;
    doc.set_path("cfg.b", "NO")?;
    doc.set_path("list.1", 42)?;
    Ok(doc.to_yaml_string())
}
```

## remove_path

[仕様を見る](../../docs/System.Text.Yaml/YamlDocument.md#remove_path)

```rust
use dotrs::prelude::*;
use dotrs::System::Text::Yaml::{YamlDocument, YamlResult};

fn remove_existing_and_missing() -> YamlResult<(bool, bool, String)> {
    let mut doc = YamlDocument::parse("server:\n  port: 8080\n  debug: false\n")?;
    let removed_debug = doc.remove_path("server.debug")?;
    let removed_missing = doc.remove_path("server.none")?;
    Ok((removed_debug, removed_missing, doc.to_yaml_string())) // (true, false, "server:\n  port: 8080\n")
}
```

## leading_comment

[仕様を見る](../../docs/System.Text.Yaml/YamlDocument.md#leading_comment)

```rust
use dotrs::prelude::*;
use dotrs::System::Text::Yaml::{YamlDocument, YamlResult};

fn read_leading_comment() -> YamlResult<Option<String>> {
    let doc = YamlDocument::parse("# サーバーポート\nport: 8080\n")?;
    doc.leading_comment("port") // Ok(Some("サーバーポート"))
}
```

## set_leading_comment

[仕様を見る](../../docs/System.Text.Yaml/YamlDocument.md#set_leading_comment)

```rust
use dotrs::prelude::*;
use dotrs::System::Text::Yaml::{YamlDocument, YamlResult};

fn update_and_clear_leading_comment() -> YamlResult<(String, String)> {
    let mut doc = YamlDocument::parse("\n# 旧ヘッダ\nport: 8080\n")?;
    doc.set_leading_comment("port", Some("新ヘッダ\n2 行目"))?;
    let updated = doc.to_yaml_string();
    doc.set_leading_comment("port", None)?;
    let cleared = doc.to_yaml_string();
    Ok((updated, cleared))
}
```

## inline_comment

[仕様を見る](../../docs/System.Text.Yaml/YamlDocument.md#inline_comment)

```rust
use dotrs::prelude::*;
use dotrs::System::Text::Yaml::{YamlDocument, YamlResult};

fn read_inline_comment() -> YamlResult<Option<String>> {
    let doc = YamlDocument::parse("port: 8080 # 待ち受けポート\n")?;
    doc.inline_comment("port") // Ok(Some("待ち受けポート"))
}
```

## set_inline_comment

[仕様を見る](../../docs/System.Text.Yaml/YamlDocument.md#set_inline_comment)

```rust
use dotrs::prelude::*;
use dotrs::System::Text::Yaml::{YamlDocument, YamlErrorKind, YamlResult};

fn update_inline_comment() -> YamlResult<(String, String, bool)> {
    let mut doc = YamlDocument::parse("port: 8080 # 旧ポート\n")?;
    doc.set_inline_comment("port", Some("新ポート"))?;
    let updated = doc.to_yaml_string();

    let newline_rejected = match doc.set_inline_comment("port", Some("line1\nline2")) {
        Err(err) => err.kind() == YamlErrorKind::InvalidControlChar,
        Ok(_) => false,
    };

    doc.set_inline_comment("port", None)?;
    let cleared = doc.to_yaml_string();
    Ok((updated, cleared, newline_rejected))
}
```
