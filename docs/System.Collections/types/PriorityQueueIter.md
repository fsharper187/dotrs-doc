[仕様トップ](../../index.md) > [System.Collections](../index.md) > PriorityQueueIter ｜ [この型のコード例一覧へ](../../../examples/System.Collections/types/PriorityQueueIter.md)

# PriorityQueueIter

[`PriorityQueue::unordered_items`](../PriorityQueue.md#unordered_items) および `&PriorityQueue<TElement, TPriority>` の `IntoIterator` 実装が返すイテレータ型です。内部の二分ヒープ配列を先頭から順に走査し、`(&TElement, &TPriority)` を返します。

* **名前空間：** `dotrs::System::Collections`
* **対応する .NET 11 型：** `PriorityQueue<TElement, TPriority>.UnorderedItemsCollection`（列挙子相当）
* **必要な Cargo Feature：** なし（常時有効）

```rust
pub struct PriorityQueueIter<'a, TElement, TPriority> { /* 内部フィールド非公開 */ }
```

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点**
> * **優先度順ではなくヒープ配列順：** ヒープ内部配列（`Vec<(TElement, TPriority)>` のスライス）をそのまま巡回するため、出力は優先度順になりません。優先度の昇順に取り出したい場合は [`PriorityQueue::dequeue_with_priority`](../PriorityQueue.md#dequeue_with_priority) または [`PriorityQueue::into_sorted_vec`](../PriorityQueue.md#into_sorted_vec) を使用してください。
> * **所有権消費型 `IntoIterator` との違い：** 所有権を消費する `PriorityQueue<TElement, TPriority>::into_iter(self)` は `PriorityQueueIter` ではなく `alloc::vec::IntoIter<(TElement, TPriority)>` を返します（こちらもヒープ配列順です）。
> * **実装トレイト範囲：** `Iterator`（`next`, `size_hint`）および `ExactSizeIterator` を直接実装しています（`FusedIterator` や `DoubleEndedIterator` は未実装です）。

---

## トレイト実装一覧

| トレイト | `Item` | 説明 |
| :--- | :--- | :--- |
| `Iterator` | `(&'a TElement, &'a TPriority)` | ヒープ配列順に次の `(要素参照, 優先度参照)` を取得 |
| `ExactSizeIterator` | `(&'a TElement, &'a TPriority)` | 残り正確な要素数 `len()` を $O(1)$ で取得 |

---

## メソッド一覧

| メソッド | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- |
| `next` | `Option<(&'a TElement, &'a TPriority)>` | 次の要素と優先度の参照ペアを取得 | [例](../../../examples/System.Collections/types/PriorityQueueIter.md#next) |
| `size_hint` | `(usize, Option<usize>)` | 残り正確な要素数を取得 | [例](../../../examples/System.Collections/types/PriorityQueueIter.md#size_hint) |

---

## メソッド詳細

### next

[コード例を見る](../../../examples/System.Collections/types/PriorityQueueIter.md#next)

```rust
// impl<'a, TElement, TPriority> Iterator for PriorityQueueIter<'a, TElement, TPriority>
fn next(&mut self) -> Option<(&'a TElement, &'a TPriority)>
```

内部スライスイテレータを進め、次の要素と優先度への参照ペア `(&'a TElement, &'a TPriority)` を返します。終端に到達した場合は `None` を返します。

* **引数：** なし
* **戻り値：** 次の `(要素参照, 優先度参照)` ペア（終端時は `None`）

### size_hint

[コード例を見る](../../../examples/System.Collections/types/PriorityQueueIter.md#size_hint)

```rust
// impl<'a, TElement, TPriority> Iterator for PriorityQueueIter<'a, TElement, TPriority>
fn size_hint(&self) -> (usize, Option<usize>)
```

残りの正確な要素数を `(len, Some(len))` として返します。`ExactSizeIterator::len()` でも同じ値を得られます。

* **引数：** なし
* **戻り値：** `(len, Some(len))`
