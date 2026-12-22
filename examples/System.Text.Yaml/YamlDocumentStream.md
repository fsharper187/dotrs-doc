[サンプル集トップ](../index.md) > [System.Text.Yaml](./index.md) > YamlDocumentStream ｜ [仕様リファレンスへ戻る](../../docs/System.Text.Yaml/YamlDocumentStream.md)

# YamlDocumentStream コード例

すべてのサンプルは `#![no_std]` + `alloc`（`dotrs` の `features = ["yaml"]`）環境を前提とし、パニック誘発や直接添字・範囲スライスを使用しません。`YamlDocumentStream` は `dotrs::prelude` には含まれないため、`dotrs::System::Text::Yaml` から明示的にインポートします。

## new

[仕様を見る](../../docs/System.Text.Yaml/YamlDocumentStream.md#new)

```rust
use dotrs::System::Text::Yaml::YamlDocumentStream;

fn create_empty_stream() -> (usize, bool, bool) {
    let stream = YamlDocumentStream::new();
    (
        stream.len(),
        stream.is_empty(),
        stream.to_yaml_string().is_empty(),
    ) // (0, true, true)
}
```

## had_bom

[仕様を見る](../../docs/System.Text.Yaml/YamlDocumentStream.md#had_bom)

```rust
use dotrs::prelude::*;
use dotrs::System::Text::Yaml::{YamlDocumentStream, YamlResult};

fn check_stream_bom() -> YamlResult<(bool, String)> {
    let stream = YamlDocumentStream::parse("\u{FEFF}---\na: 1\n---\nb: 2\n")?;
    Ok((stream.had_bom(), stream.to_yaml_string())) // (true, "---\na: 1\n---\nb: 2\n")
}
```

## len

[仕様を見る](../../docs/System.Text.Yaml/YamlDocumentStream.md#len)

```rust
use dotrs::System::Text::Yaml::{YamlDocumentStream, YamlResult};

fn count_documents() -> YamlResult<usize> {
    let src = "---\nkind: ConfigMap\n---\nkind: Service\n---\nkind: Deployment\n";
    let stream = YamlDocumentStream::parse(src)?;
    Ok(stream.len()) // 3
}
```

## is_empty

[仕様を見る](../../docs/System.Text.Yaml/YamlDocumentStream.md#is_empty)

```rust
use dotrs::prelude::*;
use dotrs::System::Text::Yaml::{YamlDocumentStream, YamlResult};

fn comment_only_stream_is_empty() -> YamlResult<(bool, String)> {
    let raw = "# コメントのみ\n";
    let stream = YamlDocumentStream::parse(raw)?;
    Ok((stream.is_empty(), stream.to_yaml_string())) // (true, "# コメントのみ\n")
}
```

## documents

[仕様を見る](../../docs/System.Text.Yaml/YamlDocumentStream.md#documents)

```rust
use dotrs::prelude::*;
use dotrs::System::Text::Yaml::{YamlDocumentStream, YamlResult};

fn inspect_each_document() -> YamlResult<Vec<Option<i64>>> {
    let src = "---\nid: 1\n---\nid: 2\n";
    let stream = YamlDocumentStream::parse(src)?;
    let ids = stream
        .documents()
        .iter()
        .map(|doc| doc.get_path("id").and_then(|v| v.as_i64()))
        .collect();
    Ok(ids) // [Some(1), Some(2)]
}
```

## documents_mut

[仕様を見る](../../docs/System.Text.Yaml/YamlDocumentStream.md#documents_mut)

```rust
use dotrs::prelude::*;
use dotrs::System::Text::Yaml::{YamlDocumentStream, YamlResult};

fn edit_second_document_only() -> YamlResult<String> {
    let src = "%YAML 1.2\n---\n# doc 1\na: 1 # one\n...\n---\n# doc 2\nb: 2\n";
    let mut stream = YamlDocumentStream::parse(src)?;
    if let Some(second) = stream.documents_mut().get_mut(1) {
        second.set_path("b", 20)?;
    }
    Ok(stream.to_yaml_string())
}
```

## parse

[仕様を見る](../../docs/System.Text.Yaml/YamlDocumentStream.md#parse)

```rust
use dotrs::System::Text::Yaml::{YamlDocumentStream, YamlResult};

fn parse_multi_document_stream() -> YamlResult<(usize, bool)> {
    let src = "%YAML 1.2\n---\n# doc 1\na: 1 # one\n...\n---\n# doc 2\nitems:\n  - x\n  - y\n";
    let stream = YamlDocumentStream::parse(src)?;
    Ok((stream.len(), stream.to_yaml_string() == src)) // (2, true)
}
```

## parse_with_options

[仕様を見る](../../docs/System.Text.Yaml/YamlDocumentStream.md#parse_with_options)

```rust
use dotrs::System::Text::Yaml::{
    YamlDocumentStream, YamlErrorKind, YamlParseOptions, YamlQuota,
};

fn limit_document_count() -> bool {
    let opts = YamlParseOptions::new().with_quota(YamlQuota::new().with_max_documents(1));
    match YamlDocumentStream::parse_with_options("---\na: 1\n---\nb: 2\n", &opts) {
        Err(err) => err.kind() == YamlErrorKind::QuotaExceeded,
        Ok(_) => false,
    }
}
```

## to_yaml_string

[仕様を見る](../../docs/System.Text.Yaml/YamlDocumentStream.md#to_yaml_string)

```rust
use dotrs::prelude::*;
use dotrs::System::Text::Yaml::{YamlDocumentStream, YamlResult};

fn roundtrip_crlf_stream() -> YamlResult<bool> {
    let lf = "%YAML 1.2\n---\na: 1\n...\n---\nb: 2\n# 末尾\n";
    let crlf = lf.replace('\n', "\r\n");
    let stream = YamlDocumentStream::parse(&crlf)?;
    Ok(stream.to_yaml_string() == crlf) // true
}
```

## to_values

[仕様を見る](../../docs/System.Text.Yaml/YamlDocumentStream.md#to_values)

```rust
use dotrs::prelude::*;
use dotrs::System::Text::Yaml::{YamlDocumentStream, YamlResult};

fn resolve_all_documents() -> YamlResult<Vec<Option<i64>>> {
    let src = "---\nn: 10\n---\nbase: &b\n  n: 20\nref: *b\n";
    let stream = YamlDocumentStream::parse(src)?;
    let vals = stream.to_values()?;
    let first_n = vals.first().and_then(|v| v.get_path_i64("n"));
    let second_n = vals.get(1).and_then(|v| v.get_path_i64("ref.n"));
    Ok(vec![first_n, second_n]) // [Some(10), Some(20)]
}
```

## to_values_with_options

[仕様を見る](../../docs/System.Text.Yaml/YamlDocumentStream.md#to_values_with_options)

```rust
use dotrs::System::Text::Yaml::{YamlDocumentStream, YamlParseOptions, YamlResult, YamlSchema};

fn resolve_with_failsafe_schema() -> YamlResult<Option<bool>> {
    let stream = YamlDocumentStream::parse("---\nflag: true\n")?;
    let opts = YamlParseOptions::new().with_schema(YamlSchema::Failsafe);
    let values = stream.to_values_with_options(&opts)?;
    Ok(values.first().map(|v| v.get_path_str("flag") == Some("true"))) // Some(true)
}
```

## read_from

[仕様を見る](../../docs/System.Text.Yaml/YamlDocumentStream.md#read_from)

```rust
use dotrs::prelude::*;
use dotrs::System::IO::Cursor;
use dotrs::System::Text::Yaml::{YamlDocumentStream, YamlResult};

fn read_stream_from_cursor() -> YamlResult<usize> {
    let bytes = Vec::from("---\na: 1\n---\nb: 2\n".as_bytes());
    let mut reader = Cursor::new(bytes);
    let stream = YamlDocumentStream::read_from(&mut reader)?;
    Ok(stream.len()) // 2
}
```

## read_from_with_options

[仕様を見る](../../docs/System.Text.Yaml/YamlDocumentStream.md#read_from_with_options)

```rust
use dotrs::prelude::*;
use dotrs::System::IO::Cursor;
use dotrs::System::Text::Yaml::{
    YamlDocumentStream, YamlErrorKind, YamlParseOptions, YamlQuota,
};

fn read_stream_with_quota() -> bool {
    let opts = YamlParseOptions::new().with_quota(YamlQuota::new().with_max_input_bytes(10));
    let mut reader = Cursor::new(Vec::from("---\na: 1\n---\nb: 2\n".as_bytes()));
    match YamlDocumentStream::read_from_with_options(&mut reader, &opts) {
        Err(err) => err.kind() == YamlErrorKind::QuotaExceeded,
        Ok(_) => false,
    }
}
```

## write_to

[仕様を見る](../../docs/System.Text.Yaml/YamlDocumentStream.md#write_to)

```rust
use dotrs::prelude::*;
use dotrs::System::IO::Cursor;
use dotrs::System::Text::Yaml::{YamlDocumentStream, YamlResult};

fn write_stream_to_cursor() -> YamlResult<Vec<u8>> {
    let stream = YamlDocumentStream::parse("---\na: 1\n...\n---\nb: 2\n")?;
    let mut writer = Cursor::new(Vec::<u8>::new());
    stream.write_to(&mut writer)?;
    Ok(writer.into_inner())
}
```

## load_file

[仕様を見る](../../docs/System.Text.Yaml/YamlDocumentStream.md#load_file)

```rust
use dotrs::System::IO::TempDirectory;
use dotrs::System::Text::Yaml::{YamlDocumentStream, YamlError, YamlResult};

fn load_stream_file() -> YamlResult<bool> {
    let tmp = TempDirectory::create().map_err(YamlError::from)?;
    let path = tmp.path().join("multi.yaml");
    let raw = "---\na: 1\n...\n---\nb: 2\n";
    let stream = YamlDocumentStream::parse(raw)?;
    stream.save_file(&path)?;

    let loaded = YamlDocumentStream::load_file(&path)?;
    Ok(loaded.len() == 2 && loaded.to_yaml_string() == raw)
}
```

## load_file_with_options

[仕様を見る](../../docs/System.Text.Yaml/YamlDocumentStream.md#load_file_with_options)

```rust
use dotrs::System::IO::TempDirectory;
use dotrs::System::Text::Yaml::{
    BomPolicy, YamlDocumentStream, YamlError, YamlParseOptions, YamlResult,
};

fn load_stream_file_strict() -> YamlResult<usize> {
    let tmp = TempDirectory::create().map_err(YamlError::from)?;
    let path = tmp.path().join("multi.yaml");
    let stream = YamlDocumentStream::parse("---\na: 1\n")?;
    stream.save_file(&path)?;

    let opts = YamlParseOptions::new().with_bom_policy(BomPolicy::Reject);
    let loaded = YamlDocumentStream::load_file_with_options(&path, &opts)?;
    Ok(loaded.len())
}
```

## save_file

[仕様を見る](../../docs/System.Text.Yaml/YamlDocumentStream.md#save_file)

```rust
use dotrs::System::IO::TempDirectory;
use dotrs::System::Text::Yaml::{YamlDocumentStream, YamlError, YamlResult};

fn save_stream_file() -> YamlResult<()> {
    let tmp = TempDirectory::create().map_err(YamlError::from)?;
    let path = tmp.path().join("manifests.yaml");
    let stream = YamlDocumentStream::parse("---\nkind: ConfigMap\n---\nkind: Secret\n")?;
    stream.save_file(&path)
}
```

## save_atomic_file

[仕様を見る](../../docs/System.Text.Yaml/YamlDocumentStream.md#save_atomic_file)

```rust
use dotrs::System::IO::TempDirectory;
use dotrs::System::Text::Yaml::{YamlDocumentStream, YamlError, YamlResult};

fn save_stream_atomically() -> YamlResult<bool> {
    let tmp = TempDirectory::create().map_err(YamlError::from)?;
    let path = tmp.path().join("manifests.yaml");
    let raw = "---\n# 文書 1\na: 1\n...\n---\n# 文書 2\nb: 2\n";
    let stream = YamlDocumentStream::parse(raw)?;
    stream.save_atomic_file(&path)?;

    let reloaded = YamlDocumentStream::load_file(&path)?;
    Ok(reloaded.to_yaml_string() == raw)
}
```
