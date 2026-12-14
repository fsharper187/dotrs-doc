[仕様トップ](../index.md) > [System.Threading](./index.md) > Thread ｜ [このクラスのコード例一覧へ](../../examples/System.Threading/Thread.md)

# Thread (`spawn_thread`, `current_thread_id`, `sleep`, `sleep_ms`)

OS ネイティブスレッドの起動、現在のスレッド識別子の取得、および指定時間だけ現在のスレッドを休止する関数群です。[`ThreadHandle`](./types/ThreadHandle.md) と組み合わせて、標準ライブラリ（`std::thread`）非依存の `#![no_std]` 環境でマルチスレッド処理を構築できます。

* **名前空間：** `dotrs::System::Threading::{spawn_thread, current_thread_id, sleep, sleep_ms}`
* **対応する .NET 11 型：** `System.Threading.Thread`（静的メソッド `Start` / `Sleep` および `CurrentThread.ManagedThreadId` に相当）
* **必要な Cargo Feature：** なし（常時有効）

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点**
> * **クラスではなく関数群として提供：** .NET の `Thread` クラス（インスタンス生成・優先度・アパートメント状態・`Abort` 等）とは異なり、`dotrs` では OS スレッド生成用の [`spawn_thread`](#spawn_thread) と、待機・ID 取得用の関数（[`current_thread_id`](#current_thread_id)・[`sleep`](#sleep)・[`sleep_ms`](#sleep_ms)）のみを軽量に提供します。
> * **Panic-Free なスレッド起動：** [`spawn_thread`](#spawn_thread) はスレッド生成に失敗した場合に例外を送出せず `None` を返します（`Option<ThreadHandle>`）。失敗時は内部でボックス化したクロージャも安全に解放されます。
> * **OS 依存の待機上限・割り込み吸収：** [`sleep`](#sleep) は [`TimeSpan`](../System/TimeSpan.md) を受け取り、`<= TimeSpan::ZERO` では待機せず即座に戻り、長時間の待機も Win32 の `INFINITE`（`u32::MAX`）を回避するよう分割して実行します。Linux 上の [`sleep_ms`](#sleep_ms) は `EINTR` による中断時に残り時間へ自動で再待機します。

---

## メソッド一覧

| 関数 | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `spawn_thread` | `new Thread(ThreadStart).Start()` 相当 | [`Option<ThreadHandle>`](./types/ThreadHandle.md) | 新しい OS スレッドを起動してクロージャを実行します | [例](../../examples/System.Threading/Thread.md#spawn_thread) |
| `current_thread_id` | `Environment.CurrentManagedThreadId` / `Thread.ManagedThreadId` | `u64` | 現在の OS スレッド識別子を取得します | [例](../../examples/System.Threading/Thread.md#current_thread_id) |
| `sleep` | `Thread.Sleep(TimeSpan)` | `()` | 指定した [`TimeSpan`](../System/TimeSpan.md) だけ現在のスレッドを休止します | [例](../../examples/System.Threading/Thread.md#sleep) |
| `sleep_ms` | `Thread.Sleep(int)` | `()` | 指定したミリ秒数だけ現在のスレッドを休止します | [例](../../examples/System.Threading/Thread.md#sleep_ms) |

---

## メソッド詳細

### spawn_thread
[コード例を見る](../../examples/System.Threading/Thread.md#spawn_thread)

```rust
pub fn spawn_thread<F>(f: F) -> Option<ThreadHandle>
where
    F: FnOnce() + Send + 'static,
```

新しい OS スレッドを起動し、クロージャ `f` をそのスレッド上で実行します。

* **引数：**
  * `f: F` — 新規スレッドで実行するクロージャ（`FnOnce() + Send + 'static`）
* **戻り値：** 起動に成功した場合は `Some(ThreadHandle)`、OS リソース不足等で失敗した場合は `None`（[`ThreadHandle`](./types/ThreadHandle.md) 参照）
* **プラットフォーム別の挙動：**
  * **Windows：** `CreateThread` をスタックサイズ `0`（OS 既定値）で呼び出します。失敗時は確保済みクロージャを解放して `None` を返します。
  * **Linux：** `pthread_attr_setstacksize` でスタックサイズを 2 MiB に設定したうえで `pthread_create` を呼び出します。失敗時は属性破棄とクロージャ解放を行い `None` を返します。
* **境界挙動：** 返却された [`ThreadHandle`](./types/ThreadHandle.md) に対して [`join`](./types/ThreadHandle.md#join) を呼ばずにドロップした場合、Windows では `CloseHandle`、Linux では `pthread_detach` が実行され、スレッド自体の実行は継続します。

### current_thread_id
[コード例を見る](../../examples/System.Threading/Thread.md#current_thread_id)

```rust
pub fn current_thread_id() -> u64
```

現在実行中の OS スレッドの識別子（スレッド ID）を `u64` として返します。

* **引数：** なし
* **戻り値：** OS が割り当てた現在のスレッド ID（Windows では `GetCurrentThreadId`、Linux では `SYS_GETTID` の戻り値。取得値が 0 以下の場合は `0`）

### sleep
[コード例を見る](../../examples/System.Threading/Thread.md#sleep)

```rust
pub fn sleep(timeout: TimeSpan)
```

現在のスレッドを指定された [`TimeSpan`](../System/TimeSpan.md) だけ休止します。

* **引数：**
  * `timeout: TimeSpan` — 休止する時間間隔
* **戻り値：** なし
* **境界挙動：**
  * `timeout <= TimeSpan::ZERO`（`0` または負の時間間隔）の場合は待機せず即座に戻ります。
  * 1 ミリ秒未満の正の値（`1..=999_999` ナノ秒）を含む正の待機時間はミリ秒単位へ切り上げられます（`((total_nanos - 1) / 1_000_000) + 1`）。
  * Windows の `Sleep(u32::MAX)` が無限待機（`INFINITE`）を意味する仕様を回避するため、`u32::MAX - 1` ミリ秒を上限として複数回に分割して [`sleep_ms`](#sleep_ms) を呼び出します。

### sleep_ms
[コード例を見る](../../examples/System.Threading/Thread.md#sleep_ms)

```rust
pub fn sleep_ms(millis: u32)
```

現在のスレッドを指定したミリ秒数 `millis` だけ休止します。

* **引数：**
  * `millis: u32` — 休止する時間（ミリ秒）
* **戻り値：** なし
* **境界挙動：**
  * Linux では `nanosleep` がシグナル割り込み（`EINTR`）で中断された場合、残り時間を用いて自動的に再待機します。
  * Windows では `Sleep(millis)` を直接呼び出すため、`millis == u32::MAX`（`0xFFFF_FFFF`）を渡すと Win32 仕様上の `INFINITE`（無期限待機）となります。長時間の待機や `TimeSpan` ベースで安全に分割待機したい場合は [`sleep`](#sleep) を使用してください。
