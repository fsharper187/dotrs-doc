[サンプル集トップ](../../index.md) > [System.Text.Toml](../index.md) > TomlDateTimeParts ｜ [仕様リファレンスへ戻る](../../../docs/System.Text.Toml/types/TomlDateTimeParts.md)

# TomlDate / TomlTime / TomlOffset コード例

すべてのサンプルは `#![no_std]` + `alloc`（`dotrs` の `features = ["toml"]`）環境を前提とし、パニック誘発や直接添字・範囲スライスを使用しません。

## tomldate_create

[仕様を見る](../../../docs/System.Text.Toml/types/TomlDateTimeParts.md#tomldate_create)

```rust
use dotrs::prelude::*;
use dotrs::System::Text::Toml::{TomlDate, TomlErrorKind, TomlResult};

fn create_and_validate_date() -> TomlResult<(String, bool)> {
    let leap = TomlDate::create(2000, 2, 29)?;
    let _parts = (leap.year, leap.month, leap.day);
    let non_leap_rejected = match TomlDate::create(1900, 2, 29) {
        Err(err) => err.kind() == TomlErrorKind::InvalidDateTime,
        Ok(_) => false,
    };
    Ok((format!("{leap}"), non_leap_rejected)) // ("2000-02-29", true)
}
```

## tomldate_to_date_only

[仕様を見る](../../../docs/System.Text.Toml/types/TomlDateTimeParts.md#tomldate_to_date_only)

```rust
use dotrs::System::DateOnly;
use dotrs::System::Text::Toml::{TomlDate, TomlErrorKind, TomlResult};

fn convert_date_only() -> TomlResult<(DateOnly, bool)> {
    let date = TomlDate::create(2026, 12, 21)?;
    let d = date.to_date_only()?;

    let year_zero = TomlDate::create(0, 1, 1)?;
    let zero_rejected = match year_zero.to_date_only() {
        Err(err) => err.kind() == TomlErrorKind::ValueOutOfRange,
        Ok(_) => false,
    };
    Ok((d, zero_rejected))
}
```

## tomltime_create

[仕様を見る](../../../docs/System.Text.Toml/types/TomlDateTimeParts.md#tomltime_create)

```rust
use dotrs::prelude::*;
use dotrs::System::Text::Toml::{LeapSecondPolicy, TomlErrorKind, TomlResult, TomlTime};

fn create_time_with_leap_policies() -> TomlResult<(String, u8, bool)> {
    let t = TomlTime::create(7, 32, 0, 123_000_000, LeapSecondPolicy::Allow)?;
    let _fields = (t.hour, t.minute, t.second, t.nanosecond);
    let clamped = TomlTime::create(23, 59, 60, 0, LeapSecondPolicy::ClampTo59)?;
    let rejected = match TomlTime::create(23, 59, 60, 0, LeapSecondPolicy::Reject) {
        Err(err) => err.kind() == TomlErrorKind::InvalidDateTime,
        Ok(_) => false,
    };
    Ok((format!("{t}"), clamped.second, rejected)) // ("07:32:00.123", 59, true)
}
```

## tomltime_to_time_only

[仕様を見る](../../../docs/System.Text.Toml/types/TomlDateTimeParts.md#tomltime_to_time_only)

```rust
use dotrs::System::Text::Toml::{LeapSecondPolicy, TomlErrorKind, TomlResult, TomlTime};
use dotrs::System::TimeOnly;

fn strict_time_only() -> TomlResult<(TimeOnly, bool)> {
    let normal = TomlTime::create(14, 15, 16, 250_000_000, LeapSecondPolicy::Allow)?;
    let to = normal.to_time_only()?;

    let leap = TomlTime::create(23, 59, 60, 0, LeapSecondPolicy::Allow)?;
    let leap_err = match leap.to_time_only() {
        Err(err) => err.kind() == TomlErrorKind::ValueOutOfRange,
        Ok(_) => false,
    };
    Ok((to, leap_err))
}
```

## tomltime_to_time_only_clamped_leap

[仕様を見る](../../../docs/System.Text.Toml/types/TomlDateTimeParts.md#tomltime_to_time_only_clamped_leap)

```rust
use dotrs::System::Text::Toml::{LeapSecondPolicy, TomlResult, TomlTime};

fn clamp_time_only() -> TomlResult<u8> {
    let leap = TomlTime::create(23, 59, 60, 500_000_000, LeapSecondPolicy::Allow)?;
    let to = leap.to_time_only_clamped_leap()?;
    Ok(to.second()) // 59
}
```

## tomloffset_total_minutes

[仕様を見る](../../../docs/System.Text.Toml/types/TomlDateTimeParts.md#tomloffset_total_minutes)

```rust
use dotrs::prelude::*;
use dotrs::System::Text::Toml::TomlOffset;

fn inspect_offsets() -> (i16, i16, String, &'static str) {
    let utc = TomlOffset::Z;
    let jst = TomlOffset::Custom { minutes: 540 };
    let label = match utc {
        TomlOffset::Z => "UTC (Z)",
        TomlOffset::Custom { .. } => "固定オフセット",
    };
    (utc.total_minutes(), jst.total_minutes(), format!("{jst}"), label) // (0, 540, "+09:00", "UTC (Z)")
}
```

## tomloffset_create

[仕様を見る](../../../docs/System.Text.Toml/types/TomlDateTimeParts.md#tomloffset_create)

```rust
use dotrs::prelude::*;
use dotrs::System::Text::Toml::{TomlErrorKind, TomlOffset, TomlResult};

fn create_offsets() -> TomlResult<(String, bool, bool)> {
    let pdt = TomlOffset::create(true, 7, 0)?;
    let zero_custom = TomlOffset::create(false, 0, 0)?;
    let distinct_from_z = zero_custom != TomlOffset::Z && zero_custom.total_minutes() == 0;
    let out_of_range = match TomlOffset::create(false, 24, 0) {
        Err(err) => err.kind() == TomlErrorKind::InvalidDateTime,
        Ok(_) => false,
    };
    Ok((format!("{pdt}"), distinct_from_z, out_of_range)) // ("-07:00", true, true)
}
```
