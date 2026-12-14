[仕様トップ](../../index.md) > [System.Collections](../index.md) > HashSetIterators ｜ [この型のコード例一覧へ](../../../examples/System.Collections/types/HashSetIterators.md)

# HashSetIterators (`SetIter`, `SetIntoIter`)

[`HashSet<T>`](../HashSet.md) の [`iter`](../HashSet.md#iter) および `IntoIterator` 実装が返すイテレータ型群です。内部では [`Dictionary`](./DictionaryIterators.md) の `Keys` および `IntoIter` をラップしており、要素を 1 つずつ巡回します。

* **名前空間：** `dotrs::System::Collections`
* **対応する .NET 11 型：** `HashSet<T>.Enumerator`
* **必要な Cargo Feature：** なし（常時有効）

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点**
> * **不変参照巡回と所有権消費巡回の分離：** `SetIter<'a, T>` は要素への不変参照 `&'a T` を返し、`SetIntoIter<T>` は `HashSet<T>` の所有権を消費して値 `T` を返します（ハッシュ集合の整合性を保つため可変参照イテレータはありません）。
> * **非決定な巡回順序：** 内部でランダムシードのハッシュテーブルを使用しているため、巡回順序は実行ごとに異なり、挿入順序は保持されません。
> * **実装トレイト範囲：** 2 型とも `Iterator`（`next`, `size_hint`）および `ExactSizeIterator` を直接実装しています（`FusedIterator` や `DoubleEndedIterator` は未実装です）。

---

## 型定義・トレイト実装一覧

| イテレータ型 | 生成元メソッド / `IntoIterator` | `Iterator::Item` | 実装トレイト |
| :--- | :--- | :--- | :--- |
| `SetIter<'a, T>` | `HashSet::iter(&self)` / `&HashSet<T>` | `&'a T` | `Iterator`, `ExactSizeIterator` |
| `SetIntoIter<T>` | `HashSet::into_iter(self)` | `T` | `Iterator`, `ExactSizeIterator` |

```rust
pub struct SetIter<'a, T> { /* 内部フィールド非公開 */ }
pub struct SetIntoIter<T> { /* 内部フィールド非公開 */ }
```

---

## メソッド一覧

| 型 | メソッド | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `SetIter<'a, T>` | `next` | `Option<&'a T>` | 次の要素への不変参照を取得 | [例](../../../examples/System.Collections/types/HashSetIterators.md#set_iter_next) |
| `SetIter<'a, T>` | `size_hint` | `(usize, Option<usize>)` | 残り正確な要素数 `(remaining, Some(remaining))` を取得 | [例](../../../examples/System.Collections/types/HashSetIterators.md#set_iter_size_hint) |
| `SetIntoIter<T>` | `next` | `Option<T>` | 次の要素の所有権を取得 | [例](../../../examples/System.Collections/types/HashSetIterators.md#set_into_iter_next) |
| `SetIntoIter<T>` | `size_hint` | `(usize, Option<usize>)` | 残り正確な要素数 `(remaining, Some(remaining))` を取得 | [例](../../../examples/System.Collections/types/HashSetIterators.md#set_into_iter_size_hint) |

---

## メソッド詳細

### set_iter_next

[コード例を見る](../../../examples/System.Collections/types/HashSetIterators.md#set_iter_next)

```rust
// impl<'a, T> Iterator for SetIter<'a, T>
fn next(&mut self) -> Option<&'a T>
```

内部の `Keys<'a, T, ()>` イテレータを進め、次の要素への不変参照 `&'a T` を返します。全要素を巡回した後は `None` を返します。

* **引数：** なし
* **戻り値：** 次の要素への参照（終端時は `None`）

### set_iter_size_hint

[コード例を見る](../../../examples/System.Collections/types/HashSetIterators.md#set_iter_size_hint)

```rust
// impl<'a, T> Iterator for SetIter<'a, T>
fn size_hint(&self) -> (usize, Option<usize>)
```

残りの正確な要素数 `(remaining, Some(remaining))` を返します。`ExactSizeIterator::len()` でも同じ残り要素数を $O(1)$ で取得できます。

* **引数：** なし
* **戻り値：** `(remaining, Some(remaining))`

### set_into_iter_next

[コード例を見る](../../../examples/System.Collections/types/HashSetIterators.md#set_into_iter_next)

```rust
// impl<T> Iterator for SetIntoIter<T>
fn next(&mut self) -> Option<T>
```

内部の `IntoIter<T, ()>` から次の要素 `T` の所有権を取り出して返します。全要素を取り出した後は `None` を返します。

* **引数：** なし
* **戻り値：** 次の要素 `T`（終端時は `None`）

### set_into_iter_size_hint

[コード例を見る](../../../examples/System.Collections/types/HashSetIterators.md#set_into_iter_size_hint)

```rust
// impl<T> Iterator for SetIntoIter<T>
fn size_hint(&self) -> (usize, Option<usize>)
```

残りの正確な要素数 `(remaining, Some(remaining))` を返します。

* **引数：** なし
* **戻り値：** `(remaining, Some(remaining))`
