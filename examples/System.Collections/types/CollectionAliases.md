[サンプル集トップ](../../index.md) > [System.Collections](../index.md) > CollectionAliases ｜ [仕様リファレンスへ戻る](../../../docs/System.Collections/types/CollectionAliases.md)

# CollectionAliases コード例

## list_usage

[仕様を見る](../../../docs/System.Collections/types/CollectionAliases.md)

```rust
use dotrs::prelude::*;

fn example() {
    let mut list: List<String> = List::with_capacity(4);
    list.push(String::from("alpha"));
    list.push(String::from("beta"));

    // 境界安全な参照には [] ではなく get() / first() を使用
    if let Some(second) = list.get(1) {
        let _ = second.as_str();
    }
    if let Some(first_mut) = list.get_mut(0) {
        first_mut.push_str("-updated");
    }
    let _ = list.len();
}
```

## queue_usage

[仕様を見る](../../../docs/System.Collections/types/CollectionAliases.md)

```rust
use dotrs::prelude::*;

fn example() {
    let mut queue: Queue<&str> = Queue::new();
    queue.push_back("job-1");
    queue.push_back("job-2");

    if let Some(next_job) = queue.front() {
        let _ = *next_job;
    }
    while let Some(job) = queue.pop_front() {
        let _ = job;
    }
}
```

## sorted_dictionary_usage

[仕様を見る](../../../docs/System.Collections/types/CollectionAliases.md)

```rust
use dotrs::prelude::*;

fn example() {
    let mut map: SortedDictionary<i32, &str> = SortedDictionary::new();
    map.insert(30, "thirty");
    map.insert(10, "ten");
    map.insert(20, "twenty");

    // 範囲指定や昇順イテレーションが可能
    for (k, v) in map.range(10..=20) {
        let _ = (*k, *v);
    }
    if let Some(val) = map.get(&30) {
        let _ = *val;
    }
}
```

## sorted_set_usage

[仕様を見る](../../../docs/System.Collections/types/CollectionAliases.md)

```rust
use dotrs::System::Collections::SortedSet;

fn example() {
    let mut set: SortedSet<i32> = SortedSet::new();
    set.insert(50);
    set.insert(10);
    set.insert(30);

    let min_val = set.first().copied();
    let max_val = set.last().copied();
    let mid_count = set.range(10..=30).count();
    let _ = (min_val, max_val, mid_count);
}
```
