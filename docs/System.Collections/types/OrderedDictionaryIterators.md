[仕様トップ](../../index.md) > [System.Collections](../index.md) > OrderedDictionaryIterators ｜ [この型のコード例一覧へ](../../../examples/System.Collections/types/OrderedDictionaryIterators.md)

# OrderedDictionaryIterators (`OrderedIter`, `OrderedIterMut`, `OrderedIntoIter`, `OrderedKeys`, `OrderedValues`)

[`OrderedDictionary<K, V>`](../OrderedDictionary.md) の各種巡回メソッドおよび `IntoIterator` 実装が返すイテレータ型群です。すべて **挿入順序**（インデックス `0, 1, 2, ...` 順）どおりに要素を巡回し、`Iterator` と `ExactSizeIterator` を実装しています。

* **名前空間：** `dotrs::System::Collections`
* **対応する .NET 11 型：** `OrderedDictionary<TKey, TValue>.Enumerator` / `KeyCollection.Enumerator` / `ValueCollection.Enumerator`
* **必要な Cargo Feature：** なし（常時有効）

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点**
> * **挿入順序の厳密保証：** [`DictionaryIterators`](./DictionaryIterators.md) と異なり、内部の順序配列 `entries` を先頭から走査するため、常に現在のインデックス順で要素を返します（`swap_remove` を実行した場合はスワップ後の並び順になります）。
> * **型別の独立イテレータ：** 不変参照（`OrderedIter`）・可変値参照（`OrderedIterMut`）・所有権消費（`OrderedIntoIter`）・キー専用（`OrderedKeys`）・値専用（`OrderedValues`）を個別の型として提供しています。
> * **実装トレイト範囲：** 5 型すべてが `Iterator`（`next`, `size_hint`）および `ExactSizeIterator` を実装しています（`FusedIterator` や `DoubleEndedIterator` は未実装です）。

---

## 型定義・トレイト実装一覧

| イテレータ型 | 生成元メソッド / `IntoIterator` | `Iterator::Item` | 実装トレイト |
| :--- | :--- | :--- | :--- |
| `OrderedIter<'a, K, V>` | `OrderedDictionary::iter(&self)` / `&OrderedDictionary` | `(&'a K, &'a V)` | `Iterator`, `ExactSizeIterator` |
| `OrderedIterMut<'a, K, V>` | `OrderedDictionary::iter_mut(&mut self)` / `&mut OrderedDictionary` | `(&'a K, &'a mut V)` | `Iterator`, `ExactSizeIterator` |
| `OrderedIntoIter<K, V>` | `OrderedDictionary::into_iter(self)` | `(K, V)` | `Iterator`, `ExactSizeIterator` |
| `OrderedKeys<'a, K, V>` | `OrderedDictionary::keys(&self)` | `&'a K` | `Iterator`, `ExactSizeIterator` |
| `OrderedValues<'a, K, V>` | `OrderedDictionary::values(&self)` | `&'a V` | `Iterator`, `ExactSizeIterator` |

```rust
pub struct OrderedIter<'a, K, V> { /* 内部フィールド非公開 */ }
pub struct OrderedIterMut<'a, K, V> { /* 内部フィールド非公開 */ }
pub struct OrderedIntoIter<K, V> { /* 内部フィールド非公開 */ }
pub struct OrderedKeys<'a, K, V> { /* 内部フィールド非公開 */ }
pub struct OrderedValues<'a, K, V> { /* 内部フィールド非公開 */ }
```

---

## メソッド一覧

