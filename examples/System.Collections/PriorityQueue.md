[サンプル集トップ](../index.md) > [System.Collections](./index.md) > PriorityQueue ｜ [仕様リファレンスへ戻る](../../docs/System.Collections/PriorityQueue.md)

# PriorityQueue コード例

## new

[仕様を見る](../../docs/System.Collections/PriorityQueue.md#new)

```rust
use dotrs::prelude::*;

const EMPTY_TASKS: PriorityQueue<&str, u32> = PriorityQueue::new();

fn example() {
    let pq: PriorityQueue<String, i32> = PriorityQueue::new();
    let _ = (EMPTY_TASKS.is_empty(), pq.is_empty());
}
```

## with_capacity

[仕様を見る](../../docs/System.Collections/PriorityQueue.md#with_capacity)

```rust
use dotrs::prelude::*;

fn example() {
    let pq: PriorityQueue<&str, i32> = PriorityQueue::with_capacity(16);
    let _cap = pq.capacity();
}
```

## count

[仕様を見る](../../docs/System.Collections/PriorityQueue.md#count)

```rust
use dotrs::prelude::*;

fn example() {
    let mut pq = PriorityQueue::new();
    pq.enqueue("task-a", 2);
    pq.enqueue("task-b", 1);
    let total = pq.count();
    let _ = total;
}
```

## len

[仕様を見る](../../docs/System.Collections/PriorityQueue.md#len)

```rust
use dotrs::prelude::*;

fn example() {
    let mut pq = PriorityQueue::new();
    pq.enqueue("job", 10);
    let length = pq.len();
    let _ = length;
}
```

## is_empty

[仕様を見る](../../docs/System.Collections/PriorityQueue.md#is_empty)

```rust
use dotrs::prelude::*;

fn example() {
    let mut pq: PriorityQueue<&str, i32> = PriorityQueue::new();
    let before = pq.is_empty();
    pq.enqueue("init", 0);
    let after = pq.is_empty();
    let _ = (before, after);
}
```

## capacity

[仕様を見る](../../docs/System.Collections/PriorityQueue.md#capacity)

```rust
use dotrs::prelude::*;

fn example() {
    let pq: PriorityQueue<i32, i32> = PriorityQueue::with_capacity(8);
    let cap = pq.capacity();
    let _ = cap;
}
```

## clear

[仕様を見る](../../docs/System.Collections/PriorityQueue.md#clear)

```rust
use dotrs::prelude::*;

fn example() {
    let mut pq: PriorityQueue<&str, i32> = [("a", 3), ("b", 1)].into_iter().collect();
    let cap_before = pq.capacity();
    pq.clear();
    let _ = (pq.is_empty(), pq.capacity() == cap_before);
}
```

## reserve

[仕様を見る](../../docs/System.Collections/PriorityQueue.md#reserve)

```rust
use dotrs::prelude::*;

fn example() {
    let mut pq: PriorityQueue<i32, i32> = PriorityQueue::new();
    pq.reserve(32);
    for i in 0..32 {
        pq.enqueue(i, 32 - i);
    }
}
```

## shrink_to_fit

[仕様を見る](../../docs/System.Collections/PriorityQueue.md#shrink_to_fit)

```rust
use dotrs::prelude::*;

fn example() {
    let mut pq: PriorityQueue<i32, i32> = PriorityQueue::with_capacity(64);
    pq.enqueue(1, 1);
    pq.shrink_to_fit();
    let _ = pq.capacity();
}
```

## peek

[仕様を見る](../../docs/System.Collections/PriorityQueue.md#peek)

```rust
use dotrs::prelude::*;

fn example() {
    let mut pq = PriorityQueue::new();
    pq.enqueue("low", 30);
    pq.enqueue("urgent", 1);

    if let Some((task, priority)) = pq.peek() {
        let _ = (*task, *priority);
    }
}
```

## unordered_items

[仕様を見る](../../docs/System.Collections/PriorityQueue.md#unordered_items)

```rust
use dotrs::prelude::*;

fn example() {
    let pq: PriorityQueue<&str, i32> = [("a", 3), ("b", 1), ("c", 2)].into_iter().collect();
    let mut priority_sum = 0;
    for (_item, &prio) in pq.unordered_items() {
        priority_sum += prio;
    }
    let _ = priority_sum;
}
```

## enqueue

[仕様を見る](../../docs/System.Collections/PriorityQueue.md#enqueue)

```rust
use dotrs::prelude::*;

struct Job {
    id: u32,
}

fn example() {
    // TElement は Ord / Eq を実装していなくてもよい
    let mut pq = PriorityQueue::new();
    pq.enqueue(Job { id: 1 }, 20);
    pq.enqueue(Job { id: 2 }, 5);
    let _ = pq.len();
}
```

## dequeue

[仕様を見る](../../docs/System.Collections/PriorityQueue.md#dequeue)

```rust
use dotrs::prelude::*;

fn example() {
    let mut pq = PriorityQueue::new();
    pq.enqueue("later", 10);
    pq.enqueue("first", 1);

    while let Some(task) = pq.dequeue() {
        let _ = task;
    }
}
```

## dequeue_with_priority

[仕様を見る](../../docs/System.Collections/PriorityQueue.md#dequeue_with_priority)

```rust
use dotrs::prelude::*;

fn example() {
    let mut pq = PriorityQueue::new();
    pq.enqueue("mail", 5);
    pq.enqueue("alert", 1);

    if let Some((task, priority)) = pq.dequeue_with_priority() {
        let _ = (task, priority);
    }
}
```

## enqueue_dequeue

[仕様を見る](../../docs/System.Collections/PriorityQueue.md#enqueue_dequeue)

```rust
use dotrs::prelude::*;

fn example() {
    let mut pq = PriorityQueue::new();
    pq.enqueue("task-1", 10);
    pq.enqueue("task-2", 20);

    // 最小優先度 (10) より小さい優先度 (2) は挿入せず即返却
    let bypassed = pq.enqueue_dequeue("urgent", 2);
    // 先頭 (10) 以上の優先度 (15) は最小要素を取り出し "mid" を挿入
    let replaced = pq.enqueue_dequeue("mid", 15);
    let _ = (bypassed, replaced);
}
```

## into_sorted_vec

[仕様を見る](../../docs/System.Collections/PriorityQueue.md#into_sorted_vec)

```rust
use dotrs::prelude::*;

fn example() {
    let pq: PriorityQueue<&str, i32> = [("c", 30), ("a", 10), ("b", 20)].into_iter().collect();
    let sorted = pq.into_sorted_vec();
    for (name, prio) in &sorted {
        let _ = (name, prio);
    }
}
```
