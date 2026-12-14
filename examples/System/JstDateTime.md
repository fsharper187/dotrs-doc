[サンプル集トップ](../index.md) > [System](./index.md) > JstDateTime ｜ [仕様リファレンスへ戻る](../../docs/System/JstDateTime.md)

# JstDateTime コード例

## now

[仕様を見る](../../docs/System/JstDateTime.md#now)

```rust
use dotrs::prelude::*;

fn current_jst_iso() -> String {
    let now = JstDateTime::now();
    now.to_iso8601()
}
```

## from_utc

[仕様を見る](../../docs/System/JstDateTime.md#from_utc)

```rust
use dotrs::prelude::*;

fn from_utc_sample() -> Option<(i32, u8, u8, u8)> {
    let utc = UtcDateTime::from_ymd_hms(2026, 12, 31, 20, 0, 0)?;
    let jst = JstDateTime::from_utc(utc);
    Some((jst.year(), jst.month(), jst.day(), jst.hour())) // (2027, 1, 1, 5)
}
```

## to_utc

[仕様を見る](../../docs/System/JstDateTime.md#to_utc)

```rust
use dotrs::prelude::*;

fn to_utc_sample() -> Option<bool> {
    let utc = UtcDateTime::from_ymd_hms(2026, 12, 1, 0, 0, 0)?;
    let jst = JstDateTime::from_ymd_hms(2026, 12, 1, 9, 0, 0)?;
    Some(jst.to_utc() == utc)
}
```

## to_offset_date_time

[仕様を見る](../../docs/System/JstDateTime.md#to_offset_date_time)

```rust
use dotrs::prelude::*;

fn to_offset_date_time_sample() -> Option<i16> {
    let jst = JstDateTime::from_ymd_hms(2026, 12, 1, 19, 40, 30)?;
    let odt = jst.to_offset_date_time();
    Some(odt.offset_minutes()) // 540
}
```

## from_ymd_hms

[仕様を見る](../../docs/System/JstDateTime.md#from_ymd_hms)

```rust
use dotrs::prelude::*;

fn from_ymd_hms_sample() -> Option<String> {
    let jst = JstDateTime::from_ymd_hms(2026, 12, 1, 9, 0, 0)?;
    Some(jst.to_iso8601()) // "2026-12-01T09:00:00+09:00"
}
```

## from_ymd_hms_nano

[仕様を見る](../../docs/System/JstDateTime.md#from_ymd_hms_nano)

```rust
use dotrs::prelude::*;

fn from_ymd_hms_nano_sample() -> Option<String> {
    let jst = JstDateTime::from_ymd_hms_nano(2026, 12, 1, 9, 0, 0, 250_000_000)?;
    Some(format!("{jst}")) // "2026-12-01T09:00:00.250+09:00"
}
```

## unix_secs

[仕様を見る](../../docs/System/JstDateTime.md#unix_secs)

```rust
use dotrs::prelude::*;

fn unix_secs_sample() -> Option<i64> {
    let jst = JstDateTime::from_ymd_hms(1970, 1, 1, 9, 0, 10)?;
    Some(jst.unix_secs()) // 10
}
```

## unix_millis

[仕様を見る](../../docs/System/JstDateTime.md#unix_millis)

```rust
use dotrs::prelude::*;

fn unix_millis_sample() -> Option<i64> {
    let jst = JstDateTime::from_ymd_hms_nano(1970, 1, 1, 9, 0, 1, 500_000_000)?;
    Some(jst.unix_millis()) // 1500
}
```

## unix_nanos

[仕様を見る](../../docs/System/JstDateTime.md#unix_nanos)

```rust
use dotrs::prelude::*;

fn unix_nanos_sample() -> Option<i128> {
    let jst = JstDateTime::from_ymd_hms_nano(1970, 1, 1, 9, 0, 0, 123)?;
    Some(jst.unix_nanos()) // 123
}
```

## subsec_nanos

[仕様を見る](../../docs/System/JstDateTime.md#subsec_nanos)

```rust
use dotrs::prelude::*;

fn subsec_nanos_sample() -> Option<u32> {
    let jst = JstDateTime::from_ymd_hms_nano(2026, 12, 1, 9, 0, 0, 42_000_000)?;
    Some(jst.subsec_nanos()) // 42_000_000
}
```

## subsec_millis

[仕様を見る](../../docs/System/JstDateTime.md#subsec_millis)

```rust
use dotrs::prelude::*;

fn subsec_millis_sample() -> Option<u16> {
    let jst = JstDateTime::from_ymd_hms_nano(2026, 12, 1, 9, 0, 0, 250_000_000)?;
    Some(jst.subsec_millis()) // 250
}
```

## to_ymd_hms

[仕様を見る](../../docs/System/JstDateTime.md#to_ymd_hms)

```rust
use dotrs::prelude::*;

fn to_ymd_hms_sample() -> (i32, u8, u8, u8, u8, u8) {
    JstDateTime::from_utc(UtcDateTime::UNIX_EPOCH).to_ymd_hms() // (1970, 1, 1, 9, 0, 0)
}
```

## date

[仕様を見る](../../docs/System/JstDateTime.md#date)

```rust
use dotrs::prelude::*;

fn date_sample() -> Option<DateOnly> {
    let jst = JstDateTime::from_ymd_hms(2026, 12, 1, 19, 40, 30)?;
    Some(jst.date())
}
```

## time

[仕様を見る](../../docs/System/JstDateTime.md#time)

```rust
use dotrs::prelude::*;

fn time_sample() -> Option<TimeOnly> {
    let jst = JstDateTime::from_ymd_hms(2026, 12, 1, 19, 40, 30)?;
    Some(jst.time())
}
```

## year

[仕様を見る](../../docs/System/JstDateTime.md#year)

```rust
use dotrs::prelude::*;

fn year_sample() -> Option<i32> {
    let utc = UtcDateTime::from_ymd_hms(2026, 12, 31, 20, 0, 0)?;
    Some(utc.to_jst().year()) // 2027
}
```

## month

[仕様を見る](../../docs/System/JstDateTime.md#month)

```rust
use dotrs::prelude::*;

fn month_sample() -> Option<u8> {
    let utc = UtcDateTime::from_ymd_hms(2026, 12, 31, 20, 0, 0)?;
    Some(utc.to_jst().month()) // 1
}
```

## day

[仕様を見る](../../docs/System/JstDateTime.md#day)

```rust
use dotrs::prelude::*;

fn day_sample() -> Option<u8> {
    let utc = UtcDateTime::from_ymd_hms(2026, 12, 31, 20, 0, 0)?;
    Some(utc.to_jst().day()) // 1
}
```

## hour

[仕様を見る](../../docs/System/JstDateTime.md#hour)

```rust
use dotrs::prelude::*;

fn hour_sample() -> Option<u8> {
    let jst = JstDateTime::parse_local_jst("2026-12-01 19:40:30")?;
    Some(jst.hour()) // 19
}
```

## minute

[仕様を見る](../../docs/System/JstDateTime.md#minute)

```rust
use dotrs::prelude::*;

fn minute_sample() -> Option<u8> {
    let jst = JstDateTime::parse_local_jst("2026-12-01 19:40:30")?;
    Some(jst.minute()) // 40
}
```

## second

[仕様を見る](../../docs/System/JstDateTime.md#second)

```rust
use dotrs::prelude::*;

fn second_sample() -> Option<u8> {
    let jst = JstDateTime::parse_local_jst("2026-12-01 19:40:30")?;
    Some(jst.second()) // 30
}
```

## day_of_week

[仕様を見る](../../docs/System/JstDateTime.md#day_of_week)

```rust
use dotrs::prelude::*;

fn day_of_week_sample() -> Option<DayOfWeek> {
    let jst = JstDateTime::from_ymd_hms(2026, 12, 1, 9, 0, 0)?;
    Some(jst.day_of_week()) // DayOfWeek::Tuesday
}
```

## day_of_year

[仕様を見る](../../docs/System/JstDateTime.md#day_of_year)

```rust
use dotrs::prelude::*;

fn day_of_year_sample() -> Option<u16> {
    let jst = JstDateTime::from_ymd_hms(2024, 12, 31, 23, 59, 59)?;
    Some(jst.day_of_year()) // 366
}
```

## add_days

[仕様を見る](../../docs/System/JstDateTime.md#add_days)

```rust
use dotrs::prelude::*;

fn add_days_sample() -> Option<TimeSpan> {
    let jst = JstDateTime::from_ymd_hms(2026, 12, 1, 9, 0, 0)?;
    let tomorrow = jst.add_days(1);
    Some(tomorrow - jst)
}
```

## add_hours

[仕様を見る](../../docs/System/JstDateTime.md#add_hours)

```rust
use dotrs::prelude::*;

fn add_hours_sample() -> Option<JstDateTime> {
    let jst = JstDateTime::from_ymd_hms(2026, 12, 1, 9, 0, 0)?;
    Some(jst.add_hours(3))
}
```

## add_minutes

[仕様を見る](../../docs/System/JstDateTime.md#add_minutes)

```rust
use dotrs::prelude::*;

fn add_minutes_sample() -> Option<JstDateTime> {
    let jst = JstDateTime::from_ymd_hms(2026, 12, 1, 9, 0, 0)?;
    Some(jst.add_minutes(45))
}
```

## add_secs

[仕様を見る](../../docs/System/JstDateTime.md#add_secs)

```rust
use dotrs::prelude::*;

fn add_secs_sample() -> Option<JstDateTime> {
    let jst = JstDateTime::from_ymd_hms(2026, 12, 1, 9, 0, 0)?;
    Some(jst.add_secs(-30) + TimeSpan::from_secs(30))
}
```

## add_millis

[仕様を見る](../../docs/System/JstDateTime.md#add_millis)

```rust
use dotrs::prelude::*;

fn add_millis_sample() -> Option<JstDateTime> {
    let jst = JstDateTime::from_ymd_hms(2026, 12, 1, 9, 0, 0)?;
    Some(jst.add_millis(500))
}
```

## to_iso8601

[仕様を見る](../../docs/System/JstDateTime.md#to_iso8601)

```rust
use dotrs::prelude::*;

fn to_iso8601_sample() -> Option<String> {
    let jst = JstDateTime::from_ymd_hms(2026, 12, 1, 9, 0, 0)?;
    Some(jst.to_iso8601()) // "2026-12-01T09:00:00+09:00"
}
```

## parse_iso8601

[仕様を見る](../../docs/System/JstDateTime.md#parse_iso8601)

```rust
use dotrs::prelude::*;

fn parse_iso8601_sample() -> Option<u8> {
    let jst = JstDateTime::parse_iso8601("2026-12-01T00:00:00Z")?;
    Some(jst.hour()) // 9
}
```

## parse_local_jst

[仕様を見る](../../docs/System/JstDateTime.md#parse_local_jst)

```rust
use dotrs::prelude::*;

fn parse_local_jst_sample() -> Option<(JstDateTime, JstDateTime)> {
    let a = JstDateTime::parse_local_jst("2026-12-01 19:40:30")?;
    let b = match "2026-12-01T19:40:30".parse::<JstDateTime>() {
        Ok(v) => v,
        Err(()) => return None,
    };
    Some((a, b))
}
```
