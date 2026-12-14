[仕様トップ](../index.md) > System.Threading ｜ [この名前空間のコード例一覧へ](../../examples/System.Threading/index.md)

# System.Threading

`dotrs::System::Threading` 名前空間は、OS ネイティブスレッド制御・同期プリミティブ（[`Mutex`](./Mutex.md) / [`Condvar`](./Condvar.md) / [`RwLock`](./RwLock.md) / [`OnceLock`](./OnceLock.md) / [`LazyLock`](./LazyLock.md)）と、外部クレート依存ゼロ・`#![forbid(unsafe_code)]` の軽量非同期ランタイム／非同期同期プリミティブ（[`block_on`](./Task.md#block_on) / [`Task`](./Task.md) / [`CancellationTokenSource`](./CancellationTokenSource.md) / [`PeriodicTimer`](./PeriodicTimer.md) / [`AsyncMutex`](./AsyncMutex.md) / [`AsyncSemaphore`](./AsyncSemaphore.md)）を提供します。

* **Rust パス：** `dotrs::System::Threading`（主要な型・関数は `dotrs::prelude` にも再公開されています）
* **Cargo Feature：** なし（常時有効）

各主役型に関連するハンドル・ガード・トークン・`Future`・エラー型（`types/` 配下）は、該当する主役型の仕様ページ内リンクから参照できます。また、非同期チャネル群は [`dotrs::System::Threading::Channels`](../System.Threading.Channels/index.md) に整理されています。

## 主役型 / 機能一覧

| 主役型 / 機能 | Rust パス | 対応する .NET 11 型 | 必要な Feature | 概要 |
| :--- | :--- | :--- | :--- | :--- |
| [Thread](./Thread.md) | `dotrs::System::Threading::{spawn_thread, current_thread_id, sleep, sleep_ms}` | `System.Threading.Thread` | なし（常時有効） | OS スレッドの起動、現在のスレッド ID 取得、`TimeSpan` / ミリ秒単位の休止 |
| [Mutex](./Mutex.md) | `dotrs::System::Threading::Mutex` | `System.Threading.Mutex` / `System.Threading.Lock` | なし（常時有効） | 値所有型・Poison なし・`const fn` 構築可能な排他ロック（Windows `SRWLOCK` / Linux `futex`） |
| [Condvar](./Condvar.md) | `dotrs::System::Threading::Condvar` | `System.Threading.Monitor`（`Wait` / `Pulse` / `PulseAll`） | なし（常時有効） | `Mutex` と併用する条件変数（`wait`・`wait_timeout`・`notify_one`・`notify_all`） |
| [RwLock](./RwLock.md) | `dotrs::System::Threading::RwLock` | `System.Threading.ReaderWriterLockSlim` | なし（常時有効） | 複数リーダー共有・単一ライター排他の読み書きロック（Poison なし・`const fn`） |
| [OnceLock](./OnceLock.md) | `dotrs::System::Threading::OnceLock` | `System.Threading.LazyInitializer` | なし（常時有効） | 最大 1 回限りのスレッド安全初期化セル（失敗時リトライ可能な `get_or_try_init` 対応） |
| [LazyLock](./LazyLock.md) | `dotrs::System::Threading::LazyLock` | `System.Lazy<T>` | なし（常時有効） | 初回アクセス時に 1 回だけ評価される遅延初期化セル（`Deref`・キャプチャ付きクロージャ対応） |
| [Task](./Task.md) | `dotrs::System::Threading::{Task, block_on}` | `System.Threading.Tasks.Task` | なし（常時有効） | ルート駆動 `block_on`、ワーカースレッドプール投入、遅延・タイムアウト・`when_all` / `when_any` |
| [CancellationTokenSource](./CancellationTokenSource.md) | `dotrs::System::Threading::CancellationTokenSource` | `System.Threading.CancellationTokenSource` | なし（常時有効） | 非同期処理へのキャンセル通知、親トークン連動（`create_linked*`）、遅延自動キャンセル |
| [PeriodicTimer](./PeriodicTimer.md) | `dotrs::System::Threading::PeriodicTimer` | `System.Threading.PeriodicTimer` | なし（常時有効） | ドリフトおよび遅延後のバースト発火を抑制する一定間隔の非同期定期タイマー |
| [AsyncMutex](./AsyncMutex.md) | `dotrs::System::Threading::AsyncMutex` | なし（dotrs 独自拡張） | なし（常時有効） | `.await` を跨いで保持できる `#![forbid(unsafe_code)]` 非同期排他ロック（`const fn`） |
| [AsyncSemaphore](./AsyncSemaphore.md) | `dotrs::System::Threading::AsyncSemaphore` | `System.Threading.SemaphoreSlim` | なし（常時有効） | FIFO 起床・借用/所有権パーミット・キャンセル対応を備えた軽量非同期セマフォ |
