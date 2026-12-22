[サンプル集トップ](../index.md) > [System.Text.Yaml](./index.md) > YamlValue ｜ [仕様リファレンスへ戻る](../../docs/System.Text.Yaml/YamlValue.md)

# YamlValue コード例

`YamlValue` の全 40 公開メソッドおよび全 22 `From` 変換トレイトの、`#![no_std]` + `alloc`・Panic-Free なコード例です。

## from_conversions
[仕様を見る](../../docs/System.Text.Yaml/YamlValue.md#実装トレイト一覧)

```rust
use alloc::string::String;
use alloc::vec;
use dotrs::System::{DateOnly, OffsetDateTime, TimeOnly};
use dotrs::System::Text::Yaml::{
    YamlDateTime, YamlMapping, YamlResult, YamlTagged, YamlValue,
};

fn from_conversions_example() -> YamlResult<usize> {
    let mut map = YamlMapping::new();
    let _ = map.insert("env", "prod");

    let parsed_dt = YamlDateTime::parse("2026-12-21T14:15:30Z")?;
    let tagged = YamlTagged::new("!custom", YamlValue::from("payload"));

    let mut values = vec![
        YamlValue::from(true),
        YamlValue::from(1i8),
        YamlValue::from(2i16),
        YamlValue::from(3i32),
        YamlValue::from(4i64),
        YamlValue::from(5u8),
        YamlValue::from(6u16),
        YamlValue::from(7u32),
        YamlValue::from(u64::MAX),
        YamlValue::from(1.5f32),
        YamlValue::from(2.5f64),
        YamlValue::from("slice"),
        YamlValue::from(String::from("owned")),
        YamlValue::from(parsed_dt),
        YamlValue::from(vec![YamlValue::from(10i64)]),
        YamlValue::from(map),
        YamlValue::from(tagged),
    ];

    if let Some(odt) = OffsetDateTime::from_ymd_hms_nano_offset(2026, 12, 21, 14, 15, 30, 0, 540) {
        let utc = odt.to_utc();
        let jst = odt.to_jst();
        values.push(YamlValue::from(odt));
        values.push(YamlValue::from(utc));
        values.push(YamlValue::from(jst));
    }
    if let Some(date) = DateOnly::from_ymd(2026, 12, 21) {
        values.push(YamlValue::from(date));
    }
    if let Some(time) = TimeOnly::from_hms_nano(14, 15, 30, 0) {
        values.push(YamlValue::from(time));
    }

    Ok(values.len())
}
```

## kind
[仕様を見る](../../docs/System.Text.Yaml/YamlValue.md#kind)

```rust
use dotrs::System::Text::Yaml::{YamlValue, YamlValueKind};

fn kind_example() -> &'static str {
    const SAMPLE: YamlValue = YamlValue::UnsignedInteger(u64::MAX);
    const KIND: YamlValueKind = SAMPLE.kind();
    KIND.as_jp()
}
```

## structural_eq
[仕様を見る](../../docs/System.Text.Yaml/YamlValue.md#structural_eq)

```rust
use dotrs::System::Text::Yaml::{YamlMapping, YamlTagged, YamlValue};

fn structural_eq_example() -> bool {
    let nan_a = YamlValue::Float(f64::NAN);
    let nan_b = YamlValue::Float(-f64::NAN);
    let pos_zero = YamlValue::Float(0.0);
    let neg_zero = YamlValue::Float(-0.0);
    let int_ten = YamlValue::Integer(10);
    let uint_ten = YamlValue::UnsignedInteger(10);
    let int_one = YamlValue::Integer(1);
    let flt_one = YamlValue::Float(1.0);

    let mut m1 = YamlMapping::new();
    let _ = m1.insert("a", 1i64);
    let _ = m1.insert("b", f64::NAN);
    let _ = m1.insert("t", YamlTagged::new("!id", YamlValue::from("x")));

    let mut m2 = YamlMapping::new();
    let _ = m2.insert("t", YamlTagged::new("!id", YamlValue::from("x")));
    let _ = m2.insert("b", -f64::NAN);
    let _ = m2.insert("a", YamlValue::UnsignedInteger(1));

    // PartialEq (==) では NaN 同士および Integer/UnsignedInteger が false
    let partial_eq_diff = (nan_a != nan_b) && (int_ten != uint_ten);

    partial_eq_diff
        && nan_a.structural_eq(&nan_b)
        && pos_zero.structural_eq(&neg_zero)
        && int_ten.structural_eq(&uint_ten)
        && !int_one.structural_eq(&flt_one)
        && YamlValue::Mapping(m1).structural_eq(&YamlValue::Mapping(m2))
}
```

## is_null
[仕様を見る](../../docs/System.Text.Yaml/YamlValue.md#is_null)

```rust
use dotrs::System::Text::Yaml::YamlValue;

fn is_null_example() -> bool {
    const V: YamlValue = YamlValue::Null;
    const RESULT: bool = V.is_null();
    RESULT
}
```

## is_bool
[仕様を見る](../../docs/System.Text.Yaml/YamlValue.md#is_bool)

```rust
use dotrs::System::Text::Yaml::YamlValue;

fn is_bool_example() -> bool {
    const V: YamlValue = YamlValue::Boolean(true);
    const RESULT: bool = V.is_bool();
    RESULT
}
```

## is_integer
[仕様を見る](../../docs/System.Text.Yaml/YamlValue.md#is_integer)

```rust
use dotrs::System::Text::Yaml::YamlValue;

fn is_integer_example() -> bool {
    const SIGNED: YamlValue = YamlValue::Integer(-42);
    const UNSIGNED: YamlValue = YamlValue::UnsignedInteger(u64::MAX);
    const R1: bool = SIGNED.is_integer();
    const R2: bool = !UNSIGNED.is_integer();
    R1 && R2
}
```

## is_u64
[仕様を見る](../../docs/System.Text.Yaml/YamlValue.md#is_u64)

```rust
use dotrs::System::Text::Yaml::YamlValue;

fn is_u64_example() -> bool {
    const UNSIGNED: YamlValue = YamlValue::UnsignedInteger(u64::MAX);
    const SMALL: YamlValue = YamlValue::Integer(10);
    const R1: bool = UNSIGNED.is_u64();
    const R2: bool = !SMALL.is_u64();
    R1 && R2
}
```

## is_float
[仕様を見る](../../docs/System.Text.Yaml/YamlValue.md#is_float)

```rust
use dotrs::System::Text::Yaml::YamlValue;

fn is_float_example() -> bool {
    const V: YamlValue = YamlValue::Float(3.5);
    const RESULT: bool = V.is_float();
    RESULT
}
```

## is_str
[仕様を見る](../../docs/System.Text.Yaml/YamlValue.md#is_str)

```rust
use dotrs::System::Text::Yaml::YamlValue;

fn is_str_example() -> bool {
    let v = YamlValue::from("NO");
    v.is_str()
}
```

## is_datetime
[仕様を見る](../../docs/System.Text.Yaml/YamlValue.md#is_datetime)

```rust
use dotrs::System::DateOnly;
use dotrs::System::Text::Yaml::YamlValue;

fn is_datetime_example() -> bool {
    if let Some(date) = DateOnly::from_ymd(2026, 12, 21) {
        let v = YamlValue::from(date);
        v.is_datetime()
    } else {
        false
    }
}
```

## is_sequence
[仕様を見る](../../docs/System.Text.Yaml/YamlValue.md#is_sequence)

```rust
use alloc::vec;
use dotrs::System::Text::Yaml::YamlValue;

fn is_sequence_example() -> bool {
    let v = YamlValue::from(vec![YamlValue::from(1i64), YamlValue::from(2i64)]);
    v.is_sequence()
}
```

## is_mapping
[仕様を見る](../../docs/System.Text.Yaml/YamlValue.md#is_mapping)

```rust
use dotrs::System::Text::Yaml::{YamlMapping, YamlValue};

fn is_mapping_example() -> bool {
    let v = YamlValue::from(YamlMapping::new());
    v.is_mapping()
}
```

## is_tagged
[仕様を見る](../../docs/System.Text.Yaml/YamlValue.md#is_tagged)

```rust
use dotrs::System::Text::Yaml::{YamlTagged, YamlValue};

fn is_tagged_example() -> bool {
    let v = YamlValue::from(YamlTagged::new("!expr", YamlValue::from("1+1")));
    v.is_tagged()
}
```

## as_str
[仕様を見る](../../docs/System.Text.Yaml/YamlValue.md#as_str)

```rust
use dotrs::System::Text::Yaml::YamlValue;

fn as_str_example() -> bool {
    let text = YamlValue::from("hello");
    let num = YamlValue::from(123i64);
    text.as_str() == Some("hello") && num.as_str().is_none()
}
```

## as_bool
[仕様を見る](../../docs/System.Text.Yaml/YamlValue.md#as_bool)

```rust
use dotrs::System::Text::Yaml::YamlValue;

fn as_bool_example() -> bool {
    const FLAG: YamlValue = YamlValue::Boolean(false);
    const EXTRACTED: Option<bool> = FLAG.as_bool();
    EXTRACTED == Some(false)
}
```

## as_i64
[仕様を見る](../../docs/System.Text.Yaml/YamlValue.md#as_i64)

```rust
use dotrs::System::Text::Yaml::YamlValue;

fn as_i64_example() -> bool {
    const SIGNED: YamlValue = YamlValue::Integer(-128);
    const SMALL_UINT: YamlValue = YamlValue::UnsignedInteger(500);
    const BIG_UINT: YamlValue = YamlValue::UnsignedInteger(u64::MAX);
    const FLT: YamlValue = YamlValue::Float(1.0);

    SIGNED.as_i64() == Some(-128)
        && SMALL_UINT.as_i64() == Some(500)
        && BIG_UINT.as_i64().is_none()
        && FLT.as_i64().is_none()
}
```

## as_u64
[仕様を見る](../../docs/System.Text.Yaml/YamlValue.md#as_u64)

```rust
use dotrs::System::Text::Yaml::YamlValue;

fn as_u64_example() -> bool {
    const BIG_UINT: YamlValue = YamlValue::UnsignedInteger(u64::MAX);
    const POS_INT: YamlValue = YamlValue::Integer(42);
    const NEG_INT: YamlValue = YamlValue::Integer(-1);

    BIG_UINT.as_u64() == Some(u64::MAX)
        && POS_INT.as_u64() == Some(42)
        && NEG_INT.as_u64().is_none()
}
```

## as_f64
[仕様を見る](../../docs/System.Text.Yaml/YamlValue.md#as_f64)

```rust
use dotrs::System::Text::Yaml::YamlValue;

fn as_f64_example() -> bool {
    const FLT: YamlValue = YamlValue::Float(2.5);
    const INT: YamlValue = YamlValue::Integer(2);
    FLT.as_f64() == Some(2.5) && INT.as_f64().is_none()
}
```

## as_datetime
[仕様を見る](../../docs/System.Text.Yaml/YamlValue.md#as_datetime)

```rust
use alloc::string::String;
use dotrs::System::Text::Yaml::{YamlDateTime, YamlResult, YamlValue};

fn as_datetime_example() -> YamlResult<Option<String>> {
    let dt = YamlDateTime::parse("2026-12-21T14:15:30Z")?;
    let val = YamlValue::from(dt);
    let raw_str = YamlValue::from("2026-12-21T14:15:30Z");
    if raw_str.as_datetime().is_none() {
        Ok(val.as_datetime().map(YamlDateTime::to_rfc3339))
    } else {
        Ok(None)
    }
}
```

## parse_datetime
[仕様を見る](../../docs/System.Text.Yaml/YamlValue.md#parse_datetime)

```rust
use dotrs::System::Text::Yaml::{YamlErrorKind, YamlResult, YamlValue};

fn parse_datetime_example() -> YamlResult<bool> {
    let from_str_val = YamlValue::from("2026-12-21");
    let dt = from_str_val.parse_datetime()?;

    let already_dt = YamlValue::from(dt);
    let dt2 = already_dt.parse_datetime()?;

    let wrong_type = YamlValue::from(123i64);
    let is_mismatch = matches!(
        wrong_type.parse_datetime(),
        Err(ref e) if e.kind() == YamlErrorKind::TypeMismatch
    );

    Ok(dt == dt2 && is_mismatch)
}
```

## as_sequence
[仕様を見る](../../docs/System.Text.Yaml/YamlValue.md#as_sequence)

```rust
use alloc::vec;
use dotrs::System::Text::Yaml::YamlValue;

fn as_sequence_example() -> Option<i64> {
    let value = YamlValue::from(vec![YamlValue::from(10i64), YamlValue::from(20i64)]);
    value
        .as_sequence()
        .and_then(|items| items.get(1))
        .and_then(YamlValue::as_i64)
}
```

## as_sequence_mut
[仕様を見る](../../docs/System.Text.Yaml/YamlValue.md#as_sequence_mut)

```rust
use alloc::vec;
use dotrs::System::Text::Yaml::YamlValue;

fn as_sequence_mut_example() -> usize {
    let mut value = YamlValue::from(vec![YamlValue::from("alpha")]);
    if let Some(items) = value.as_sequence_mut() {
        items.push(YamlValue::from("beta"));
    }
    value.as_sequence().map_or(0, |items| items.len())
}
```

## as_mapping
[仕様を見る](../../docs/System.Text.Yaml/YamlValue.md#as_mapping)

```rust
use dotrs::System::Text::Yaml::{YamlMapping, YamlValue};

fn as_mapping_example() -> bool {
    let mut map = YamlMapping::new();
    let _ = map.insert("role", "worker");
    let value = YamlValue::from(map);
    value
        .as_mapping()
        .and_then(|m| m.get("role"))
        .and_then(YamlValue::as_str)
        == Some("worker")
}
```

## as_mapping_mut
[仕様を見る](../../docs/System.Text.Yaml/YamlValue.md#as_mapping_mut)

```rust
use dotrs::System::Text::Yaml::{YamlMapping, YamlValue};

fn as_mapping_mut_example() -> Option<i64> {
    let mut value = YamlValue::from(YamlMapping::new());
    if let Some(map) = value.as_mapping_mut() {
        let _ = map.insert("port", 8080i64);
    }
    value.get("port").and_then(YamlValue::as_i64)
}
```

## as_tagged
[仕様を見る](../../docs/System.Text.Yaml/YamlValue.md#as_tagged)

```rust
use dotrs::System::Text::Yaml::{YamlTagged, YamlValue};

fn as_tagged_example() -> bool {
    let value = YamlValue::from(YamlTagged::new("!secret", YamlValue::from("token")));
    value
        .as_tagged()
        .is_some_and(|t| t.tag == "!secret" && t.value.as_str() == Some("token"))
}
```

## as_tagged_mut
[仕様を見る](../../docs/System.Text.Yaml/YamlValue.md#as_tagged_mut)

```rust
use alloc::string::String;
use dotrs::System::Text::Yaml::{YamlTagged, YamlValue};

fn as_tagged_mut_example() -> bool {
    let mut value = YamlValue::from(YamlTagged::new("!v1", YamlValue::from(1i64)));
    if let Some(tagged) = value.as_tagged_mut() {
        tagged.tag = String::from("!v2");
        tagged.value = YamlValue::from(2i64);
    }
    value
        .as_tagged()
        .is_some_and(|t| t.tag == "!v2" && t.value.as_i64() == Some(2))
}
```

## get
[仕様を見る](../../docs/System.Text.Yaml/YamlValue.md#get)

```rust
use dotrs::System::Text::Yaml::{YamlMapping, YamlValue};

fn get_example() -> Option<i64> {
    let mut map = YamlMapping::new();
    let _ = map.insert("retries", 3i64);
    let root = YamlValue::from(map);
    let scalar = YamlValue::from(3i64);
    if scalar.get("retries").is_none() {
        root.get("retries").and_then(YamlValue::as_i64)
    } else {
        None
    }
}
```

## get_index
[仕様を見る](../../docs/System.Text.Yaml/YamlValue.md#get_index)

```rust
use alloc::vec;
use dotrs::System::Text::Yaml::YamlValue;

fn get_index_example() -> bool {
    let seq = YamlValue::from(vec![YamlValue::from("first"), YamlValue::from("second")]);
    seq.get_index(0).and_then(YamlValue::as_str) == Some("first")
        && seq.get_index(1).and_then(YamlValue::as_str) == Some("second")
        && seq.get_index(99).is_none()
}
```

## get_path
[仕様を見る](../../docs/System.Text.Yaml/YamlValue.md#get_path)

```rust
use dotrs::System::Text::Yaml;
use dotrs::System::Text::Yaml::{YamlResult, YamlValue};

fn get_path_example() -> YamlResult<bool> {
    let doc = Yaml::parse(
        "servers:\n  - host: api.local\n  - host: backup.local\n\"a.b\":\n  'c.d': ok\n",
    )?;
    let host = doc.get_path("servers.1.host").and_then(YamlValue::as_str);
    let escaped = doc.get_path("a\\.b.'c.d'").and_then(YamlValue::as_str);
    let invalid = doc.get_path("servers..host");
    Ok(host == Some("backup.local") && escaped == Some("ok") && invalid.is_none())
}
```

## get_path_mut
[仕様を見る](../../docs/System.Text.Yaml/YamlValue.md#get_path_mut)

```rust
use dotrs::System::Text::Yaml;
use dotrs::System::Text::Yaml::{YamlResult, YamlValue};

fn get_path_mut_example() -> YamlResult<bool> {
    let mut doc = Yaml::parse("servers:\n  - port: 8080\n")?;
    if let Some(slot) = doc.get_path_mut("servers.0.port") {
        *slot = YamlValue::from(8443i64);
    }
    Ok(doc.get_path_i64("servers.0.port") == Some(8443))
}
```

## get_path_segments
[仕様を見る](../../docs/System.Text.Yaml/YamlValue.md#get_path_segments)

```rust
use dotrs::System::Text::Yaml::{YamlMapping, YamlValue};

fn get_path_segments_example() -> bool {
    let mut inner = YamlMapping::new();
    let _ = inner.insert("key\"with'quote", "found");
    let mut root_map = YamlMapping::new();
    let _ = root_map.insert("a.b\\c", inner);
    let root = YamlValue::from(root_map);

    let hit = root
        .get_path_segments(&["a.b\\c", "key\"with'quote"])
        .and_then(YamlValue::as_str);
    let self_hit = root.get_path_segments(&[]).is_some();
    hit == Some("found") && self_hit
}
```

## get_path_str
[仕様を見る](../../docs/System.Text.Yaml/YamlValue.md#get_path_str)

```rust
use dotrs::System::Text::Yaml;
use dotrs::System::Text::Yaml::YamlResult;

fn get_path_str_example() -> YamlResult<bool> {
    let doc = Yaml::parse("service:\n  name: billing\n  country: NO\n")?;
    Ok(doc.get_path_str("service.name") == Some("billing")
        && doc.get_path_str("service.country") == Some("NO"))
}
```

## get_path_i64
[仕様を見る](../../docs/System.Text.Yaml/YamlValue.md#get_path_i64)

```rust
use dotrs::System::Text::Yaml;
use dotrs::System::Text::Yaml::YamlResult;

fn get_path_i64_example() -> YamlResult<bool> {
    let doc = Yaml::parse("limits:\n  retries: 5\n  huge: 18446744073709551615\n")?;
    Ok(doc.get_path_i64("limits.retries") == Some(5)
        && doc.get_path_i64("limits.huge").is_none())
}
```

## get_path_u64
[仕様を見る](../../docs/System.Text.Yaml/YamlValue.md#get_path_u64)

```rust
use dotrs::System::Text::Yaml;
use dotrs::System::Text::Yaml::YamlResult;

fn get_path_u64_example() -> YamlResult<bool> {
    let doc = Yaml::parse("limits:\n  count: 10\n  huge: 0xFFFFFFFFFFFFFFFF\n  neg: -1\n")?;
    Ok(doc.get_path_u64("limits.count") == Some(10)
        && doc.get_path_u64("limits.huge") == Some(u64::MAX)
        && doc.get_path_u64("limits.neg").is_none())
}
```

## get_path_f64
[仕様を見る](../../docs/System.Text.Yaml/YamlValue.md#get_path_f64)

```rust
use dotrs::System::Text::Yaml;
use dotrs::System::Text::Yaml::YamlResult;

fn get_path_f64_example() -> YamlResult<bool> {
    let doc = Yaml::parse("math:\n  ratio: 0.75\n  int_val: 1\n")?;
    Ok(doc.get_path_f64("math.ratio") == Some(0.75)
        && doc.get_path_f64("math.int_val").is_none())
}
```

## get_path_bool
[仕様を見る](../../docs/System.Text.Yaml/YamlValue.md#get_path_bool)

```rust
use dotrs::System::Text::Yaml;
use dotrs::System::Text::Yaml::YamlResult;

fn get_path_bool_example() -> YamlResult<bool> {
    let doc = Yaml::parse("flags:\n  enabled: true\n  label: yes\n")?;
    Ok(doc.get_path_bool("flags.enabled") == Some(true)
        && doc.get_path_bool("flags.label").is_none())
}
```

## get_path_datetime
[仕様を見る](../../docs/System.Text.Yaml/YamlValue.md#get_path_datetime)

```rust
use alloc::string::String;
use dotrs::System::Text::Yaml::{YamlDateTime, YamlMapping, YamlResult, YamlValue};

fn get_path_datetime_example() -> YamlResult<Option<String>> {
    let dt = YamlDateTime::parse("2026-12-21T14:15:30+09:00")?;
    let mut audit = YamlMapping::new();
    let _ = audit.insert("created_at", dt);
    let mut root_map = YamlMapping::new();
    let _ = root_map.insert("audit", audit);
    let root = YamlValue::from(root_map);
    Ok(root
        .get_path_datetime("audit.created_at")
        .map(YamlDateTime::to_rfc3339))
}
```

## get_path_sequence
[仕様を見る](../../docs/System.Text.Yaml/YamlValue.md#get_path_sequence)

```rust
use dotrs::System::Text::Yaml;
use dotrs::System::Text::Yaml::YamlResult;

fn get_path_sequence_example() -> YamlResult<usize> {
    let doc = Yaml::parse("app:\n  tags:\n    - web\n    - api\n")?;
    Ok(doc.get_path_sequence("app.tags").map_or(0, |s| s.len()))
}
```

## get_path_mapping
[仕様を見る](../../docs/System.Text.Yaml/YamlValue.md#get_path_mapping)

```rust
use dotrs::System::Text::Yaml;
use dotrs::System::Text::Yaml::YamlResult;

fn get_path_mapping_example() -> YamlResult<bool> {
    let doc = Yaml::parse("db:\n  primary:\n    host: db1.local\n")?;
    Ok(doc
        .get_path_mapping("db.primary")
        .and_then(|m| m.get_str("host"))
        == Some("db1.local"))
}
```

## set_path
[仕様を見る](../../docs/System.Text.Yaml/YamlValue.md#set_path)

```rust
use alloc::vec;
use dotrs::System::Text::Yaml::{YamlErrorKind, YamlMapping, YamlResult, YamlValue};

fn set_path_example() -> YamlResult<bool> {
    let mut root = YamlValue::from(YamlMapping::new());
    // 途中の未定義マッピングを自動生成して設定
    root.set_path("server.\"api.v1\".port", 8080i64)?;
    root.set_path("items", vec![YamlValue::from("old")])?;
    // 既存シーケンス要素の上書き
    root.set_path("items.0", "new")?;

    let oob_err = matches!(
        root.set_path("items.5", "bad"),
        Err(ref e) if e.kind() == YamlErrorKind::KeyNotFound
    );
    let invalid_err = matches!(
        root.set_path("server..port", 1i64),
        Err(ref e) if e.kind() == YamlErrorKind::InvalidPath
    );

    Ok(root.get_path_i64("server.\"api.v1\".port") == Some(8080)
        && root.get_path_str("items.0") == Some("new")
        && oob_err
        && invalid_err)
}
```

## remove_path
[仕様を見る](../../docs/System.Text.Yaml/YamlValue.md#remove_path)

```rust
use dotrs::System::Text::Yaml;
use dotrs::System::Text::Yaml::{YamlErrorKind, YamlResult, YamlValue};

fn remove_path_example() -> YamlResult<bool> {
    let mut doc = Yaml::parse("app:\n  mode: debug\n  items:\n    - first\n    - second\n")?;
    let removed_mode = doc.remove_path("app.mode")?;
    let removed_item = doc.remove_path("app.items.0")?;
    let missing = doc.remove_path("app.nonexistent")?;
    let invalid_err = matches!(
        doc.remove_path("app."),
        Err(ref e) if e.kind() == YamlErrorKind::InvalidPath
    );

    Ok(removed_mode.as_ref().and_then(YamlValue::as_str) == Some("debug")
        && removed_item.as_ref().and_then(YamlValue::as_str) == Some("first")
        && doc.get_path_str("app.items.0") == Some("second")
        && missing.is_none()
        && invalid_err)
}
```
