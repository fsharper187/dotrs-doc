[サンプル集トップ](../../index.md) > [System](../index.md) > DayOfWeek ｜ [仕様リファレンスへ戻る](../../../docs/System/types/DayOfWeek.md)

# DayOfWeek コード例

## number_from_sunday

[仕様を見る](../../../docs/System/types/DayOfWeek.md#number_from_sunday)

```rust
use dotrs::prelude::*;

fn japanese_weekday_label(dow: DayOfWeek) -> &'static str {
    match dow {
        DayOfWeek::Sunday => "日曜日",
        DayOfWeek::Monday => "月曜日",
        DayOfWeek::Tuesday => "火曜日",
        DayOfWeek::Wednesday => "水曜日",
        DayOfWeek::Thursday => "木曜日",
        DayOfWeek::Friday => "金曜日",
        DayOfWeek::Saturday => "土曜日",
    }
}

fn run() {
    let today = DateOnly::today_jst();
    let dow = today.day_of_week();
    let sun_zero = dow.number_from_sunday(); // Sunday=0 .. Saturday=6
    let label = japanese_weekday_label(dow);
    Console::write_line(&format!("{today} は {label} (日曜起算番号: {sun_zero})"));
}
```

## iso_weekday_number

[仕様を見る](../../../docs/System/types/DayOfWeek.md#iso_weekday_number)

```rust
use dotrs::prelude::*;

fn is_weekend(dow: DayOfWeek) -> bool {
    dow.iso_weekday_number() >= 6
}

fn run() {
    if let Some(date) = DateOnly::from_ymd(2026, 12, 6) {
        let dow = date.day_of_week(); // DayOfWeek::Sunday
        let iso_num = dow.iso_weekday_number(); // 7
        Console::write_line(&format!(
            "{date}: ISO 曜日番号 = {iso_num}, 週末 = {}",
            is_weekend(dow)
        ));
    }
}
```
