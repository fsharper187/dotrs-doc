[サンプル集トップ](../index.md) > [System.Threading](./index.md) > LazyLock ｜ [仕様リファレンスへ戻る](../../docs/System.Threading/LazyLock.md)

# LazyLock コード例

[`LazyLock<T, F>`](../../docs/System.Threading/LazyLock.md) の全公開関数・メソッドおよび `Deref` / `Default` 利用の Panic-Free なコンパイル可能コード例です。

## new
[仕様を見る](../../docs/System.Threading/LazyLock.md#new)

```rust
use dotrs::prelude::*;

fn compute_magic_number() -> i32 {
    40 + 2
}

static STATIC_MAGIC: LazyLock<i32> = LazyLock::new(compute_magic_number as fn() -> i32);

fn static_lazy_example() -> i32 {
    // 初回の間接参照（Deref）時にのみ compute_magic_number が実行される
    *STATIC_MAGIC
}
```

## force
[仕様を見る](../../docs/System.Threading/LazyLock.md#force)

```rust
use core::sync::atomic::{AtomicUsize, Ordering};
use dotrs::System::Threading::spawn_thread;
use dotrs::prelude::*;

fn force_once_across_threads() -> (usize, bool) {
    let eval_count = Arc::new(AtomicUsize::new(0));
    let count_ref = Arc::clone(&eval_count);
    let prefix = String::from("lazy-");

    let shared = Arc::new(LazyLock::new(move || {
        count_ref.fetch_add(1, Ordering::SeqCst);
        format!("{prefix}ok")
    }));

    let mut handles = Vec::new();
    for _ in 0..4 {
        let cell = Arc::clone(&shared);
        if let Some(h) = spawn_thread(move || {
            let val: &str = LazyLock::force(&cell).as_str();
            let _ = val;
        }) {
            handles.push(h);
        }
    }

    let main_val: &str = LazyLock::force(&shared).as_str();
    let all_joined = handles.into_iter().all(|h| h.join());

    (eval_count.load(Ordering::SeqCst), all_joined && main_val == "lazy-ok")
}
```

## get
[仕様を見る](../../docs/System.Threading/LazyLock.md#get)

```rust
use dotrs::prelude::*;

fn get_without_forcing_example() -> (bool, Option<i32>) {
    let lazy: LazyLock<i32> = LazyLock::new((|| 314) as fn() -> i32);

    // force される前は None が返る
    let before = LazyLock::get(&lazy).is_none();

    // Deref で初期化した後は Some(&314) が返る
    let _val = *lazy;
    let after = LazyLock::get(&lazy).copied();

    (before, after)
}
```
