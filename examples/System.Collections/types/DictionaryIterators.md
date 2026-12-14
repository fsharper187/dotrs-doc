[サンプル集トップ](../../index.md) > [System.Collections](../index.md) > DictionaryIterators ｜ [仕様リファレンスへ戻る](../../../docs/System.Collections/types/DictionaryIterators.md)

# DictionaryIterators コード例

## iter_next

[仕様を見る](../../../docs/System.Collections/types/DictionaryIterators.md#iter_next)

```rust
use dotrs::System::Collections::Iter;
use dotrs::prelude::*;

fn example() {
    let mut dict: Dictionary<&str, i32> = Dictionary::new();
    dict.insert("a", 1);
    dict.insert("b", 2);

    let mut it: Iter<'_, &str, i32> = dict.iter();
    while let Some((k, v)) = it.next() {
        let _ = (*k, *v);
    }
}
```

## iter_size_hint

[仕様を見る](../../../docs/System.Collections/types/DictionaryIterators.md#iter_size_hint)

```rust
use dotrs::prelude::*;

fn example() {
    let mut dict: Dictionary<&str, i32> = Dictionary::new();
    dict.insert("x", 10);
    dict.insert("y", 20);

    let mut it = dict.iter();
    let (low, high) = it.size_hint();
    let exact_len = it.len();
    let _ = (low, high, exact_len);
    let _ = it.next();
}
```

## iter_mut_next

[仕様を見る](../../../docs/System.Collections/types/DictionaryIterators.md#iter_mut_next)

```rust
use dotrs::System::Collections::IterMut;
use dotrs::prelude::*;

fn example() {
    let mut dict: Dictionary<&str, i32> = Dictionary::new();
    dict.insert("alpha", 1);
    dict.insert("beta", 2);

    let mut it: IterMut<'_, &str, i32> = dict.iter_mut();
    while let Some((_k, v)) = it.next() {
        *v *= 10;
    }
}
```

## iter_mut_size_hint

[仕様を見る](../../../docs/System.Collections/types/DictionaryIterators.md#iter_mut_size_hint)

```rust
use dotrs::prelude::*;

fn example() {
    let mut dict: Dictionary<i32, i32> = [(1, 100), (2, 200)].into_iter().collect();
    let it = dict.iter_mut();
    let (low, high) = it.size_hint();
    let _ = (low, high, it.len());
}
```

## into_iter_next

[仕様を見る](../../../docs/System.Collections/types/DictionaryIterators.md#into_iter_next)

```rust
use dotrs::System::Collections::IntoIter;
use dotrs::prelude::*;

fn example() {
    let mut dict: Dictionary<String, i32> = Dictionary::new();
    dict.insert(String::from("k1"), 1);

    let mut it: IntoIter<String, i32> = dict.into_iter();
    while let Some((k, v)) = it.next() {
        let _ = (k, v);
    }
}
```

## into_iter_size_hint

[仕様を見る](../../../docs/System.Collections/types/DictionaryIterators.md#into_iter_size_hint)

```rust
use dotrs::prelude::*;

fn example() {
    let dict: Dictionary<i32, &str> = [(1, "one"), (2, "two")].into_iter().collect();
    let it = dict.into_iter();
    let (low, high) = it.size_hint();
    let _ = (low, high, it.len());
}
```

## keys_next

[仕様を見る](../../../docs/System.Collections/types/DictionaryIterators.md#keys_next)

```rust
use dotrs::System::Collections::Keys;
use dotrs::prelude::*;

fn example() {
    let dict: Dictionary<&str, i32> = [("host", 1), ("port", 2)].into_iter().collect();
    let mut keys: Keys<'_, &str, i32> = dict.keys();
    while let Some(k) = keys.next() {
        let _ = *k;
    }
}
```

## keys_size_hint

[仕様を見る](../../../docs/System.Collections/types/DictionaryIterators.md#keys_size_hint)

```rust
use dotrs::prelude::*;

fn example() {
    let dict: Dictionary<i32, i32> = [(1, 10), (2, 20), (3, 30)].into_iter().collect();
    let keys = dict.keys();
    let (low, high) = keys.size_hint();
    let _ = (low, high, keys.len());
}
```

## values_next

[仕様を見る](../../../docs/System.Collections/types/DictionaryIterators.md#values_next)

```rust
use dotrs::System::Collections::Values;
use dotrs::prelude::*;

fn example() {
    let dict: Dictionary<&str, i32> = [("a", 10), ("b", 20)].into_iter().collect();
    let mut values: Values<'_, &str, i32> = dict.values();
    let mut sum = 0;
    while let Some(&v) = values.next() {
        sum += v;
    }
    let _ = sum;
}
```

## values_size_hint

[仕様を見る](../../../docs/System.Collections/types/DictionaryIterators.md#values_size_hint)

```rust
use dotrs::prelude::*;

fn example() {
    let dict: Dictionary<&str, i32> = [("a", 1), ("b", 2)].into_iter().collect();
    let values = dict.values();
    let (low, high) = values.size_hint();
    let _ = (low, high, values.len());
}
```
