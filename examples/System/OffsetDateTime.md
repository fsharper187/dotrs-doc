[サンプル集トップ](../index.md) > [System](./index.md) > OffsetDateTime ｜ [仕様リファレンスへ戻る](../../docs/System/OffsetDateTime.md)

# OffsetDateTime コード例

## now_utc

[仕様を見る](../../docs/System/OffsetDateTime.md#now_utc)

```rust
use dotrs::prelude::*;

fn now_utc_sample() -> i16 {
    let now = OffsetDateTime::now_utc();
    now.offset_minutes() // 0
}
```

## now_local

[仕様を見る](../../docs/System/OffsetDateTime.md#now_local)

```rust
use dotrs::prelude::*;

fn now_local_sample() -> String {
    let now = OffsetDateTime::now_local();
    now.to_iso8601()
}
```

## from_utc

[仕様を見る](../../docs/System/OffsetDateTime.md#from_utc)

```rust
use dotrs::prelude::*;

fn from_utc_sample() -> Option<OffsetDateTime> {
    if OffsetDateTime::from_utc(UtcDateTime::UNIX_EPOCH, 900).is_some() {
        return None;
    }
    OffsetDateTime::from_utc(UtcDateTime::UNIX_EPOCH, 540)
}
```

## from_ymd_hms_offset

[仕様を見る](../../docs/System/OffsetDateTime.md#from_ymd_hms_offset)

```rust
use dotrs::prelude::*;

fn from_ymd_hms_offset_sample() -> Option<String> {
    let dt = OffsetDateTime::from_ymd_hms_offset(2026, 12, 1, 9, 0, 0, 540)?;
    Some(dt.to_iso8601()) // "2026-12-01T09:00:00+09:00"
}
```

## from_ymd_hms_nano_offset

[仕様を見る](../../docs/System/OffsetDateTime.md#from_ymd_hms_nano_offset)

```rust
use dotrs::prelude::*;

fn from_ymd_hms_nano_offset_sample() -> Option<String> {
    let dt = OffsetDateTime::from_ymd_hms_nano_offset(
        2026,
        12,
        1,
        9,
        0,
        0,
        250_000_000,
        540,
    )?;
    Some(format!("{dt}")) // "2026-12-01T09:00:00.250+09:00"
}
```

## to_utc

[仕様を見る](../../docs/System/OffsetDateTime.md#to_utc)

```rust
use dotrs::prelude::*;

fn to_utc_sample() -> Option<UtcDateTime> {
    let odt = OffsetDateTime::parse_iso8601("2026-12-01T09:00:00+09:00")?;
    Some(odt.to_utc()) // 2026-12-01T00:00:00Z
}
```

## to_jst

[仕様を見る](../../docs/System/OffsetDateTime.md#to_jst)

```rust
use dotrs::prelude::*;

fn to_jst_sample() -> Option<JstDateTime> {
    let ny = OffsetDateTime::parse_iso8601("2026-11-30T19:00:00-0500")?;
    Some(ny.to_jst()) // 2026-12-01T09:00:00+09:00
}
```

## with_offset

[仕様を見る](../../docs/System/OffsetDateTime.md#with_offset)

```rust
use dotrs::prelude::*;

fn with_offset_sample() -> Option<OffsetDateTime> {
    let utc = OffsetDateTime::parse_iso8601("2026-12-01T00:00:00Z")?;
    utc.with_offset(540) // 2026-12-01T09:00:00+09:00
}
```

## offset_minutes

[仕様を見る](../../docs/System/OffsetDateTime.md#offset_minutes)

```rust
use dotrs::prelude::*;

fn offset_minutes_sample() -> Option<i16> {
    let ny = OffsetDateTime::parse_iso8601("2026-11-30T19:00:00-0500")?;
    Some(ny.offset_minutes()) // -300
}
```

## offset

[仕様を見る](../../docs/System/OffsetDateTime.md#offset)

```rust
use dotrs::prelude::*;

fn offset_sample() -> Option<TimeSpan> {
    let jst = OffsetDateTime::parse_iso8601("2026-12-01T09:00:00+09:00")?;
    Some(jst.offset()) // 09:00:00.000
}
```

## unix_secs

[仕様を見る](../../docs/System/OffsetDateTime.md#unix_secs)

```rust
use dotrs::prelude::*;

fn unix_secs_sample() -> Option<i64> {
    let dt = OffsetDateTime::parse_iso8601("1970-01-01T09:00:00+09:00")?;
    Some(dt.unix_secs()) // 0
}
```

## unix_millis

[仕様を見る](../../docs/System/OffsetDateTime.md#unix_millis)

```rust
use dotrs::prelude::*;

fn unix_millis_sample() -> Option<i64> {
    let dt = OffsetDateTime::parse_iso8601("1970-01-01T09:00:01.250+09:00")?;
    Some(dt.unix_millis()) // 1250
}
```

## unix_nanos

[仕様を見る](../../docs/System/OffsetDateTime.md#unix_nanos)

```rust
use dotrs::prelude::*;

fn unix_nanos_sample() -> Option<i128> {
    let dt = OffsetDateTime::parse_iso8601("1970-01-01T09:00:00.000000500+09:00")?;
    Some(dt.unix_nanos()) // 500
}
```

## subsec_nanos

[仕様を見る](../../docs/System/OffsetDateTime.md#subsec_nanos)

```rust
use dotrs::prelude::*;

fn subsec_nanos_sample() -> Option<u32> {
    let dt = OffsetDateTime::parse_iso8601("2026-12-01T09:00:00.123456789+09:00")?;
    Some(dt.subsec_nanos()) // 123_456_789
}
```

## subsec_millis

[仕様を見る](../../docs/System/OffsetDateTime.md#subsec_millis)

```rust
use dotrs::prelude::*;

fn subsec_millis_sample() -> Option<u16> {
    let dt = OffsetDateTime::parse_iso8601("2026-12-01T09:00:00.250+09:00")?;
    Some(dt.subsec_millis()) // 250
}
```

## to_ymd_hms

[仕様を見る](../../docs/System/OffsetDateTime.md#to_ymd_hms)

```rust
use dotrs::prelude::*;

fn to_ymd_hms_sample() -> Option<(i32, u8, u8, u8, u8, u8)> {
    let dt = OffsetDateTime::parse_iso8601("2026-12-01T09:30:15+09:00")?;
    Some(dt.to_ymd_hms()) // (2026, 12, 1, 9, 30, 15)
}
```

## date

[仕様を見る](../../docs/System/OffsetDateTime.md#date)

```rust
use dotrs::prelude::*;

fn date_sample() -> Option<DateOnly> {
    let ny = OffsetDateTime::parse_iso8601("2026-11-30T19:00:00-0500")?;
    Some(ny.date()) // 2026-11-30
}
```

## time

[仕様を見る](../../docs/System/OffsetDateTime.md#time)

```rust
use dotrs::prelude::*;

fn time_sample() -> Option<TimeOnly> {
    let ny = OffsetDateTime::parse_iso8601("2026-11-30T19:00:00-0500")?;
    Some(ny.time()) // 19:00:00
}
```

## year

[仕様を見る](../../docs/System/OffsetDateTime.md#year)

```rust
use dotrs::prelude::*;

fn year_sample() -> Option<i32> {
    let dt = OffsetDateTime::parse_iso8601("2026-12-31T20:00:00Z")?.with_offset(540)?;
    Some(dt.year()) // 2027
}
```

## month

[仕様を見る](../../docs/System/OffsetDateTime.md#month)

```rust
use dotrs::prelude::*;

fn month_sample() -> Option<u8> {
    let dt = OffsetDateTime::parse_iso8601("2026-12-31T20:00:00Z")?.with_offset(540)?;
    Some(dt.month()) // 1
}
```

## day

[仕様を見る](../../docs/System/OffsetDateTime.md#day)

```rust
use dotrs::prelude::*;

fn day_sample() -> Option<u8> {
    let dt = OffsetDateTime::parse_iso8601("2026-12-31T20:00:00Z")?.with_offset(540)?;
    Some(dt.day()) // 1
}
```

## hour

[仕様を見る](../../docs/System/OffsetDateTime.md#hour)

```rust
use dotrs::prelude::*;

fn hour_sample() -> Option<u8> {
    let ny = OffsetDateTime::parse_iso8601("2026-11-30T19:00:00-0500")?;
    Some(ny.hour()) // 19
}
```

## minute

[仕様を見る](../../docs/System/OffsetDateTime.md#minute)

```rust
use dotrs::prelude::*;

fn minute_sample() -> Option<u8> {
    let dt = OffsetDateTime::parse_iso8601("2026-12-01T12:34:56+05:30")?;
    Some(dt.minute()) // 34
}
```

## second

[仕様を見る](../../docs/System/OffsetDateTime.md#second)

```rust
use dotrs::prelude::*;

fn second_sample() -> Option<u8> {
    let dt = OffsetDateTime::parse_iso8601("2026-12-01T12:34:56+05:30")?;
    Some(dt.second()) // 56
}
```

## day_of_week

[仕様を見る](../../docs/System/OffsetDateTime.md#day_of_week)

```rust
use dotrs::prelude::*;

fn day_of_week_sample() -> Option<DayOfWeek> {
    let ny = OffsetDateTime::parse_iso8601("2026-11-30T19:00:00-0500")?;
    Some(ny.day_of_week()) // DayOfWeek::Monday
}
```

## day_of_year

[仕様を見る](../../docs/System/OffsetDateTime.md#day_of_year)

```rust
use dotrs::prelude::*;

fn day_of_year_sample() -> Option<u16> {
    let dt = OffsetDateTime::parse_iso8601("2024-12-31T23:59:59+09:00")?;
    Some(dt.day_of_year()) // 366
}
```

## exact_eq

[仕様を見る](../../docs/System/OffsetDateTime.md#exact_eq)

```rust
use dotrs::prelude::*;
use dotrs::System::Collections::HashSet;

fn exact_eq_sample() -> Option<(bool, bool, usize)> {
    let utc = OffsetDateTime::parse_iso8601("2026-12-01T00:00:00Z")?;
    let jst = OffsetDateTime::parse_iso8601("2026-12-01T09:00:00+09:00")?;

    // PartialEq / Hash は UTC 絶対瞬間のみで比較する
    let same_instant = utc == jst;
    let same_instant_and_offset = utc.exact_eq(&jst);

    let mut set = HashSet::new();
    set.add(utc);
    set.add(jst); // 同一ハッシュ・同一キーとみなされ要素数は 1

    Some((same_instant, same_instant_and_offset, set.count()))
}
```

## add_days

[仕様を見る](../../docs/System/OffsetDateTime.md#add_days)

```rust
use dotrs::prelude::*;

fn add_days_sample() -> Option<TimeSpan> {
    let dt = OffsetDateTime::parse_iso8601("2026-12-01T09:00:00+09:00")?;
    let next = dt.add_days(1);
    Some(next - dt)
}
```

## add_hours

[仕様を見る](../../docs/System/OffsetDateTime.md#add_hours)

```rust
use dotrs::prelude::*;

fn add_hours_sample() -> Option<OffsetDateTime> {
    let dt = OffsetDateTime::parse_iso8601("2026-12-01T09:00:00+09:00")?;
    Some(dt.add_hours(3))
}
```

## add_minutes

[仕様を見る](../../docs/System/OffsetDateTime.md#add_minutes)

```rust
use dotrs::prelude::*;

fn add_minutes_sample() -> Option<OffsetDateTime> {
    let dt = OffsetDateTime::parse_iso8601("2026-12-01T09:00:00+09:00")?;
    Some(dt.add_minutes(30))
}
```

## add_secs

[仕様を見る](../../docs/System/OffsetDateTime.md#add_secs)

```rust
use dotrs::prelude::*;

fn add_secs_sample() -> Option<OffsetDateTime> {
    let dt = OffsetDateTime::parse_iso8601("2026-12-01T09:00:00+09:00")?;
    Some(dt.add_secs(45) - TimeSpan::from_secs(45))
}
```

## add_millis

[仕様を見る](../../docs/System/OffsetDateTime.md#add_millis)

```rust
use dotrs::prelude::*;

fn add_millis_sample() -> Option<OffsetDateTime> {
    let dt = OffsetDateTime::parse_iso8601("2026-12-01T09:00:00+09:00")?;
    Some(dt.add_millis(500))
}
```

## to_iso8601

[仕様を見る](../../docs/System/OffsetDateTime.md#to_iso8601)

```rust
use dotrs::prelude::*;

fn to_iso8601_sample() -> Option<String> {
    let dt = OffsetDateTime::from_ymd_hms_offset(2026, 12, 1, 9, 0, 0, 540)?;
    Some(dt.to_iso8601()) // "2026-12-01T09:00:00+09:00"
}
```

## parse_iso8601

[仕様を見る](../../docs/System/OffsetDateTime.md#parse_iso8601)

```rust
use dotrs::prelude::*;

fn parse_iso8601_sample() -> Option<(OffsetDateTime, OffsetDateTime)> {
    let jst = OffsetDateTime::parse_iso8601("2026-12-01T09:00:00+09:00")?;
    let ny = match "2026-11-30T19:00:00-0500".parse::<OffsetDateTime>() {
        Ok(v) => v,
        Err(()) => return None,
    };
    Some((jst, ny))
}
```

## local_utc_offset_minutes

[仕様を見る](../../docs/System/OffsetDateTime.md#local_utc_offset_minutes)

```rust
use dotrs::System::local_utc_offset_minutes;

fn local_offset_mins_sample() -> bool {
    let mins = local_utc_offset_minutes();
    (-840..=840).contains(&mins)
}
```

## local_utc_offset

[仕様を見る](../../docs/System/OffsetDateTime.md#local_utc_offset)

```rust
use dotrs::System::{TimeSpan, local_utc_offset, local_utc_offset_minutes};

fn local_offset_span_sample() -> bool {
    let span = local_utc_offset();
    let mins = local_utc_offset_minutes();
    span == TimeSpan::from_minutes(mins as i64)
}
```
