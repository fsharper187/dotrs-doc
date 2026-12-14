[サンプル集トップ](../../index.md) > [System.Collections](../index.md) > Entry ｜ [仕様リファレンスへ戻る](../../../docs/System.Collections/types/Entry.md)

# Entry コード例

## entry_or_insert

[仕様を見る](../../../docs/System.Collections/types/Entry.md#entry_or_insert)

```rust
use dotrs::prelude::*;

fn example() {
    let mut scores: Dictionary<String, i32> = Dictionary::new();
    let score = scores.entry(String::from("alice")).or_insert(10);
    *score += 5;
}
```

## entry_or_insert_with

[仕様を見る](../../../docs/System.Collections/types/Entry.md#entry_or_insert_with)

```rust
use dotrs::prelude::*;

fn example() {
    let mut groups: Dictionary<String, Vec<i32>> = Dictionary::new();
    groups
        .entry(String::from("even"))
        .or_insert_with(Vec::new)
        .push(2);
}
```

## entry_or_insert_with_key

[仕様を見る](../../../docs/System.Collections/types/Entry.md#entry_or_insert_with_key)

```rust
use dotrs::prelude::*;

fn example() {
    let mut lengths: Dictionary<String, usize> = Dictionary::new();
    lengths
        .entry(String::from("dotrs"))
        .or_insert_with_key(|k| k.len());
}
```

## entry_or_default

[仕様を見る](../../../docs/System.Collections/types/Entry.md#entry_or_default)

```rust
use dotrs::prelude::*;

fn example() {
    let mut counts: Dictionary<String, u32> = Dictionary::new();
    *counts.entry(String::from("hits")).or_default() += 1;
}
```

## entry_and_modify

[仕様を見る](../../../docs/System.Collections/types/Entry.md#entry_and_modify)

```rust
use dotrs::prelude::*;

fn example() {
    let mut counts: Dictionary<String, i32> = Dictionary::new();
    counts.insert(String::from("item"), 10);

    // 既存時のみ +1 し、未登録時は 1 を挿入
    counts
        .entry(String::from("item"))
        .and_modify(|v| *v += 1)
        .or_insert(1);
}
```

## entry_key

[仕様を見る](../../../docs/System.Collections/types/Entry.md#entry_key)

```rust
use dotrs::prelude::*;

fn example() {
    let mut map: Dictionary<String, i32> = Dictionary::new();
    let entry = map.entry(String::from("sample"));
    let k_len = entry.key().len();
    let _ = k_len;
}
```

## occupied_entry_key

[仕様を見る](../../../docs/System.Collections/types/Entry.md#occupied_entry_key)

```rust
use dotrs::System::Collections::Entry;
use dotrs::prelude::*;

fn example() {
    let mut map: Dictionary<String, i32> = Dictionary::new();
    map.insert(String::from("port"), 8080);

    if let Entry::Occupied(occ) = map.entry(String::from("port")) {
        let _key: &str = occ.key().as_str();
    }
}
```

## occupied_entry_get

[仕様を見る](../../../docs/System.Collections/types/Entry.md#occupied_entry_get)

```rust
use dotrs::System::Collections::Entry;
use dotrs::prelude::*;

fn example() {
    let mut map: Dictionary<String, i32> = Dictionary::new();
    map.insert(String::from("timeout"), 30);

    if let Entry::Occupied(occ) = map.entry(String::from("timeout")) {
        let current = *occ.get();
        let _ = current;
    }
}
```

## occupied_entry_get_mut

[仕様を見る](../../../docs/System.Collections/types/Entry.md#occupied_entry_get_mut)

```rust
use dotrs::System::Collections::Entry;
use dotrs::prelude::*;

fn example() {
    let mut map: Dictionary<String, i32> = Dictionary::new();
    map.insert(String::from("retries"), 1);

    if let Entry::Occupied(mut occ) = map.entry(String::from("retries")) {
        *occ.get_mut() += 2;
    }
}
```

## occupied_entry_into_mut

[仕様を見る](../../../docs/System.Collections/types/Entry.md#occupied_entry_into_mut)

```rust
use dotrs::System::Collections::Entry;
use dotrs::prelude::*;

fn example() {
    let mut map: Dictionary<String, i32> = Dictionary::new();
    map.insert(String::from("counter"), 0);

    if let Entry::Occupied(occ) = map.entry(String::from("counter")) {
        let val_ref = occ.into_mut();
        *val_ref += 10;
    }
}
```

## occupied_entry_insert

[仕様を見る](../../../docs/System.Collections/types/Entry.md#occupied_entry_insert)

```rust
use dotrs::System::Collections::Entry;
use dotrs::prelude::*;

fn example() {
    let mut map: Dictionary<String, i32> = Dictionary::new();
    map.insert(String::from("version"), 1);

    if let Entry::Occupied(mut occ) = map.entry(String::from("version")) {
        let old = occ.insert(2);
        let _ = old;
    }
}
```

## occupied_entry_remove

[仕様を見る](../../../docs/System.Collections/types/Entry.md#occupied_entry_remove)

```rust
use dotrs::System::Collections::Entry;
use dotrs::prelude::*;

fn example() {
    let mut map: Dictionary<String, i32> = Dictionary::new();
    map.insert(String::from("obsolete"), 99);

    if let Entry::Occupied(occ) = map.entry(String::from("obsolete")) {
        let removed_val = occ.remove();
        let _ = removed_val;
    }
}
```

## occupied_entry_remove_entry

[仕様を見る](../../../docs/System.Collections/types/Entry.md#occupied_entry_remove_entry)

```rust
use dotrs::System::Collections::Entry;
use dotrs::prelude::*;

fn example() {
    let mut map: Dictionary<String, i32> = Dictionary::new();
    map.insert(String::from("session"), 42);

    if let Entry::Occupied(occ) = map.entry(String::from("session")) {
        let (k, v) = occ.remove_entry();
        let _ = (k, v);
    }
}
```

## vacant_entry_key

[仕様を見る](../../../docs/System.Collections/types/Entry.md#vacant_entry_key)

```rust
use dotrs::System::Collections::Entry;
use dotrs::prelude::*;

fn example() {
    let mut map: Dictionary<String, i32> = Dictionary::new();

    if let Entry::Vacant(vac) = map.entry(String::from("pending")) {
        let _pending_key: &str = vac.key().as_str();
    }
}
```

## vacant_entry_into_key

[仕様を見る](../../../docs/System.Collections/types/Entry.md#vacant_entry_into_key)

```rust
use dotrs::System::Collections::Entry;
use dotrs::prelude::*;

fn example() {
    let mut map: Dictionary<String, i32> = Dictionary::new();

    if let Entry::Vacant(vac) = map.entry(String::from("unused")) {
        let owned_key = vac.into_key();
        let _ = owned_key;
    }
}
```

## vacant_entry_insert

[仕様を見る](../../../docs/System.Collections/types/Entry.md#vacant_entry_insert)

```rust
use dotrs::System::Collections::Entry;
use dotrs::prelude::*;

fn example() {
    let mut map: Dictionary<String, i32> = Dictionary::new();

    if let Entry::Vacant(vac) = map.entry(String::from("created")) {
        let v_ref = vac.insert(100);
        *v_ref += 1;
    }
}
```
