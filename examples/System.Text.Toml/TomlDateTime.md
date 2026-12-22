[サンプル集トップ](../index.md) > [System.Text.Toml](./index.md) > TomlDateTime ｜ [仕様リファレンスへ戻る](../../docs/System.Text.Toml/TomlDateTime.md)

# TomlDateTime コード例

すべてのサンプルは `#![no_std]` + `alloc`（`dotrs` の `features = ["toml"]`）環境を前提とし、パニック誘発や直接添字・範囲スライスを使用しません。

## parse_with

[仕様を見る](../../docs/System.Text.Toml/TomlDateTime.md#parse_with)

```rust
use dotrs::System::Text::Toml::{LeapSecondPolicy, TomlDateTime, TomlResult, TomlVersion};

fn parse_variants() -> TomlResult<(TomlDateTime, TomlDateTime, TomlDateTime, TomlDateTime)> {
    let odt = TomlDateTime::parse_with(
        "1979-05-27 07:32:00+09:00",
        TomlVersion::V1_0,
        LeapSecondPolicy::Allow,
    )?;
    let ldt = TomlDateTime::parse_with(
        "1979-05-27T07:32",
        TomlVersion::V1_1,
        LeapSecondPolicy::Allow,
    )?;
    let ld = TomlDateTime::parse_with(
        "2000-02-29",
        TomlVersion::V1_0,
        LeapSecondPolicy::Reject,
    )?;
    let lt = TomlDateTime::parse_with(
        "12:34:56.123456789987",
        TomlVersion::V1_0,
        LeapSecondPolicy::Allow,
    )?;
    Ok((odt, ldt, ld, lt))
}
```

## to_offset_date_time

[仕様を見る](../../docs/System.Text.Toml/TomlDateTime.md#to_offset_date_time)

```rust
use dotrs::System::OffsetDateTime;
use dotrs::System::Text::Toml::{LeapSecondPolicy, TomlDateTime, TomlResult, TomlVersion};

fn roundtrip_offset() -> Option<TomlResult<bool>> {
    let odt = OffsetDateTime::from_ymd_hms_nano_offset(2026, 12, 21, 9, 15, 30, 123_456_789, 540)?;
    let toml_dt = TomlDateTime::from(odt);
    let back_by_try_from = OffsetDateTime::try_from(toml_dt);
    let parsed = TomlDateTime::parse_with(
        "2026-12-21T09:15:30.123456789+09:00",
        TomlVersion::V1_0,
        LeapSecondPolicy::Allow,
    );
    Some(match (back_by_try_from, parsed) {
        (Ok(a), Ok(p)) => p.to_offset_date_time().map(|b| a.exact_eq(&b)),
        (Err(e), _) | (_, Err(e)) => Err(e),
    })
}
```

## to_offset_date_time_clamped_leap

[仕様を見る](../../docs/System.Text.Toml/TomlDateTime.md#to_offset_date_time_clamped_leap)

```rust
use dotrs::System::Text::Toml::{
    LeapSecondPolicy, TomlDateTime, TomlErrorKind, TomlResult, TomlVersion,
};

fn clamp_leap_offset() -> TomlResult<(bool, u8)> {
    let dt = TomlDateTime::parse_with(
        "2016-12-31T23:59:60Z",
        TomlVersion::V1_0,
        LeapSecondPolicy::Allow,
    )?;
    let strict_out_of_range = match dt.to_offset_date_time() {
        Err(err) => err.kind() == TomlErrorKind::ValueOutOfRange,
        Ok(_) => false,
    };
    let clamped = dt.to_offset_date_time_clamped_leap()?;
    Ok((strict_out_of_range, clamped.second())) // (true, 59)
}
```

## to_utc_date_time

[仕様を見る](../../docs/System.Text.Toml/TomlDateTime.md#to_utc_date_time)

```rust
use dotrs::System::Text::Toml::{TomlDateTime, TomlResult};
use dotrs::System::UtcDateTime;

fn roundtrip_utc() -> Option<TomlResult<bool>> {
    let utc = UtcDateTime::from_ymd_hms_nano(2026, 12, 21, 0, 15, 30, 123_456_789)?;
    let toml_dt = TomlDateTime::from(utc);
    let direct = toml_dt.to_utc_date_time();
    let via_ref = UtcDateTime::try_from(&toml_dt);
    Some(match (direct, via_ref) {
        (Ok(a), Ok(b)) => Ok(a == utc && b == utc),
        (Err(e), _) | (_, Err(e)) => Err(e),
    })
}
```

## to_utc_date_time_clamped_leap

[仕様を見る](../../docs/System.Text.Toml/TomlDateTime.md#to_utc_date_time_clamped_leap)

```rust
use dotrs::System::Text::Toml::{LeapSecondPolicy, TomlDateTime, TomlResult, TomlVersion};

fn clamp_leap_utc() -> TomlResult<u8> {
    let dt = TomlDateTime::parse_with(
        "2016-12-31T23:59:60Z",
        TomlVersion::V1_0,
        LeapSecondPolicy::Allow,
    )?;
    let utc = dt.to_utc_date_time_clamped_leap()?;
    Ok(utc.second()) // 59
}
```

## to_jst_date_time

[仕様を見る](../../docs/System.Text.Toml/TomlDateTime.md#to_jst_date_time)

```rust
use dotrs::System::JstDateTime;
use dotrs::System::Text::Toml::{TomlDateTime, TomlResult};

fn roundtrip_jst() -> Option<TomlResult<bool>> {
    let jst = JstDateTime::from_ymd_hms_nano(2026, 12, 21, 9, 15, 30, 987_654_321)?;
    let toml_dt = TomlDateTime::from(jst);
    let direct = toml_dt.to_jst_date_time();
    let via_try_from = JstDateTime::try_from(toml_dt);
    Some(match (direct, via_try_from) {
        (Ok(a), Ok(b)) => Ok(a == jst && b == jst),
        (Err(e), _) | (_, Err(e)) => Err(e),
    })
}
```

## to_jst_date_time_clamped_leap

[仕様を見る](../../docs/System.Text.Toml/TomlDateTime.md#to_jst_date_time_clamped_leap)

```rust
use dotrs::System::Text::Toml::{LeapSecondPolicy, TomlDateTime, TomlResult, TomlVersion};

fn clamp_leap_jst() -> TomlResult<(u8, u8)> {
    let dt = TomlDateTime::parse_with(
        "2016-12-31T23:59:60Z",
        TomlVersion::V1_0,
        LeapSecondPolicy::Allow,
    )?;
    let jst = dt.to_jst_date_time_clamped_leap()?;
    Ok((jst.hour(), jst.second())) // (8, 59)
}
```

## to_date_only

[仕様を見る](../../docs/System.Text.Toml/TomlDateTime.md#to_date_only)

```rust
use dotrs::System::DateOnly;
use dotrs::System::Text::Toml::{TomlDateTime, TomlResult};

fn roundtrip_date() -> Option<TomlResult<bool>> {
    let date = DateOnly::from_ymd(2026, 12, 21)?;
    let toml_dt = TomlDateTime::from(date);
    let direct = toml_dt.to_date_only();
    let via_try_from = DateOnly::try_from(&toml_dt);
    Some(match (direct, via_try_from) {
        (Ok(a), Ok(b)) => Ok(a == date && b == date),
        (Err(e), _) | (_, Err(e)) => Err(e),
    })
}
```

## to_time_only

[仕様を見る](../../docs/System.Text.Toml/TomlDateTime.md#to_time_only)

```rust
use dotrs::System::Text::Toml::{TomlDateTime, TomlResult};
use dotrs::System::TimeOnly;

fn roundtrip_time() -> Option<TomlResult<bool>> {
    let time = TimeOnly::from_hms_nano(14, 15, 16, 250_000_000)?;
    let toml_dt = TomlDateTime::from(time);
    let direct = toml_dt.to_time_only();
    let via_try_from = TimeOnly::try_from(toml_dt);
    Some(match (direct, via_try_from) {
        (Ok(a), Ok(b)) => Ok(a == time && b == time),
        (Err(e), _) | (_, Err(e)) => Err(e),
    })
}
```

## to_time_only_clamped_leap

[仕様を見る](../../docs/System.Text.Toml/TomlDateTime.md#to_time_only_clamped_leap)

```rust
use dotrs::System::Text::Toml::{LeapSecondPolicy, TomlDateTime, TomlResult, TomlVersion};

fn clamp_leap_time() -> TomlResult<u8> {
    let dt = TomlDateTime::parse_with(
        "23:59:60",
        TomlVersion::V1_0,
        LeapSecondPolicy::Allow,
    )?;
    let time = dt.to_time_only_clamped_leap()?;
    Ok(time.second()) // 59
}
```

## to_rfc3339

[仕様を見る](../../docs/System.Text.Toml/TomlDateTime.md#to_rfc3339)

```rust
use dotrs::prelude::*;
use dotrs::System::OffsetDateTime;
use dotrs::System::Text::Toml::TomlDateTime;

fn format_rfc3339() -> Option<String> {
    let odt = OffsetDateTime::from_ymd_hms_nano_offset(2026, 12, 21, 9, 15, 30, 123_456_789, 540)?;
    let toml_dt = TomlDateTime::from(odt);
    let s = toml_dt.to_rfc3339(); // "2026-12-21T09:15:30.123456789+09:00"
    let _same = format!("{toml_dt}") == s;
    Some(s)
}
```
