[サンプル集トップ](../index.md) > [System.Text.Yaml](./index.md) > YamlMapping ｜ [仕様リファレンスへ戻る](../../docs/System.Text.Yaml/YamlMapping.md)

# YamlMapping コード例

`YamlMapping` の全 45 公開メソッド（`mapping.rs` の 32 件＋`path.rs` の 13 件）および実装トレイト群の、`#![no_std]` + `alloc`・Panic-Free なコード例です。

## trait_usage
[仕様を見る](../../docs/System.Text.Yaml/YamlMapping.md#実装トレイト一覧)

```rust
use alloc::format;
use alloc::vec;
use alloc::vec::Vec;
use dotrs::System::Text::Yaml::{FromYaml, ToYaml, YamlMapping, YamlResult, YamlValue};

fn trait_usage_example() -> YamlResult<bool> {
    // FromIterator<(YamlValue, YamlValue)> で定義順・非文字列キーを保持して構築
    let map: YamlMapping = vec![
        (YamlValue::from("first"), YamlValue::from(1i64)),
        (YamlValue::Integer(404), YamlValue::from("Not Found")),
        (YamlValue::from("second"), YamlValue::from(2i64)),
    ]
    .into_iter()
    .collect();

    // IntoIterator for &YamlMapping（定義順の参照走査）
    let mut count = 0usize;
    for (_k, _v) in &map {
        count = count.saturating_add(1);
    }

    // PartialEq はキー順序非依存
    let mut reordered = YamlMapping::new();
    let _ = reordered.insert("second", 2i64);
    let _ = reordered.insert_key(YamlValue::Integer(404), YamlValue::from("Not Found"));
    let _ = reordered.insert("first", 1i64);
    let eq_ok = map == reordered;

    // Debug は定義順マップ形式
    let debug_text = format!("{map:?}");

    // Default / Clone
    let empty = YamlMapping::default();
    let cloned = map.clone();

    // ToYaml / FromYaml / From<YamlMapping> for YamlValue
    let as_yaml = cloned.to_yaml();
    let restored = YamlMapping::from_yaml(&as_yaml)?;
    let wrapped: YamlValue = restored.into();

    // IntoIterator for YamlMapping（所有権消費）
    let owned_pairs: Vec<(YamlValue, YamlValue)> = map.into_iter().collect();

    Ok(count == 3
        && eq_ok
        && debug_text.contains("first")
        && empty.is_empty()
        && wrapped.is_mapping()
        && owned_pairs.len() == 3)
}
```

## new
[仕様を見る](../../docs/System.Text.Yaml/YamlMapping.md#new)

```rust
use dotrs::System::Text::Yaml::YamlMapping;

fn new_example() -> bool {
    let map = YamlMapping::new();
    map.is_empty() && map.len() == 0
}
```

## with_capacity
[仕様を見る](../../docs/System.Text.Yaml/YamlMapping.md#with_capacity)

```rust
use dotrs::System::Text::Yaml::YamlMapping;

fn with_capacity_example() -> usize {
    let mut map = YamlMapping::with_capacity(4);
    let _ = map.insert("host", "127.0.0.1");
    let _ = map.insert("port", 8080i64);
    map.len()
}
```

## len
[仕様を見る](../../docs/System.Text.Yaml/YamlMapping.md#len)

```rust
use dotrs::System::Text::Yaml::{YamlMapping, YamlValue};

fn len_example() -> usize {
    let mut map = YamlMapping::new();
    let _ = map.insert("name", "api");
    let _ = map.insert_key(YamlValue::Integer(200), YamlValue::from("OK"));
    map.len()
}
```

## is_empty
[仕様を見る](../../docs/System.Text.Yaml/YamlMapping.md#is_empty)

```rust
use dotrs::System::Text::Yaml::YamlMapping;

fn is_empty_example() -> bool {
    let map = YamlMapping::new();
    map.is_empty()
}
```

## clear
[仕様を見る](../../docs/System.Text.Yaml/YamlMapping.md#clear)

```rust
use dotrs::System::Text::Yaml::YamlMapping;

fn clear_example() -> bool {
    let mut map = YamlMapping::new();
    let _ = map.insert("temp", true);
    map.clear();
    map.is_empty() && !map.contains_key("temp")
}
```

## entries
[仕様を見る](../../docs/System.Text.Yaml/YamlMapping.md#entries)

```rust
use dotrs::System::Text::Yaml::{YamlMapping, YamlValue};

fn entries_example() -> bool {
    let mut map = YamlMapping::new();
    let _ = map.insert("z", 1i64);
    let _ = map.insert("a", 2i64);
    let _ = map.insert("m", 3i64);
    let slice = map.entries();
    slice.first().and_then(|(k, _)| k.as_str()) == Some("z")
        && slice.get(1).and_then(|(k, _)| k.as_str()) == Some("a")
        && slice.get(2).and_then(|(k, _)| k.as_str()) == Some("m")
        && slice.first().and_then(|(_, v)| YamlValue::as_i64(v)) == Some(1)
}
```

## iter
[仕様を見る](../../docs/System.Text.Yaml/YamlMapping.md#iter)

```rust
use alloc::vec::Vec;
use dotrs::System::Text::Yaml::YamlMapping;

fn iter_example() -> Vec<i64> {
    let mut map = YamlMapping::new();
    let _ = map.insert("first", 10i64);
    let _ = map.insert("second", 20i64);
    map.iter()
        .filter_map(|(_k, v)| v.as_i64())
        .collect()
}
```

## iter_mut
[仕様を見る](../../docs/System.Text.Yaml/YamlMapping.md#iter_mut)

```rust
use dotrs::System::Text::Yaml::{YamlMapping, YamlValue};

fn iter_mut_example() -> Option<i64> {
    let mut map = YamlMapping::new();
    let _ = map.insert("retries", 2i64);
    // キーは書き換えず値のみを更新する
    for (_k, v) in map.iter_mut() {
        if let Some(n) = v.as_i64() {
            *v = YamlValue::Integer(n.saturating_add(1));
        }
    }
    map.get_i64("retries")
}
```

## keys
[仕様を見る](../../docs/System.Text.Yaml/YamlMapping.md#keys)

```rust
use alloc::vec::Vec;
use dotrs::System::Text::Yaml::{YamlMapping, YamlValue};

fn keys_example() -> Vec<&'static str> {
    let mut map = YamlMapping::new();
    let _ = map.insert("alpha", 1i64);
    let _ = map.insert("beta", 2i64);
    let _ = map.insert_key(YamlValue::Boolean(true), YamlValue::from("flag"));
    map.keys()
        .filter_map(|k| match k.as_str() {
            Some("alpha") => Some("alpha"),
            Some("beta") => Some("beta"),
            _ => None,
        })
        .collect()
}
```

## values
[仕様を見る](../../docs/System.Text.Yaml/YamlMapping.md#values)

```rust
use dotrs::System::Text::Yaml::YamlMapping;

fn values_example() -> i64 {
    let mut map = YamlMapping::new();
    let _ = map.insert("a", 10i64);
    let _ = map.insert("b", 25i64);
    map.values()
        .filter_map(|v| v.as_i64())
        .fold(0i64, |acc, n| acc.saturating_add(n))
}
```

## contains_key
[仕様を見る](../../docs/System.Text.Yaml/YamlMapping.md#contains_key)

```rust
use dotrs::System::Text::Yaml::YamlMapping;

fn contains_key_example() -> (bool, bool) {
    let mut map = YamlMapping::new();
    let _ = map.insert("enabled", true);
    (map.contains_key("enabled"), map.contains_key("missing"))
}
```

## get
[仕様を見る](../../docs/System.Text.Yaml/YamlMapping.md#get)

```rust
use dotrs::System::Text::Yaml::{YamlMapping, YamlValue};

fn get_example() -> Option<&'static str> {
    let mut map = YamlMapping::new();
    let _ = map.insert("env", "production");
    match map.get("env") {
        Some(YamlValue::String(s)) if s == "production" => Some("production"),
        _ => None,
    }
}
```

## try_get
[仕様を見る](../../docs/System.Text.Yaml/YamlMapping.md#try_get)

```rust
use dotrs::System::Text::Yaml::{YamlErrorKind, YamlMapping};

fn try_get_example() -> (bool, bool) {
    let mut map = YamlMapping::new();
    let _ = map.insert("host", "localhost");
    let found = map.try_get("host").is_ok();
    let missing = matches!(
        map.try_get("port"),
        Err(err) if err.kind() == YamlErrorKind::KeyNotFound && err.key_path() == Some("port")
    );
    (found, missing)
}
```

## get_mut
[仕様を見る](../../docs/System.Text.Yaml/YamlMapping.md#get_mut)

```rust
use dotrs::System::Text::Yaml::{YamlMapping, YamlValue};

fn get_mut_example() -> Option<i64> {
    let mut map = YamlMapping::new();
    let _ = map.insert("timeout", 30i64);
    if let Some(slot) = map.get_mut("timeout") {
        *slot = YamlValue::Integer(60);
    }
    map.get_i64("timeout")
}
```

## get_str
[仕様を見る](../../docs/System.Text.Yaml/YamlMapping.md#get_str)

```rust
use dotrs::System::Text::Yaml::YamlMapping;

fn get_str_example() -> bool {
    let mut map = YamlMapping::new();
    let _ = map.insert("service", "gateway");
    map.get_str("service") == Some("gateway") && map.get_str("none").is_none()
}
```

## get_i64
[仕様を見る](../../docs/System.Text.Yaml/YamlMapping.md#get_i64)

```rust
use dotrs::System::Text::Yaml::{YamlMapping, YamlValue};

fn get_i64_example() -> (Option<i64>, Option<i64>, Option<i64>) {
    let mut map = YamlMapping::new();
    let _ = map.insert("signed", -42i64);
    let _ = map.insert("small_unsigned", YamlValue::UnsignedInteger(100));
    let _ = map.insert("too_big", YamlValue::UnsignedInteger(u64::MAX));
    (
        map.get_i64("signed"),
        map.get_i64("small_unsigned"),
        map.get_i64("too_big"),
    )
}
```

## get_u64
[仕様を見る](../../docs/System.Text.Yaml/YamlMapping.md#get_u64)

```rust
use dotrs::System::Text::Yaml::{YamlMapping, YamlValue};

fn get_u64_example() -> (Option<u64>, Option<u64>, Option<u64>) {
    let mut map = YamlMapping::new();
    let _ = map.insert("max", YamlValue::UnsignedInteger(u64::MAX));
    let _ = map.insert("positive", 7i64);
    let _ = map.insert("negative", -1i64);
    (
        map.get_u64("max"),
        map.get_u64("positive"),
        map.get_u64("negative"),
    )
}
```

## get_f64
[仕様を見る](../../docs/System.Text.Yaml/YamlMapping.md#get_f64)

```rust
use dotrs::System::Text::Yaml::YamlMapping;

fn get_f64_example() -> (Option<f64>, Option<f64>) {
    let mut map = YamlMapping::new();
    let _ = map.insert("ratio", 0.75f64);
    // 整数からの暗黙変換は行われないため None になる
    let _ = map.insert("count", 3i64);
    (map.get_f64("ratio"), map.get_f64("count"))
}
```

## get_bool
[仕様を見る](../../docs/System.Text.Yaml/YamlMapping.md#get_bool)

```rust
use dotrs::System::Text::Yaml::YamlMapping;

fn get_bool_example() -> Option<bool> {
    let mut map = YamlMapping::new();
    let _ = map.insert("debug", false);
    map.get_bool("debug")
}
```

## get_datetime
[仕様を見る](../../docs/System.Text.Yaml/YamlMapping.md#get_datetime)

```rust
use dotrs::System::Text::Yaml::{YamlDate, YamlDateTime, YamlMapping, YamlResult};

fn get_datetime_example() -> YamlResult<bool> {
    let date = YamlDate::create(2026, 4, 1)?;
    let mut map = YamlMapping::new();
    let _ = map.insert("release", YamlDateTime::LocalDate(date));
    Ok(matches!(
        map.get_datetime("release"),
        Some(YamlDateTime::LocalDate(d)) if d.year == 2026 && d.month == 4 && d.day == 1
    ))
}
```

## get_sequence
[仕様を見る](../../docs/System.Text.Yaml/YamlMapping.md#get_sequence)

```rust
use alloc::vec;
use dotrs::System::Text::Yaml::{YamlMapping, YamlValue};

fn get_sequence_example() -> Option<i64> {
    let mut map = YamlMapping::new();
    let _ = map.insert(
        "ports",
        vec![YamlValue::from(80i64), YamlValue::from(443i64)],
    );
    map.get_sequence("ports")
        .and_then(|seq| seq.get(1))
        .and_then(YamlValue::as_i64)
}
```

## get_mapping
[仕様を見る](../../docs/System.Text.Yaml/YamlMapping.md#get_mapping)

```rust
use dotrs::System::Text::Yaml::YamlMapping;

fn get_mapping_example() -> Option<i64> {
    let mut db = YamlMapping::new();
    let _ = db.insert("port", 5432i64);
    let mut root = YamlMapping::new();
    let _ = root.insert("database", db);
    root.get_mapping("database").and_then(|m| m.get_i64("port"))
}
```

## insert
[仕様を見る](../../docs/System.Text.Yaml/YamlMapping.md#insert)

```rust
use dotrs::System::Text::Yaml::{YamlMapping, YamlValue};

fn insert_example() -> (Option<YamlValue>, Option<YamlValue>, bool) {
    let mut map = YamlMapping::new();
    let first = map.insert("port", 8080i64);
    let _ = map.insert("host", "localhost");
    // 既存キーの上書きは元の位置（先頭）を保持したまま旧値を返す
    let replaced = map.insert("port", 9090i64);
    let kept_order = map.get_at(0).and_then(|(k, _)| k.as_str()) == Some("port");
    (first, replaced, kept_order)
}
```

## remove
[仕様を見る](../../docs/System.Text.Yaml/YamlMapping.md#remove)

```rust
use dotrs::System::Text::Yaml::YamlMapping;

fn remove_example() -> bool {
    let mut map = YamlMapping::new();
    let _ = map.insert("a", 1i64);
    let _ = map.insert("b", 2i64);
    let _ = map.insert("c", 3i64);
    let removed = map.remove("b").and_then(|v| v.as_i64());
    removed == Some(2)
        && map.get_at(0).and_then(|(k, _)| k.as_str()) == Some("a")
        && map.get_at(1).and_then(|(k, _)| k.as_str()) == Some("c")
        && map.get_i64("c") == Some(3)
}
```

## contains_yaml_key
[仕様を見る](../../docs/System.Text.Yaml/YamlMapping.md#contains_yaml_key)

```rust
use alloc::vec;
use dotrs::System::Text::Yaml::{YamlMapping, YamlValue};

fn contains_yaml_key_example() -> (bool, bool) {
    let mut map = YamlMapping::new();
    let composite = YamlValue::Sequence(vec![YamlValue::from(1i64), YamlValue::from(2i64)]);
    let _ = map.insert_key(composite.clone(), YamlValue::from("pair"));
    (
        map.contains_yaml_key(&composite),
        map.contains_yaml_key(&YamlValue::Integer(404)),
    )
}
```

## get_by_key
[仕様を見る](../../docs/System.Text.Yaml/YamlMapping.md#get_by_key)

```rust
use dotrs::System::Text::Yaml::{YamlMapping, YamlValue};

fn get_by_key_example() -> bool {
    let mut map = YamlMapping::new();
    let _ = map.insert_key(YamlValue::Integer(404), YamlValue::from("Not Found"));
    let _ = map.insert_key(YamlValue::Boolean(true), YamlValue::from("yes_label"));
    // 非負整数キーは structural_eq により UnsignedInteger とも一致
    map.get_by_key(&YamlValue::UnsignedInteger(404))
        .and_then(YamlValue::as_str)
        == Some("Not Found")
        && map
            .get_by_key(&YamlValue::Boolean(true))
            .and_then(YamlValue::as_str)
            == Some("yes_label")
}
```

## get_by_key_mut
[仕様を見る](../../docs/System.Text.Yaml/YamlMapping.md#get_by_key_mut)

```rust
use dotrs::System::Text::Yaml::{YamlMapping, YamlValue};

fn get_by_key_mut_example() -> bool {
    let mut map = YamlMapping::new();
    let _ = map.insert_key(YamlValue::Integer(200), YamlValue::from("OK"));
    if let Some(slot) = map.get_by_key_mut(&YamlValue::Integer(200)) {
        *slot = YamlValue::from("Updated");
    }
    map.get_by_key(&YamlValue::Integer(200))
        .and_then(YamlValue::as_str)
        == Some("Updated")
}
```

## insert_key
[仕様を見る](../../docs/System.Text.Yaml/YamlMapping.md#insert_key)

```rust
use alloc::vec;
use dotrs::System::Text::Yaml::{YamlMapping, YamlValue};

fn insert_key_example() -> bool {
    let mut map = YamlMapping::new();
    let seq_key = YamlValue::Sequence(vec![YamlValue::from("a"), YamlValue::from("b")]);
    let first = map.insert_key(seq_key.clone(), YamlValue::from("v1"));
    let _ = map.insert_key(YamlValue::from("next"), YamlValue::from("v2"));
    // 既存キーの上書きは元のキー・挿入位置を保持して旧値を返す
    let replaced = map.insert_key(seq_key.clone(), YamlValue::from("v1_updated"));
    first.is_none()
        && replaced.and_then(|v| v.as_str().map(|s| s == "v1")) == Some(true)
        && map.get_at(0).is_some_and(|(k, _)| k.structural_eq(&seq_key))
}
```

## remove_by_key
[仕様を見る](../../docs/System.Text.Yaml/YamlMapping.md#remove_by_key)

```rust
use dotrs::System::Text::Yaml::{YamlMapping, YamlValue};

fn remove_by_key_example() -> bool {
    let mut map = YamlMapping::new();
    let _ = map.insert_key(YamlValue::Integer(1), YamlValue::from("one"));
    let _ = map.insert("two", 2i64);
    let removed = map.remove_by_key(&YamlValue::Integer(1));
    removed.is_some() && map.len() == 1 && map.get_i64("two") == Some(2)
}
```

## get_at
[仕様を見る](../../docs/System.Text.Yaml/YamlMapping.md#get_at)

```rust
use dotrs::System::Text::Yaml::{YamlMapping, YamlValue};

fn get_at_example() -> bool {
    let mut map = YamlMapping::new();
    let _ = map.insert("first", 10i64);
    let _ = map.insert("second", 20i64);
    let first_ok = matches!(
        map.get_at(0),
        Some((k, v)) if k.as_str() == Some("first") && YamlValue::as_i64(v) == Some(10)
    );
    first_ok && map.get_at(99).is_none()
}
```

## structural_eq
[仕様を見る](../../docs/System.Text.Yaml/YamlMapping.md#structural_eq)

```rust
use dotrs::System::Text::Yaml::{YamlMapping, YamlValue};

fn structural_eq_example() -> bool {
    let mut left = YamlMapping::new();
    let _ = left.insert("score", YamlValue::Float(f64::NAN));
    let _ = left.insert("count", YamlValue::Integer(10));

    let mut right = YamlMapping::new();
    let _ = right.insert("count", YamlValue::UnsignedInteger(10));
    let _ = right.insert("score", YamlValue::Float(f64::NAN));

    // PartialEq では false だが、structural_eq では順序非依存かつ NaN/非負整数も含め一致
    left != right && left.structural_eq(&right)
}
```

## exact_order_eq
[仕様を見る](../../docs/System.Text.Yaml/YamlMapping.md#exact_order_eq)

```rust
use dotrs::System::Text::Yaml::YamlMapping;

fn exact_order_eq_example() -> (bool, bool) {
    let mut a = YamlMapping::new();
    let _ = a.insert("x", 1i64);
    let _ = a.insert("y", 2i64);

    let mut same_order = YamlMapping::new();
    let _ = same_order.insert("x", 1i64);
    let _ = same_order.insert("y", 2i64);

    let mut diff_order = YamlMapping::new();
    let _ = diff_order.insert("y", 2i64);
    let _ = diff_order.insert("x", 1i64);

    (a.exact_order_eq(&same_order), a.exact_order_eq(&diff_order))
}
```

## get_path
[仕様を見る](../../docs/System.Text.Yaml/YamlMapping.md#get_path)

```rust
use dotrs::System::Text::Yaml;
use dotrs::System::Text::Yaml::YamlResult;

fn get_path_example() -> YamlResult<bool> {
    let doc = Yaml::parse("servers:\n  - host: 127.0.0.1\n    port: 8080\n")?;
    let Some(root) = doc.as_mapping() else {
        return Ok(false);
    };
    let port = root.get_path("servers.0.port").and_then(|v| v.as_i64());
    let missing = root.get_path("servers.9.port");
    Ok(port == Some(8080) && missing.is_none())
}
```

## get_path_mut
[仕様を見る](../../docs/System.Text.Yaml/YamlMapping.md#get_path_mut)

```rust
use dotrs::System::Text::Yaml;
use dotrs::System::Text::Yaml::{YamlResult, YamlValue};

fn get_path_mut_example() -> YamlResult<Option<i64>> {
    let mut doc = Yaml::parse("servers:\n  - port: 8080\n")?;
    let Some(root) = doc.as_mapping_mut() else {
        return Ok(None);
    };
    if let Some(slot) = root.get_path_mut("servers.0.port") {
        *slot = YamlValue::Integer(8443);
    }
    Ok(root.get_path_i64("servers.0.port"))
}
```

## get_path_segments
[仕様を見る](../../docs/System.Text.Yaml/YamlMapping.md#get_path_segments)

```rust
use dotrs::System::Text::Yaml::YamlMapping;

fn get_path_segments_example() -> bool {
    let mut inner = YamlMapping::new();
    let _ = inner.insert("host.name", "api.local");
    let mut root = YamlMapping::new();
    let _ = root.insert("v1.0", inner);
    root.get_path_segments(&["v1.0", "host.name"])
        .and_then(|v| v.as_str())
        == Some("api.local")
}
```

## get_path_str
[仕様を見る](../../docs/System.Text.Yaml/YamlMapping.md#get_path_str)

```rust
use dotrs::System::Text::Yaml;
use dotrs::System::Text::Yaml::YamlResult;

fn get_path_str_example() -> YamlResult<bool> {
    let doc = Yaml::parse("servers:\n  \"api.v1\":\n    host: example.local\n")?;
    let Some(root) = doc.as_mapping() else {
        return Ok(false);
    };
    Ok(root.get_path_str("servers.\"api.v1\".host") == Some("example.local"))
}
```

## get_path_i64
[仕様を見る](../../docs/System.Text.Yaml/YamlMapping.md#get_path_i64)

```rust
use dotrs::System::Text::Yaml;
use dotrs::System::Text::Yaml::YamlResult;

fn get_path_i64_example() -> YamlResult<Option<i64>> {
    let doc = Yaml::parse("http:\n  port: 8080\n")?;
    Ok(doc.as_mapping().and_then(|m| m.get_path_i64("http.port")))
}
```

## get_path_u64
[仕様を見る](../../docs/System.Text.Yaml/YamlMapping.md#get_path_u64)

```rust
use dotrs::System::Text::Yaml::{YamlMapping, YamlValue};

fn get_path_u64_example() -> Option<u64> {
    let mut limits = YamlMapping::new();
    let _ = limits.insert("max_bytes", YamlValue::UnsignedInteger(u64::MAX));
    let mut root = YamlMapping::new();
    let _ = root.insert("limits", limits);
    root.get_path_u64("limits.max_bytes")
}
```

## get_path_f64
[仕様を見る](../../docs/System.Text.Yaml/YamlMapping.md#get_path_f64)

```rust
use dotrs::System::Text::Yaml;
use dotrs::System::Text::Yaml::YamlResult;

fn get_path_f64_example() -> YamlResult<Option<f64>> {
    let doc = Yaml::parse("metrics:\n  threshold: 0.95\n")?;
    Ok(doc
        .as_mapping()
        .and_then(|m| m.get_path_f64("metrics.threshold")))
}
```

## get_path_bool
[仕様を見る](../../docs/System.Text.Yaml/YamlMapping.md#get_path_bool)

```rust
use dotrs::System::Text::Yaml;
use dotrs::System::Text::Yaml::YamlResult;

fn get_path_bool_example() -> YamlResult<Option<bool>> {
    let doc = Yaml::parse("feature:\n  enabled: true\n")?;
    Ok(doc
        .as_mapping()
        .and_then(|m| m.get_path_bool("feature.enabled")))
}
```

## get_path_datetime
[仕様を見る](../../docs/System.Text.Yaml/YamlMapping.md#get_path_datetime)

```rust
use dotrs::System::Text::Yaml::{YamlDateTime, YamlMapping, YamlResult};

fn get_path_datetime_example() -> YamlResult<bool> {
    let dt = YamlDateTime::parse("2026-04-01T12:30:00Z")?;
    let mut root = YamlMapping::new();
    root.set_path("schedule.start", dt)?;
    Ok(matches!(
        root.get_path_datetime("schedule.start"),
        Some(YamlDateTime::OffsetDateTime { .. })
    ))
}
```

## get_path_sequence
[仕様を見る](../../docs/System.Text.Yaml/YamlMapping.md#get_path_sequence)

```rust
use dotrs::System::Text::Yaml;
use dotrs::System::Text::Yaml::YamlResult;

fn get_path_sequence_example() -> YamlResult<usize> {
    let doc = Yaml::parse("app:\n  tags:\n    - web\n    - api\n")?;
    Ok(doc
        .as_mapping()
        .and_then(|m| m.get_path_sequence("app.tags"))
        .map_or(0, |s| s.len()))
}
```

## get_path_mapping
[仕様を見る](../../docs/System.Text.Yaml/YamlMapping.md#get_path_mapping)

```rust
use dotrs::System::Text::Yaml;
use dotrs::System::Text::Yaml::YamlResult;

fn get_path_mapping_example() -> YamlResult<bool> {
    let doc = Yaml::parse("services:\n  auth:\n    enabled: true\n")?;
    Ok(doc
        .as_mapping()
        .and_then(|m| m.get_path_mapping("services.auth"))
        .and_then(|m| m.get_bool("enabled"))
        == Some(true))
}
```

## set_path
[仕様を見る](../../docs/System.Text.Yaml/YamlMapping.md#set_path)

```rust
use dotrs::System::Text::Yaml::{YamlErrorKind, YamlMapping, YamlResult};

fn set_path_example() -> YamlResult<bool> {
    let mut root = YamlMapping::new();
    // 途中の未定義マッピング（server / tls）を自動生成する
    root.set_path("server.tls.enabled", true)?;
    root.set_path("server.\"api.v1\".port", 8443i64)?;
    // 末尾ドットなどの不正パスは InvalidPath エラーになる
    let invalid = matches!(
        root.set_path("server.", 1i64),
        Err(err) if err.kind() == YamlErrorKind::InvalidPath
    );
    Ok(root.get_path_bool("server.tls.enabled") == Some(true)
        && root.get_path_i64("server.\"api.v1\".port") == Some(8443)
        && invalid)
}
```

## remove_path
[仕様を見る](../../docs/System.Text.Yaml/YamlMapping.md#remove_path)

```rust
use dotrs::System::Text::Yaml;
use dotrs::System::Text::Yaml::{YamlErrorKind, YamlResult};

fn remove_path_example() -> YamlResult<bool> {
    let mut doc = Yaml::parse("items:\n  - alpha\n  - beta\n  - gamma\n")?;
    let Some(root) = doc.as_mapping_mut() else {
        return Ok(false);
    };
    let removed = root.remove_path("items.1")?;
    let missing = root.remove_path("items.99")?;
    let invalid = matches!(
        root.remove_path(""),
        Err(err) if err.kind() == YamlErrorKind::InvalidPath
    );
    Ok(removed.is_some_and(|v| v.as_str() == Some("beta"))
        && missing.is_none()
        && root.get_path_str("items.1") == Some("gamma")
        && invalid)
}
```
