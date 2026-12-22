[サンプル集トップ](../index.md) > [System.Xml](./index.md) > XmlConvert ｜ [仕様リファレンスへ戻る](../../docs/System.Xml/XmlConvert.md)

# XmlConvert コード例

本ページのサンプルはすべて `#![no_std]` + `alloc` 環境・`dotrs` の Cargo Feature `xml` 有効（`default` / `offline` に含まれます）を前提としています。`XmlConvert` は `dotrs::prelude` に収録されていないため、`dotrs::System::Xml::XmlConvert` を明示的にインポートします。

## encode_name

[仕様を見る](../../docs/System.Xml/XmlConvert.md#encode_name)

```rust
use alloc::string::String;
use dotrs::System::Xml::XmlConvert;

fn encode_name_example() -> (String, String, String, String, String, String) {
    let space = XmlConvert::encode_name("order details"); // "order_x0020_details"
    let digit = XmlConvert::encode_name("123item"); // "_x0031_23item"
    let qname = XmlConvert::encode_name("ns:item"); // "ns:item"（コロンは保持）
    let sym = XmlConvert::encode_name("Order Detail+1"); // "Order_x0020_Detail_x002B_1"
    let escaped_collide = XmlConvert::encode_name("a_x0020_b"); // "a_x005F_x0020_b"
    let emoji = XmlConvert::encode_name("item\u{1F680}"); // "item_x0001F680_"
    (space, digit, qname, sym, escaped_collide, emoji)
}
```

## encode_local_name

[仕様を見る](../../docs/System.Xml/XmlConvert.md#encode_local_name)

```rust
use alloc::string::String;
use dotrs::System::Xml::XmlConvert;

fn encode_local_name_example() -> (String, String) {
    let colon = XmlConvert::encode_local_name("ns:item"); // "ns_x003A_item"
    let collide = XmlConvert::encode_local_name("_x005F_"); // "_x005F_x005F_"
    (colon, collide)
}
```

## decode_name

[仕様を見る](../../docs/System.Xml/XmlConvert.md#decode_name)

```rust
use alloc::string::String;
use dotrs::System::Xml::XmlConvert;

fn decode_name_example() -> (String, String, String, String, String) {
    let basic = XmlConvert::decode_name("order_x0020_details"); // "order details"
    let collide = XmlConvert::decode_name("a_x005F_x0020_b"); // "a_x0020_b"
    let non_bmp = XmlConvert::decode_name("item_x0001f680_"); // "item\u{1F680}"（小文字可）
    let surrogate = XmlConvert::decode_name("_xd83d__xde00_"); // "\u{1F600}"（サロゲートペア）
    let lone = XmlConvert::decode_name("_xD800_"); // "_xD800_"（不正な単独サロゲートはそのまま）
    (basic, collide, non_bmp, surrogate, lone)
}
```

## verify_name

[仕様を見る](../../docs/System.Xml/XmlConvert.md#verify_name)

```rust
use alloc::string::String;
use dotrs::System::Xml::{XmlConvert, XmlErrorKind};

fn verify_name_example() -> (bool, bool, bool) {
    let ok = XmlConvert::verify_name("ns:ok") == Ok("ns:ok");
    let invalid = XmlConvert::verify_name("123bad")
        .is_err_and(|e| e.kind() == XmlErrorKind::InvalidName);
    let too_long: String = core::iter::repeat_n('a', 65_537).collect();
    let quota = XmlConvert::verify_name(&too_long)
        .is_err_and(|e| e.kind() == XmlErrorKind::QuotaExceeded);
    (ok, invalid, quota)
}
```

## verify_nc_name

[仕様を見る](../../docs/System.Xml/XmlConvert.md#verify_nc_name)

```rust
use dotrs::System::Xml::{XmlConvert, XmlErrorKind};

fn verify_nc_name_example() -> (bool, bool) {
    let ok = XmlConvert::verify_nc_name("local_name-1") == Ok("local_name-1");
    let reject_colon = XmlConvert::verify_nc_name("ns:bad")
        .is_err_and(|e| e.kind() == XmlErrorKind::InvalidName);
    (ok, reject_colon)
}
```

## verify_xml_chars

[仕様を見る](../../docs/System.Xml/XmlConvert.md#verify_xml_chars)

```rust
use dotrs::System::Xml::{XmlConvert, XmlErrorKind};

fn verify_xml_chars_example() -> (bool, bool) {
    let ok = XmlConvert::verify_xml_chars("a\tb\nc\r") == Ok("a\tb\nc\r");
    let reject_nul = XmlConvert::verify_xml_chars("a\x00b")
        .is_err_and(|e| e.kind() == XmlErrorKind::InvalidCharacter);
    (ok, reject_nul)
}
```

## to_boolean

[仕様を見る](../../docs/System.Xml/XmlConvert.md#to_boolean)

```rust
use dotrs::System::Xml::{XmlConvert, XmlErrorKind, XmlResult};

fn to_boolean_example() -> XmlResult<(bool, bool, bool, bool, bool)> {
    let t1 = XmlConvert::to_boolean(" true ")?; // true
    let t2 = XmlConvert::to_boolean("\t1\n")?; // true
    let f1 = XmlConvert::to_boolean("false")?; // false
    let f2 = XmlConvert::to_boolean("0")?; // false
    let rejected = XmlConvert::to_boolean("TRUE")
        .is_err_and(|e| e.kind() == XmlErrorKind::InvalidValue);
    Ok((t1, t2, f1, f2, rejected))
}
```

## format_boolean

[仕様を見る](../../docs/System.Xml/XmlConvert.md#format_boolean)

```rust
use dotrs::System::Xml::XmlConvert;

const TRUE_LITERAL: &str = XmlConvert::format_boolean(true);
const FALSE_LITERAL: &str = XmlConvert::format_boolean(false);

fn format_boolean_example() -> (&'static str, &'static str) {
    (TRUE_LITERAL, FALSE_LITERAL) // ("true", "false")
}
```

## to_i32

[仕様を見る](../../docs/System.Xml/XmlConvert.md#to_i32)

```rust
use dotrs::System::Xml::{XmlConvert, XmlErrorKind, XmlResult};

fn to_i32_example() -> XmlResult<(i32, bool)> {
    let val = XmlConvert::to_i32(" -42 ")?; // -42
    let overflow = XmlConvert::to_i32("2147483648")
        .is_err_and(|e| e.kind() == XmlErrorKind::InvalidValue);
    Ok((val, overflow))
}
```

## format_i32

[仕様を見る](../../docs/System.Xml/XmlConvert.md#format_i32)

```rust
use alloc::string::String;
use dotrs::System::Xml::XmlConvert;

fn format_i32_example() -> String {
    XmlConvert::format_i32(-42) // "-42"
}
```

## to_i64

[仕様を見る](../../docs/System.Xml/XmlConvert.md#to_i64)

```rust
use dotrs::System::Xml::{XmlConvert, XmlResult};

fn to_i64_example() -> XmlResult<i64> {
    XmlConvert::to_i64("9223372036854775807") // Ok(i64::MAX)
}
```

## format_i64

[仕様を見る](../../docs/System.Xml/XmlConvert.md#format_i64)

```rust
use alloc::string::String;
use dotrs::System::Xml::XmlConvert;

fn format_i64_example() -> String {
    XmlConvert::format_i64(i64::MIN) // "-9223372036854775808"
}
```

## to_u64

[仕様を見る](../../docs/System.Xml/XmlConvert.md#to_u64)

```rust
use dotrs::System::Xml::{XmlConvert, XmlErrorKind, XmlResult};

fn to_u64_example() -> XmlResult<(u64, bool)> {
    let max = XmlConvert::to_u64("18446744073709551615")?; // u64::MAX
    let reject_neg = XmlConvert::to_u64("-1")
        .is_err_and(|e| e.kind() == XmlErrorKind::InvalidValue);
    Ok((max, reject_neg))
}
```

## format_u64

[仕様を見る](../../docs/System.Xml/XmlConvert.md#format_u64)

```rust
use alloc::string::String;
use dotrs::System::Xml::XmlConvert;

fn format_u64_example() -> String {
    XmlConvert::format_u64(u64::MAX) // "18446744073709551615"
}
```

## to_f32

[仕様を見る](../../docs/System.Xml/XmlConvert.md#to_f32)

```rust
use dotrs::System::Xml::{XmlConvert, XmlErrorKind, XmlResult};

fn to_f32_example() -> XmlResult<(f32, bool, bool)> {
    let num = XmlConvert::to_f32(" 1.5e2 ")?; // 150.0_f32
    let is_pos_inf = XmlConvert::to_f32("INF")
        .is_ok_and(|v| v.is_infinite() && v.is_sign_positive());
    let reject_lower_nan = XmlConvert::to_f32("nan")
        .is_err_and(|e| e.kind() == XmlErrorKind::InvalidValue);
    Ok((num, is_pos_inf, reject_lower_nan))
}
```

## format_f32

[仕様を見る](../../docs/System.Xml/XmlConvert.md#format_f32)

```rust
use alloc::string::String;
use dotrs::System::Xml::XmlConvert;

fn format_f32_example() -> (String, String, String, String) {
    let pos_inf = XmlConvert::format_f32(f32::INFINITY); // "INF"
    let neg_inf = XmlConvert::format_f32(f32::NEG_INFINITY); // "-INF"
    let nan = XmlConvert::format_f32(f32::NAN); // "NaN"
    let neg_zero = XmlConvert::format_f32(-0.0_f32); // "-0"
    (pos_inf, neg_inf, nan, neg_zero)
}
```

## to_f64

[仕様を見る](../../docs/System.Xml/XmlConvert.md#to_f64)

```rust
use dotrs::System::Xml::{XmlConvert, XmlErrorKind};

fn to_f64_example() -> (bool, bool, bool, bool, bool) {
    let pos_inf = XmlConvert::to_f64("INF")
        .is_ok_and(|v| v.is_infinite() && v.is_sign_positive());
    let neg_inf = XmlConvert::to_f64("-INF")
        .is_ok_and(|v| v.is_infinite() && v.is_sign_negative());
    let nan = XmlConvert::to_f64("NaN").is_ok_and(f64::is_nan);
    let reject_plus_inf = XmlConvert::to_f64("+INF")
        .is_err_and(|e| e.kind() == XmlErrorKind::InvalidValue);
    let reject_infinity = XmlConvert::to_f64("Infinity")
        .is_err_and(|e| e.kind() == XmlErrorKind::InvalidValue);
    (pos_inf, neg_inf, nan, reject_plus_inf, reject_infinity)
}
```

## format_f64

[仕様を見る](../../docs/System.Xml/XmlConvert.md#format_f64)

```rust
use alloc::string::String;
use dotrs::System::Xml::XmlConvert;

fn format_f64_example() -> (String, String, String, String, String) {
    let pos_inf = XmlConvert::format_f64(f64::INFINITY); // "INF"
    let neg_inf = XmlConvert::format_f64(f64::NEG_INFINITY); // "-INF"
    let nan = XmlConvert::format_f64(f64::NAN); // "NaN"
    let neg_zero = XmlConvert::format_f64(-0.0_f64); // "-0"
    let val = XmlConvert::format_f64(3.25); // "3.25"
    (pos_inf, neg_inf, nan, neg_zero, val)
}
```

## to_utc_date_time

[仕様を見る](../../docs/System.Xml/XmlConvert.md#to_utc_date_time)

```rust
use dotrs::System::UtcDateTime;
use dotrs::System::Xml::{XmlConvert, XmlResult};

fn to_utc_date_time_example() -> XmlResult<(UtcDateTime, UtcDateTime)> {
    let from_z = XmlConvert::to_utc_date_time("2026-12-21T04:05:06Z")?;
    // オフセット付き文字列も UTC 絶対瞬間へ変換して受理
    let from_offset = XmlConvert::to_utc_date_time("2026-12-21T13:05:06+09:00")?;
    Ok((from_z, from_offset))
}
```

## format_utc_date_time

[仕様を見る](../../docs/System.Xml/XmlConvert.md#format_utc_date_time)

```rust
use alloc::string::String;
use dotrs::System::UtcDateTime;
use dotrs::System::Xml::XmlConvert;

fn format_utc_date_time_example() -> Option<String> {
    let dt = UtcDateTime::from_ymd_hms(2026, 12, 21, 4, 5, 6)?;
    Some(XmlConvert::format_utc_date_time(dt)) // "2026-12-21T04:05:06Z"
}
```

## to_offset_date_time

[仕様を見る](../../docs/System.Xml/XmlConvert.md#to_offset_date_time)

```rust
use dotrs::System::OffsetDateTime;
use dotrs::System::Xml::{XmlConvert, XmlResult};

fn to_offset_date_time_example() -> XmlResult<bool> {
    let parsed = XmlConvert::to_offset_date_time("2026-12-21T13:05:06+09:00")?;
    let Some(expected) = OffsetDateTime::from_ymd_hms_offset(2026, 12, 21, 13, 5, 6, 540) else {
        return Ok(false);
    };
    Ok(parsed.exact_eq(&expected))
}
```

## format_offset_date_time

[仕様を見る](../../docs/System.Xml/XmlConvert.md#format_offset_date_time)

```rust
use alloc::string::String;
use dotrs::System::OffsetDateTime;
use dotrs::System::Xml::XmlConvert;

fn format_offset_date_time_example() -> Option<String> {
    let dt = OffsetDateTime::from_ymd_hms_offset(2026, 12, 21, 13, 5, 6, 540)?;
    Some(XmlConvert::format_offset_date_time(dt)) // "2026-12-21T13:05:06+09:00"
}
```

## to_jst_date_time

[仕様を見る](../../docs/System.Xml/XmlConvert.md#to_jst_date_time)

```rust
use dotrs::System::JstDateTime;
use dotrs::System::Xml::{XmlConvert, XmlResult};

fn to_jst_date_time_example() -> XmlResult<(JstDateTime, JstDateTime)> {
    let iso = XmlConvert::to_jst_date_time("2026-12-21T13:05:06+09:00")?;
    // オフセット表記のない日本ローカル日時文字列も受理
    let local = XmlConvert::to_jst_date_time("2026-12-21 13:05:06")?;
    Ok((iso, local))
}
```

## format_jst_date_time

[仕様を見る](../../docs/System.Xml/XmlConvert.md#format_jst_date_time)

```rust
use alloc::string::String;
use dotrs::System::JstDateTime;
use dotrs::System::Xml::XmlConvert;

fn format_jst_date_time_example() -> Option<String> {
    let jst = JstDateTime::from_ymd_hms(2026, 12, 21, 13, 5, 6)?;
    Some(XmlConvert::format_jst_date_time(jst)) // "2026-12-21T13:05:06+09:00"
}
```

## to_date_only

[仕様を見る](../../docs/System.Xml/XmlConvert.md#to_date_only)

```rust
use dotrs::System::DateOnly;
use dotrs::System::Xml::{XmlConvert, XmlResult};

fn to_date_only_example() -> XmlResult<DateOnly> {
    XmlConvert::to_date_only(" 2026-12-21 ")
}
```

## format_date_only

[仕様を見る](../../docs/System.Xml/XmlConvert.md#format_date_only)

```rust
use alloc::string::String;
use dotrs::System::DateOnly;
use dotrs::System::Xml::XmlConvert;

fn format_date_only_example() -> Option<String> {
    let d = DateOnly::from_ymd(2026, 12, 21)?;
    Some(XmlConvert::format_date_only(d)) // "2026-12-21"
}
```

## to_time_only

[仕様を見る](../../docs/System.Xml/XmlConvert.md#to_time_only)

```rust
use dotrs::System::TimeOnly;
use dotrs::System::Xml::{XmlConvert, XmlResult};

fn to_time_only_example() -> XmlResult<TimeOnly> {
    XmlConvert::to_time_only("13:05:06.250")
}
```

## format_time_only

[仕様を見る](../../docs/System.Xml/XmlConvert.md#format_time_only)

```rust
use alloc::string::String;
use dotrs::System::TimeOnly;
use dotrs::System::Xml::XmlConvert;

fn format_time_only_example() -> Option<String> {
    let t = TimeOnly::from_hms_milli(13, 5, 6, 250)?;
    Some(XmlConvert::format_time_only(t)) // "13:05:06.250"
}
```

## to_time_span

[仕様を見る](../../docs/System.Xml/XmlConvert.md#to_time_span)

```rust
use dotrs::System::TimeSpan;
use dotrs::System::Xml::{XmlConvert, XmlErrorKind, XmlResult};

fn to_time_span_example() -> XmlResult<(TimeSpan, TimeSpan, TimeSpan, bool)> {
    let zero = XmlConvert::to_time_span("PT0S")?; // TimeSpan::ZERO
    let neg = XmlConvert::to_time_span("-PT1H30M")?; // -(1時間30分)
    // 1Y = 365日、1M = 30日 の固定換算（365 + 60 + 3 = 428日 と 4時間）
    let ym = XmlConvert::to_time_span("P1Y2M3DT4H")?;
    let reject_empty_t = XmlConvert::to_time_span("P1DT")
        .is_err_and(|e| e.kind() == XmlErrorKind::InvalidValue);
    Ok((zero, neg, ym, reject_empty_t))
}
```

## format_time_span

[仕様を見る](../../docs/System.Xml/XmlConvert.md#format_time_span)

```rust
use alloc::string::String;
use dotrs::System::TimeSpan;
use dotrs::System::Xml::XmlConvert;

fn format_time_span_example() -> (String, String, String, String) {
    let complex = TimeSpan::from_days(2)
        + TimeSpan::from_hours(3)
        + TimeSpan::from_minutes(4)
        + TimeSpan::from_secs(5)
        + TimeSpan::from_millis(500);
    let s1 = XmlConvert::format_time_span(complex); // "P2DT3H4M5.5S"
    let s2 = XmlConvert::format_time_span(TimeSpan::ZERO); // "PT0S"
    let s3 = XmlConvert::format_time_span(-(TimeSpan::from_hours(1) + TimeSpan::from_minutes(30))); // "-PT1H30M"
    let s4 = XmlConvert::format_time_span(TimeSpan::from_nanos(5)); // "PT0.000000005S"
    (s1, s2, s3, s4)
}
```
