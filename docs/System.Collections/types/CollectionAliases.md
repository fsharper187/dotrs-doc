[仕様トップ](../../index.md) > [System.Collections](../index.md) > CollectionAliases ｜ [この型のコード例一覧へ](../../../examples/System.Collections/types/CollectionAliases.md)

# CollectionAliases (`List`, `Queue`, `SortedDictionary`, `SortedSet`)

`System.Collections` 名前空間では、Rust の `alloc` クレートが提供する標準汎用コレクション型を .NET 親和の名称で型エイリアス公開しています。すべて独立した新規ラッパー型ではなく、元の `alloc` 型そのものと同一の型です。

* **名前空間：** `dotrs::System::Collections`
* **対応する .NET 11 型：** `List<T>`, `Queue<T>`, `SortedDictionary<TKey, TValue>`, `SortedSet<T>`
* **必要な Cargo Feature：** なし（常時有効）

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点**
> * **Rust `alloc` 型の直接エイリアス：** 独自のラッパー構造体ではないため、すべてのメソッドは Rust 標準 `Vec<T>` / `VecDeque<T>` / `BTreeMap<K, V>` / `BTreeSet<T>` の仕様に準拠します。
> * **Panic-Free 利用上の注意（添字アクセス禁止）：** `Vec<T>` や `VecDeque<T>` は Rust 標準の `Index`（`list[i]`）を持ちますが、`panic = "abort"` 環境で範囲外アクセスによる即座の異常終了を防ぐため、`dotrs` では **`list.get(i)` / `list.get_mut(i)` / `list.first()` / `queue.front()` / `queue.pop_front()`** 等の `Option` 返却メソッドの使用を推奨します。
> * **`SortedSet<T>` の `prelude` 非収録：** `List`, `Queue`, `SortedDictionary` は `dotrs::prelude::*` でも再公開されていますが、`SortedSet` は `dotrs::System::Collections::SortedSet` からのみ直接インポートできます。

---

## 型エイリアス定義一覧

| 型エイリアス | 定義元（`alloc` 型） | 対応する .NET 11 型 | `prelude` 再公開 | 特徴 |
| :--- | :--- | :--- | :--- | :--- |
| `List<T>` | `alloc::vec::Vec<T>` | `System.Collections.Generic.List<T>` | あり | 連続メモリ上の可変長動的配列 |
| `Queue<T>` | `alloc::collections::VecDeque<T>` | `System.Collections.Generic.Queue<T>` | あり | 両端 O(1) 操作可能なリングバッファキュー |
| `SortedDictionary<K, V>` | `alloc::collections::BTreeMap<K, V>` | `System.Collections.Generic.SortedDictionary<TKey, TValue>` | あり | キー昇順（`K: Ord`）の B-Tree 連想配列 |
| `SortedSet<T>` | `alloc::collections::BTreeSet<T>` | `System.Collections.Generic.SortedSet<T>` | なし | 要素昇順（`T: Ord`）の B-Tree 集合 |

```rust
pub type List<T> = alloc::vec::Vec<T>;
pub type Queue<T> = alloc::collections::VecDeque<T>;
pub type SortedDictionary<K, V> = alloc::collections::BTreeMap<K, V>;
pub type SortedSet<T> = alloc::collections::BTreeSet<T>;
```

---

## .NET 11 主要操作との対応指針

### `List<T>` (`Vec<T>`)

| .NET 11 API | 推奨される Rust (`List<T>`) 操作 | コード例 |
| :--- | :--- | :--- |
| `new List<T>()` / `new List<T>(cap)` | `List::new()` / `List::with_capacity(cap)` | [例](../../../examples/System.Collections/types/CollectionAliases.md#list_usage) |
| `Add(item)` / `Insert(i, item)` | `push(item)` / `insert(i, item)`（`i <= len()` 事前確認） | [例](../../../examples/System.Collections/types/CollectionAliases.md#list_usage) |
| `list[i]`（安全な参照） | `list.get(i)` / `list.get_mut(i)` | [例](../../../examples/System.Collections/types/CollectionAliases.md#list_usage) |
| `Count` / `Clear()` / `Contains(x)` | `len()` / `clear()` / `contains(&x)` | [例](../../../examples/System.Collections/types/CollectionAliases.md#list_usage) |

### `Queue<T>` (`VecDeque<T>`)

| .NET 11 API | 推奨される Rust (`Queue<T>`) 操作 | コード例 |
| :--- | :--- | :--- |
| `Enqueue(item)` | `push_back(item)` | [例](../../../examples/System.Collections/types/CollectionAliases.md#queue_usage) |
| `TryDequeue(out item)` | `pop_front()` -> `Option<T>` | [例](../../../examples/System.Collections/types/CollectionAliases.md#queue_usage) |
| `TryPeek(out item)` | `front()` -> `Option<&T>` | [例](../../../examples/System.Collections/types/CollectionAliases.md#queue_usage) |
| `Count` / `Clear()` | `len()` / `clear()` | [例](../../../examples/System.Collections/types/CollectionAliases.md#queue_usage) |

### `SortedDictionary<K, V>` (`BTreeMap<K, V>`)

| .NET 11 API | 推奨される Rust (`SortedDictionary<K, V>`) 操作 | コード例 |
| :--- | :--- | :--- |
| `Add(k, v)` / `dict[k] = v` | `insert(k, v)` | [例](../../../examples/System.Collections/types/CollectionAliases.md#sorted_dictionary_usage) |
| `TryGetValue(k, out v)` | `get(&k)` -> `Option<&V>` | [例](../../../examples/System.Collections/types/CollectionAliases.md#sorted_dictionary_usage) |
| `ContainsKey(k)` / `Remove(k)` | `contains_key(&k)` / `remove(&k)` | [例](../../../examples/System.Collections/types/CollectionAliases.md#sorted_dictionary_usage) |
| 範囲検索・順序巡回 | `range(start..end)` / `iter()`（キー昇順） | [例](../../../examples/System.Collections/types/CollectionAliases.md#sorted_dictionary_usage) |

### `SortedSet<T>` (`BTreeSet<T>`)

| .NET 11 API | 推奨される Rust (`SortedSet<T>`) 操作 | コード例 |
| :--- | :--- | :--- |
| `Add(item)` / `Remove(item)` | `insert(item)` / `remove(&item)` | [例](../../../examples/System.Collections/types/CollectionAliases.md#sorted_set_usage) |
| `Min` / `Max` | `first()` / `last()` -> `Option<&T>` | [例](../../../examples/System.Collections/types/CollectionAliases.md#sorted_set_usage) |
| `GetViewBetween(min, max)` | `range(min..=max)` | [例](../../../examples/System.Collections/types/CollectionAliases.md#sorted_set_usage) |
| `IsSubsetOf` / `Overlaps` | `is_subset(&other)` / `!is_disjoint(&other)` | [例](../../../examples/System.Collections/types/CollectionAliases.md#sorted_set_usage) |
