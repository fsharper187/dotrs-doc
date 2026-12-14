[サンプル集トップ](../index.md) > [System.Threading](./index.md) > OnceLock ｜ [仕様リファレンスへ戻る](../../docs/System.Threading/OnceLock.md)

# OnceLock コード例

[`OnceLock<T>`](../../docs/System.Threading/OnceLock.md) の全公開メソッドの Panic-Free なコンパイル可能コード例です。

## new
[仕様を見る](../../docs/System.Threading/OnceLock.md#new)

```rust
use dotrs::prelude::*;

static APP_SEED: OnceLock<u64> = OnceLock::new();

fn static_once_example() -> Option<&'static u64> {
    let _ = APP_SEED.set(12345);
    APP_SEED.get()
}
```

## get
[仕様を見る](../../docs/System.Threading/OnceLock.md#get)

```rust
use dotrs::prelude::*;

fn get_example() -> (bool, Option<i32>) {
    let cell = OnceLock::new();
    let empty_before = cell.get().is_none();
    let _ = cell.set(42);
    let value = cell.get().copied();
    (empty_before, value)
}
```

## get_mut
[仕様を見る](../../docs/System.Threading/OnceLock.md#get_mut)

```rust
use dotrs::prelude::*;

fn get_mut_example() -> Option<String> {
    let mut cell = OnceLock::from(String::from("hello"));
    if let Some(s) = cell.get_mut() {
        s.push_str("-mut");
    }
    cell.into_inner()
}
```

## set
[仕様を見る](../../docs/System.Threading/OnceLock.md#set)

```rust
use dotrs::prelude::*;

fn set_example() -> (bool, Result<(), String>) {
    let cell = OnceLock::new();
    let first_ok = cell.set(String::from("first")).is_ok();
    // 2 回目は格納されず Err(渡した値) が返る
    let second_res = cell.set(String::from("second"));
    (first_ok, second_res)
}
```

## get_or_init
[仕様を見る](../../docs/System.Threading/OnceLock.md#get_or_init)

```rust
use dotrs::System::Threading::spawn_thread;
use dotrs::prelude::*;

fn get_or_init_example() -> bool {
    let cell = Arc::new(OnceLock::new());
    let mut handles = Vec::new();

    for i in 0..4u32 {
        let shared = Arc::clone(&cell);
        if let Some(h) = spawn_thread(move || {
            let val = shared.get_or_init(|| 100 + i);
            let _ = *val;
        }) {
            handles.push(h);
        }
    }

    for h in handles {
        let _ = h.join();
    }

    cell.get().is_some()
}
```

## get_or_try_init
[仕様を見る](../../docs/System.Threading/OnceLock.md#get_or_try_init)

```rust
use dotrs::prelude::*;

fn get_or_try_init_example() -> Result<u32, &'static str> {
    let cell = OnceLock::<u32>::new();

    // 初回が失敗しても Poison されず未初期化へ戻る
    let first_attempt = cell.get_or_try_init(|| Err("temporary failure"));
    if first_attempt.is_ok() {
        return Err("unexpected success");
    }

    // 2 回目の試行で正常に初期化できる
    let value = cell.get_or_try_init(|| Ok(999))?;
    Ok(*value)
}
```

## take
[仕様を見る](../../docs/System.Threading/OnceLock.md#take)

```rust
use dotrs::prelude::*;

fn take_example() -> (Option<String>, bool) {
    let mut cell = OnceLock::from(String::from("cached"));
    let taken = cell.take();
    let now_empty = cell.get().is_none();
    (taken, now_empty)
}
```

## into_inner
[仕様を見る](../../docs/System.Threading/OnceLock.md#into_inner)

```rust
use dotrs::prelude::*;

fn into_inner_example() -> Option<String> {
    let cell = OnceLock::new();
    let _ = cell.set(String::from("owned"));
    cell.into_inner()
}
```
