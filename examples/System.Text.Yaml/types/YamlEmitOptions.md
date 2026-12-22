[サンプル集トップ](../../index.md) > [System.Text.Yaml](../index.md) > YamlEmitOptions ｜ [仕様リファレンスへ戻る](../../../docs/System.Text.Yaml/types/YamlEmitOptions.md)

# YamlEmitOptions コード例

`YamlEmitOptions`、`QuotePolicy`、`LineEnding` の構築およびシリアライズ制御例です（要 `feature = "yaml"`）。

## yamlemitoptions_new

[仕様を見る](../../../docs/System.Text.Yaml/types/YamlEmitOptions.md#yamlemitoptions_new)

```rust
use dotrs::System::Text::Yaml::{LineEnding, QuotePolicy, YamlEmitOptions, YamlQuota};

const DEFAULT_EMIT: YamlEmitOptions = YamlEmitOptions::new();

fn demo_new() -> bool {
    DEFAULT_EMIT == YamlEmitOptions::default()
        && DEFAULT_EMIT.quote_policy == QuotePolicy::Yaml11CompatSafe
        && DEFAULT_EMIT.indent == 2
        && DEFAULT_EMIT.line_ending == LineEnding::Lf
        && !DEFAULT_EMIT.literal_block_strings
        && !DEFAULT_EMIT.flow_style
        && !DEFAULT_EMIT.explicit_start
        && DEFAULT_EMIT.max_depth == YamlQuota::DEFAULT_MAX_DEPTH
}
```

## yamlemitoptions_with_quote_policy

[仕様を見る](../../../docs/System.Text.Yaml/types/YamlEmitOptions.md#yamlemitoptions_with_quote_policy)

```rust
use dotrs::System::Text::Yaml::{QuotePolicy, YamlEmitOptions, YamlMapping, to_string_with_options};

fn demo_with_quote_policy() -> bool {
    let mut map = YamlMapping::new();
    let _ = map.insert("country", "NO");
    let val = map.into();

    let safe_opts = YamlEmitOptions::new().with_quote_policy(QuotePolicy::Yaml11CompatSafe);
    let min_opts = YamlEmitOptions::new().with_quote_policy(QuotePolicy::MinimalYaml12);
    let always_opts = YamlEmitOptions::new().with_quote_policy(QuotePolicy::AlwaysDouble);

    let safe_ok = match to_string_with_options(&val, &safe_opts) {
        Ok(text) => text == "country: \"NO\"\n",
        Err(_) => false,
    };
    let min_ok = match to_string_with_options(&val, &min_opts) {
        Ok(text) => text == "country: NO\n",
        Err(_) => false,
    };
    let always_ok = match to_string_with_options(&val, &always_opts) {
        Ok(text) => text == "\"country\": \"NO\"\n",
        Err(_) => false,
    };

    safe_ok && min_ok && always_ok
}
```

## yamlemitoptions_with_indent

[仕様を見る](../../../docs/System.Text.Yaml/types/YamlEmitOptions.md#yamlemitoptions_with_indent)

```rust
use dotrs::System::Text::Yaml::{YamlEmitOptions, YamlMapping, to_string_with_options};

fn demo_with_indent() -> bool {
    let mut child = YamlMapping::new();
    let _ = child.insert("host", "localhost");
    let mut root = YamlMapping::new();
    let _ = root.insert("server", child);

    let opts = YamlEmitOptions::new().with_indent(4);
    match to_string_with_options(&root.into(), &opts) {
        Ok(text) => text == "server:\n    host: localhost\n",
        Err(_) => false,
    }
}
```

## yamlemitoptions_with_line_ending

[仕様を見る](../../../docs/System.Text.Yaml/types/YamlEmitOptions.md#yamlemitoptions_with_line_ending)

```rust
use dotrs::System::Text::Yaml::{LineEnding, YamlEmitOptions, YamlMapping, to_string_with_options};

fn demo_with_line_ending() -> bool {
    let mut map = YamlMapping::new();
    let _ = map.insert("a", 1i64);
    let _ = map.insert("b", 2i64);

    let opts = YamlEmitOptions::new().with_line_ending(LineEnding::Crlf);
    match to_string_with_options(&map.into(), &opts) {
        Ok(text) => text == "a: 1\r\nb: 2\r\n",
        Err(_) => false,
    }
}
```

## yamlemitoptions_with_literal_block_strings

[仕様を見る](../../../docs/System.Text.Yaml/types/YamlEmitOptions.md#yamlemitoptions_with_literal_block_strings)

```rust
use dotrs::System::Text::Yaml::{YamlEmitOptions, YamlMapping, to_string_with_options};

fn demo_with_literal_block_strings() -> bool {
    let mut map = YamlMapping::new();
    let _ = map.insert("note", "line1\nline2\n");

    let opts = YamlEmitOptions::new().with_literal_block_strings(true);
    match to_string_with_options(&map.into(), &opts) {
        Ok(text) => text == "note: |\n  line1\n  line2\n",
        Err(_) => false,
    }
}
```

## yamlemitoptions_with_flow_style

[仕様を見る](../../../docs/System.Text.Yaml/types/YamlEmitOptions.md#yamlemitoptions_with_flow_style)

```rust
use dotrs::System::Text::Yaml::{YamlEmitOptions, YamlMapping, to_string_with_options};

fn demo_with_flow_style() -> bool {
    let mut map = YamlMapping::new();
    let _ = map.insert("a", 1i64);
    let _ = map.insert("b", true);

    let opts = YamlEmitOptions::new().with_flow_style(true);
    match to_string_with_options(&map.into(), &opts) {
        Ok(text) => text == "{a: 1, b: true}\n",
        Err(_) => false,
    }
}
```

## yamlemitoptions_with_explicit_start

[仕様を見る](../../../docs/System.Text.Yaml/types/YamlEmitOptions.md#yamlemitoptions_with_explicit_start)

```rust
use dotrs::System::Text::Yaml::{YamlEmitOptions, YamlMapping, to_string_with_options};

fn demo_with_explicit_start() -> bool {
    let mut map = YamlMapping::new();
    let _ = map.insert("ok", true);

    let opts = YamlEmitOptions::new().with_explicit_start(true);
    match to_string_with_options(&map.into(), &opts) {
        Ok(text) => text == "---\nok: true\n",
        Err(_) => false,
    }
}
```

## yamlemitoptions_with_max_depth

[仕様を見る](../../../docs/System.Text.Yaml/types/YamlEmitOptions.md#yamlemitoptions_with_max_depth)

```rust
use alloc::vec;
use dotrs::System::Text::Yaml::{
    YamlEmitOptions, YamlErrorKind, YamlValue, to_string_with_options,
};

fn demo_with_max_depth() -> bool {
    let nested = YamlValue::Sequence(vec![YamlValue::Sequence(vec![YamlValue::Sequence(vec![
        YamlValue::Integer(1),
    ])])]);
    let opts = YamlEmitOptions::new().with_max_depth(2);
    match to_string_with_options(&nested, &opts) {
        Err(err) => err.kind() == YamlErrorKind::QuotaExceeded,
        Ok(_) => false,
    }
}
```

## quotepolicy_usage

[仕様を見る](../../../docs/System.Text.Yaml/types/YamlEmitOptions.md#quotepolicy)

```rust
use dotrs::System::Text::Yaml::QuotePolicy;

fn describe_quote_policy(policy: QuotePolicy) -> &'static str {
    match policy {
        QuotePolicy::Yaml11CompatSafe => "YAML 1.1 誤変換防止付き安全クォート",
        QuotePolicy::MinimalYaml12 => "YAML 1.2.2 最小クォート",
        QuotePolicy::AlwaysDouble => "常時二重引用符",
    }
}

fn demo_quotepolicy() -> bool {
    QuotePolicy::default() == QuotePolicy::Yaml11CompatSafe
        && describe_quote_policy(QuotePolicy::AlwaysDouble) == "常時二重引用符"
}
```

## lineending_as_str

[仕様を見る](../../../docs/System.Text.Yaml/types/YamlEmitOptions.md#lineending_as_str)

```rust
use dotrs::System::Text::Yaml::LineEnding;

const LF: &str = LineEnding::Lf.as_str();
const CRLF: &str = LineEnding::Crlf.as_str();

fn demo_lineending_as_str() -> bool {
    LineEnding::default() == LineEnding::Lf && LF == "\n" && CRLF == "\r\n"
}
```
