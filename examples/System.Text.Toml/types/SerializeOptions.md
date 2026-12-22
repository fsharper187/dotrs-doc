[サンプル集トップ](../../index.md) > [System.Text.Toml](../index.md) > SerializeOptions ｜ [仕様リファレンスへ戻る](../../../docs/System.Text.Toml/types/SerializeOptions.md)

# SerializeOptions / LineEnding コード例

`SerializeOptions` および `LineEnding` の構築・正規シリアライズ適用例です（要 `feature = "toml"`）。

## serializeoptions_new

[仕様を見る](../../../docs/System.Text.Toml/types/SerializeOptions.md#serializeoptions_new)

```rust
use dotrs::System::Text::Toml::{LineEnding, SerializeOptions, TomlQuota, TomlTable, to_string_with};

const DEFAULT_SER: SerializeOptions = SerializeOptions::new();

fn demo_new() -> bool {
    let fields_ok = DEFAULT_SER == SerializeOptions::default()
        && DEFAULT_SER.omit_empty_parent_tables
        && DEFAULT_SER.line_ending == LineEnding::Lf
        && DEFAULT_SER.max_depth == TomlQuota::DEFAULT_MAX_DEPTH;

    let mut table = TomlTable::new();
    table.insert("name", "dotrs");
    match to_string_with(&table, &DEFAULT_SER) {
        Ok(out) => fields_ok && out == "name = \"dotrs\"\n",
        Err(_) => false,
    }
}
```

## serializeoptions_with_omit_empty_parent_tables

[仕様を見る](../../../docs/System.Text.Toml/types/SerializeOptions.md#serializeoptions_with_omit_empty_parent_tables)

```rust
use dotrs::System::Text::Toml::{SerializeOptions, TomlTable, to_string_with};

fn demo_omit_empty_parent_tables() -> bool {
    let mut child = TomlTable::new();
    child.insert("port", 8080);

    let mut parent = TomlTable::new();
    parent.insert("http", child);

    let mut root = TomlTable::new();
    root.insert("server", parent);

    let omit_opts = SerializeOptions::new().with_omit_empty_parent_tables(true);
    let keep_opts = SerializeOptions::new().with_omit_empty_parent_tables(false);

    let omitted_ok = match to_string_with(&root, &omit_opts) {
        Ok(s) => !s.contains("[server]\n") && s.contains("[server.http]"),
        Err(_) => false,
    };
    let kept_ok = match to_string_with(&root, &keep_opts) {
        Ok(s) => s.contains("[server]\n") && s.contains("[server.http]"),
        Err(_) => false,
    };
    omitted_ok && kept_ok
}
```

## serializeoptions_with_line_ending

[仕様を見る](../../../docs/System.Text.Toml/types/SerializeOptions.md#serializeoptions_with_line_ending)

```rust
use dotrs::System::Text::Toml::{LineEnding, SerializeOptions, TomlTable, to_string_with};

fn demo_with_line_ending() -> bool {
    let mut table = TomlTable::new();
    table.insert("host", "localhost");
    table.insert("port", 8080);

    let opts = SerializeOptions::new().with_line_ending(LineEnding::Crlf);
    match to_string_with(&table, &opts) {
        Ok(out) => out == "host = \"localhost\"\r\nport = 8080\r\n",
        Err(_) => false,
    }
}
```

## serializeoptions_with_max_depth

[仕様を見る](../../../docs/System.Text.Toml/types/SerializeOptions.md#serializeoptions_with_max_depth)

```rust
use dotrs::System::Text::Toml::{SerializeOptions, TomlErrorKind, TomlTable, to_string_with};

fn demo_with_max_depth() -> bool {
    let mut leaf = TomlTable::new();
    leaf.insert("v", 1);

    let mut mid = TomlTable::new();
    mid.insert("leaf", leaf);

    let mut root = TomlTable::new();
    root.insert("mid", mid);

    let opts = SerializeOptions::new().with_max_depth(1);
    match to_string_with(&root, &opts) {
        Err(err) => err.kind() == TomlErrorKind::QuotaExceeded,
        Ok(_) => false,
    }
}
```

## lineending_as_str

[仕様を見る](../../../docs/System.Text.Toml/types/SerializeOptions.md#lineending_as_str)

```rust
use dotrs::System::Text::Toml::LineEnding;

const LF_STR: &str = LineEnding::Lf.as_str();
const CRLF_STR: &str = LineEnding::Crlf.as_str();

fn demo_line_ending_as_str() -> bool {
    LF_STR == "\n" && CRLF_STR == "\r\n"
}
```
