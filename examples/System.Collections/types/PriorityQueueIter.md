[サンプル集トップ](../../index.md) > [System.Collections](../index.md) > PriorityQueueIter ｜ [仕様リファレンスへ戻る](../../../docs/System.Collections/types/PriorityQueueIter.md)

# PriorityQueueIter コード例

## next

[仕様を見る](../../../docs/System.Collections/types/PriorityQueueIter.md#next)

```rust
use dotrs::System::Collections::PriorityQueueIter;
use dotrs::prelude::*;

fn example() {
    let mut pq = PriorityQueue::new();
    pq.enqueue("task-a", 10);
    pq.enqueue("task-b", 5);
    pq.enqueue("task-c", 20);

    let mut it: PriorityQueueIter<'_, &str, i32> = pq.unordered_items();
    while let Some((task, priority)) = it.next() {
        let _ = (*task, *priority);
    }
}
```

## size_hint

[仕様を見る](../../../docs/System.Collections/types/PriorityQueueIter.md#size_hint)

```rust
use dotrs::prelude::*;

fn example() {
    let pq: PriorityQueue<&str, i32> = [("x", 2), ("y", 1), ("z", 3)].into_iter().collect();
    let it = pq.unordered_items();
    let (low, high) = it.size_hint();
    let _ = (low, high, it.len());
}
```
