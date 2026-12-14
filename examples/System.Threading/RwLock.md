[サンプル集トップ](../index.md) > [System.Threading](./index.md) > RwLock ｜ [仕様リファレンスへ戻る](../../docs/System.Threading/RwLock.md)

# RwLock コード例

[`RwLock<T>`](../../docs/System.Threading/RwLock.md) の全公開メソッドの Panic-Free なコンパイル可能コード例です。

## new
[仕様を見る](../../docs/System.Threading/RwLock.md#new)

```rust
use dotrs::prelude::*;

static CONFIG_VERSION: RwLock<u32> = RwLock::new(1);

fn read_static_version() -> u32 {
    *CONFIG_VERSION.read()
}
```

## read
[仕様を見る](../../docs/System.Threading/RwLock.md#read)

```rust
use dotrs::System::Threading::spawn_thread;
use dotrs::prelude::*;

fn concurrent_read_example() -> bool {
    let shared = Arc::new(RwLock::new(123i32));
    let worker_ref = Arc::clone(&shared);

    let handle = spawn_thread(move || {
        let guard = worker_ref.read();
        let _val = *guard;
    });

    // 他のスレッドが read ロック中でも同時に read ロックを取得できる
    let main_guard = shared.read();
    let val = *main_guard;
    drop(main_guard);

    let joined = handle.is_some_and(|h| h.join());
    joined && val == 123
}
```

## try_read
[仕様を見る](../../docs/System.Threading/RwLock.md#try_read)

```rust
use dotrs::prelude::*;

fn try_read_example() -> (bool, Option<i32>) {
    let rw = RwLock::new(50i32);

    let write_guard = rw.write();
    // 書き込みロック保持中は try_read が None になる
    let blocked = rw.try_read().is_none();
    drop(write_guard);

    // 書き込みロック解放後は try_read で取得可能
    let value = rw.try_read().map(|g| *g);
    (blocked, value)
}
```

## write
[仕様を見る](../../docs/System.Threading/RwLock.md#write)

```rust
use dotrs::prelude::*;

fn write_example() -> i32 {
    let rw = RwLock::new(10i32);
    {
        let mut guard = rw.write();
        *guard += 32;
    }
    *rw.read()
}
```

## try_write
[仕様を見る](../../docs/System.Threading/RwLock.md#try_write)

```rust
use dotrs::prelude::*;

fn try_write_example() -> (bool, i32) {
    let rw = RwLock::new(10i32);

    let read_guard = rw.read();
    // 読み取りロック保持中は try_write が None になる
    let blocked = rw.try_write().is_none();
    drop(read_guard);

    if let Some(mut wg) = rw.try_write() {
        *wg = 99;
    }
    (blocked, *rw.read())
}
```

## get_mut
[仕様を見る](../../docs/System.Threading/RwLock.md#get_mut)

```rust
use dotrs::prelude::*;

fn get_mut_example() -> String {
    let mut rw = RwLock::new(String::from("hello"));
    rw.get_mut().push_str("-rw");
    rw.into_inner()
}
```

## into_inner
[仕様を見る](../../docs/System.Threading/RwLock.md#into_inner)

```rust
use dotrs::prelude::*;

fn into_inner_example() -> Vec<i32> {
    let rw = RwLock::new(vec![1, 2, 3]);
    {
        let mut guard = rw.write();
        guard.push(4);
    }
    rw.into_inner()
}
```
