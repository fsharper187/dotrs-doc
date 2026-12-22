[サンプル集トップ](../../index.md) > [System.Text.Toml](../index.md) > ParseOptions ｜ [仕様リファレンスへ戻る](../../../docs/System.Text.Toml/types/ParseOptions.md)

# ParseOptions / TomlVersion / BomPolicy / LeapSecondPolicy コード例

`ParseOptions` および関連列挙型（`TomlVersion`、`BomPolicy`、`LeapSecondPolicy`）の構築と `parse_with` での実践利用例です（要 `feature = "toml"`）。

## parseoptions_new

[仕様を見る](../../../docs/System.Text.Toml/types/ParseOptions.md#parseoptions_new)

```rust
use dotrs::System::Text::Toml::{BomPolicy, LeapSecondPolicy, ParseOptions, TomlVersion, parse_with};

const DEFAULT_OPTS: ParseOptions = ParseOptions::new();

fn demo_new() -> bool {
    let same = DEFAULT_OPTS == ParseOptions::default()
        && DEFAULT_OPTS.version == TomlVersion::V1_0
        && DEFAULT_OPTS.bom_policy == BomPolicy::Skip
        && DEFAULT_OPTS.leap_second_policy == LeapSecondPolicy::Allow;
    same && parse_with("name = \"dotrs\"\n", &DEFAULT_OPTS).is_ok()
}
```

## parseoptions_v1_0

[仕様を見る](../../../docs/System.Text.Toml/types/ParseOptions.md#parseoptions_v1_0)

```rust
use dotrs::System::Text::Toml::{ParseOptions, parse_with};

fn demo_v1_0() -> bool {
    let opts = ParseOptions::v1_0();
    // TOML v1.1.0 のインラインテーブル末尾カンマは v1.0.0 では拒否される
    let v1_1_input = "point = { x = 1, y = 2, }\n";
    let basic_ok = parse_with("point = { x = 1, y = 2 }\n", &opts).is_ok();
    let trailing_comma_err = parse_with(v1_1_input, &opts).is_err();
    basic_ok && trailing_comma_err
}
```

## parseoptions_v1_1

[仕様を見る](../../../docs/System.Text.Toml/types/ParseOptions.md#parseoptions_v1_1)

```rust
use dotrs::System::Text::Toml::{ParseOptions, parse_with};

fn demo_v1_1() -> bool {
    let opts = ParseOptions::v1_1();
    // インラインテーブル改行・末尾カンマ、\e / \xHH、秒省略時刻を許可
    let src = "tbl = {\n  esc = \"\\e\\x41\",\n  time = 12:34,\n}\n";
    parse_with(src, &opts).is_ok()
}
```

## parseoptions_with_version

[仕様を見る](../../../docs/System.Text.Toml/types/ParseOptions.md#parseoptions_with_version)

```rust
use dotrs::System::Text::Toml::{ParseOptions, TomlVersion, parse_with};

fn demo_with_version(allow_v1_1: bool) -> bool {
    let version = if allow_v1_1 {
        TomlVersion::V1_1
    } else {
        TomlVersion::V1_0
    };
    let opts = ParseOptions::new().with_version(version);
    parse_with("t = 08:30\n", &opts).is_ok() == allow_v1_1
}
```

## parseoptions_with_bom_policy

[仕様を見る](../../../docs/System.Text.Toml/types/ParseOptions.md#parseoptions_with_bom_policy)

```rust
use dotrs::System::Text::Toml::{BomPolicy, ParseOptions, TomlErrorKind, parse_with};

fn demo_with_bom_policy() -> bool {
    let with_bom = "\u{FEFF}title = \"hello\"\n";
    let skip_opts = ParseOptions::new().with_bom_policy(BomPolicy::Skip);
    let reject_opts = ParseOptions::new().with_bom_policy(BomPolicy::Reject);

    let skipped = parse_with(with_bom, &skip_opts).is_ok();
    let rejected = match parse_with(with_bom, &reject_opts) {
        Err(err) => {
            err.kind() == TomlErrorKind::UnexpectedBom
                && err.line() == Some(1)
                && err.column() == Some(1)
        }
        Ok(_) => false,
    };
    skipped && rejected
}
```

## parseoptions_with_leap_second_policy

[仕様を見る](../../../docs/System.Text.Toml/types/ParseOptions.md#parseoptions_with_leap_second_policy)

```rust
use dotrs::System::Text::Toml::{
    LeapSecondPolicy, ParseOptions, TomlDateTime, TomlErrorKind, TomlValue, parse_with,
};

fn demo_with_leap_second_policy() -> bool {
    let src = "ts = 2016-12-31T23:59:60Z\n";
    let clamp_opts = ParseOptions::new().with_leap_second_policy(LeapSecondPolicy::ClampTo59);
    let reject_opts = ParseOptions::new().with_leap_second_policy(LeapSecondPolicy::Reject);

    let clamped_ok = match parse_with(src, &clamp_opts) {
        Ok(table) => match table.get("ts").and_then(TomlValue::as_datetime) {
            Some(TomlDateTime::OffsetDateTime { time, .. }) => time.second == 59,
            _ => false,
        },
        Err(_) => false,
    };
    let rejected_ok = match parse_with(src, &reject_opts) {
        Err(err) => err.kind() == TomlErrorKind::InvalidDateTime,
        Ok(_) => false,
    };
    clamped_ok && rejected_ok
}
```

## parseoptions_with_quota

[仕様を見る](../../../docs/System.Text.Toml/types/ParseOptions.md#parseoptions_with_quota)

```rust
use dotrs::System::Text::Toml::{ParseOptions, TomlErrorKind, TomlQuota, parse_with};

const STRICT_OPTS: ParseOptions = ParseOptions::new().with_quota(
    TomlQuota::new()
        .with_max_bytes(4096)
        .with_max_keys(2),
);

fn demo_with_quota() -> bool {
    match parse_with("a = 1\nb = 2\nc = 3\n", &STRICT_OPTS) {
        Err(err) => err.kind() == TomlErrorKind::QuotaExceeded,
        Ok(_) => false,
    }
}
```

## tomlversion_usage

[仕様を見る](../../../docs/System.Text.Toml/types/ParseOptions.md#tomlversion)

```rust
use dotrs::System::Text::Toml::TomlVersion;

fn describe_version(ver: TomlVersion) -> &'static str {
    match ver {
        TomlVersion::V1_0 => "TOML v1.0.0 厳格準拠",
        TomlVersion::V1_1 => "TOML v1.1.0 拡張許可",
    }
}
```

## bompolicy_usage

[仕様を見る](../../../docs/System.Text.Toml/types/ParseOptions.md#bompolicy)

```rust
use dotrs::System::Text::Toml::BomPolicy;

fn rejects_bom(policy: BomPolicy) -> bool {
    match policy {
        BomPolicy::Skip => false,
        BomPolicy::Reject => true,
    }
}
```

## leapsecondpolicy_usage

[仕様を見る](../../../docs/System.Text.Toml/types/ParseOptions.md#leapsecondpolicy)

```rust
use dotrs::System::Text::Toml::LeapSecondPolicy;

fn allows_second_60(policy: LeapSecondPolicy) -> bool {
    match policy {
        LeapSecondPolicy::Allow => true,
        LeapSecondPolicy::ClampTo59 | LeapSecondPolicy::Reject => false,
    }
}
```
