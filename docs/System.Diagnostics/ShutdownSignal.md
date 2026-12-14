[仕様トップ](../index.md) > [System.Diagnostics](./index.md) > ShutdownSignal ｜ [このクラスのコード例一覧へ](../../examples/System.Diagnostics/ShutdownSignal.md)

# ShutdownSignal

Windows の `Ctrl+C` 等および Linux の `SIGINT` / `SIGTERM` を統合捕捉し、アプリケーションのグレースフルシャットダウン（優雅停止）を同期・非同期の両面から待機できる制御型です。

* **名前空間：** `dotrs::System::Diagnostics`（`dotrs::prelude::ShutdownSignal` でも再公開）
* **対応する .NET 11 型：** `System.Console.CancelKeyPress` / `System.Runtime.InteropServices.PosixSignalRegistration` 相当（`dotrs` 独自統合 API）
* **必要な Cargo Feature：** なし（常時有効）

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点**
> * **Windows / Linux 統合のプロセス単一シグナルモデル：** .NET では `Console.CancelKeyPress`（イベント）と `PosixSignalRegistration`（`IDisposable`）が分離していますが、`dotrs` では OS 差異を吸収した静的 API `ShutdownSignal` に統合しています。
> * **べき等なハンドラ登録：** `install`・`wait`・`wait_timeout`・`wait_async`・`wait_with_token_async`・`cancellation_token` は何度呼び出しても安全であり、ハンドラ登録はプロセス内でべき等に実行されます。
> * **`CancellationToken` 連動と非同期待機キャンセルの安全性：** `cancellation_token` で OS シグナルと連動するプロセス共有の [`CancellationToken`](../System.Threading/types/CancellationToken.md) を取得でき、`wait_with_token_async` では待機途中でトークンがキャンセルされた際にバックグラウンドの OS 待機を即座に解除してスレッドリークを防ぎます。
> * **手動発火サポート：** `trigger` によりテストコードやプログラム内の終了要求から同じシャットダウン経路を発火できます。

