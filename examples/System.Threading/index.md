[サンプル集トップ](../index.md) > System.Threading ｜ [仕様リファレンスへ戻る](../../docs/System.Threading/index.md)

# System.Threading コード例一覧

`dotrs::System::Threading` 名前空間の主役型に対応する Panic-Free な実践コード例一覧です。

| 主役型 / 機能 | コード例 | 仕様リファレンス | 主な収録内容 |
| :--- | :--- | :--- | :--- |
| Thread | [Thread](./Thread.md) | [仕様](../../docs/System.Threading/Thread.md) | `spawn_thread` と `join`、スレッド ID 比較、`sleep` / `sleep_ms` |
| Mutex | [Mutex](./Mutex.md) | [仕様](../../docs/System.Threading/Mutex.md) | `static` 初期化、複数スレッドからの排他更新、`try_lock` |
| Condvar | [Condvar](./Condvar.md) | [仕様](../../docs/System.Threading/Condvar.md) | 条件待機ループ、`wait_timeout`、`notify_one` / `notify_all` |
| RwLock | [RwLock](./RwLock.md) | [仕様](../../docs/System.Threading/RwLock.md) | 並行読み取り、排他書き込み、`try_read` / `try_write`、`into_inner` |
| OnceLock | [OnceLock](./OnceLock.md) | [仕様](../../docs/System.Threading/OnceLock.md) | `set` 競合、`get_or_init`、`get_or_try_init` 失敗復帰、`take` / `into_inner` |
| LazyLock | [LazyLock](./LazyLock.md) | [仕様](../../docs/System.Threading/LazyLock.md) | 関数ポインタ / キャプチャ付きクロージャの遅延評価、`force` / `get` |
| Task | [Task](./Task.md) | [仕様](../../docs/System.Threading/Task.md) | `block_on`、`run` / `try_run`、`delay`、`with_timeout`、`when_all` / `when_any`、`yield_now` |
| CancellationTokenSource | [CancellationTokenSource](./CancellationTokenSource.md) | [仕様](../../docs/System.Threading/CancellationTokenSource.md) | トークン発行、即時/タイマーキャンセル、複数親トークン連動（`create_linked*`） |
| PeriodicTimer | [PeriodicTimer](./PeriodicTimer.md) | [仕様](../../docs/System.Threading/PeriodicTimer.md) | 定期ティック待機、キャンセル監視付き待機、`reset`、終了通知 `close` |
| AsyncMutex | [AsyncMutex](./AsyncMutex.md) | [仕様](../../docs/System.Threading/AsyncMutex.md) | `.await` を跨いだロック保持、`try_lock`、キャンセル対応ロック、`get_mut` / `into_inner` |
| AsyncSemaphore | [AsyncSemaphore](./AsyncSemaphore.md) | [仕様](../../docs/System.Threading/AsyncSemaphore.md) | 同時実行数制限、借用/所有権パーミット、キャンセル対応取得、`add_permits` |
