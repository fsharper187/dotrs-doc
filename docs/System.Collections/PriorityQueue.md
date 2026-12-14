[仕様トップ](../index.md) > [System.Collections](./index.md) > PriorityQueue ｜ [このクラスのコード例一覧へ](../../examples/System.Collections/PriorityQueue.md)

# PriorityQueue

`PriorityQueue<TElement, TPriority>` は、最小の優先度（`TPriority`）を持つ要素が先頭に取り出される二分ヒープ（Min-Heap）優先度キューです。`TElement` は `Ord` や `Eq` を実装している必要がなく、`TPriority: Ord` のみで動作します。

* **名前空間：** `dotrs::System::Collections`（`dotrs::prelude::PriorityQueue` でも再公開）
* **対応する .NET 11 型：** `System.Collections.Generic.PriorityQueue<TElement, TPriority>`
* **必要な Cargo Feature：** なし（常時有効）

```rust
#[derive(Clone, Debug)]
pub struct PriorityQueue<TElement, TPriority> { /* 内部フィールド非公開 */ }
```

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点**
> * **Min-Heap（最小優先度先頭）への統一：** `.NET` と同じく `TPriority` が小さい要素ほど優先的に取り出されます。最大ヒープにしたい場合は `core::cmp::Reverse<TPriority>` 等を利用してください。
> * **Rust 構造特性・非 `Ord` 要素対応：** Rust 標準の `BinaryHeap<T>` と異なり、要素 `TElement` に `Ord` / `Eq` を要求しません。また `new()` は `const fn` であり、`static` / `const` 初期化が可能です。
> * **`Option` 返却による Panic-Free 取り出し：** `dequeue` / `dequeue_with_priority` / `peek` は空キュー時に例外を投げず `None` を返します。
> * **`enqueue_dequeue` のバイパス仕様：** キューが空の場合、または新しい要素の優先度が現在の最小優先度より厳密に小さい場合（`*root_p <= priority` が `false`）は、キューを変更せず引数 `(element, priority)` をそのまま返却します。
> * **`unordered_items` と `into_sorted_vec`：** .NET の `UnorderedItems` プロパティに対応する [`unordered_items()`](#unordered_items)（[`PriorityQueueIter`](./types/PriorityQueueIter.md) 返却）に加え、全要素を優先度昇順の `Vec<(TElement, TPriority)>` に変換する [`into_sorted_vec()`](#into_sorted_vec) を独自提供しています。
> * **O(N) ボトムアップ構築：** `FromIterator<(TElement, TPriority)>` および空状態での `Extend` は Floyd のボトムアップヒープ化（$O(N)$）を使用します。

---

## トレイト実装一覧

| トレイト | 型パラメータ境界 | 説明 |
| :--- | :--- | :--- |
| `Default` | なし | `PriorityQueue::new()` と等価な空キューを生成 |
| `Clone` | `TElement: Clone, TPriority: Clone` | 内部配列を複製 |
| `fmt::Debug` | `TElement: fmt::Debug, TPriority: fmt::Debug` | デバッグ整形出力 |
| `FromIterator<(TElement, TPriority)>` | `TPriority: Ord` | ペア列を収集し $O(N)$ ヒープ化で構築 |
| `Extend<(TElement, TPriority)>` | `TPriority: Ord` | 空なら一括 $O(N)$ ヒープ化、非空なら `reserve` 後に順次 `enqueue` |
| `IntoIterator` (`&'a PriorityQueue`) | なし | `Item = (&'a TElement, &'a TPriority)`、[`PriorityQueueIter`](./types/PriorityQueueIter.md) を返却 |
| `IntoIterator` (`PriorityQueue`) | なし | `Item = (TElement, TPriority)`、`alloc::vec::IntoIter<(TElement, TPriority)>`（ヒープ配列順）を返却 |

---

## メソッド一覧

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `new` | `PriorityQueue()` | `Self` | 空の `PriorityQueue` を `const` で生成 | [例](../../examples/System.Collections/PriorityQueue.md#new) |
| `with_capacity` | `PriorityQueue(Int32)` | `Self` | 指定初期容量で空の `PriorityQueue` を生成 | [例](../../examples/System.Collections/PriorityQueue.md#with_capacity) |
| `count` | `Count` | `usize` | 格納要素数を取得 | [例](../../examples/System.Collections/PriorityQueue.md#count) |
| `len` | `Count`（Rust 慣習） | `usize` | 格納要素数を取得 | [例](../../examples/System.Collections/PriorityQueue.md#len) |
| `is_empty` | `Count == 0` | `bool` | キューが空かどうかを判定 | [例](../../examples/System.Collections/PriorityQueue.md#is_empty) |
| `capacity` | `Capacity` | `usize` | 再確保なしで保持可能な容量を取得 | [例](../../examples/System.Collections/PriorityQueue.md#capacity) |
| `clear` | `Clear()` | `()` | 確保済みバッファを保持して全要素を削除 | [例](../../examples/System.Collections/PriorityQueue.md#clear) |
| `reserve` | `EnsureCapacity(Int32)` | `()` | 追加要素数分の容量を事前確保 | [例](../../examples/System.Collections/PriorityQueue.md#reserve) |
| `shrink_to_fit` | `TrimExcess()` | `()` | 現在の要素数に合わせて余剰容量を解放 | [例](../../examples/System.Collections/PriorityQueue.md#shrink_to_fit) |
| `peek` | `Peek()` / `TryPeek()` | `Option<(&TElement, &TPriority)>` | 最小優先度要素と優先度への参照を削除せずに取得 | [例](../../examples/System.Collections/PriorityQueue.md#peek) |
| `unordered_items` | `UnorderedItems` | [`PriorityQueueIter<'_, TElement, TPriority>`](./types/PriorityQueueIter.md) | 内部ヒープ配列順で要素と優先度を巡回 | [例](../../examples/System.Collections/PriorityQueue.md#unordered_items) |
| `enqueue` | `Enqueue(TElement, TPriority)` | `()` | 要素と優先度のペアを追加 | [例](../../examples/System.Collections/PriorityQueue.md#enqueue) |
| `dequeue` | `Dequeue()` / `TryDequeue()` | `Option<TElement>` | 最小優先度要素を取り出して返却 | [例](../../examples/System.Collections/PriorityQueue.md#dequeue) |
| `dequeue_with_priority` | `TryDequeue(out, out)` | `Option<(TElement, TPriority)>` | 最小優先度要素と優先度のペアを取り出して返却 | [例](../../examples/System.Collections/PriorityQueue.md#dequeue_with_priority) |
| `enqueue_dequeue` | `EnqueueDequeue(TElement, TPriority)` | `(TElement, TPriority)` | 1 回のヒープ操作で挿入と最小要素取り出しを実行 | [例](../../examples/System.Collections/PriorityQueue.md#enqueue_dequeue) |
| `into_sorted_vec` | なし（dotrs 独自拡張） | `Vec<(TElement, TPriority)>` | 全要素を優先度昇順の `Vec` へ変換して返却 | [例](../../examples/System.Collections/PriorityQueue.md#into_sorted_vec) |

---

## メソッド詳細

### new

[コード例を見る](../../examples/System.Collections/PriorityQueue.md#new)

```rust
pub const fn new() -> Self
```

空の `PriorityQueue<TElement, TPriority>` を生成します。`const fn` のため定数・静的変数の初期化にも使用でき、最初の要素追加までヒープ確保を行いません。

* **引数：** なし
* **戻り値：** 空の `PriorityQueue<TElement, TPriority>`

### with_capacity

[コード例を見る](../../examples/System.Collections/PriorityQueue.md#with_capacity)

```rust
pub fn with_capacity(capacity: usize) -> Self
```

指定した初期容量 `capacity` で空の `PriorityQueue` を生成します。

* **引数：** `capacity` — 事前確保する要素数
* **戻り値：** 指定容量を持つ `PriorityQueue<TElement, TPriority>`

### count

[コード例を見る](../../examples/System.Collections/PriorityQueue.md#count)

```rust
pub fn count(&self) -> usize
```

キューに格納されている要素数を返します（.NET の `Count` プロパティ相当）。

* **引数：** なし
* **戻り値：** 要素数

### len

[コード例を見る](../../examples/System.Collections/PriorityQueue.md#len)

```rust
pub fn len(&self) -> usize
```

キューに格納されている要素数を返します（Rust 標準慣習名）。

* **引数：** なし
* **戻り値：** 要素数

### is_empty

[コード例を見る](../../examples/System.Collections/PriorityQueue.md#is_empty)

```rust
pub fn is_empty(&self) -> bool
```

キューが空かどうかを判定します。

* **引数：** なし
* **戻り値：** 空であれば `true`、要素が 1 つ以上あれば `false`

### capacity

[コード例を見る](../../examples/System.Collections/PriorityQueue.md#capacity)

```rust
pub fn capacity(&self) -> usize
```

内部バッファが再確保なしで保持できる要素数を返します。

* **引数：** なし
* **戻り値：** 確保済み容量

### clear

[コード例を見る](../../examples/System.Collections/PriorityQueue.md#clear)

```rust
pub fn clear(&mut self)
```

確保済みのバッファ容量を維持したまま、キュー内の全要素を削除します。

* **引数：** なし
* **戻り値：** なし

### reserve

[コード例を見る](../../examples/System.Collections/PriorityQueue.md#reserve)

```rust
pub fn reserve(&mut self, additional: usize)
```

現在の要素数に加えて、さらに `additional` 個の要素を再確保なしで格納できるよう容量を事前確保します。

* **引数：** `additional` — 追加で格納予定の要素数
* **戻り値：** なし

### shrink_to_fit

[コード例を見る](../../examples/System.Collections/PriorityQueue.md#shrink_to_fit)

```rust
pub fn shrink_to_fit(&mut self)
```

現在の要素数に合わせて内部バッファの余剰容量を解放します。

* **引数：** なし
* **戻り値：** なし

### peek

[コード例を見る](../../examples/System.Collections/PriorityQueue.md#peek)

```rust
pub fn peek(&self) -> Option<(&TElement, &TPriority)>
```

最小の優先度を持つ要素と優先度への不変参照を削除せずに返します。

* **引数：** なし
* **戻り値：** `Some((&element, &priority))`（空の場合は `None`）

### unordered_items

[コード例を見る](../../examples/System.Collections/PriorityQueue.md#unordered_items)

```rust
pub fn unordered_items(&self) -> PriorityQueueIter<'_, TElement, TPriority>
```

ヒープ内部配列の並び順（優先度順は保証されません）で全要素と優先度の参照ペアを巡回するイテレータ [`PriorityQueueIter<'_, TElement, TPriority>`](./types/PriorityQueueIter.md) を返します。

* **引数：** なし
* **戻り値：** `PriorityQueueIter<'_, TElement, TPriority>`

### enqueue

[コード例を見る](../../examples/System.Collections/PriorityQueue.md#enqueue)

```rust
pub fn enqueue(&mut self, element: TElement, priority: TPriority)
where
    TPriority: Ord,
```

要素 `element` と優先度 `priority` のペアをキューへ追加し、二分ヒープ条件を再構築します（計算量 $O(\log N)$）。

* **引数：** `element` — 追加する要素、`priority` — 優先度（小さいほど先頭）
* **戻り値：** なし

### dequeue

[コード例を見る](../../examples/System.Collections/PriorityQueue.md#dequeue)

```rust
pub fn dequeue(&mut self) -> Option<TElement>
where
    TPriority: Ord,
```

最小の優先度を持つ要素をキューから取り出して返します（計算量 $O(\log N)$）。

* **引数：** なし
* **戻り値：** 最小優先度要素（空の場合は `None`）

### dequeue_with_priority

[コード例を見る](../../examples/System.Collections/PriorityQueue.md#dequeue_with_priority)

```rust
pub fn dequeue_with_priority(&mut self) -> Option<(TElement, TPriority)>
where
    TPriority: Ord,
```

最小の優先度を持つ要素と優先度のペア `(TElement, TPriority)` をキューから取り出して返します。

* **引数：** なし
* **戻り値：** 最小優先度の `(element, priority)` ペア（空の場合は `None`）

### enqueue_dequeue

[コード例を見る](../../examples/System.Collections/PriorityQueue.md#enqueue_dequeue)

```rust
pub fn enqueue_dequeue(
    &mut self,
    element: TElement,
    priority: TPriority,
) -> (TElement, TPriority)
where
    TPriority: Ord,
```

新しい要素を挿入しつつ最小の優先度を持つ要素を 1 回のヒープ操作（$O(\log N)$）で取り出します。`enqueue` と `dequeue` を個別に呼ぶよりもヒープ操作を 1 回分削減できます。

* **引数：** `element` — 挿入する要素、`priority` — 優先度
* **戻り値：** 取り出された最小優先度の `(TElement, TPriority)` ペア
* **境界挙動：**
  * キューが空の場合：キューを変更せず、引数 `(element, priority)` をそのまま返します。
  * キュー先頭要素の優先度 `root_p` に対して `priority < root_p` の場合：新規要素が最小であるためキューを変更せず、引数 `(element, priority)` をそのまま返します。
  * `root_p <= priority` の場合：先頭要素を取り出して新規ペアで置き換え、ルートから `sift_down` を 1 回だけ実行して取り出した先頭要素を返します。

### into_sorted_vec

[コード例を見る](../../examples/System.Collections/PriorityQueue.md#into_sorted_vec)

```rust
pub fn into_sorted_vec(mut self) -> Vec<(TElement, TPriority)>
where
    TPriority: Ord,
```

キューの所有権を消費し、全要素を優先度の昇順に並べ替えた `Vec<(TElement, TPriority)>` を返します（インプレースヒープソート＋反転、計算量 $O(N \log N)$）。

* **引数：** なし
* **戻り値：** 優先度の昇順に並んだ `(TElement, TPriority)` の `Vec`