## メソッド一覧

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `install` | `PosixSignalRegistration.Create` 相当 | [`IoResult`](../System.IO/types/IoError.md)`<()>` | OS の終了シグナルハンドラをべき等に登録します | [例](../../examples/System.Diagnostics/ShutdownSignal.md#install) |
| `is_requested` | 独自拡張 | `bool` | 終了シグナル（または `trigger`）が既に発火済みかを返します | [例](../../examples/System.Diagnostics/ShutdownSignal.md#is_requested) |
| `trigger` | 独自拡張 | `()` | プロセス内から手動で終了シグナルを発火させます | [例](../../examples/System.Diagnostics/ShutdownSignal.md#trigger) |
| `wait` | 独自拡張 | [`IoResult`](../System.IO/types/IoError.md)`<()>` | 終了シグナルが発火するまで現在のスレッドを同期待機します | [例](../../examples/System.Diagnostics/ShutdownSignal.md#wait) |
| `wait_timeout` | 独自拡張 | [`IoResult`](../System.IO/types/IoError.md)`<bool>` | 指定時間だけ終了シグナルの発火を同期待機します | [例](../../examples/System.Diagnostics/ShutdownSignal.md#wait_timeout) |
| `wait_async` | 独自拡張 | [`IoResult`](../System.IO/types/IoError.md)`<()>` | 終了シグナルが発火するまで非同期で待機します | [例](../../examples/System.Diagnostics/ShutdownSignal.md#wait_async) |
| `wait_with_token_async` | 独自拡張 | [`IoResult`](../System.IO/types/IoError.md)`<()>` | キャンセルトークン監視付きで終了シグナルを非同期待機します | [例](../../examples/System.Diagnostics/ShutdownSignal.md#wait_with_token_async) |
| `cancellation_token` | 独自拡張 | [`IoResult`](../System.IO/types/IoError.md)`<`[`CancellationToken`](../System.Threading/types/CancellationToken.md)`>` | 終了シグナルと連動するプロセス共有の [`CancellationToken`](../System.Threading/types/CancellationToken.md) を取得します | [例](../../examples/System.Diagnostics/ShutdownSignal.md#cancellation_token) |

## メソッド詳細

### install
[コード例を見る](../../examples/System.Diagnostics/ShutdownSignal.md#install)

```rust
pub fn install() -> IoResult<()>
```

OS の終了シグナルハンドラを登録します。複数回呼び出しても 2 回目以降は安全に無視される（べき等）ため、初期化処理で明示的に呼んでも、各待機メソッドに任せても問題ありません。

* **引数：** なし
* **戻り値：** 登録成功時は `Ok(())`
* **エラー条件：** OS 側のシグナルハンドラ登録に失敗した場合、対応する [`IoError`](../System.IO/types/IoError.md) を返します。

### is_requested
[コード例を見る](../../examples/System.Diagnostics/ShutdownSignal.md#is_requested)

```rust
pub fn is_requested() -> bool
```

OS から終了シグナルを受信したか、または `trigger()` が呼び出されたかをノンブロッキングで確認します。

* **引数：** なし
* **戻り値：** 終了要求が発火済みであれば `true`、未発火であれば `false`

### trigger
[コード例を見る](../../examples/System.Diagnostics/ShutdownSignal.md#trigger)

```rust
pub fn trigger()
```

プロセス内からプログラム的に終了シグナルを発火させます。`wait`・`wait_timeout`・`wait_async`・`wait_with_token_async` で待機中のスレッド／タスク、および `cancellation_token` で取得した [`CancellationToken`](../System.Threading/types/CancellationToken.md) を即座に起床・キャンセル状態にします。

* **引数：** なし
* **戻り値：** なし

### wait
[コード例を見る](../../examples/System.Diagnostics/ShutdownSignal.md#wait)

```rust
pub fn wait() -> IoResult<()>
```

内部で `install()` を実行した上で、終了シグナルが発火するまで現在のスレッドを同期ブロック待機します。

* **引数：** なし
* **戻り値：** シグナル発火時に `Ok(())`
* **エラー条件：** ハンドラ登録または OS 待機処理でエラーが発生した場合に [`IoError`](../System.IO/types/IoError.md) を返します。

### wait_timeout
[コード例を見る](../../examples/System.Diagnostics/ShutdownSignal.md#wait_timeout)

```rust
pub fn wait_timeout(timeout: TimeSpan) -> IoResult<bool>
```

内部で `install()` を実行し、最大 `timeout` の時間だけ終了シグナルの発火を同期待機します。

* **引数：** `timeout` — 最大待機時間を表す [`TimeSpan`](../System/TimeSpan.md)
* **戻り値：** シグナルが発火した場合は `Ok(true)`、タイムアウトに達した場合は `Ok(false)`
* **境界挙動：** `timeout` が `TimeSpan::ZERO` の場合はブロッキングせず即座に発火状態を返します。
* **エラー条件：** `timeout.is_negative()` が `true` の場合は `IoErrorKind::InvalidInput` を返します。ハンドラ登録や OS 待機に失敗した場合も [`IoError`](../System.IO/types/IoError.md) を返します。

### wait_async
[コード例を見る](../../examples/System.Diagnostics/ShutdownSignal.md#wait_async)

```rust
pub async fn wait_async() -> IoResult<()>
```

終了シグナルが発火するまで非同期で待機します。内部的には `wait_with_token_async(&CancellationToken::none()).await` を実行します。Future がタイムアウト等でドロップされた場合も内部ガードにより OS 待機はキャンセルされます。

* **引数：** なし
* **戻り値：** シグナル発火時に `Ok(())`
* **エラー条件：** ハンドラ登録または OS 待機でエラーが発生した場合に [`IoError`](../System.IO/types/IoError.md) を返します。

### wait_with_token_async
[コード例を見る](../../examples/System.Diagnostics/ShutdownSignal.md#wait_with_token_async)

```rust
pub async fn wait_with_token_async(token: &CancellationToken) -> IoResult<()>
```

[`CancellationToken`](../System.Threading/types/CancellationToken.md) を監視しながら終了シグナルを非同期待機します。

* **引数：** `token` — 待機中断用の [`CancellationToken`](../System.Threading/types/CancellationToken.md)
* **戻り値：** シグナル発火時に `Ok(())`
* **エラー条件：** `token` が呼び出し時点または待機中にキャンセルされた場合、OS 側の待機を即座に解除した上で `IoErrorKind::OperationCanceled` を返します（既に終了シグナルが発火済みの場合は `token` 未キャンセル時のみ即座に `Ok(())` を返します）。

### cancellation_token
[コード例を見る](../../examples/System.Diagnostics/ShutdownSignal.md#cancellation_token)

```rust
pub fn cancellation_token() -> IoResult<CancellationToken>
```

終了シグナルの発火に連動して自動的にキャンセル状態へ遷移する、プロセス共有の [`CancellationToken`](../System.Threading/types/CancellationToken.md) を取得します。初回呼び出し時に `install()` と監視用のデタッチ済みバックグラウンドスレッド（プロセス終了を阻害しない）を初期化します。

* **引数：** なし
* **戻り値：** 終了シグナル連動型の [`CancellationToken`](../System.Threading/types/CancellationToken.md)
* **エラー条件：** ハンドラ登録またはシグナル監視スレッドの起動に失敗した場合に [`IoError`](../System.IO/types/IoError.md)（`IoErrorKind::Other` 等）を返します。
