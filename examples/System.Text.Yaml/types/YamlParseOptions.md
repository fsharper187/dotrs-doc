[サンプル集トップ](../../index.md) > [System.Text.Yaml](../index.md) > YamlParseOptions ｜ [仕様リファレンスへ戻る](../../../docs/System.Text.Yaml/types/YamlParseOptions.md)

# YamlParseOptions コード例

`YamlParseOptions` および関連する 5 列挙型（`YamlSchema` / `BomPolicy` / `DuplicateKeyPolicy` / `MergeKeyPolicy` / `UnknownTagPolicy`）の構築・切り替え例です（要 `feature = "yaml"`）。

## yamlparseoptions_new

[仕様を見る](../../../docs/System.Text.Yaml/types/YamlParseOptions.md#yamlparseoptions_new)

```rust
use dotrs::System::Text::Yaml::{
    BomPolicy, DuplicateKeyPolicy, MergeKeyPolicy, UnknownTagPolicy, YamlParseOptions, YamlQuota,
    YamlSchema,
};

const DEFAULT_OPTS: YamlParseOptions = YamlParseOptions::new();

fn demo_new() -> bool {
    DEFAULT_OPTS == YamlParseOptions::default()
        && DEFAULT_OPTS.schema == YamlSchema::Core
        && DEFAULT_OPTS.bom_policy == BomPolicy::Skip
        && DEFAULT_OPTS.duplicate_key_policy == DuplicateKeyPolicy::Reject
        && DEFAULT_OPTS.merge_key_policy == MergeKeyPolicy::Enabled
        && DEFAULT_OPTS.unknown_tag_policy == UnknownTagPolicy::Preserve
        && DEFAULT_OPTS.quota == YamlQuota::new()
}
```

## yamlparseoptions_with_schema

[仕様を見る](../../../docs/System.Text.Yaml/types/YamlParseOptions.md#yamlparseoptions_with_schema)

```rust
use dotrs::System::Text::Yaml::{YamlErrorKind, YamlParseOptions, YamlSchema, parse_with_options};

fn demo_with_schema() -> bool {
    let json_opts = YamlParseOptions::new().with_schema(YamlSchema::Json);
    let json_ok = parse_with_options("{\"a\": 1, \"b\": true, \"c\": null}", &json_opts).is_ok();
    let plain_rejected = match parse_with_options("a: hello\n", &json_opts) {
        Err(err) => err.kind() == YamlErrorKind::SyntaxError,
        Ok(_) => false,
    };

    let fs_opts = YamlParseOptions::new().with_schema(YamlSchema::Failsafe);
    let failsafe_ok = match parse_with_options("n: 42\nb: true\nz: null\n", &fs_opts) {
        Ok(val) => {
            val.get_path_str("n") == Some("42")
                && val.get_path_str("b") == Some("true")
                && val.get_path_str("z") == Some("null")
        }
        Err(_) => false,
    };

    json_ok && plain_rejected && failsafe_ok
}
```

## yamlparseoptions_with_bom_policy

[仕様を見る](../../../docs/System.Text.Yaml/types/YamlParseOptions.md#yamlparseoptions_with_bom_policy)

```rust
use dotrs::System::Text::Yaml::{BomPolicy, YamlErrorKind, YamlParseOptions, parse_with_options};

fn demo_with_bom_policy() -> bool {
    let skip_opts = YamlParseOptions::new().with_bom_policy(BomPolicy::Skip);
    let skip_ok = match parse_with_options("\u{FEFF}a: 1\n", &skip_opts) {
        Ok(val) => val.get_path_i64("a") == Some(1),
        Err(_) => false,
    };

    let reject_opts = YamlParseOptions::new().with_bom_policy(BomPolicy::Reject);
    let reject_ok = match parse_with_options("\u{FEFF}a: 1\n", &reject_opts) {
        Err(err) => err.kind() == YamlErrorKind::UnexpectedBom,
        Ok(_) => false,
    };

    skip_ok && reject_ok
}
```

## yamlparseoptions_with_duplicate_key_policy

[仕様を見る](../../../docs/System.Text.Yaml/types/YamlParseOptions.md#yamlparseoptions_with_duplicate_key_policy)

```rust
use dotrs::System::Text::Yaml::{
    DuplicateKeyPolicy, YamlErrorKind, YamlParseOptions, parse_with_options,
};

fn demo_with_duplicate_key_policy() -> bool {
    let input = "k: 1\nk: 2\n";

    let rej_opts = YamlParseOptions::new().with_duplicate_key_policy(DuplicateKeyPolicy::Reject);
    let rej_ok = match parse_with_options(input, &rej_opts) {
        Err(err) => err.kind() == YamlErrorKind::DuplicateKey,
        Ok(_) => false,
    };

    let over_opts =
        YamlParseOptions::new().with_duplicate_key_policy(DuplicateKeyPolicy::Overwrite);
    let over_ok = match parse_with_options(input, &over_opts) {
        Ok(val) => val.get_path_i64("k") == Some(2),
        Err(_) => false,
    };

    let first_opts =
        YamlParseOptions::new().with_duplicate_key_policy(DuplicateKeyPolicy::KeepFirst);
    let first_ok = match parse_with_options(input, &first_opts) {
        Ok(val) => val.get_path_i64("k") == Some(1),
        Err(_) => false,
    };

    rej_ok && over_ok && first_ok
}
```

## yamlparseoptions_with_merge_key_policy

[仕様を見る](../../../docs/System.Text.Yaml/types/YamlParseOptions.md#yamlparseoptions_with_merge_key_policy)

```rust
use dotrs::System::Text::Yaml::{MergeKeyPolicy, YamlParseOptions, parse_with_options};

fn demo_with_merge_key_policy() -> bool {
    let input = "base: &base\n  timeout: 30\napp:\n  <<: *base\n  port: 8080\n";

    let enabled_opts = YamlParseOptions::new().with_merge_key_policy(MergeKeyPolicy::Enabled);
    let merged_ok = match parse_with_options(input, &enabled_opts) {
        Ok(val) => {
            val.get_path_i64("app.timeout") == Some(30) && val.get_path_i64("app.port") == Some(8080)
        }
        Err(_) => false,
    };

    let disabled_opts = YamlParseOptions::new().with_merge_key_policy(MergeKeyPolicy::Disabled);
    let raw_ok = match parse_with_options(input, &disabled_opts) {
        Ok(val) => {
            val.get_path_i64("app.timeout").is_none()
                && val.get_path_i64("app.<<.timeout") == Some(30)
        }
        Err(_) => false,
    };

    merged_ok && raw_ok
}
```

## yamlparseoptions_with_unknown_tag_policy

[仕様を見る](../../../docs/System.Text.Yaml/types/YamlParseOptions.md#yamlparseoptions_with_unknown_tag_policy)

```rust
use dotrs::System::Text::Yaml::{
    UnknownTagPolicy, YamlErrorKind, YamlParseOptions, YamlValue, parse_with_options,
};

fn demo_with_unknown_tag_policy() -> bool {
    let input = "ref: !Ref MyResource\n";

    let preserve_opts =
        YamlParseOptions::new().with_unknown_tag_policy(UnknownTagPolicy::Preserve);
    let preserved_ok = match parse_with_options(input, &preserve_opts) {
        Ok(val) => match val.get("ref").and_then(YamlValue::as_tagged) {
            Some(tagged) => {
                tagged.tag == "!Ref" && tagged.value.as_str() == Some("MyResource")
            }
            None => false,
        },
        Err(_) => false,
    };

    let reject_opts = YamlParseOptions::new().with_unknown_tag_policy(UnknownTagPolicy::Reject);
    let rejected_ok = match parse_with_options(input, &reject_opts) {
        Err(err) => err.kind() == YamlErrorKind::UnknownTag,
        Ok(_) => false,
    };

    preserved_ok && rejected_ok
}
```

## yamlparseoptions_with_quota

[仕様を見る](../../../docs/System.Text.Yaml/types/YamlParseOptions.md#yamlparseoptions_with_quota)

```rust
use dotrs::System::Text::Yaml::{YamlErrorKind, YamlParseOptions, YamlQuota, parse_with_options};

fn demo_with_quota() -> bool {
    let tight = YamlQuota::new()
        .with_max_depth(8)
        .with_max_alias_expansions(100);
    let opts = YamlParseOptions::new().with_quota(tight);

    let laughs = "a: &a [x, x, x, x]\nb: &b [*a, *a, *a, *a]\nc: &c [*b, *b, *b, *b]\n";
    match parse_with_options(laughs, &opts) {
        Err(err) => err.kind() == YamlErrorKind::QuotaExceeded,
        Ok(_) => false,
    }
}
```

## yamlschema_usage

[仕様を見る](../../../docs/System.Text.Yaml/types/YamlParseOptions.md#yamlschema)

```rust
use dotrs::System::Text::Yaml::YamlSchema;

fn describe_schema(schema: YamlSchema) -> &'static str {
    match schema {
        YamlSchema::Core => "YAML 1.2.2 Core Schema",
        YamlSchema::CoreWithTimestamp => "Core Schema + Timestamp 自動解決",
        YamlSchema::Json => "YAML 1.2.2 JSON Schema",
        YamlSchema::Failsafe => "YAML 1.2.2 Failsafe Schema",
    }
}

fn demo_yamlschema() -> bool {
    YamlSchema::default() == YamlSchema::Core
        && describe_schema(YamlSchema::CoreWithTimestamp) == "Core Schema + Timestamp 自動解決"
}
```

## bompolicy_usage

[仕様を見る](../../../docs/System.Text.Yaml/types/YamlParseOptions.md#bompolicy)

```rust
use alloc::vec;
use dotrs::System::IO::Cursor;
use dotrs::System::Text::Yaml::{BomPolicy, YamlErrorKind, read_from};

fn demo_bompolicy() -> bool {
    let default_is_skip = BomPolicy::default() == BomPolicy::Skip;
    let mut utf16_le = Cursor::new(vec![0xFFu8, 0xFE, b'a', 0]);
    let utf16_rejected = match read_from(&mut utf16_le) {
        Err(err) => err.kind() == YamlErrorKind::UnexpectedBom,
        Ok(_) => false,
    };
    default_is_skip && utf16_rejected
}
```

## duplicatekeypolicy_usage

[仕様を見る](../../../docs/System.Text.Yaml/types/YamlParseOptions.md#duplicatekeypolicy)

```rust
use dotrs::System::Text::Yaml::DuplicateKeyPolicy;

fn allows_duplicate(policy: DuplicateKeyPolicy) -> bool {
    match policy {
        DuplicateKeyPolicy::Reject => false,
        DuplicateKeyPolicy::Overwrite | DuplicateKeyPolicy::KeepFirst => true,
    }
}

fn demo_duplicatekeypolicy() -> bool {
    !allows_duplicate(DuplicateKeyPolicy::default())
        && allows_duplicate(DuplicateKeyPolicy::Overwrite)
        && allows_duplicate(DuplicateKeyPolicy::KeepFirst)
}
```

## mergekeypolicy_usage

[仕様を見る](../../../docs/System.Text.Yaml/types/YamlParseOptions.md#mergekeypolicy)

```rust
use dotrs::System::Text::Yaml::MergeKeyPolicy;

fn is_merge_enabled(policy: MergeKeyPolicy) -> bool {
    match policy {
        MergeKeyPolicy::Enabled => true,
        MergeKeyPolicy::Disabled => false,
    }
}

fn demo_mergekeypolicy() -> bool {
    is_merge_enabled(MergeKeyPolicy::default()) && !is_merge_enabled(MergeKeyPolicy::Disabled)
}
```

## unknowntagpolicy_usage

[仕様を見る](../../../docs/System.Text.Yaml/types/YamlParseOptions.md#unknowntagpolicy)

```rust
use dotrs::System::Text::Yaml::UnknownTagPolicy;

fn preserves_custom_tag(policy: UnknownTagPolicy) -> bool {
    match policy {
        UnknownTagPolicy::Preserve => true,
        UnknownTagPolicy::Reject => false,
    }
}

fn demo_unknowntagpolicy() -> bool {
    preserves_custom_tag(UnknownTagPolicy::default())
        && !preserves_custom_tag(UnknownTagPolicy::Reject)
}
```
