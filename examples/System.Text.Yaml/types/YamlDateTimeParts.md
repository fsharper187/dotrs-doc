[サンプル集トップ](../../index.md) > [System.Text.Yaml](../index.md) > YamlDateTimeParts ｜ [仕様リファレンスへ戻る](../../../docs/System.Text.Yaml/types/YamlDateTimeParts.md)

# YamlDate / YamlTime / YamlOffset コード例

すべてのサンプルは `#![no_std]` + `alloc`（`dotrs` の `features = ["yaml"]`）環境を前提とし、パニック誘発や直接添字・範囲スライスを使用しません。`YamlDate`・`YamlTime`・`YamlOffset` は `dotrs::prelude` には含まれないため、`dotrs::System::Text::Yaml` から明示的にインポートします。

## yamldate_create

[仕様を見る](../../../docs/System.Text.Yaml/types/YamlDateTimeParts.md#yamldate_create)

```rust
use dotrs::prelude::*;
use dotrs::System::Text::Yaml::{YamlDate, YamlErrorKind, YamlResult};

fn create_and_validate_date() -> YamlResult<(String, bool)> {
    let leap = YamlDate::create(2000, 2, 29)?;
    let _parts = (leap.year, leap.month, leap.day);
    let non_leap_rejected = match YamlDate::create(1900, 2, 29) {
        Err(err) => err.kind() == YamlErrorKind::InvalidDateTime,
        Ok(_) => false,
    };
    Ok((format!("{leap}"), non_leap_rejected)) // ("2000-02-29", true)
}
```

## yamldate_to_date_only

[仕様を見る](../../../docs/System.Text.Yaml/types/YamlDateTimeParts.md#yamldate_to_date_only)

```rust
use dotrs::System::DateOnly;
use dotrs::System::Text::Yaml::{YamlDate, YamlErrorKind, YamlResult};

fn convert_date_only() -> YamlResult<(DateOnly, bool)> {
    let date = YamlDate::create(2026, 12, 21)?;
    let d = date.to_date_only()?;

    let year_zero = YamlDate::create(0, 1, 1)?;
    let zero_rejected = match year_zero.to_date_only() {
        Err(err) => err.kind() == YamlErrorKind::ValueOutOfRange,
        Ok(_) => false,
    };
    Ok((d, zero_rejected))
}
```

## yamltime_create

[仕様を見る](../../../docs/System.Text.Yaml/types/YamlDateTimeParts.md#yamltime_create)

```rust
use dotrs::prelude::*;
use dotrs::System::Text::Yaml::{YamlErrorKind, YamlResult, YamlTime};

fn create_and_validate_time() -> YamlResult<(String, bool)> {
    let t = YamlTime::create(5, 50, 10, 123_000_000)?;
    let _fields = (t.hour, t.minute, t.second, t.nanosecond);
    let leap_rejected = match YamlTime::create(23, 59, 60, 0) {
        Err(err) => err.kind() == YamlErrorKind::InvalidDateTime,
        Ok(_) => false,
    };
    Ok((format!("{t}"), leap_rejected)) // ("05:50:10.123", true)
}
```

## yamltime_to_time_only

[仕様を見る](../../../docs/System.Text.Yaml/types/YamlDateTimeParts.md#yamltime_to_time_only)

```rust
use dotrs::System::Text::Yaml::{YamlResult, YamlTime};
use dotrs::System::TimeOnly;

fn convert_time_only() -> YamlResult<TimeOnly> {
    let time = YamlTime::create(14, 15, 16, 250_000_000)?;
    time.to_time_only()
}
```

## yamloffset_total_minutes

[仕様を見る](../../../docs/System.Text.Yaml/types/YamlDateTimeParts.md#yamloffset_total_minutes)

```rust
use dotrs::prelude::*;
use dotrs::System::Text::Yaml::YamlOffset;

fn inspect_offsets() -> (i16, i16, String, &'static str) {
    let utc = YamlOffset::Z;
    let jst = YamlOffset::Custom { minutes: 540 };
    let label = match utc {
        YamlOffset::Z => "UTC (Z)",
        YamlOffset::Custom { .. } => "固定オフセット",
    };
    (utc.total_minutes(), jst.total_minutes(), format!("{jst}"), label) // (0, 540, "+09:00", "UTC (Z)")
}
```

## yamloffset_create

[仕様を見る](../../../docs/System.Text.Yaml/types/YamlDateTimeParts.md#yamloffset_create)

```rust
use dotrs::prelude::*;
use dotrs::System::Text::Yaml::{YamlErrorKind, YamlOffset, YamlResult};

fn create_offsets() -> YamlResult<(String, bool, bool)> {
    let pdt = YamlOffset::create(true, 7, 0)?;
    let zero_custom = YamlOffset::create(false, 0, 0)?;
    let distinct_from_z = zero_custom != YamlOffset::Z && zero_custom.total_minutes() == 0;
    let out_of_range = match YamlOffset::create(false, 24, 0) {
        Err(err) => err.kind() == YamlErrorKind::InvalidDateTime,
        Ok(_) => false,
    };
    Ok((format!("{pdt}"), distinct_from_z, out_of_range)) // ("-07:00", true, true)
}
```
