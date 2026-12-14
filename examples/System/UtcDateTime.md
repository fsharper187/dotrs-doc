[サンプル集トップ](../index.md) > [System](./index.md) > UtcDateTime ｜ [仕様リファレンスへ戻る](../../docs/System/UtcDateTime.md)

# UtcDateTime コード例

## now

[仕様を見る](../../docs/System/UtcDateTime.md#now)

```rust
use dotrs::prelude::*;

fn current_utc_year() -> i32 {
    let now = UtcDateTime::now();
    now.year()
}
```

## from_unix_secs

[仕様を見る](../../docs/System/UtcDateTime.md#from_unix_secs)

```rust
use dotrs::prelude::*;

fn from_secs_sample() -> String {
    let dt = UtcDateTime::from_unix_secs(-1);
    dt.to_iso8601() // "1969-12-31T23:59:59Z"
}
```

## from_unix_millis

[仕様を見る](../../docs/System/UtcDateTime.md#from_unix_millis)

```rust
use dotrs::prelude::*;

fn from_millis_sample() -> u16 {
    let dt = UtcDateTime::from_unix_millis(1_700_000_000_250);
    dt.subsec_millis() // 250
}
```

## from_unix_nanos

[仕様を見る](../../docs/System/UtcDateTime.md#from_unix_nanos)

```rust
use dotrs::prelude::*;

fn from_nanos_sample() -> bool {
    let epoch = UtcDateTime::from_unix_nanos(0);
    epoch == UtcDateTime::UNIX_EPOCH
}
```

## from_ymd_hms

[仕様を見る](../../docs/System/UtcDateTime.md#from_ymd_hms)

```rust
use dotrs::prelude::*;

fn from_ymd_hms_sample() -> Option<String> {
    let valid = UtcDateTime::from_ymd_hms(2024, 2, 29, 12, 0, 0)?;
    if UtcDateTime::from_ymd_hms(2026, 2, 29, 12, 0, 0).is_some() {
        return None;
    }
    Some(valid.to_iso8601())
}
```

## from_ymd_hms_nano

[仕様を見る](../../docs/System/UtcDateTime.md#from_ymd_hms_nano)

```rust
use dotrs::prelude::*;

fn from_ymd_hms_nano_sample() -> Option<String> {
    let dt = UtcDateTime::from_ymd_hms_nano(2026, 12, 1, 10, 40, 30, 123_456_789)?;
    Some(format!("{dt}")) // "2026-12-01T10:40:30.123456789Z"
}
```

## unix_secs

[仕様を見る](../../docs/System/UtcDateTime.md#unix_secs)

```rust
use dotrs::prelude::*;

fn unix_secs_sample() -> Option<i64> {
    let pre = UtcDateTime::from_ymd_hms(1969, 12, 31, 23, 59, 59)?;
    Some(pre.unix_secs()) // -1
}
```

## unix_millis

[仕様を見る](../../docs/System/UtcDateTime.md#unix_millis)

```rust
use dotrs::prelude::*;

fn unix_millis_sample() -> Option<i64> {
    let dt = UtcDateTime::parse_iso8601("1970-01-01T00:00:01.500Z")?;
    Some(dt.unix_millis()) // 1500
}
```

## unix_nanos

[仕様を見る](../../docs/System/UtcDateTime.md#unix_nanos)

```rust
use dotrs::prelude::*;

fn unix_nanos_sample() -> Option<i128> {
    let dt = UtcDateTime::from_ymd_hms_nano(1970, 1, 1, 0, 0, 0, 42)?;
    Some(dt.unix_nanos()) // 42
}
```

## subsec_nanos

[仕様を見る](../../docs/System/UtcDateTime.md#subsec_nanos)

```rust
use dotrs::prelude::*;

fn subsec_nanos_sample() -> Option<u32> {
    let dt = UtcDateTime::parse_iso8601("1969-12-31T23:59:59.250Z")?;
    Some(dt.subsec_nanos()) // 250_000_000
}
```

## subsec_millis

[仕様を見る](../../docs/System/UtcDateTime.md#subsec_millis)

```rust
use dotrs::prelude::*;

fn subsec_millis_sample() -> Option<u16> {
    let dt = UtcDateTime::parse_iso8601("2026-12-01T10:40:30.250Z")?;
    Some(dt.subsec_millis()) // 250
}
```

## to_ymd_hms

[仕様を見る](../../docs/System/UtcDateTime.md#to_ymd_hms)

```rust
use dotrs::prelude::*;

fn to_ymd_hms_sample() -> (i32, u8, u8, u8, u8, u8) {
    UtcDateTime::UNIX_EPOCH.to_ymd_hms() // (1970, 1, 1, 0, 0, 0)
}
```

## year

[仕様を見る](../../docs/System/UtcDateTime.md#year)

```rust
use dotrs::prelude::*;

fn year_sample() -> i32 {
    UtcDateTime::UNIX_EPOCH.year() // 1970
}
```

## month

[仕様を見る](../../docs/System/UtcDateTime.md#month)

```rust
use dotrs::prelude::*;

fn month_sample() -> Option<u8> {
    let dt = UtcDateTime::from_ymd_hms(2026, 12, 1, 10, 40, 30)?;
    Some(dt.month()) // 12
}
```

## day

[仕様を見る](../../docs/System/UtcDateTime.md#day)

```rust
use dotrs::prelude::*;

fn day_sample() -> Option<u8> {
    let dt = UtcDateTime::from_ymd_hms(2026, 12, 1, 10, 40, 30)?;
    Some(dt.day()) // 1
}
```

## hour

[仕様を見る](../../docs/System/UtcDateTime.md#hour)

```rust
use dotrs::prelude::*;

fn hour_sample() -> Option<u8> {
    let dt = UtcDateTime::from_ymd_hms(2026, 12, 1, 10, 40, 30)?;
    Some(dt.hour()) // 10
}
```

## minute

[仕様を見る](../../docs/System/UtcDateTime.md#minute)

```rust
use dotrs::prelude::*;

fn minute_sample() -> Option<u8> {
    let dt = UtcDateTime::from_ymd_hms(2026, 12, 1, 10, 40, 30)?;
    Some(dt.minute()) // 40
}
```

## second

[仕様を見る](../../docs/System/UtcDateTime.md#second)

```rust
use dotrs::prelude::*;

fn second_sample() -> Option<u8> {
    let dt = UtcDateTime::from_ymd_hms(2026, 12, 1, 10, 40, 30)?;
    Some(dt.second()) // 30
}
```

## day_of_week

[仕様を見る](../../docs/System/UtcDateTime.md#day_of_week)

```rust
use dotrs::prelude::*;

fn day_of_week_sample() -> bool {
    UtcDateTime::UNIX_EPOCH.day_of_week() == DayOfWeek::Thursday
}
```

## day_of_year

[仕様を見る](../../docs/System/UtcDateTime.md#day_of_year)

```rust
use dotrs::prelude::*;

fn day_of_year_sample() -> Option<(u16, u16)> {
    let leap_end = UtcDateTime::from_ymd_hms(2024, 12, 31, 0, 0, 0)?;
    let normal_end = UtcDateTime::from_ymd_hms(2025, 12, 31, 0, 0, 0)?;
    Some((leap_end.day_of_year(), normal_end.day_of_year())) // (366, 365)
}
```

## date

[仕様を見る](../../docs/System/UtcDateTime.md#date)

```rust
use dotrs::prelude::*;

fn date_sample() -> Option<DateOnly> {
    let dt = UtcDateTime::from_ymd_hms(2026, 12, 1, 10, 40, 30)?;
    Some(dt.date())
}
```

## time

[仕様を見る](../../docs/System/UtcDateTime.md#time)

```rust
use dotrs::prelude::*;

fn time_sample() -> Option<TimeOnly> {
    let dt = UtcDateTime::from_ymd_hms_nano(2026, 12, 1, 10, 40, 30, 500_000_000)?;
    Some(dt.time())
}
```

## to_jst

[仕様を見る](../../docs/System/UtcDateTime.md#to_jst)

```rust
use dotrs::prelude::*;

fn to_jst_sample() -> Option<JstDateTime> {
    let utc = UtcDateTime::from_ymd_hms(2026, 12, 31, 20, 0, 0)?;
    Some(utc.to_jst()) // 2027-01-01T05:00:00+09:00
}
```

## to_offset

[仕様を見る](../../docs/System/UtcDateTime.md#to_offset)

```rust
use dotrs::prelude::*;

fn to_offset_sample() -> Option<OffsetDateTime> {
    let utc = UtcDateTime::from_ymd_hms(2026, 12, 1, 0, 0, 0)?;
    utc.to_offset(-300) // 2026-11-30T19:00:00-05:00
}
```

## to_local

[仕様を見る](../../docs/System/UtcDateTime.md#to_local)

```rust
use dotrs::prelude::*;

fn to_local_sample() -> OffsetDateTime {
    UtcDateTime::now().to_local()
}
```

## add_days

[仕様を見る](../../docs/System/UtcDateTime.md#add_days)

```rust
use dotrs::prelude::*;

fn add_days_sample() -> Option<TimeSpan> {
    let dt = UtcDateTime::from_ymd_hms(2026, 12, 1, 10, 40, 30)?;
    let next = dt.add_days(1);
    Some(next - dt) // 24 hours
}
```

## add_hours

[仕様を見る](../../docs/System/UtcDateTime.md#add_hours)

```rust
use dotrs::prelude::*;

fn add_hours_sample() -> UtcDateTime {
    UtcDateTime::UNIX_EPOCH.add_hours(9)
}
```

## add_minutes

[仕様を見る](../../docs/System/UtcDateTime.md#add_minutes)

```rust
use dotrs::prelude::*;

fn add_minutes_sample() -> UtcDateTime {
    UtcDateTime::UNIX_EPOCH.add_minutes(-30)
}
```

## add_secs

[仕様を見る](../../docs/System/UtcDateTime.md#add_secs)

```rust
use dotrs::prelude::*;

fn add_secs_sample() -> UtcDateTime {
    UtcDateTime::UNIX_EPOCH.add_secs(60)
}
```

## add_millis

[仕様を見る](../../docs/System/UtcDateTime.md#add_millis)

```rust
use dotrs::prelude::*;

fn add_millis_sample() -> UtcDateTime {
    UtcDateTime::UNIX_EPOCH.add_millis(500) + TimeSpan::from_millis(500)
}
```

## to_iso8601

[仕様を見る](../../docs/System/UtcDateTime.md#to_iso8601)

```rust
use dotrs::prelude::*;

fn to_iso8601_sample() -> Option<String> {
    let dt = UtcDateTime::from_ymd_hms(2026, 12, 1, 10, 40, 30)?;
    Some(dt.to_iso8601()) // "2026-12-01T10:40:30Z"
}
```

## parse_iso8601

[仕様を見る](../../docs/System/UtcDateTime.md#parse_iso8601)

```rust
use dotrs::prelude::*;

fn parse_iso8601_sample() -> Option<u16> {
    let dt = UtcDateTime::parse_iso8601("2026-12-01T10:40:30.250Z")?;
    Some(dt.subsec_millis())
}
```

## to_http_date

[仕様を見る](../../docs/System/UtcDateTime.md#to_http_date)

```rust
use dotrs::prelude::*;

fn to_http_date_sample() -> Option<String> {
    let dt = UtcDateTime::from_ymd_hms(2026, 12, 1, 10, 40, 30)?;
    Some(dt.to_http_date()) // "Tue, 01 Dec 2026 10:40:30 GMT"
}
```

## parse_http_date

[仕様を見る](../../docs/System/UtcDateTime.md#parse_http_date)

```rust
use dotrs::prelude::*;

fn parse_http_date_sample() -> Option<UtcDateTime> {
    if UtcDateTime::parse_http_date("Mon, 01 Dec 2026 10:40:30 GMT").is_some() {
        return None;
    }
    UtcDateTime::parse_http_date("Tue, 01 Dec 2026 10:40:30 GMT")
}
```

## is_leap_year

[仕様を見る](../../docs/System/UtcDateTime.md#is_leap_year)

```rust
use dotrs::prelude::*;

fn is_leap_year_sample() -> (bool, bool, bool) {
    (
        UtcDateTime::is_leap_year(2000), // true
        UtcDateTime::is_leap_year(1900), // false
        UtcDateTime::is_leap_year(2024), // true
    )
}
```
