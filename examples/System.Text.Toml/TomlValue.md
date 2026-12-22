[サンプル集トップ](../index.md) > [System.Text.Toml](./index.md) > TomlValue ｜ [仕様リファレンスへ戻る](../../docs/System.Text.Toml/TomlValue.md)

# TomlValue コード例

`TomlValue` の全 20 公開メソッドおよび全 20 `From` 変換トレイトの、`#![no_std]` + `alloc`・Panic-Free なコード例です。

## from_conversions
[仕様を見る](../../docs/System.Text.Toml/TomlValue.md#from-変換トレイト全-20-実装)

```rust
use alloc::string::String;
use alloc::vec;
use dotrs::System::{DateOnly, OffsetDateTime, TimeOnly};
use dotrs::System::Text::Toml::{
    LeapSecondPolicy, TomlDateTime, TomlResult, TomlTable, TomlValue, TomlVersion,
};

fn from_conversions_example() -> TomlResult<usize> {
    let mut table = TomlTable::new();
    table.insert("env", "prod");

    let parsed_dt = TomlDateTime::parse_with(
        "2026-12-21T14:15:30Z",
        TomlVersion::V1_0,
        LeapSecondPolicy::Allow,
    )?;

    let mut values = vec![
        TomlValue::from(true),
        TomlValue::from(1i8),
        TomlValue::from(2i16),
        TomlValue::from(3i32),
        TomlValue::from(4i64),
        TomlValue::from(5u8),
        TomlValue::from(6u16),
        TomlValue::from(7u32),
        TomlValue::from(1.5f32),
        TomlValue::from(2.5f64),
        TomlValue::from("slice"),
        TomlValue::from(String::from("owned")),
        TomlValue::from(parsed_dt),
        TomlValue::from(table),
        TomlValue::from(vec![TomlValue::from(10i64)]),
    ];

    if let Some(odt) = OffsetDateTime::from_ymd_hms_nano_offset(2026, 12, 21, 14, 15, 30, 0, 540) {
        let utc = odt.to_utc();
        let jst = odt.to_jst();
        values.push(TomlValue::from(odt));
        values.push(TomlValue::from(utc));
        values.push(TomlValue::from(jst));
    }
    if let Some(date) = DateOnly::from_ymd(2026, 12, 21) {
        values.push(TomlValue::from(date));
    }
    if let Some(time) = TimeOnly::from_hms_nano(14, 15, 30, 0) {
        values.push(TomlValue::from(time));
    }

    Ok(values.len())
}
```

## kind
[仕様を見る](../../docs/System.Text.Toml/TomlValue.md#kind)

```rust
use dotrs::System::Text::Toml::{TomlValue, TomlValueKind};

fn kind_example() -> &'static str {
    const SAMPLE: TomlValue = TomlValue::Integer(42);
    const KIND: TomlValueKind = SAMPLE.kind();
    KIND.as_jp()
}
```

## structural_eq
[仕様を見る](../../docs/System.Text.Toml/TomlValue.md#structural_eq)

```rust
use dotrs::System::Text::Toml::{TomlTable, TomlValue};

fn structural_eq_example() -> bool {
    let nan_a = TomlValue::Float(f64::NAN);
    let nan_b = TomlValue::Float(-f64::NAN);
    let pos_zero = TomlValue::Float(0.0);
    let neg_zero = TomlValue::Float(-0.0);
    let int_one = TomlValue::Integer(1);
    let flt_one = TomlValue::Float(1.0);

    let mut t1 = TomlTable::new();
    t1.insert("a", 1i64);
    t1.insert("b", f64::NAN);

    let mut t2 = TomlTable::new();
    t2.insert("b", -f64::NAN);
    t2.insert("a", 1i64);

    nan_a.structural_eq(&nan_b)
        && pos_zero.structural_eq(&neg_zero)
        && !int_one.structural_eq(&flt_one)
        && TomlValue::Table(t1).structural_eq(&TomlValue::Table(t2))
}
```

## as_str
[仕様を見る](../../docs/System.Text.Toml/TomlValue.md#as_str)

```rust
use dotrs::System::Text::Toml::TomlValue;

fn as_str_example() -> bool {
    let text = TomlValue::from("hello");
    let num = TomlValue::from(10i64);
    text.as_str() == Some("hello") && num.as_str().is_none()
}
```

## as_integer
[仕様を見る](../../docs/System.Text.Toml/TomlValue.md#as_integer)

```rust
use dotrs::System::Text::Toml::TomlValue;

fn as_integer_example() -> bool {
    const INT_VAL: TomlValue = TomlValue::Integer(-128);
    const EXTRACTED: Option<i64> = INT_VAL.as_integer();
    let flt_val = TomlValue::Float(-128.0);
    EXTRACTED == Some(-128) && flt_val.as_integer().is_none()
}
```

## as_float
[仕様を見る](../../docs/System.Text.Toml/TomlValue.md#as_float)

```rust
use dotrs::System::Text::Toml::TomlValue;

fn as_float_example() -> bool {
    const FLT_VAL: TomlValue = TomlValue::Float(2.5);
    const EXTRACTED: Option<f64> = FLT_VAL.as_float();
    let int_val = TomlValue::Integer(2);
    EXTRACTED == Some(2.5) && int_val.as_float().is_none()
}
```

## as_bool
[仕様を見る](../../docs/System.Text.Toml/TomlValue.md#as_bool)

```rust
use dotrs::System::Text::Toml::TomlValue;

fn as_bool_example() -> bool {
    const FLAG: TomlValue = TomlValue::Boolean(true);
    const EXTRACTED: Option<bool> = FLAG.as_bool();
    EXTRACTED == Some(true)
}
```

## as_datetime
[仕様を見る](../../docs/System.Text.Toml/TomlValue.md#as_datetime)

```rust
use alloc::string::String;
use dotrs::System::Text::Toml::{
    LeapSecondPolicy, TomlDateTime, TomlResult, TomlValue, TomlVersion,
};

fn as_datetime_example() -> TomlResult<Option<String>> {
    let dt = TomlDateTime::parse_with(
        "2026-12-21T14:15:30Z",
        TomlVersion::V1_0,
        LeapSecondPolicy::Allow,
    )?;
    let value = TomlValue::from(dt);
    Ok(value.as_datetime().map(TomlDateTime::to_rfc3339))
}
```

## as_array
[仕様を見る](../../docs/System.Text.Toml/TomlValue.md#as_array)

```rust
use alloc::vec;
use dotrs::System::Text::Toml::TomlValue;

fn as_array_example() -> Option<i64> {
    let value = TomlValue::from(vec![TomlValue::from(10i64), TomlValue::from(20i64)]);
    value
        .as_array()
        .and_then(|items| items.get(1))
        .and_then(TomlValue::as_integer)
}
```

## as_array_mut
[仕様を見る](../../docs/System.Text.Toml/TomlValue.md#as_array_mut)

```rust
use alloc::vec;
use dotrs::System::Text::Toml::TomlValue;

fn as_array_mut_example() -> usize {
    let mut value = TomlValue::from(vec![TomlValue::from("alpha")]);
    if let Some(items) = value.as_array_mut() {
        items.push(TomlValue::from("beta"));
    }
    value.as_array().map_or(0, |items| items.len())
}
```

## as_table
[仕様を見る](../../docs/System.Text.Toml/TomlValue.md#as_table)

```rust
use dotrs::System::Text::Toml::{TomlTable, TomlValue};

fn as_table_example() -> Option<&'static str> {
    let mut tbl = TomlTable::new();
    tbl.insert("role", "worker");
    let value = TomlValue::from(tbl);
    if value.as_table().and_then(|t| t.get("role")).and_then(TomlValue::as_str) == Some("worker") {
        Some("worker")
    } else {
        None
    }
}
```

## as_table_mut
[仕様を見る](../../docs/System.Text.Toml/TomlValue.md#as_table_mut)

```rust
use dotrs::System::Text::Toml::{TomlTable, TomlValue};

fn as_table_mut_example() -> Option<i64> {
    let mut value = TomlValue::from(TomlTable::new());
    if let Some(tbl) = value.as_table_mut() {
        tbl.insert("port", 8080i64);
    }
    value.get("port").and_then(TomlValue::as_integer)
}
```

## is_str
[仕様を見る](../../docs/System.Text.Toml/TomlValue.md#is_str)

```rust
use dotrs::System::Text::Toml::TomlValue;

fn is_str_example() -> bool {
    let v = TomlValue::from("config");
    v.is_str()
}
```

## is_integer
[仕様を見る](../../docs/System.Text.Toml/TomlValue.md#is_integer)

```rust
use dotrs::System::Text::Toml::TomlValue;

fn is_integer_example() -> bool {
    const V: TomlValue = TomlValue::Integer(99);
    const RESULT: bool = V.is_integer();
    RESULT
}
```

## is_float
[仕様を見る](../../docs/System.Text.Toml/TomlValue.md#is_float)

```rust
use dotrs::System::Text::Toml::TomlValue;

fn is_float_example() -> bool {
    const V: TomlValue = TomlValue::Float(1.0);
    const RESULT: bool = V.is_float();
    RESULT
}
```

## is_bool
[仕様を見る](../../docs/System.Text.Toml/TomlValue.md#is_bool)

```rust
use dotrs::System::Text::Toml::TomlValue;

fn is_bool_example() -> bool {
    const V: TomlValue = TomlValue::Boolean(false);
    const RESULT: bool = V.is_bool();
    RESULT
}
```

## is_datetime
[仕様を見る](../../docs/System.Text.Toml/TomlValue.md#is_datetime)

```rust
use dotrs::System::DateOnly;
use dotrs::System::Text::Toml::TomlValue;

fn is_datetime_example() -> bool {
    if let Some(date) = DateOnly::from_ymd(2026, 12, 21) {
        let v = TomlValue::from(date);
        v.is_datetime()
    } else {
        false
    }
}
```

## is_array
[仕様を見る](../../docs/System.Text.Toml/TomlValue.md#is_array)

```rust
use alloc::vec;
use dotrs::System::Text::Toml::TomlValue;

fn is_array_example() -> bool {
    let v = TomlValue::from(vec![TomlValue::from(true)]);
    v.is_array()
}
```

## is_table
[仕様を見る](../../docs/System.Text.Toml/TomlValue.md#is_table)

```rust
use dotrs::System::Text::Toml::{TomlTable, TomlValue};

fn is_table_example() -> bool {
    let v = TomlValue::from(TomlTable::new());
    v.is_table()
}
```

## get
[仕様を見る](../../docs/System.Text.Toml/TomlValue.md#get)

```rust
use dotrs::System::Text::Toml::{TomlTable, TomlValue};

fn get_example() -> Option<i64> {
    let mut tbl = TomlTable::new();
    tbl.insert("retries", 3i64);
    let root = TomlValue::from(tbl);
    let scalar = TomlValue::from(3i64);
    if scalar.get("retries").is_none() {
        root.get("retries").and_then(TomlValue::as_integer)
    } else {
        None
    }
}
```

## get_path
[仕様を見る](../../docs/System.Text.Toml/TomlValue.md#get_path)

```rust
use dotrs::System::Text::Toml::{TomlResult, TomlTable, TomlValue};

fn get_path_example() -> TomlResult<bool> {
    let mut tbl = TomlTable::new();
    tbl.set_path("server.\"api.v1\".'host name'", "gateway.local")?;
    let root = TomlValue::from(tbl);
    let host = root
        .get_path("server.\"api.v1\".'host name'")
        .and_then(TomlValue::as_str);
    let invalid = root.get_path("server..bad");
    Ok(host == Some("gateway.local") && invalid.is_none())
}
```
