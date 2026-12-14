[サンプル集トップ](../index.md) > [System](./index.md) > TimeOnly ｜ [仕様リファレンスへ戻る](../../docs/System/TimeOnly.md)

# TimeOnly コード例

## from_hms

[仕様を見る](../../docs/System/TimeOnly.md#from_hms)

```rust
use dotrs::prelude::*;

fn run() {
    if let Some(t) = TimeOnly::from_hms(14, 30, 5) {
        Console::write_line(&format!("時刻: {t}")); // 14:30:05
    }

    if TimeOnly::from_hms(24, 0, 0).is_none() {
        Console::write_line("24:00:00 は無効です");
    }
}
```

## from_hms_milli

[仕様を見る](../../docs/System/TimeOnly.md#from_hms_milli)

```rust
use dotrs::prelude::*;

fn run() {
    if let Some(t) = TimeOnly::from_hms_milli(9, 5, 30, 250) {
        Console::write_line(&t.to_iso8601()); // 09:05:30.250
    }
}
```

## from_hms_nano

[仕様を見る](../../docs/System/TimeOnly.md#from_hms_nano)

```rust
use dotrs::prelude::*;

fn run() {
    if let Some(t) = TimeOnly::from_hms_nano(9, 5, 6, 123_456_789) {
        Console::write_line(&t.to_iso8601()); // 09:05:06.123456789
    }
}
```

## from_nanos_since_midnight

[仕様を見る](../../docs/System/TimeOnly.md#from_nanos_since_midnight)

```rust
use dotrs::prelude::*;

fn run() {
    // 1 時間 = 3_600_000_000_000 ナノ秒
    if let Some(t) = TimeOnly::from_nanos_since_midnight(3_600_000_000_000) {
        Console::write_line(&t.to_iso8601()); // 01:00:00
    }

    // ちょうど 24 時間は 1 日の範囲外のため None
    if TimeOnly::from_nanos_since_midnight(86_400_000_000_000).is_none() {
        Console::write_line("86_400 秒以上は構築できません");
    }
}
```

## nanos_since_midnight

[仕様を見る](../../docs/System/TimeOnly.md#nanos_since_midnight)

```rust
use dotrs::prelude::*;

fn run() {
    if let Some(t) = TimeOnly::from_hms(0, 1, 0) {
        let ns = t.nanos_since_midnight(); // 60_000_000_000
        Console::write_line(&format!("経過ナノ秒: {ns}"));
    }
}
```

## hour

[仕様を見る](../../docs/System/TimeOnly.md#hour)

```rust
use dotrs::prelude::*;

fn run() {
    if let Some(t) = TimeOnly::from_hms(23, 45, 12) {
        let h = t.hour(); // 23
        Console::write_line(&format!("時: {h}"));
    }
}
```

## minute

[仕様を見る](../../docs/System/TimeOnly.md#minute)

```rust
use dotrs::prelude::*;

fn run() {
    if let Some(t) = TimeOnly::from_hms(23, 45, 12) {
        let m = t.minute(); // 45
        Console::write_line(&format!("分: {m}"));
    }
}
```

## second

[仕様を見る](../../docs/System/TimeOnly.md#second)

```rust
use dotrs::prelude::*;

fn run() {
    if let Some(t) = TimeOnly::from_hms(23, 45, 12) {
        let s = t.second(); // 12
        Console::write_line(&format!("秒: {s}"));
    }
}
```

## millisecond

[仕様を見る](../../docs/System/TimeOnly.md#millisecond)

```rust
use dotrs::prelude::*;

fn run() {
    if let Some(t) = TimeOnly::from_hms_nano(12, 0, 0, 456_789_000) {
        let ms = t.millisecond(); // 456
        Console::write_line(&format!("ミリ秒: {ms}"));
    }
}
```

## nanosecond

[仕様を見る](../../docs/System/TimeOnly.md#nanosecond)

```rust
use dotrs::prelude::*;

fn run() {
    if let Some(t) = TimeOnly::from_hms_nano(12, 0, 0, 456_789_123) {
        let ns = t.nanosecond(); // 456_789_123
        Console::write_line(&format!("ナノ秒部: {ns}"));
    }
}
```

## add_wrapping

[仕様を見る](../../docs/System/TimeOnly.md#add_wrapping)

```rust
use dotrs::prelude::*;

fn run() {
    if let (Some(late), Some(early)) = (
        TimeOnly::from_hms(23, 30, 0),
        TimeOnly::from_hms(0, 30, 0),
    ) {
        let (wrapped_fwd, days_fwd) = late.add_wrapping(TimeSpan::from_hours(1));
        // wrapped_fwd == 00:30:00, days_fwd == 1
        Console::write_line(&format!("翌日方向: {wrapped_fwd} (日数変化: {days_fwd})"));

        let (wrapped_bwd, days_bwd) = early.add_wrapping(TimeSpan::from_hours(-1));
        // wrapped_bwd == 23:30:00, days_bwd == -1
        Console::write_line(&format!("前日方向: {wrapped_bwd} (日数変化: {days_bwd})"));
    }
}
```

## add

[仕様を見る](../../docs/System/TimeOnly.md#add)

```rust
use dotrs::prelude::*;

fn run() {
    if let Some(start) = TimeOnly::from_hms(22, 15, 0) {
        let next = start.add(TimeSpan::from_hours(3)); // 01:15:00
        Console::write_line(&format!("3 時間後: {next}"));
    }
}
```

## elapsed_since

[仕様を見る](../../docs/System/TimeOnly.md#elapsed_since)

```rust
use dotrs::prelude::*;

fn run() {
    if let (Some(shift_start), Some(shift_end)) = (
        TimeOnly::from_hms(23, 30, 0),
        TimeOnly::from_hms(0, 30, 0),
    ) {
        // 日をまたいだ深夜勤務でも 1 時間の経過時間として算出される
        let worked = shift_end.elapsed_since(shift_start);
        Console::write_line(&format!("勤務時間: {worked}")); // 01:00:00
    }
}
```

## to_iso8601

[仕様を見る](../../docs/System/TimeOnly.md#to_iso8601)

```rust
use dotrs::prelude::*;

fn run() {
    let midnight = TimeOnly::MIDNIGHT.to_iso8601(); // "00:00:00"
    Console::write_line(&midnight);

    if let Some(ms_time) = TimeOnly::from_hms_milli(8, 5, 2, 7) {
        Console::write_line(&ms_time.to_iso8601()); // "08:05:02.007"
    }
}
```

## try_parse

[仕様を見る](../../docs/System/TimeOnly.md#try_parse)

```rust
use dotrs::prelude::*;

fn run() {
    if let Some(hm) = TimeOnly::try_parse("09:05") {
        Console::write_line(&hm.to_iso8601()); // "09:05:00"
    }

    if let Some(nano) = TimeOnly::try_parse(" 09:05:06.123456789 ") {
        Console::write_line(&format!("ナノ秒: {}", nano.nanosecond()));
    }

    match "18:30:00.5".parse::<TimeOnly>() {
        Ok(t) => Console::write_line(&t.to_iso8601()), // "18:30:00.500"
        Err(()) => Console::write_error_line("時刻パース失敗"),
    }
}
```
