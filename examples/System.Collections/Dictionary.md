[サンプル集トップ](../index.md) > [System.Collections](./index.md) > Dictionary ｜ [仕様リファレンスへ戻る](../../docs/System.Collections/Dictionary.md)

# Dictionary コード例

`Dictionary<K, V>` の全 32 公開メソッドに対応するコンパイル可能な Panic-Free コード例です。

## new
[仕様を見る](../../docs/System.Collections/Dictionary.md#new)

```rust
use dotrs::prelude::*;

fn new_example() -> bool {
    let dict: Dictionary<String, i32> = Dictionary::new();
    dict.is_empty() && dict.capacity() == 0
}
```

## with_capacity
[仕様を見る](../../docs/System.Collections/Dictionary.md#with_capacity)

```rust
use dotrs::prelude::*;

fn with_capacity_example() -> bool {
    let mut dict: Dictionary<String, i32> = Dictionary::with_capacity(16);
    let initial_cap = dict.capacity();
    for i in 0..16 {
        dict.insert(format!("key_{i}"), i);
    }
    initial_cap >= 16 && dict.capacity() == initial_cap
}
```

## count
[仕様を見る](../../docs/System.Collections/Dictionary.md#count)

```rust
use dotrs::prelude::*;

fn count_example() -> usize {
    let mut dict: Dictionary<&str, i32> = Dictionary::new();
    dict.insert("a", 1);
    dict.insert("b", 2);
    dict.count() // 2
}
```

## len
[仕様を見る](../../docs/System.Collections/Dictionary.md#len)

```rust
use dotrs::prelude::*;

fn len_example() -> usize {
    let mut dict: Dictionary<&str, i32> = Dictionary::new();
    dict.insert("x", 10);
    dict.len() // 1
}
```

## is_empty
[仕様を見る](../../docs/System.Collections/Dictionary.md#is_empty)

```rust
use dotrs::prelude::*;

fn is_empty_example() -> bool {
    let mut dict: Dictionary<&str, i32> = Dictionary::new();
    let before = dict.is_empty();
    dict.insert("item", 42);
    before && !dict.is_empty()
}
```

## capacity
[仕様を見る](../../docs/System.Collections/Dictionary.md#capacity)

```rust
use dotrs::prelude::*;

fn capacity_example() -> usize {
    let dict: Dictionary<i32, i32> = Dictionary::with_capacity(10);
    dict.capacity() // 10 以上
}
```

## reserve
[仕様を見る](../../docs/System.Collections/Dictionary.md#reserve)

```rust
use dotrs::prelude::*;

fn reserve_example() -> bool {
    let mut dict: Dictionary<String, i32> = Dictionary::new();
    dict.reserve(40);
    let cap_before = dict.capacity();
    for i in 0..40 {
        dict.insert(format!("k{i}"), i);
    }
    cap_before >= 40 && dict.capacity() == cap_before
}
```

## shrink_to_fit
[仕様を見る](../../docs/System.Collections/Dictionary.md#shrink_to_fit)

```rust
use dotrs::prelude::*;

fn shrink_to_fit_example() -> bool {
    let mut dict: Dictionary<i32, i32> = Dictionary::with_capacity(64);
    dict.insert(1, 100);
    let large_cap = dict.capacity();
    dict.shrink_to_fit();
    let shrunk_cap = dict.capacity();

    dict.clear();
    dict.shrink_to_fit();
    shrunk_cap < large_cap && dict.capacity() == 0
}
```

## clear
[仕様を見る](../../docs/System.Collections/Dictionary.md#clear)

```rust
use dotrs::prelude::*;

fn clear_example() -> bool {
    let mut dict: Dictionary<&str, i32> = Dictionary::with_capacity(16);
    dict.insert("a", 1);
    let cap = dict.capacity();
    dict.clear();
    dict.is_empty() && dict.capacity() == cap
}
```

## retain
[仕様を見る](../../docs/System.Collections/Dictionary.md#retain)

```rust
use dotrs::prelude::*;

fn retain_example() -> bool {
    let mut scores: Dictionary<&str, i32> = Dictionary::new();
    scores.insert("alice", 80);
    scores.insert("bob", 45);
    scores.insert("carol", 90);

    scores.retain(|_name, score| {
        *score += 5;
        *score >= 60
    });

    scores.len() == 2 && scores.get("alice") == Some(&85) && scores.get("bob").is_none()
}
```

## iter
[仕様を見る](../../docs/System.Collections/Dictionary.md#iter)

```rust
use dotrs::prelude::*;

fn iter_example() -> i32 {
    let mut dict: Dictionary<&str, i32> = Dictionary::new();
    dict.insert("a", 10);
    dict.insert("b", 20);

    let mut total = 0;
    for (_key, value) in dict.iter() {
        total += *value;
    }
    total
}
```

## iter_mut
[仕様を見る](../../docs/System.Collections/Dictionary.md#iter_mut)

```rust
use dotrs::prelude::*;

fn iter_mut_example() -> Option<i32> {
    let mut dict: Dictionary<&str, i32> = Dictionary::new();
    dict.insert("a", 10);
    dict.insert("b", 20);

    for (_key, value) in dict.iter_mut() {
        *value *= 2;
    }
    dict.get("b").copied() // Some(40)
}
```

## keys
[仕様を見る](../../docs/System.Collections/Dictionary.md#keys)

```rust
use dotrs::prelude::*;

fn keys_example() -> usize {
    let mut dict: Dictionary<&str, i32> = Dictionary::new();
    dict.insert("host", 1);
    dict.insert("port", 2);
    dict.keys().filter(|k| k.len() == 4).count()
}
```

## values
[仕様を見る](../../docs/System.Collections/Dictionary.md#values)

```rust
use dotrs::prelude::*;

fn values_example() -> i32 {
    let mut dict: Dictionary<&str, i32> = Dictionary::new();
    dict.insert("p1", 100);
    dict.insert("p2", 250);
    dict.values().copied().sum()
}
```

## insert
[仕様を見る](../../docs/System.Collections/Dictionary.md#insert)

```rust
use dotrs::prelude::*;

fn insert_example() -> (Option<i32>, Option<i32>) {
    let mut dict: Dictionary<String, i32> = Dictionary::new();
    let first = dict.insert(String::from("port"), 80); // None
    let second = dict.insert(String::from("port"), 443); // Some(80)
    (first, second)
}
```

## try_add
[仕様を見る](../../docs/System.Collections/Dictionary.md#try_add)

```rust
use dotrs::prelude::*;

fn try_add_example() -> bool {
    let mut dict: Dictionary<String, i32> = Dictionary::new();
    let added = dict.try_add(String::from("timeout"), 30);
    let skipped = dict.try_add(String::from("timeout"), 60);
    added && !skipped && dict.get("timeout") == Some(&30)
}
```

## get_or_add
[仕様を見る](../../docs/System.Collections/Dictionary.md#get_or_add)

```rust
use dotrs::prelude::*;

fn get_or_add_example() -> i32 {
    let mut counters: Dictionary<String, i32> = Dictionary::new();
    let val_ref = counters.get_or_add(String::from("hits"), || 0);
    *val_ref += 1;
    *counters.get_or_add(String::from("hits"), || 999) // 1（クロージャは実行されない）
}
```

## get
[仕様を見る](../../docs/System.Collections/Dictionary.md#get)

```rust
use dotrs::prelude::*;

fn get_example() -> Option<i32> {
    let mut dict: Dictionary<String, i32> = Dictionary::new();
    dict.insert(String::from("retries"), 3);
    // String キーに対し &str で検索可能（ヒープ確保なし）
    dict.get("retries").copied()
}
```

## try_get
[仕様を見る](../../docs/System.Collections/Dictionary.md#try_get)

```rust
use dotrs::prelude::*;

fn try_get_example(dict: &Dictionary<String, String>) -> IoResult<String> {
    let value = dict.try_get("endpoint")?;
    Ok(value.clone())
}
```

## get_or
[仕様を見る](../../docs/System.Collections/Dictionary.md#get_or)

```rust
use dotrs::prelude::*;

fn get_or_example() -> i32 {
    let mut dict: Dictionary<String, i32> = Dictionary::new();
    dict.insert(String::from("workers"), 4);

    let fallback = 1;
    let workers = *dict.get_or("workers", &fallback); // 4
    let missing = *dict.get_or("unknown", &fallback); // 1
    workers + missing
}
```

## get_mut
[仕様を見る](../../docs/System.Collections/Dictionary.md#get_mut)

```rust
use dotrs::prelude::*;

fn get_mut_example() -> Option<i32> {
    let mut dict: Dictionary<String, i32> = Dictionary::new();
    dict.insert(String::from("count"), 10);
    if let Some(v) = dict.get_mut("count") {
        *v += 5;
    }
    dict.get("count").copied() // Some(15)
}
```

## contains_key
[仕様を見る](../../docs/System.Collections/Dictionary.md#contains_key)

```rust
use dotrs::prelude::*;

fn contains_key_example() -> bool {
    let mut dict: Dictionary<String, i32> = Dictionary::new();
    dict.insert(String::from("active"), 1);
    dict.contains_key("active") && !dict.contains_key("inactive")
}
```

## remove
[仕様を見る](../../docs/System.Collections/Dictionary.md#remove)

```rust
use dotrs::prelude::*;

fn remove_example() -> bool {
    let mut dict: Dictionary<String, i32> = Dictionary::new();
    dict.insert(String::from("temp"), 123);
    let removed = dict.remove("temp");
    removed == Some(123) && !dict.contains_key("temp")
}
```

## entry
[仕様を見る](../../docs/System.Collections/Dictionary.md#entry)

```rust
use dotrs::prelude::*;

fn entry_example() -> Option<i32> {
    let mut counts: Dictionary<String, i32> = Dictionary::new();
    for word in ["apple", "banana", "apple"] {
        counts
            .entry(String::from(word))
            .and_modify(|c| *c += 1)
            .or_insert(1);
    }
    counts.get("apple").copied() // Some(2)
}
```

## insert_str
[仕様を見る](../../docs/System.Collections/Dictionary.md#insert_str)

```rust
use dotrs::prelude::*;

fn insert_str_example() -> Option<String> {
    let mut headers: Dictionary<AsciiIgnoreCase<String>, String> = Dictionary::new();
    headers.insert_str("Content-Type", String::from("text/plain"));
    // 大文字・小文字が異なる同一キーは String 再確保なしで値だけ置換
    headers.insert_str("content-type", String::from("application/json"))
}
```

## try_add_str
[仕様を見る](../../docs/System.Collections/Dictionary.md#try_add_str)

```rust
use dotrs::prelude::*;

fn try_add_str_example() -> bool {
    let mut headers: Dictionary<AsciiIgnoreCase<String>, i32> = Dictionary::new();
    let first = headers.try_add_str("X-Request-Id", 1);
    let dup = headers.try_add_str("x-request-id", 99);
    first && !dup && headers.get_str("X-REQUEST-ID") == Some(&1)
}
```

## get_str
[仕様を見る](../../docs/System.Collections/Dictionary.md#get_str)

```rust
use dotrs::prelude::*;

fn get_str_example() -> Option<i32> {
    let mut headers: Dictionary<AsciiIgnoreCase<String>, i32> = Dictionary::new();
    headers.insert_str("Cache-Control", 3600);
    headers.get_str("cache-control").copied()
}
```

## try_get_str
[仕様を見る](../../docs/System.Collections/Dictionary.md#try_get_str)

```rust
use dotrs::prelude::*;

fn try_get_str_example(headers: &Dictionary<AsciiIgnoreCase<String>, String>) -> IoResult<String> {
    let ct = headers.try_get_str("content-type")?;
    Ok(ct.clone())
}
```

## get_or_str
[仕様を見る](../../docs/System.Collections/Dictionary.md#get_or_str)

```rust
use dotrs::prelude::*;

fn get_or_str_example() -> i32 {
    let mut headers: Dictionary<AsciiIgnoreCase<String>, i32> = Dictionary::new();
    headers.insert_str("Retry-After", 10);

    let default_val = 0;
    *headers.get_or_str("retry-after", &default_val)
}
```

## get_mut_str
[仕様を見る](../../docs/System.Collections/Dictionary.md#get_mut_str)

```rust
use dotrs::prelude::*;

fn get_mut_str_example() -> Option<i32> {
    let mut headers: Dictionary<AsciiIgnoreCase<String>, i32> = Dictionary::new();
    headers.insert_str("X-Retry", 1);
    if let Some(v) = headers.get_mut_str("x-retry") {
        *v += 1;
    }
    headers.get_str("X-RETRY").copied()
}
```

## contains_key_str
[仕様を見る](../../docs/System.Collections/Dictionary.md#contains_key_str)

```rust
use dotrs::prelude::*;

fn contains_key_str_example() -> bool {
    let mut headers: Dictionary<AsciiIgnoreCase<String>, i32> = Dictionary::new();
    headers.insert_str("Authorization", 1);
    headers.contains_key_str("authorization")
}
```

## remove_str
[仕様を見る](../../docs/System.Collections/Dictionary.md#remove_str)

```rust
use dotrs::prelude::*;

fn remove_str_example() -> Option<i32> {
    let mut headers: Dictionary<AsciiIgnoreCase<String>, i32> = Dictionary::new();
    headers.insert_str("X-Temp", 77);
    headers.remove_str("x-temp") // Some(77)
}
```
