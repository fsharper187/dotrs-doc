[サンプル集トップ](../../index.md) > [System.Collections](../index.md) > HashSetIterators ｜ [仕様リファレンスへ戻る](../../../docs/System.Collections/types/HashSetIterators.md)

# HashSetIterators コード例

## set_iter_next

[仕様を見る](../../../docs/System.Collections/types/HashSetIterators.md#set_iter_next)

```rust
use dotrs::System::Collections::SetIter;
use dotrs::prelude::*;

fn example() {
    let set: HashSet<&str> = ["alpha", "beta", "gamma"].into_iter().collect();
    let mut it: SetIter<'_, &str> = set.iter();
    while let Some(item) = it.next() {
        let _ = *item;
    }
}
```

## set_iter_size_hint

[仕様を見る](../../../docs/System.Collections/types/HashSetIterators.md#set_iter_size_hint)

```rust
use dotrs::prelude::*;

fn example() {
    let set: HashSet<i32> = [10, 20, 30].into_iter().collect();
    let it = set.iter();
    let (low, high) = it.size_hint();
    let _ = (low, high, it.len());
}
```

## set_into_iter_next

[仕様を見る](../../../docs/System.Collections/types/HashSetIterators.md#set_into_iter_next)

```rust
use dotrs::System::Collections::SetIntoIter;
use dotrs::prelude::*;

fn example() {
    let set: HashSet<String> = [String::from("one"), String::from("two")]
        .into_iter()
        .collect();
    let mut it: SetIntoIter<String> = set.into_iter();
    while let Some(owned) = it.next() {
        let _ = owned;
    }
}
```

## set_into_iter_size_hint

[仕様を見る](../../../docs/System.Collections/types/HashSetIterators.md#set_into_iter_size_hint)

```rust
use dotrs::prelude::*;

fn example() {
    let set: HashSet<i32> = [1, 2, 3, 4].into_iter().collect();
    let it = set.into_iter();
    let (low, high) = it.size_hint();
    let _ = (low, high, it.len());
}
```
