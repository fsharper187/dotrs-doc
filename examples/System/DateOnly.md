[サンプル集トップ](../index.md) > [System](./index.md) > DateOnly ｜ [仕様リファレンスへ戻る](../../docs/System/DateOnly.md)

# DateOnly コード例

## from_ymd

[仕様を見る](../../docs/System/DateOnly.md#from_ymd)

```rust
use dotrs::prelude::*;

fn run() {
    if let Some(leap) = DateOnly::from_ymd(2024, 2, 29) {
        Console::write_line(&format!("うるう日: {leap}"));
    }

    // 平年の 2 月 29 日はパニックせず None になる
    if DateOnly::from_ymd(2026, 2, 29).is_none() {
        Console::write_line("2026-02-29 は存在しません");
    }
}
```

## today_utc

[仕様を見る](../../docs/System/DateOnly.md#today_utc)

```rust
use dotrs::prelude::*;

fn run() {
    let utc_today = DateOnly::today_utc();
    Console::write_line(&format!("現在の UTC 日付: {utc_today}"));
}
```

## today_jst

[仕様を見る](../../docs/System/DateOnly.md#today_jst)

```rust
use dotrs::prelude::*;

fn run() {
    let jst_today = DateOnly::today_jst();
    Console::write_line(&format!("現在の JST 日付: {jst_today}"));
}
```

## to_ymd

[仕様を見る](../../docs/System/DateOnly.md#to_ymd)

```rust
use dotrs::prelude::*;

fn run() {
    if let Some(date) = DateOnly::from_ymd(2026, 12, 1) {
        let (year, month, day) = date.to_ymd();
        Console::write_line(&format!("{year}年{month}月{day}日"));
    }
}
```

## year

[仕様を見る](../../docs/System/DateOnly.md#year)

```rust
use dotrs::prelude::*;

fn run() {
    if let Some(date) = DateOnly::from_ymd(2026, 12, 1) {
        let y = date.year(); // 2026
        Console::write_line(&format!("年: {y}"));
    }
}
```

## month

[仕様を見る](../../docs/System/DateOnly.md#month)

```rust
use dotrs::prelude::*;

fn run() {
    if let Some(date) = DateOnly::from_ymd(2026, 12, 1) {
        let m = date.month(); // 12
        Console::write_line(&format!("月: {m}"));
    }
}
```

## day

[仕様を見る](../../docs/System/DateOnly.md#day)

```rust
use dotrs::prelude::*;

fn run() {
    if let Some(date) = DateOnly::from_ymd(2026, 12, 1) {
        let d = date.day(); // 1
        Console::write_line(&format!("日: {d}"));
    }
}
```

## day_of_week

[仕様を見る](../../docs/System/DateOnly.md#day_of_week)

```rust
use dotrs::prelude::*;

fn run() {
    let epoch = DateOnly::default(); // 1970-01-01
    let dow = epoch.day_of_week();
    if dow == DayOfWeek::Thursday {
        Console::write_line("1970-01-01 は木曜日です");
    }
}
```

## day_of_year

[仕様を見る](../../docs/System/DateOnly.md#day_of_year)

```rust
use dotrs::prelude::*;

fn run() {
    if let (Some(leap_end), Some(norm_end)) = (
        DateOnly::from_ymd(2024, 12, 31),
        DateOnly::from_ymd(2025, 12, 31),
    ) {
        let d1 = leap_end.day_of_year(); // 366
        let d2 = norm_end.day_of_year(); // 365
        Console::write_line(&format!("うるう年末: {d1}, 平年末: {d2}"));
    }
}
```

## days_in_month

[仕様を見る](../../docs/System/DateOnly.md#days_in_month)

```rust
use dotrs::prelude::*;

fn run() {
    let feb_2024 = DateOnly::days_in_month(2024, 2); // 29
    let feb_2026 = DateOnly::days_in_month(2026, 2); // 28
    let invalid = DateOnly::days_in_month(2026, 13); // 0
    Console::write_line(&format!("{feb_2024}, {feb_2026}, invalid={invalid}"));
}
```

## add_days

[仕様を見る](../../docs/System/DateOnly.md#add_days)

```rust
use dotrs::prelude::*;

fn run() {
    if let Some(start) = DateOnly::from_ymd(2026, 12, 30) {
        if let Some(next) = start.add_days(3) {
            Console::write_line(&format!("3 日後: {next}")); // 2027-01-02
        }
    }

    // 範囲外になる場合は None
    if DateOnly::MAX.add_days(1).is_none() {
        Console::write_line("9999-12-31 の翌日は表現範囲外です");
    }
}
```

## add_months

[仕様を見る](../../docs/System/DateOnly.md#add_months)

```rust
use dotrs::prelude::*;

fn run() {
    // 2024-01-31 + 1 ヶ月 -> 2024-02-29（うるう年クランプ）
    if let (Some(jan_leap), Some(jan_norm)) = (
        DateOnly::from_ymd(2024, 1, 31),
        DateOnly::from_ymd(2025, 1, 31),
    ) {
        if let (Some(feb_leap), Some(feb_norm)) = (jan_leap.add_months(1), jan_norm.add_months(1)) {
            Console::write_line(&format!("うるう年: {feb_leap}, 平年: {feb_norm}"));
        }
    }
}
```

## add_years

[仕様を見る](../../docs/System/DateOnly.md#add_years)

```rust
use dotrs::prelude::*;

fn run() {
    // 2024-02-29 + 1 年 -> 2025-02-28（平年クランプ）
    if let Some(leap_day) = DateOnly::from_ymd(2024, 2, 29) {
        if let Some(next_year) = leap_day.add_years(1) {
            Console::write_line(&format!("1 年後: {next_year}"));
        }
    }
}
```

## days_since

[仕様を見る](../../docs/System/DateOnly.md#days_since)

```rust
use dotrs::prelude::*;

fn run() {
    if let (Some(d1), Some(d2)) = (
        DateOnly::from_ymd(2026, 12, 10),
        DateOnly::from_ymd(2026, 12, 1),
    ) {
        let diff = d1.days_since(d2); // 9
        let rev = d2.days_since(d1); // -9
        Console::write_line(&format!("経過日数: {diff}, 逆向き: {rev}"));
    }
}
```

## days_since_unix_epoch

[仕様を見る](../../docs/System/DateOnly.md#days_since_unix_epoch)

```rust
use dotrs::prelude::*;

fn run() {
    if let Some(epoch_next) = DateOnly::from_ymd(1970, 1, 2) {
        let days = epoch_next.days_since_unix_epoch(); // 1
        Console::write_line(&format!("Unix エポックからの日数: {days}"));
    }
}
```

## and_time_utc

[仕様を見る](../../docs/System/DateOnly.md#and_time_utc)

```rust
use dotrs::prelude::*;

fn run() {
    if let (Some(date), Some(time)) = (
        DateOnly::from_ymd(2026, 12, 1),
        TimeOnly::from_hms(9, 30, 0),
    ) {
        let utc = date.and_time_utc(time);
        Console::write_line(&utc.to_iso8601()); // 2026-12-01T09:30:00Z
    }
}
```

## and_time_jst

[仕様を見る](../../docs/System/DateOnly.md#and_time_jst)

```rust
use dotrs::prelude::*;

fn run() {
    if let (Some(date), Some(time)) = (
        DateOnly::from_ymd(2026, 12, 1),
        TimeOnly::from_hms(9, 0, 0),
    ) {
        let jst = date.and_time_jst(time);
        Console::write_line(&jst.to_iso8601()); // 2026-12-01T09:00:00+09:00
        Console::write_line(&jst.to_utc().to_iso8601()); // 2026-12-01T00:00:00Z
    }
}
```

## to_iso8601

[仕様を見る](../../docs/System/DateOnly.md#to_iso8601)

```rust
use dotrs::prelude::*;

fn run() {
    if let Some(date) = DateOnly::from_ymd(2026, 1, 5) {
        let iso = date.to_iso8601(); // "2026-01-05"
        Console::write_line(&iso);
    }
}
```

## try_parse

[仕様を見る](../../docs/System/DateOnly.md#try_parse)

```rust
use dotrs::prelude::*;

fn run() {
    if let Some(parsed) = DateOnly::try_parse(" 2026-12-01 ") {
        Console::write_line(&format!("解析成功: {parsed}"));
    }

    if DateOnly::try_parse("2026/12/01").is_none() {
        Console::write_line("スラッシュ区切りは非対応です");
    }

    // FromStr 経由でのパース
    match "2026-12-01".parse::<DateOnly>() {
        Ok(d) => Console::write_line(&d.to_iso8601()),
        Err(()) => Console::write_error_line("日付パース失敗"),
    }
}
```
