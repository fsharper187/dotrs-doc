[サンプル集トップ](../index.md) > [System.Text.Yaml](./index.md) > YamlDateTime ｜ [仕様リファレンスへ戻る](../../docs/System.Text.Yaml/YamlDateTime.md)

# YamlDateTime コード例

すべてのサンプルは `#![no_std]` + `alloc`（`dotrs` の `features = ["yaml"]`）環境を前提とし、パニック誘発や直接添字・範囲スライスを使用しません。`YamlDateTime` は `dotrs::prelude` には含まれないため、`dotrs::System::Text::Yaml` から明示的にインポートします。

## parse

[仕様を見る](../../docs/System.Text.Yaml/YamlDateTime.md#parse)

```rust
use dotrs::System::Text::Yaml::{YamlDateTime, YamlErrorKind, YamlResult};

fn parse_all_four_variants() -> YamlResult<(bool, bool, bool, bool, bool)> {
    let odt = YamlDateTime::parse("2026-12-21 05:50:10 +09:00")?;
    let ldt = YamlDateTime::parse("2026-12-21T05:50:10.123")?;
    let date = YamlDateTime::parse("2026-12-21")?;
    let time = YamlDateTime::parse("05:50:10.500")?;

    let non_leap_rejected = match YamlDateTime::parse("2026-02-29") {
        Err(err) => err.kind() == YamlErrorKind::InvalidDateTime,
        Ok(_) => false,
    };

    Ok((
        matches!(odt, YamlDateTime::OffsetDateTime { .. }),
        matches!(ldt, YamlDateTime::LocalDateTime { .. }),
        matches!(date, YamlDateTime::LocalDate(_)),
        matches!(time, YamlDateTime::LocalTime(_)),
        non_leap_rejected,
    )) // (true, true, true, true, true)
}
```

## to_offset_date_time

[仕様を見る](../../docs/System.Text.Yaml/YamlDateTime.md#to_offset_date_time)

```rust
use dotrs::System::OffsetDateTime;
use dotrs::System::Text::Yaml::{YamlDateTime, YamlErrorKind, YamlResult};

fn convert_offset_date_time() -> YamlResult<(i16, bool, bool)> {
    let ydt = YamlDateTime::parse("2026-12-21T05:50:10+09:00")?;
    let odt = ydt.to_offset_date_time()?;
    let via_try_from = OffsetDateTime::try_from(&ydt)?;

    let out_of_offset = YamlDateTime::parse("2026-12-21T05:50:10+15:00")?;
    let offset_rejected = match out_of_offset.to_offset_date_time() {
        Err(err) => err.kind() == YamlErrorKind::ValueOutOfRange,
        Ok(_) => false,
    };

    Ok((odt.offset_minutes(), odt == via_try_from, offset_rejected)) // (540, true, true)
}
```

## to_utc_date_time

[仕様を見る](../../docs/System.Text.Yaml/YamlDateTime.md#to_utc_date_time)

```rust
use dotrs::System::Text::Yaml::{YamlDateTime, YamlResult};
use dotrs::System::UtcDateTime;

fn convert_to_utc() -> YamlResult<((i32, u8, u8, u8, u8, u8), bool)> {
    let ydt = YamlDateTime::parse("2026-12-21T05:50:10+09:00")?;
    let utc = ydt.to_utc_date_time()?;
    let roundtrip = YamlDateTime::from(utc);
    let back = UtcDateTime::try_from(roundtrip)?;
    Ok((utc.to_ymd_hms(), back == utc)) // ((2026, 12, 20, 20, 50, 10), true)
}
```

## to_jst_date_time

[仕様を見る](../../docs/System.Text.Yaml/YamlDateTime.md#to_jst_date_time)

```rust
use dotrs::System::JstDateTime;
use dotrs::System::Text::Yaml::{YamlDateTime, YamlResult};

fn convert_to_jst() -> YamlResult<((i32, u8, u8, u8, u8, u8), bool)> {
    let ydt = YamlDateTime::parse("2026-12-20T20:50:10Z")?;
    let jst = ydt.to_jst_date_time()?;
    let roundtrip = YamlDateTime::from(jst);
    let back = JstDateTime::try_from(roundtrip)?;
    Ok((jst.to_ymd_hms(), back == jst)) // ((2026, 12, 21, 5, 50, 10), true)
}
```

## to_date_only

[仕様を見る](../../docs/System.Text.Yaml/YamlDateTime.md#to_date_only)

```rust
use dotrs::System::DateOnly;
use dotrs::System::Text::Yaml::{YamlDateTime, YamlErrorKind, YamlResult};

fn convert_to_date_only() -> YamlResult<((i32, u8, u8), bool, bool)> {
    let ydt = YamlDateTime::parse("2026-12-21")?;
    let date = ydt.to_date_only()?;
    let roundtrip_ok = DateOnly::try_from(YamlDateTime::from(date))? == date;

    let dt = YamlDateTime::parse("2026-12-21T05:50:10")?;
    let mismatch = match dt.to_date_only() {
        Err(err) => err.kind() == YamlErrorKind::TypeMismatch,
        Ok(_) => false,
    };

    Ok((date.to_ymd(), roundtrip_ok, mismatch)) // ((2026, 12, 21), true, true)
}
```

## to_time_only

[仕様を見る](../../docs/System.Text.Yaml/YamlDateTime.md#to_time_only)

```rust
use dotrs::System::Text::Yaml::{YamlDateTime, YamlErrorKind, YamlResult};
use dotrs::System::TimeOnly;

fn convert_to_time_only() -> YamlResult<(u32, bool, bool)> {
    let ydt = YamlDateTime::parse("05:50:10.123")?;
    let time = ydt.to_time_only()?;
    let roundtrip_ok = TimeOnly::try_from(YamlDateTime::from(time))? == time;

    let date = YamlDateTime::parse("2026-12-21")?;
    let mismatch = match date.to_time_only() {
        Err(err) => err.kind() == YamlErrorKind::TypeMismatch,
        Ok(_) => false,
    };

    Ok((time.nanosecond(), roundtrip_ok, mismatch)) // (123_000_000, true, true)
}
```

## to_rfc3339

[仕様を見る](../../docs/System.Text.Yaml/YamlDateTime.md#to_rfc3339)

```rust
use dotrs::prelude::*;
use dotrs::System::Text::Yaml::{YamlDateTime, YamlResult};

fn normalize_rfc3339() -> YamlResult<(String, String)> {
    let odt = YamlDateTime::parse("2026-12-21 05:50:10.500000 +09:00")?;
    let utc = YamlDateTime::parse("2026-12-20t20:50:10z")?;
    Ok((odt.to_rfc3339(), utc.to_rfc3339())) // ("2026-12-21T05:50:10.5+09:00", "2026-12-20T20:50:10Z")
}
```
