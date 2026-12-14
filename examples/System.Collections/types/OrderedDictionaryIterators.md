[サンプル集トップ](../../index.md) > [System.Collections](../index.md) > OrderedDictionaryIterators ｜ [仕様リファレンスへ戻る](../../../docs/System.Collections/types/OrderedDictionaryIterators.md)

# OrderedDictionaryIterators コード例

## ordered_iter_next

[仕様を見る](../../../docs/System.Collections/types/OrderedDictionaryIterators.md#ordered_iter_next)

```rust
use dotrs::System::Collections::OrderedIter;
use dotrs::prelude::*;

fn example() {
    let mut od: OrderedDictionary<&str, i32> = OrderedDictionary::new();
    od.insert("first", 1);
    od.insert("second", 2);

    let mut it: OrderedIter<'_, &str, i32> = od.iter();
    while let Some((k, v)) = it.next() {
        let _ = (*k, *v);
    }
}
```

## ordered_iter_size_hint

[仕様を見る](../../../docs/System.Collections/types/OrderedDictionaryIterators.md#ordered_iter_size_hint)

```rust
use dotrs::prelude::*;

fn example() {
    let od: OrderedDictionary<&str, i32> = [("a", 1), ("b", 2)].into_iter().collect();
    let it = od.iter();
    let (low, high) = it.size_hint();
    let _ = (low, high, it.len());
}
```

## ordered_iter_mut_next

[仕様を見る](../../../docs/System.Collections/types/OrderedDictionaryIterators.md#ordered_iter_mut_next)

```rust
use dotrs::System::Collections::OrderedIterMut;
use dotrs::prelude::*;

fn example() {
    let mut od: OrderedDictionary<&str, i32> = [("one", 1), ("two", 2)].into_iter().collect();
    let mut it: OrderedIterMut<'_, &str, i32> = od.iter_mut();
    while let Some((_k, v)) = it.next() {
        *v += 100;
    }
}
```

## ordered_iter_mut_size_hint

[仕様を見る](../../../docs/System.Collections/types/OrderedDictionaryIterators.md#ordered_iter_mut_size_hint)

```rust
use dotrs::prelude::*;

fn example() {
    let mut od: OrderedDictionary<i32, i32> = [(1, 10), (2, 20)].into_iter().collect();
    let it = od.iter_mut();
    let (low, high) = it.size_hint();
    let _ = (low, high, it.len());
}
```

## ordered_into_iter_next

[仕様を見る](../../../docs/System.Collections/types/OrderedDictionaryIterators.md#ordered_into_iter_next)

```rust
use dotrs::System::Collections::OrderedIntoIter;
use dotrs::prelude::*;

fn example() {
    let od: OrderedDictionary<String, i32> = [
        (String::from("first"), 10),
        (String::from("second"), 20),
    ]
    .into_iter()
    .collect();

    let mut it: OrderedIntoIter<String, i32> = od.into_iter();
    while let Some((k, v)) = it.next() {
        let _ = (k, v);
    }
}
```

## ordered_into_iter_size_hint

[仕様を見る](../../../docs/System.Collections/types/OrderedDictionaryIterators.md#ordered_into_iter_size_hint)

```rust
use dotrs::prelude::*;

fn example() {
    let od: OrderedDictionary<i32, &str> = [(1, "a"), (2, "b")].into_iter().collect();
    let it = od.into_iter();
    let (low, high) = it.size_hint();
    let _ = (low, high, it.len());
}
```

## ordered_keys_next

[仕様を見る](../../../docs/System.Collections/types/OrderedDictionaryIterators.md#ordered_keys_next)

```rust
use dotrs::System::Collections::OrderedKeys;
use dotrs::prelude::*;

fn example() {
    let od: OrderedDictionary<&str, i32> = [("head", 1), ("tail", 2)].into_iter().collect();
    let mut keys: OrderedKeys<'_, &str, i32> = od.keys();
    while let Some(k) = keys.next() {
        let _ = *k;
    }
}
```

## ordered_keys_size_hint

[仕様を見る](../../../docs/System.Collections/types/OrderedDictionaryIterators.md#ordered_keys_size_hint)

```rust
use dotrs::prelude::*;

fn example() {
    let od: OrderedDictionary<&str, i32> = [("a", 1), ("b", 2)].into_iter().collect();
    let keys = od.keys();
    let (low, high) = keys.size_hint();
    let _ = (low, high, keys.len());
}
```

## ordered_values_next

[仕様を見る](../../../docs/System.Collections/types/OrderedDictionaryIterators.md#ordered_values_next)

```rust
use dotrs::System::Collections::OrderedValues;
use dotrs::prelude::*;

fn example() {
    let od: OrderedDictionary<&str, i32> = [("first", 10), ("second", 20)].into_iter().collect();
    let mut values: OrderedValues<'_, &str, i32> = od.values();
    while let Some(&v) = values.next() {
        let _ = v;
    }
}
```

## ordered_values_size_hint

[仕様を見る](../../../docs/System.Collections/types/OrderedDictionaryIterators.md#ordered_values_size_hint)

```rust
use dotrs::prelude::*;

fn example() {
    let od: OrderedDictionary<&str, i32> = [("x", 1), ("y", 2)].into_iter().collect();
    let values = od.values();
    let (low, high) = values.size_hint();
    let _ = (low, high, values.len());
}
```
