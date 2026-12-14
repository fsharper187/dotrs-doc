[サンプル集トップ](../index.md) > [System](./index.md) > TimeSpan ｜ [仕様リファレンスへ戻る](../../docs/System/TimeSpan.md)

# TimeSpan コード例

## from_nanos

[仕様を見る](../../docs/System/TimeSpan.md#from_nanos)

```rust
use dotrs::prelude::*;

fn nanos_sample() -> i128 {
    let ts = TimeSpan::from_nanos(1_250_000_500);
    let zero = TimeSpan::ZERO;
    let combined = ts + zero;
    combined.total_nanos()
}
```

## from_micros

[仕様を見る](../../docs/System/TimeSpan.md#from_micros)

```rust
use dotrs::prelude::*;

fn micros_sample() -> i64 {
    let ts = TimeSpan::from_micros(2_500);
    ts.total_micros()
}
```

## from_millis

[仕様を見る](../../docs/System/TimeSpan.md#from_millis)

```rust
use dotrs::prelude::*;

fn millis_sample() -> String {
    let neg_ts = TimeSpan::from_millis(-1_500);
    format!("{neg_ts}")
}
```

## from_secs

[仕様を見る](../../docs/System/TimeSpan.md#from_secs)

```rust
use dotrs::prelude::*;

fn secs_sample() -> TimeSpan {
    let base = TimeSpan::from_secs(90);
    base - TimeSpan::from_secs(30)
}
```

## from_minutes

[仕様を見る](../../docs/System/TimeSpan.md#from_minutes)

```rust
use dotrs::prelude::*;

fn minutes_sample() -> bool {
    let ts = TimeSpan::from_minutes(90);
    ts == TimeSpan::from_hours(1) + TimeSpan::from_minutes(30)
}
```

## from_hours

[仕様を見る](../../docs/System/TimeSpan.md#from_hours)

```rust
use dotrs::prelude::*;

fn hours_sample() -> String {
    let ts = TimeSpan::from_hours(1)
        + TimeSpan::from_minutes(2)
        + TimeSpan::from_secs(3)
        + TimeSpan::from_millis(456);
    ts.to_string() // "01:02:03.456"
}
```

## from_days

[仕様を見る](../../docs/System/TimeSpan.md#from_days)

```rust
use dotrs::prelude::*;

fn days_sample() -> String {
    let ts = TimeSpan::from_days(2) + TimeSpan::from_hours(5);
    ts.to_string() // "2.05:00:00.000"
}
```

## total_nanos

[仕様を見る](../../docs/System/TimeSpan.md#total_nanos)

```rust
use dotrs::prelude::*;

fn total_nanos_sample() -> i128 {
    let ts = TimeSpan::from_secs(2) + TimeSpan::from_nanos(75);
    ts.total_nanos()
}
```

## total_micros

[仕様を見る](../../docs/System/TimeSpan.md#total_micros)

```rust
use dotrs::prelude::*;

fn total_micros_sample() -> i64 {
    let ts = TimeSpan::from_millis(3) + TimeSpan::from_nanos(1_500);
    ts.total_micros() // 3001
}
```

## total_millis

[仕様を見る](../../docs/System/TimeSpan.md#total_millis)

```rust
use dotrs::prelude::*;

fn total_millis_sample() -> i64 {
    let ts = TimeSpan::from_hours(1)
        + TimeSpan::from_minutes(2)
        + TimeSpan::from_secs(3)
        + TimeSpan::from_millis(456);
    ts.total_millis() // 3_723_456
}
```

## total_secs

[仕様を見る](../../docs/System/TimeSpan.md#total_secs)

```rust
use dotrs::prelude::*;

fn total_secs_sample() -> i64 {
    let ts = TimeSpan::from_minutes(2) + TimeSpan::from_millis(900);
    ts.total_secs() // 120
}
```

## total_secs_f64

[仕様を見る](../../docs/System/TimeSpan.md#total_secs_f64)

```rust
use dotrs::prelude::*;

fn total_secs_f64_sample() -> f64 {
    let ts = TimeSpan::from_millis(1_500);
    ts.total_secs_f64() // 1.5
}
```

## total_minutes_f64

[仕様を見る](../../docs/System/TimeSpan.md#total_minutes_f64)

```rust
use dotrs::prelude::*;

fn total_minutes_f64_sample() -> f64 {
    let ts = TimeSpan::from_hours(2);
    ts.total_minutes_f64() // 120.0
}
```

## total_hours_f64

[仕様を見る](../../docs/System/TimeSpan.md#total_hours_f64)

```rust
use dotrs::prelude::*;

fn total_hours_f64_sample() -> f64 {
    let ts = TimeSpan::from_minutes(90);
    ts.total_hours_f64() // 1.5
}
```

## total_days_f64

[仕様を見る](../../docs/System/TimeSpan.md#total_days_f64)

```rust
use dotrs::prelude::*;

fn total_days_f64_sample() -> f64 {
    let ts = TimeSpan::from_hours(12);
    ts.total_days_f64() // 0.5
}
```

## days

[仕様を見る](../../docs/System/TimeSpan.md#days)

```rust
use dotrs::prelude::*;

fn days_component_sample() -> Option<i64> {
    let ts = TimeSpan::try_parse("-1.02:03:04.500")?;
    Some(ts.days()) // -1
}
```

## hours

[仕様を見る](../../docs/System/TimeSpan.md#hours)

```rust
use dotrs::prelude::*;

fn hours_component_sample() -> Option<i32> {
    let ts = TimeSpan::try_parse("-1.02:03:04.500")?;
    Some(ts.hours()) // -2
}
```

## minutes

[仕様を見る](../../docs/System/TimeSpan.md#minutes)

```rust
use dotrs::prelude::*;

fn minutes_component_sample() -> Option<i32> {
    let ts = TimeSpan::try_parse("-1.02:03:04.500")?;
    Some(ts.minutes()) // -3
}
```

## seconds

[仕様を見る](../../docs/System/TimeSpan.md#seconds)

```rust
use dotrs::prelude::*;

fn seconds_component_sample() -> Option<i32> {
    let ts = TimeSpan::try_parse("00:00:01.002003004")?;
    Some(ts.seconds()) // 1
}
```

## milliseconds

[仕様を見る](../../docs/System/TimeSpan.md#milliseconds)

```rust
use dotrs::prelude::*;

fn milliseconds_component_sample() -> Option<i32> {
    let ts = TimeSpan::try_parse("00:00:01.002003004")?;
    Some(ts.milliseconds()) // 2
}
```

## microseconds

[仕様を見る](../../docs/System/TimeSpan.md#microseconds)

```rust
use dotrs::prelude::*;

fn microseconds_component_sample() -> Option<i32> {
    let ts = TimeSpan::try_parse("00:00:01.002003004")?;
    Some(ts.microseconds()) // 3
}
```

## nanoseconds

[仕様を見る](../../docs/System/TimeSpan.md#nanoseconds)

```rust
use dotrs::prelude::*;

fn nanoseconds_component_sample() -> Option<i32> {
    let ts = TimeSpan::try_parse("00:00:01.002003004")?;
    Some(ts.nanoseconds()) // 4
}
```

## is_negative

[仕様を見る](../../docs/System/TimeSpan.md#is_negative)

```rust
use dotrs::prelude::*;

fn is_negative_sample() -> bool {
    let diff = TimeSpan::from_secs(5) - TimeSpan::from_secs(10);
    diff.is_negative() // true
}
```

## abs

[仕様を見る](../../docs/System/TimeSpan.md#abs)

```rust
use dotrs::prelude::*;

fn abs_sample() -> (TimeSpan, TimeSpan) {
    let neg = TimeSpan::from_millis(-250);
    let flipped = -neg;
    (neg.abs(), flipped)
}
```

## to_duration

[仕様を見る](../../docs/System/TimeSpan.md#to_duration)

```rust
use core::time::Duration;
use dotrs::prelude::*;

fn duration_roundtrip_sample() -> Option<Duration> {
    let from_std = TimeSpan::from(Duration::from_millis(500));
    let neg = TimeSpan::from_secs(-1);
    if neg.to_duration().is_some() {
        return None;
    }
    from_std.to_duration()
}
```

## try_parse

[仕様を見る](../../docs/System/TimeSpan.md#try_parse)

```rust
use dotrs::prelude::*;

fn try_parse_sample() -> Option<(TimeSpan, TimeSpan, TimeSpan)> {
    let colon = TimeSpan::try_parse("-1.02:03:04.500")?;
    let unit = TimeSpan::try_parse("100µs")?;
    let parsed_via_from_str = match "01:30:00".parse::<TimeSpan>() {
        Ok(v) => v,
        Err(()) => return None,
    };
    Some((colon, unit, parsed_via_from_str))
}
```
