[サンプル集トップ](../index.md) > [System.Text.Toml](./index.md) > TomlTable ｜ [仕様リファレンスへ戻る](../../docs/System.Text.Toml/TomlTable.md)

# TomlTable コード例

`TomlTable` の全 24 公開メソッドおよび `IntoIterator` 3 種・`FromIterator`・`PartialEq`・`Debug` の、`#![no_std]` + `alloc`・Panic-Free なコード例です。

## trait_usage
[仕様を見る](../../docs/System.Text.Toml/TomlTable.md#実装トレイト一覧)

```rust
use alloc::format;
use alloc::string::String;
use alloc::vec;
use alloc::vec::Vec;
use dotrs::System::Text::Toml::{TomlTable, TomlValue};

fn trait_usage_example() -> bool {
    // FromIterator<(String, TomlValue)> で定義順を保持したまま構築
    let mut table: TomlTable = vec![
        (String::from("first"), TomlValue::from(1i64)),
        (String::from("second"), TomlValue::from(2i64)),
    ]
    .into_iter()
    .collect();

    // IntoIterator for &TomlTable
    let mut seen_keys: Vec<String> = Vec::new();
    for (k, _v) in &table {
        seen_keys.push(k.clone());
    }

    // IntoIterator for &mut TomlTable
    for (_k, v) in &mut table {
        if let Some(n) = v.as_integer() {
            *v = TomlValue::from(n.saturating_mul(10));
        }
    }

    // PartialEq はキー順序非依存
    let mut reordered = TomlTable::new();
    reordered.insert("second", 20i64);
    reordered.insert("first", 10i64);
    let eq_ok = table == reordered;

    // Debug は定義順マップ形式
    let debug_text = format!("{table:?}");

    // IntoIterator for TomlTable（所有権消費）
    let owned_pairs: Vec<(String, TomlValue)> = table.into_iter().collect();

    seen_keys.len() == 2
        && seen_keys.first().map(String::as_str) == Some("first")
        && eq_ok
        && debug_text.contains("first")
        && owned_pairs.len() == 2
}
```

## new
[仕様を見る](../../docs/System.Text.Toml/TomlTable.md#new)

```rust
use dotrs::System::Text::Toml::TomlTable;

fn new_example() -> bool {
    let table = TomlTable::new();
    table.is_empty() && table.len() == 0
}
```

## with_capacity
[仕様を見る](../../docs/System.Text.Toml/TomlTable.md#with_capacity)

```rust
use dotrs::System::Text::Toml::TomlTable;

fn with_capacity_example() -> usize {
    let mut table = TomlTable::with_capacity(8);
    table.insert("host", "localhost");
    table.insert("port", 8080i64);
    table.len()
}
```

## len
[仕様を見る](../../docs/System.Text.Toml/TomlTable.md#len)

```rust
use dotrs::System::Text::Toml::TomlTable;

fn len_example() -> usize {
    let mut table = TomlTable::new();
    table.insert("a", 1i64);
    table.insert("b", 2i64);
    table.len()
}
```

## is_empty
[仕様を見る](../../docs/System.Text.Toml/TomlTable.md#is_empty)

```rust
use dotrs::System::Text::Toml::TomlTable;

fn is_empty_example() -> bool {
    let mut table = TomlTable::new();
    let initially_empty = table.is_empty();
    table.insert("active", true);
    initially_empty && !table.is_empty()
}
```

## clear
[仕様を見る](../../docs/System.Text.Toml/TomlTable.md#clear)

```rust
use dotrs::System::Text::Toml::TomlTable;

fn clear_example() -> bool {
    let mut table = TomlTable::new();
    table.insert("k", "v");
    table.clear();
    table.is_empty()
}
```

## contains_key
[仕様を見る](../../docs/System.Text.Toml/TomlTable.md#contains_key)

```rust
use dotrs::System::Text::Toml::TomlTable;

fn contains_key_example() -> bool {
    let mut table = TomlTable::new();
    table.insert("name", "dotrs");
    table.contains_key("name") && !table.contains_key("missing")
}
```

## get
[仕様を見る](../../docs/System.Text.Toml/TomlTable.md#get)

```rust
use dotrs::System::Text::Toml::{TomlTable, TomlValue};

fn get_example() -> Option<i64> {
    let mut table = TomlTable::new();
    table.insert("timeout_ms", 5000i64);
    table.get("timeout_ms").and_then(TomlValue::as_integer)
}
```

## try_get
[仕様を見る](../../docs/System.Text.Toml/TomlTable.md#try_get)

```rust
use dotrs::System::Text::Toml::{TomlErrorKind, TomlTable, TomlValue};

fn try_get_example() -> bool {
    let mut table = TomlTable::new();
    table.insert("mode", "strict");

    let hit = table
        .try_get("mode")
        .ok()
        .and_then(TomlValue::as_str)
        == Some("strict");
    let miss_is_not_found = matches!(
        table.try_get("unknown"),
        Err(ref err) if err.kind() == TomlErrorKind::KeyNotFound
    );
    hit && miss_is_not_found
}
```

## get_mut
[仕様を見る](../../docs/System.Text.Toml/TomlTable.md#get_mut)

```rust
use dotrs::System::Text::Toml::{TomlTable, TomlValue};

fn get_mut_example() -> Option<i64> {
    let mut table = TomlTable::new();
    table.insert("count", 1i64);
    if let Some(val) = table.get_mut("count") {
        *val = TomlValue::from(2i64);
    }
    table.get("count").and_then(TomlValue::as_integer)
}
```

## get_at
[仕様を見る](../../docs/System.Text.Toml/TomlTable.md#get_at)

```rust
use dotrs::System::Text::Toml::TomlTable;

fn get_at_example() -> bool {
    let mut table = TomlTable::new();
    table.insert("zebra", 1i64);
    table.insert("alpha", 2i64);

    let first_ok = matches!(
        table.get_at(0),
        Some(("zebra", v)) if v.as_integer() == Some(1)
    );
    let oob_ok = table.get_at(5).is_none();
    first_ok && oob_ok
}
```

## get_at_mut
[仕様を見る](../../docs/System.Text.Toml/TomlTable.md#get_at_mut)

```rust
use dotrs::System::Text::Toml::{TomlTable, TomlValue};

fn get_at_mut_example() -> Option<i64> {
    let mut table = TomlTable::new();
    table.insert("first", 10i64);
    if let Some((_key, val)) = table.get_at_mut(0) {
        *val = TomlValue::from(25i64);
    }
    table.get("first").and_then(TomlValue::as_integer)
}
```

## insert
[仕様を見る](../../docs/System.Text.Toml/TomlTable.md#insert)

```rust
use dotrs::System::Text::Toml::{TomlTable, TomlValue};

fn insert_example() -> bool {
    let mut table = TomlTable::new();
    let created = table.insert("host", "a.local");
    table.insert("port", 8080i64);
    let replaced = table.insert("host", "b.local");

    let order_kept = table.get_at(0).map(|(k, _)| k) == Some("host");
    created.is_none()
        && replaced.as_ref().and_then(TomlValue::as_str) == Some("a.local")
        && order_kept
}
```

## try_insert
[仕様を見る](../../docs/System.Text.Toml/TomlTable.md#try_insert)

```rust
use dotrs::System::Text::Toml::{TomlErrorKind, TomlTable, TomlValue};

fn try_insert_example() -> bool {
    let mut table = TomlTable::new();
    let first_ok = table.try_insert("id", 1i64).is_ok();
    let dup_err = matches!(
        table.try_insert("id", 2i64),
        Err(ref err) if err.kind() == TomlErrorKind::DuplicateKey
    );
    let preserved = table.get("id").and_then(TomlValue::as_integer) == Some(1);
    first_ok && dup_err && preserved
}
```

## remove
[仕様を見る](../../docs/System.Text.Toml/TomlTable.md#remove)

```rust
use dotrs::System::Text::Toml::{TomlTable, TomlValue};

fn remove_example() -> bool {
    let mut table = TomlTable::new();
    table.insert("a", 1i64);
    table.insert("b", 2i64);
    table.insert("c", 3i64);

    let removed = table.remove("b");
    let order_kept = table.get_at(0).map(|(k, _)| k) == Some("a")
        && table.get_at(1).map(|(k, _)| k) == Some("c");
    removed.as_ref().and_then(TomlValue::as_integer) == Some(2) && order_kept
}
```

## iter
[仕様を見る](../../docs/System.Text.Toml/TomlTable.md#iter)

```rust
use dotrs::System::Text::Toml::TomlTable;

fn iter_example() -> i64 {
    let mut table = TomlTable::new();
    table.insert("x", 3i64);
    table.insert("y", 7i64);

    let mut sum: i64 = 0;
    for (_key, value) in table.iter() {
        if let Some(n) = value.as_integer() {
            sum = sum.saturating_add(n);
        }
    }
    sum
}
```

## iter_mut
[仕様を見る](../../docs/System.Text.Toml/TomlTable.md#iter_mut)

```rust
use dotrs::System::Text::Toml::{TomlTable, TomlValue};

fn iter_mut_example() -> Option<i64> {
    let mut table = TomlTable::new();
    table.insert("p", 4i64);
    table.insert("q", 5i64);

    for (_key, value) in table.iter_mut() {
        if let Some(n) = value.as_integer() {
            *value = TomlValue::from(n.saturating_add(1));
        }
    }
    table.get("q").and_then(TomlValue::as_integer)
}
```

## keys
[仕様を見る](../../docs/System.Text.Toml/TomlTable.md#keys)

```rust
use alloc::string::String;
use alloc::vec::Vec;
use dotrs::System::Text::Toml::TomlTable;

fn keys_example() -> Vec<String> {
    let mut table = TomlTable::new();
    table.insert("zebra", 1i64);
    table.insert("alpha", 2i64);
    table.insert("middle", 3i64);
    table.keys().cloned().collect()
}
```

## values
[仕様を見る](../../docs/System.Text.Toml/TomlTable.md#values)

```rust
use dotrs::System::Text::Toml::TomlTable;

fn values_example() -> usize {
    let mut table = TomlTable::new();
    table.insert("a", true);
    table.insert("b", false);
    table.insert("c", true);
    table
        .values()
        .filter(|v| v.as_bool() == Some(true))
        .count()
}
```

## get_path
[仕様を見る](../../docs/System.Text.Toml/TomlTable.md#get_path)

```rust
use dotrs::System::Text::Toml::{TomlResult, TomlTable, TomlValue};

fn get_path_example() -> TomlResult<bool> {
    let mut table = TomlTable::new();
    table.set_path("3.4.''", "empty-key")?;
    let hit = table.get_path("3.4.''").and_then(TomlValue::as_str) == Some("empty-key");
    let invalid = table.get_path("3..4").is_none();
    Ok(hit && invalid)
}
```

## get_path_mut
[仕様を見る](../../docs/System.Text.Toml/TomlTable.md#get_path_mut)

```rust
use dotrs::System::Text::Toml::{TomlResult, TomlTable, TomlValue};

fn get_path_mut_example() -> TomlResult<Option<i64>> {
    let mut table = TomlTable::new();
    table.set_path("server.port", 8080i64)?;
    if let Some(port) = table.get_path_mut("server.port") {
        *port = TomlValue::from(8443i64);
    }
    Ok(table.get_path("server.port").and_then(TomlValue::as_integer))
}
```

## set_path
[仕様を見る](../../docs/System.Text.Toml/TomlTable.md#set_path)

```rust
use dotrs::System::Text::Toml::{TomlErrorKind, TomlResult, TomlTable, TomlValue};

fn set_path_example() -> TomlResult<bool> {
    let mut table = TomlTable::new();
    table.set_path("service.\"api.v1\".tls", true)?;
    table.set_path("scalar", 1i64)?;

    let conflict = matches!(
        table.set_path("scalar.child", 2i64),
        Err(ref err) if err.kind() == TomlErrorKind::KeyConflict
    );
    let saved = table
        .get_path("service.\"api.v1\".tls")
        .and_then(TomlValue::as_bool)
        == Some(true);
    Ok(saved && conflict)
}
```

## remove_path
[仕様を見る](../../docs/System.Text.Toml/TomlTable.md#remove_path)

```rust
use dotrs::System::Text::Toml::{TomlErrorKind, TomlResult, TomlTable, TomlValue};

fn remove_path_example() -> TomlResult<bool> {
    let mut table = TomlTable::new();
    table.set_path("a.b.c", "temp")?;

    let removed = table.remove_path("a.b.c")?;
    let missing = table.remove_path("a.b.c")?;
    let bad_path = matches!(
        table.remove_path(""),
        Err(ref err) if err.kind() == TomlErrorKind::InvalidPath
    );

    Ok(removed.as_ref().and_then(TomlValue::as_str) == Some("temp")
        && missing.is_none()
        && bad_path)
}
```

## structural_eq
[仕様を見る](../../docs/System.Text.Toml/TomlTable.md#structural_eq)

```rust
use dotrs::System::Text::Toml::TomlTable;

fn structural_eq_example() -> bool {
    let mut left = TomlTable::new();
    left.insert("a", 1i64);
    left.insert("nan_v", f64::NAN);

    let mut right = TomlTable::new();
    right.insert("nan_v", -f64::NAN);
    right.insert("a", 1i64);

    left.structural_eq(&right) && left != right
}
```

## exact_order_eq
[仕様を見る](../../docs/System.Text.Toml/TomlTable.md#exact_order_eq)

```rust
use dotrs::System::Text::Toml::TomlTable;

fn exact_order_eq_example() -> bool {
    let mut a = TomlTable::new();
    a.insert("first", 1i64);
    a.insert("second", 2i64);

    let mut b = TomlTable::new();
    b.insert("first", 1i64);
    b.insert("second", 2i64);

    let mut c = TomlTable::new();
    c.insert("second", 2i64);
    c.insert("first", 1i64);

    a.exact_order_eq(&b) && !a.exact_order_eq(&c) && a.structural_eq(&c)
}
```
