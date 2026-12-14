[サンプル集トップ](../index.md) > [System.Collections](./index.md) > OrderedDictionary ｜ [仕様リファレンスへ戻る](../../docs/System.Collections/OrderedDictionary.md)

# OrderedDictionary コード例

`OrderedDictionary<K, V>` の全 30 公開メソッドに対応するコンパイル可能な Panic-Free コード例です。

## new
[仕様を見る](../../docs/System.Collections/OrderedDictionary.md#new)

```rust
use dotrs::prelude::*;

fn new_example() -> bool {
    let od: OrderedDictionary<String, i32> = OrderedDictionary::new();
    od.is_empty() && od.capacity() == 0
}
```

## with_capacity
[仕様を見る](../../docs/System.Collections/OrderedDictionary.md#with_capacity)

```rust
use dotrs::prelude::*;

fn with_capacity_example() -> bool {
    let od: OrderedDictionary<String, i32> = OrderedDictionary::with_capacity(16);
    od.is_empty() && od.capacity() >= 16
}
```

## count
[仕様を見る](../../docs/System.Collections/OrderedDictionary.md#count)

```rust
use dotrs::prelude::*;

fn count_example() -> usize {
    let mut od: OrderedDictionary<&str, i32> = OrderedDictionary::new();
    od.insert("first", 1);
    od.insert("second", 2);
    od.count() // 2
}
```

## len
[仕様を見る](../../docs/System.Collections/OrderedDictionary.md#len)

```rust
use dotrs::prelude::*;

fn len_example() -> usize {
    let mut od: OrderedDictionary<&str, i32> = OrderedDictionary::new();
    od.insert("alpha", 10);
    od.len() // 1
}
```

## is_empty
[仕様を見る](../../docs/System.Collections/OrderedDictionary.md#is_empty)

```rust
use dotrs::prelude::*;

fn is_empty_example() -> bool {
    let mut od: OrderedDictionary<&str, i32> = OrderedDictionary::new();
    let empty_before = od.is_empty();
    od.insert("item", 1);
    empty_before && !od.is_empty()
}
```

## capacity
[仕様を見る](../../docs/System.Collections/OrderedDictionary.md#capacity)

```rust
use dotrs::prelude::*;

fn capacity_example() -> usize {
    let od: OrderedDictionary<i32, i32> = OrderedDictionary::with_capacity(12);
    od.capacity()
}
```

## clear
[仕様を見る](../../docs/System.Collections/OrderedDictionary.md#clear)

```rust
use dotrs::prelude::*;

fn clear_example() -> bool {
    let mut od: OrderedDictionary<&str, i32> = OrderedDictionary::with_capacity(8);
    od.insert("k1", 1);
    let cap = od.capacity();
    od.clear();
    od.is_empty() && od.capacity() == cap
}
```

## get_at
[仕様を見る](../../docs/System.Collections/OrderedDictionary.md#get_at)

```rust
use dotrs::prelude::*;

fn get_at_example() -> bool {
    let mut od: OrderedDictionary<&str, i32> = OrderedDictionary::new();
    od.insert("first", 10);
    od.insert("second", 20);

    od.get_at(1) == Some((&"second", &20)) && od.get_at(99).is_none()
}
```

## get_at_mut
[仕様を見る](../../docs/System.Collections/OrderedDictionary.md#get_at_mut)

```rust
use dotrs::prelude::*;

fn get_at_mut_example() -> Option<i32> {
    let mut od: OrderedDictionary<&str, i32> = OrderedDictionary::new();
    od.insert("first", 10);
    od.insert("second", 20);

    if let Some((_key, val)) = od.get_at_mut(1) {
        *val += 5;
    }
    od.get("second").copied() // Some(25)
}
```

## iter
[仕様を見る](../../docs/System.Collections/OrderedDictionary.md#iter)

```rust
use dotrs::prelude::*;

fn iter_example() -> Vec<&'static str> {
    let mut od: OrderedDictionary<&'static str, i32> = OrderedDictionary::new();
    od.insert("one", 1);
    od.insert("two", 2);
    od.insert("three", 3);

    // 必ず挿入順序 ("one", "two", "three") で巡回される
    od.iter().map(|(k, _v)| *k).collect()
}
```

## iter_mut
[仕様を見る](../../docs/System.Collections/OrderedDictionary.md#iter_mut)

```rust
use dotrs::prelude::*;

fn iter_mut_example() -> Option<i32> {
    let mut od: OrderedDictionary<&str, i32> = OrderedDictionary::new();
    od.insert("a", 1);
    od.insert("b", 2);

    for (idx, (_k, v)) in od.iter_mut().enumerate() {
        *v += idx as i32 * 10;
    }
    od.get("b").copied() // Some(12)
}
```

## keys
[仕様を見る](../../docs/System.Collections/OrderedDictionary.md#keys)

```rust
use dotrs::prelude::*;

fn keys_example() -> bool {
    let mut od: OrderedDictionary<&str, i32> = OrderedDictionary::new();
    od.insert("x", 1);
    od.insert("y", 2);
    od.keys().copied().eq(["x", "y"])
}
```

## values
[仕様を見る](../../docs/System.Collections/OrderedDictionary.md#values)

```rust
use dotrs::prelude::*;

fn values_example() -> bool {
    let mut od: OrderedDictionary<&str, i32> = OrderedDictionary::new();
    od.insert("x", 10);
    od.insert("y", 20);
    od.values().copied().eq([10, 20])
}
```

## reserve
[仕様を見る](../../docs/System.Collections/OrderedDictionary.md#reserve)

```rust
use dotrs::prelude::*;

fn reserve_example() -> bool {
    let mut od: OrderedDictionary<String, i32> = OrderedDictionary::new();
    od.reserve(32);
    let cap = od.capacity();
    for i in 0..32 {
        od.insert(format!("k{i}"), i);
    }
    cap >= 32 && od.capacity() == cap
}
```

## shrink_to_fit
[仕様を見る](../../docs/System.Collections/OrderedDictionary.md#shrink_to_fit)

```rust
use dotrs::prelude::*;

fn shrink_to_fit_example() -> bool {
    let mut od: OrderedDictionary<i32, i32> = OrderedDictionary::with_capacity(64);
    od.insert(1, 10);
    od.shrink_to_fit();
    let compact_cap = od.capacity();

    od.clear();
    od.shrink_to_fit();
    compact_cap < 64 && od.capacity() == 0
}
```

## retain
[仕様を見る](../../docs/System.Collections/OrderedDictionary.md#retain)

```rust
use dotrs::prelude::*;

fn retain_example() -> bool {
    let mut od: OrderedDictionary<&str, i32> = OrderedDictionary::new();
    od.insert("a", 1);
    od.insert("b", 2);
    od.insert("c", 3);
    od.insert("d", 4);

    od.retain(|_k, v| *v % 2 == 0);
    od.keys().copied().eq(["b", "d"]) && od.index_of("d") == Some(1)
}
```

## insert
[仕様を見る](../../docs/System.Collections/OrderedDictionary.md#insert)

```rust
use dotrs::prelude::*;

fn insert_example() -> bool {
    let mut od: OrderedDictionary<&str, i32> = OrderedDictionary::new();
    od.insert("first", 1);
    od.insert("second", 2);
    // 既存キーの上書きは順序を保持する
    let prev = od.insert("first", 100);
    prev == Some(1) && od.get_at(0) == Some((&"first", &100))
}
```

## try_add
[仕様を見る](../../docs/System.Collections/OrderedDictionary.md#try_add)

```rust
use dotrs::prelude::*;

fn try_add_example() -> bool {
    let mut od: OrderedDictionary<&str, i32> = OrderedDictionary::new();
    let ok1 = od.try_add("k1", 10);
    let dup = od.try_add("k1", 999);
    ok1 && !dup && od.get("k1") == Some(&10)
}
```

## get_or_add
[仕様を見る](../../docs/System.Collections/OrderedDictionary.md#get_or_add)

```rust
use dotrs::prelude::*;

fn get_or_add_example() -> i32 {
    let mut od: OrderedDictionary<String, i32> = OrderedDictionary::new();
    *od.get_or_add(String::from("counter"), || 10) += 5;
    *od.get_or_add(String::from("counter"), || 999) // 15
}
```

## get
[仕様を見る](../../docs/System.Collections/OrderedDictionary.md#get)

```rust
use dotrs::prelude::*;

fn get_example() -> Option<i32> {
    let mut od: OrderedDictionary<String, i32> = OrderedDictionary::new();
    od.insert(String::from("port"), 8080);
    od.get("port").copied()
}
```

## try_get
[仕様を見る](../../docs/System.Collections/OrderedDictionary.md#try_get)

```rust
use dotrs::prelude::*;

fn try_get_example(od: &OrderedDictionary<String, i32>) -> IoResult<i32> {
    let val = od.try_get("port")?;
    Ok(*val)
}
```

## get_or
[仕様を見る](../../docs/System.Collections/OrderedDictionary.md#get_or)

```rust
use dotrs::prelude::*;

fn get_or_example() -> i32 {
    let od: OrderedDictionary<String, i32> = OrderedDictionary::new();
    let default_port = 80;
    *od.get_or("port", &default_port) // 80
}
```

## get_mut
[仕様を見る](../../docs/System.Collections/OrderedDictionary.md#get_mut)

```rust
use dotrs::prelude::*;

fn get_mut_example() -> Option<i32> {
    let mut od: OrderedDictionary<String, i32> = OrderedDictionary::new();
    od.insert(String::from("score"), 50);
    if let Some(v) = od.get_mut("score") {
        *v += 25;
    }
    od.get("score").copied() // Some(75)
}
```

## get_full
[仕様を見る](../../docs/System.Collections/OrderedDictionary.md#get_full)

```rust
use dotrs::prelude::*;

fn get_full_example() -> bool {
    let mut od: OrderedDictionary<String, i32> = OrderedDictionary::new();
    od.insert(String::from("zero"), 100);
    od.insert(String::from("one"), 200);

    match od.get_full("one") {
        Some((idx, key, val)) => idx == 1 && key == "one" && *val == 200,
        None => false,
    }
}
```

## index_of
[仕様を見る](../../docs/System.Collections/OrderedDictionary.md#index_of)

```rust
use dotrs::prelude::*;

fn index_of_example() -> Option<usize> {
    let mut od: OrderedDictionary<String, i32> = OrderedDictionary::new();
    od.insert(String::from("first"), 1);
    od.insert(String::from("second"), 2);
    od.index_of("second") // Some(1)
}
```

## contains_key
[仕様を見る](../../docs/System.Collections/OrderedDictionary.md#contains_key)

```rust
use dotrs::prelude::*;

fn contains_key_example() -> bool {
    let mut od: OrderedDictionary<String, i32> = OrderedDictionary::new();
    od.insert(String::from("ready"), 1);
    od.contains_key("ready") && !od.contains_key("pending")
}
```

## try_insert_at
[仕様を見る](../../docs/System.Collections/OrderedDictionary.md#try_insert_at)

```rust
use dotrs::prelude::*;

fn try_insert_at_example() -> IoResult<bool> {
    let mut od: OrderedDictionary<String, i32> = OrderedDictionary::new();
    od.insert(String::from("b"), 20);
    od.try_insert_at(0, String::from("a"), 10)?; // 先頭へ挿入 -> Ok(None)
    let replaced = od.try_insert_at(0, String::from("a"), 15)?; // 同一位置置換 -> Ok(Some(10))

    let conflict = od.try_insert_at(1, String::from("a"), 99);
    let oob = od.try_insert_at(10, String::from("z"), 99);

    Ok(replaced == Some(10)
        && conflict.err().map(|e| e.kind()) == Some(IoErrorKind::AlreadyExists)
        && oob.err().map(|e| e.kind()) == Some(IoErrorKind::InvalidInput))
}
```

## remove
[仕様を見る](../../docs/System.Collections/OrderedDictionary.md#remove)

```rust
use dotrs::prelude::*;

fn remove_example() -> bool {
    let mut od: OrderedDictionary<&str, i32> = OrderedDictionary::new();
    od.insert("a", 1);
    od.insert("b", 2);
    od.insert("c", 3);

    let removed = od.remove("b");
    removed == Some(2) && od.keys().copied().eq(["a", "c"]) && od.index_of("c") == Some(1)
}
```

## swap_remove
[仕様を見る](../../docs/System.Collections/OrderedDictionary.md#swap_remove)

```rust
use dotrs::prelude::*;

fn swap_remove_example() -> bool {
    let mut od: OrderedDictionary<&str, i32> = OrderedDictionary::new();
    od.insert("a", 1);
    od.insert("b", 2);
    od.insert("c", 3);

    // "a" を O(1) 削除すると末尾の "c" がインデックス 0 へ移動する
    let removed = od.swap_remove("a");
    removed == Some(1) && od.get_at(0) == Some((&"c", &3))
}
```

## remove_at
[仕様を見る](../../docs/System.Collections/OrderedDictionary.md#remove_at)

```rust
use dotrs::prelude::*;

fn remove_at_example() -> bool {
    let mut od: OrderedDictionary<&str, i32> = OrderedDictionary::new();
    od.insert("first", 10);
    od.insert("second", 20);
    od.insert("third", 30);

    let removed = od.remove_at(1);
    removed == Some(("second", 20)) && od.keys().copied().eq(["first", "third"])
}
```
