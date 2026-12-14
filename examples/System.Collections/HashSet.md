[サンプル集トップ](../index.md) > [System.Collections](./index.md) > HashSet ｜ [仕様リファレンスへ戻る](../../docs/System.Collections/HashSet.md)

# HashSet コード例

## new

[仕様を見る](../../docs/System.Collections/HashSet.md#new)

```rust
use dotrs::prelude::*;

fn example() {
    let set: HashSet<i32> = HashSet::new();
    let _ = set.is_empty();
}
```

## with_capacity

[仕様を見る](../../docs/System.Collections/HashSet.md#with_capacity)

```rust
use dotrs::prelude::*;

fn example() {
    let mut set: HashSet<i32> = HashSet::with_capacity(32);
    let _cap = set.capacity();
    set.insert(10);
}
```

## count

[仕様を見る](../../docs/System.Collections/HashSet.md#count)

```rust
use dotrs::prelude::*;

fn example() {
    let mut set = HashSet::new();
    set.insert("alpha");
    set.insert("beta");
    let total = set.count();
    let _ = total;
}
```

## len

[仕様を見る](../../docs/System.Collections/HashSet.md#len)

```rust
use dotrs::prelude::*;

fn example() {
    let set: HashSet<i32> = [1, 2, 3].into_iter().collect();
    let length = set.len();
    let _ = length;
}
```

## is_empty

[仕様を見る](../../docs/System.Collections/HashSet.md#is_empty)

```rust
use dotrs::prelude::*;

fn example() {
    let mut set: HashSet<i32> = HashSet::new();
    let empty_before = set.is_empty();
    set.insert(1);
    let empty_after = set.is_empty();
    let _ = (empty_before, empty_after);
}
```

## capacity

[仕様を見る](../../docs/System.Collections/HashSet.md#capacity)

```rust
use dotrs::prelude::*;

fn example() {
    let empty: HashSet<i32> = HashSet::new();
    let cap_zero = empty.capacity();

    let preallocated: HashSet<i32> = HashSet::with_capacity(16);
    let cap_ready = preallocated.capacity();
    let _ = (cap_zero, cap_ready);
}
```

## clear

[仕様を見る](../../docs/System.Collections/HashSet.md#clear)

```rust
use dotrs::prelude::*;

fn example() {
    let mut set: HashSet<i32> = [10, 20, 30].into_iter().collect();
    let cap_before = set.capacity();
    set.clear();
    let _ = (set.is_empty(), set.capacity() == cap_before);
}
```

## reserve

[仕様を見る](../../docs/System.Collections/HashSet.md#reserve)

```rust
use dotrs::prelude::*;

fn example() {
    let mut set: HashSet<i32> = HashSet::new();
    set.reserve(64);
    for i in 0..64 {
        set.insert(i);
    }
}
```

## shrink_to_fit

[仕様を見る](../../docs/System.Collections/HashSet.md#shrink_to_fit)

```rust
use dotrs::prelude::*;

fn example() {
    let mut set: HashSet<i32> = (0..100).collect();
    for i in 5..100 {
        set.remove(&i);
    }
    set.shrink_to_fit();
    let _ = set.len();
}
```

## retain

[仕様を見る](../../docs/System.Collections/HashSet.md#retain)

```rust
use dotrs::prelude::*;

fn example() {
    let mut numbers: HashSet<i32> = (1..=10).collect();
    numbers.retain(|&n| n % 2 == 0);
    let _ = numbers.contains(&4);
}
```

## iter

[仕様を見る](../../docs/System.Collections/HashSet.md#iter)

```rust
use dotrs::prelude::*;

fn example() {
    let tags: HashSet<&str> = ["rust", "no_std", "collections"].into_iter().collect();
    for tag in tags.iter() {
        let _ = tag.len();
    }
}
```

## insert

[仕様を見る](../../docs/System.Collections/HashSet.md#insert)

```rust
use dotrs::prelude::*;

fn example() {
    let mut set = HashSet::new();
    let first = set.insert("apple");
    let duplicate = set.insert("apple");
    let _ = (first, duplicate);
}
```

## add

[仕様を見る](../../docs/System.Collections/HashSet.md#add)

```rust
use dotrs::prelude::*;

fn example() {
    let mut set = HashSet::new();
    let added = set.add(42);
    let _ = added;
}
```

## contains

[仕様を見る](../../docs/System.Collections/HashSet.md#contains)

```rust
use dotrs::prelude::*;

fn example() {
    let mut set: HashSet<String> = HashSet::new();
    set.insert(String::from("config.json"));
    // HashSet<String> に対して &str で検索可能
    let found = set.contains("config.json");
    let _ = found;
}
```

## remove

[仕様を見る](../../docs/System.Collections/HashSet.md#remove)

```rust
use dotrs::prelude::*;

fn example() {
    let mut set: HashSet<String> = HashSet::new();
    set.insert(String::from("temp"));
    let removed = set.remove("temp");
    let missing = set.remove("temp");
    let _ = (removed, missing);
}
```

## is_subset

[仕様を見る](../../docs/System.Collections/HashSet.md#is_subset)

```rust
use dotrs::prelude::*;

fn example() {
    let a: HashSet<i32> = [1, 2].into_iter().collect();
    let b: HashSet<i32> = [1, 2, 3].into_iter().collect();
    let _ = a.is_subset(&b);
}
```

## is_superset

[仕様を見る](../../docs/System.Collections/HashSet.md#is_superset)

```rust
use dotrs::prelude::*;

fn example() {
    let a: HashSet<i32> = [1, 2, 3].into_iter().collect();
    let b: HashSet<i32> = [1, 2].into_iter().collect();
    let _ = a.is_superset(&b);
}
```

## is_proper_subset

[仕様を見る](../../docs/System.Collections/HashSet.md#is_proper_subset)

```rust
use dotrs::prelude::*;

fn example() {
    let a: HashSet<i32> = [1, 2].into_iter().collect();
    let b: HashSet<i32> = [1, 2, 3].into_iter().collect();
    let proper_ab = a.is_proper_subset(&b);
    let proper_aa = a.is_proper_subset(&a);
    let _ = (proper_ab, proper_aa);
}
```

## is_proper_superset

[仕様を見る](../../docs/System.Collections/HashSet.md#is_proper_superset)

```rust
use dotrs::prelude::*;

fn example() {
    let a: HashSet<i32> = [1, 2, 3].into_iter().collect();
    let b: HashSet<i32> = [1, 2].into_iter().collect();
    let proper_ab = a.is_proper_superset(&b);
    let proper_aa = a.is_proper_superset(&a);
    let _ = (proper_ab, proper_aa);
}
```

## overlaps

[仕様を見る](../../docs/System.Collections/HashSet.md#overlaps)

```rust
use dotrs::prelude::*;

fn example() {
    let a: HashSet<i32> = [1, 2, 3].into_iter().collect();
    let b: HashSet<i32> = [3, 4, 5].into_iter().collect();
    let _ = a.overlaps(&b);
}
```

## is_disjoint

[仕様を見る](../../docs/System.Collections/HashSet.md#is_disjoint)

```rust
use dotrs::prelude::*;

fn example() {
    let a: HashSet<i32> = [1, 2].into_iter().collect();
    let b: HashSet<i32> = [3, 4].into_iter().collect();
    let _ = a.is_disjoint(&b);
}
```

## union_with

[仕様を見る](../../docs/System.Collections/HashSet.md#union_with)

```rust
use dotrs::prelude::*;

fn example() {
    let mut a: HashSet<i32> = [1, 2].into_iter().collect();
    a.union_with([2, 3, 4]);
    let _ = a.len();
}
```

## intersect_with

[仕様を見る](../../docs/System.Collections/HashSet.md#intersect_with)

```rust
use dotrs::prelude::*;

fn example() {
    let mut a: HashSet<i32> = [1, 2, 3].into_iter().collect();
    let b: HashSet<i32> = [2, 3, 4].into_iter().collect();
    a.intersect_with(&b);
    let _ = a.len();
}
```

## except_with

[仕様を見る](../../docs/System.Collections/HashSet.md#except_with)

```rust
use dotrs::prelude::*;

fn example() {
    let mut a: HashSet<i32> = [1, 2, 3].into_iter().collect();
    let b: HashSet<i32> = [2, 4].into_iter().collect();
    a.except_with(&b);
    let _ = a.contains(&1);
}
```

## symmetric_difference_with

[仕様を見る](../../docs/System.Collections/HashSet.md#symmetric_difference_with)

```rust
use dotrs::prelude::*;

fn example() {
    let mut a: HashSet<i32> = [1, 2, 3].into_iter().collect();
    // 重複入力を含む配列を渡しても数学的対称差 (A △ B = {1, 4}) になる
    a.symmetric_difference_with([2, 2, 3, 3, 4, 4]);
    let _ = a.contains(&4);
}
```

## insert_str

[仕様を見る](../../docs/System.Collections/HashSet.md#insert_str)

```rust
use dotrs::prelude::*;

fn example() {
    let mut headers: HashSet<AsciiIgnoreCase<String>> = HashSet::new();
    let added = headers.insert_str("Accept");
    let dup = headers.insert_str("ACCEPT");
    let _ = (added, dup);
}
```

## contains_str

[仕様を見る](../../docs/System.Collections/HashSet.md#contains_str)

```rust
use dotrs::prelude::*;

fn example() {
    let mut headers: HashSet<AsciiIgnoreCase<String>> = HashSet::new();
    headers.insert_str("Content-Type");
    let has = headers.contains_str("content-type");
    let _ = has;
}
```

## remove_str

[仕様を見る](../../docs/System.Collections/HashSet.md#remove_str)

```rust
use dotrs::prelude::*;

fn example() {
    let mut headers: HashSet<AsciiIgnoreCase<String>> = HashSet::new();
    headers.insert_str("Authorization");
    let removed = headers.remove_str("authorization");
    let _ = removed;
}
```