| 型 | メソッド | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `OrderedIter<'a, K, V>` | `next` | `Option<(&'a K, &'a V)>` | 挿入順で次の `(キー参照, 値参照)` を取得 | [例](../../../examples/System.Collections/types/OrderedDictionaryIterators.md#ordered_iter_next) |
| `OrderedIter<'a, K, V>` | `size_hint` | `(usize, Option<usize>)` | 残り正確な要素数 `(remaining, Some(remaining))` を取得 | [例](../../../examples/System.Collections/types/OrderedDictionaryIterators.md#ordered_iter_size_hint) |
| `OrderedIterMut<'a, K, V>` | `next` | `Option<(&'a K, &'a mut V)>` | 挿入順で次の `(キー参照, 値の可変参照)` を取得 | [例](../../../examples/System.Collections/types/OrderedDictionaryIterators.md#ordered_iter_mut_next) |
| `OrderedIterMut<'a, K, V>` | `size_hint` | `(usize, Option<usize>)` | 残り正確な要素数 `(remaining, Some(remaining))` を取得 | [例](../../../examples/System.Collections/types/OrderedDictionaryIterators.md#ordered_iter_mut_size_hint) |
| `OrderedIntoIter<K, V>` | `next` | `Option<(K, V)>` | 挿入順で次の所有権付き `(キー, 値)` を取得 | [例](../../../examples/System.Collections/types/OrderedDictionaryIterators.md#ordered_into_iter_next) |
| `OrderedIntoIter<K, V>` | `size_hint` | `(usize, Option<usize>)` | 残り正確な要素数 `(remaining, Some(remaining))` を取得 | [例](../../../examples/System.Collections/types/OrderedDictionaryIterators.md#ordered_into_iter_size_hint) |
| `OrderedKeys<'a, K, V>` | `next` | `Option<&'a K>` | 挿入順で次のキー参照を取得 | [例](../../../examples/System.Collections/types/OrderedDictionaryIterators.md#ordered_keys_next) |
| `OrderedKeys<'a, K, V>` | `size_hint` | `(usize, Option<usize>)` | 残り正確な要素数 `(remaining, Some(remaining))` を取得 | [例](../../../examples/System.Collections/types/OrderedDictionaryIterators.md#ordered_keys_size_hint) |
| `OrderedValues<'a, K, V>` | `next` | `Option<&'a V>` | 挿入順で次の値参照を取得 | [例](../../../examples/System.Collections/types/OrderedDictionaryIterators.md#ordered_values_next) |
| `OrderedValues<'a, K, V>` | `size_hint` | `(usize, Option<usize>)` | 残り正確な要素数 `(remaining, Some(remaining))` を取得 | [例](../../../examples/System.Collections/types/OrderedDictionaryIterators.md#ordered_values_size_hint) |

---

## メソッド詳細

### ordered_iter_next

[コード例を見る](../../../examples/System.Collections/types/OrderedDictionaryIterators.md#ordered_iter_next)

```rust
// impl<'a, K, V> Iterator for OrderedIter<'a, K, V>
fn next(&mut self) -> Option<(&'a K, &'a V)>
```

内部のエントリ列を先頭から順に走査し、次の `(&'a K, &'a V)` ペアを挿入順序どおりに返します。

* **引数：** なし
* **戻り値：** 次のキーと値の参照ペア（終端時は `None`）

### ordered_iter_size_hint

[コード例を見る](../../../examples/System.Collections/types/OrderedDictionaryIterators.md#ordered_iter_size_hint)

```rust
// impl<'a, K, V> Iterator for OrderedIter<'a, K, V>
fn size_hint(&self) -> (usize, Option<usize>)
```

残りの正確な要素数 `(remaining, Some(remaining))` を返します。

* **引数：** なし
* **戻り値：** `(remaining, Some(remaining))`

### ordered_iter_mut_next

[コード例を見る](../../../examples/System.Collections/types/OrderedDictionaryIterators.md#ordered_iter_mut_next)

```rust
// impl<'a, K, V> Iterator for OrderedIterMut<'a, K, V>
fn next(&mut self) -> Option<(&'a K, &'a mut V)>
```

挿入順序どおりにキーの不変参照と値の可変参照のペア `(&'a K, &'a mut V)` を返します。

* **引数：** なし
* **戻り値：** 次のキー参照と値の可変参照（終端時は `None`）

### ordered_iter_mut_size_hint

[コード例を見る](../../../examples/System.Collections/types/OrderedDictionaryIterators.md#ordered_iter_mut_size_hint)

```rust
// impl<'a, K, V> Iterator for OrderedIterMut<'a, K, V>
fn size_hint(&self) -> (usize, Option<usize>)
```

残りの正確な要素数 `(remaining, Some(remaining))` を返します。

* **引数：** なし
* **戻り値：** `(remaining, Some(remaining))`

### ordered_into_iter_next

[コード例を見る](../../../examples/System.Collections/types/OrderedDictionaryIterators.md#ordered_into_iter_next)

```rust
// impl<K, V> Iterator for OrderedIntoIter<K, V>
fn next(&mut self) -> Option<(K, V)>
```

`OrderedDictionary<K, V>` の所有権を消費し、挿入順序どおりに次の `(K, V)` ペアを取り出して返します。

* **引数：** なし
* **戻り値：** 次の所有権付き `(K, V)` ペア（終端時は `None`）

### ordered_into_iter_size_hint

[コード例を見る](../../../examples/System.Collections/types/OrderedDictionaryIterators.md#ordered_into_iter_size_hint)

```rust
// impl<K, V> Iterator for OrderedIntoIter<K, V>
fn size_hint(&self) -> (usize, Option<usize>)
```

残りの正確な要素数 `(remaining, Some(remaining))` を返します。

* **引数：** なし
* **戻り値：** `(remaining, Some(remaining))`

### ordered_keys_next

[コード例を見る](../../../examples/System.Collections/types/OrderedDictionaryIterators.md#ordered_keys_next)

```rust
// impl<'a, K, V> Iterator for OrderedKeys<'a, K, V>
fn next(&mut self) -> Option<&'a K>
```

挿入順序どおりに次のキーへの参照 `&'a K` を返します。

* **引数：** なし
* **戻り値：** 次のキーへの参照（終端時は `None`）

### ordered_keys_size_hint

[コード例を見る](../../../examples/System.Collections/types/OrderedDictionaryIterators.md#ordered_keys_size_hint)

```rust
// impl<'a, K, V> Iterator for OrderedKeys<'a, K, V>
fn size_hint(&self) -> (usize, Option<usize>)
```

残りの正確なキー数 `(remaining, Some(remaining))` を返します。

* **引数：** なし
* **戻り値：** `(remaining, Some(remaining))`

### ordered_values_next

[コード例を見る](../../../examples/System.Collections/types/OrderedDictionaryIterators.md#ordered_values_next)

```rust
// impl<'a, K, V> Iterator for OrderedValues<'a, K, V>
fn next(&mut self) -> Option<&'a V>
```

挿入順序どおりに次の値への参照 `&'a V` を返します。

* **引数：** なし
* **戻り値：** 次の値への参照（終端時は `None`）

### ordered_values_size_hint

[コード例を見る](../../../examples/System.Collections/types/OrderedDictionaryIterators.md#ordered_values_size_hint)

```rust
// impl<'a, K, V> Iterator for OrderedValues<'a, K, V>
fn size_hint(&self) -> (usize, Option<usize>)
```

残りの正確な値数 `(remaining, Some(remaining))` を返します。

* **引数：** なし
* **戻り値：** `(remaining, Some(remaining))`
