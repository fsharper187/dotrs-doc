[仕様トップ](../index.md) > [System.Diagnostics](./index.md) > Process ｜ [このクラスのコード例一覧へ](../../examples/System.Diagnostics/Process.md)

# Process

外部プロセスの起動、標準入出力パイプの読み書き、同期・非同期での完了待機、タイムアウト／キャンセル連動による強制終了、および自プロセスのリソース使用量取得や指定 PID の生存確認を行う中心型です。

* **名前空間：** `dotrs::System::Diagnostics`（`dotrs::prelude::Process` でも再公開）
* **対応する .NET 11 型：** `System.Diagnostics.Process`
* **必要な Cargo Feature：** `process`
* **実装トレイト：** `core::fmt::Debug`

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点**
> * **設定（[`ProcessStartInfo`](./types/ProcessStartInfo.md)）と実行ハンドル（`Process`）の分離：** .NET では `Process` 自身が設定保持と実行制御を兼ねますが、`dotrs` では Rust の `std::process::Command` / `Child` に近い責務分離を採用し、設定は再利用可能な [`ProcessStartInfo`](./types/ProcessStartInfo.md)、起動済み子プロセスハンドルは `Process` が担当します。
> * **パイプデッドロック自動回避：** `output`・`wait_with_output`・`wait_with_output_async` は `stdout` と `stderr` を並行して読み取り、さらに `wait` / `wait_async` / `wait_with_output` 等は待機前に未取得の `stdin` を自動で閉じて（`drop(self.stdin.take())`）子プロセスへの EOF 通知を保証します。
> * **構造化キャンセルと `kill_on_cancel` の明示：** `wait_with_token_async` は子プロセスを生かしたまま待機のみを中断し、`wait_or_kill_async` / `run_with_token_async` / `output_with_token_async` / `wait_with_output_or_kill_async` はキャンセル時（および待機 `Future` の途中ドロップ時）に子プロセスを自動強制終了します。
> * **UTF-8・バイナリ重視の出力モデル：** `ProcessOutput` は生の `Vec<u8>` を保持し、BOM 除去付きゼロコピー `&str` 参照や [`ProcessEncoding`](./types/ProcessEncoding.md) による明示変換を提供します。
> * **プロセス診断拡張：** `current_resource_usage` で自プロセスのメモリ（Working Set / Peak）と CPU 時間を、`is_running(pid)` で指定 PID の生存状況をプラットフォーム共通 API で確認できます。

## フィールド一覧

`stdin`・`stdout`・`stderr` は起動時に [`Stdio::Piped`](./types/Stdio.md) が指定されたストリームのみ `Some(...)` として格納されます。呼び出し側で `.take()` して所有権を取り出し、読み書きや明示的なクローズ（`drop`）を行えます。

| フィールド | 型 | 説明 |
| :--- | :--- | :--- |
| `stdin` | `Option<`[`ChildStdin`](./types/ChildStreams.md)`>` | 子プロセスの標準入力への書き込みパイプ（ドロップすると子へ EOF を通知） |
| `stdout` | `Option<`[`ChildStdout`](./types/ChildStreams.md)`>` | 子プロセスの標準出力からの読み取りパイプ |
| `stderr` | `Option<`[`ChildStderr`](./types/ChildStreams.md)`>` | 子プロセスの標準エラー出力からの読み取りパイプ |

## メソッド一覧

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `start` | `Process.Start(ProcessStartInfo)` | [`IoResult`](../System.IO/types/IoError.md)`<Self>` | 子プロセスを起動します（未指定の標準入出力は `Inherit`） | [例](../../examples/System.Diagnostics/Process.md#start) |
| `run` | `Start` + `WaitForExit` | [`IoResult`](../System.IO/types/IoError.md)`<`[`ExitStatus`](./types/ExitStatus.md)`>` | 子プロセスを起動し完了まで同期待機して終了ステータスを返します | [例](../../examples/System.Diagnostics/Process.md#run) |
| `run_async` | `Start` + `WaitForExitAsync` | [`IoResult`](../System.IO/types/IoError.md)`<`[`ExitStatus`](./types/ExitStatus.md)`>` | 子プロセスを起動し完了まで非同期待機して終了ステータスを返します | [例](../../examples/System.Diagnostics/Process.md#run_async) |
| `run_with_token_async` | `WaitForExitAsync(CancellationToken)` 相当 | [`IoResult`](../System.IO/types/IoError.md)`<`[`ExitStatus`](./types/ExitStatus.md)`>` | キャンセル監視付きで実行し、キャンセル時は自動で強制終了します | [例](../../examples/System.Diagnostics/Process.md#run_with_token_async) |
| `output` | `Start` + 標準出力/エラー一括取得 | [`IoResult`](../System.IO/types/IoError.md)`<`[`ProcessOutput`](./types/ProcessOutput.md)`>` | `stdout` / `stderr` を並行収集しながら同期実行します | [例](../../examples/System.Diagnostics/Process.md#output) |
| `output_async` | 非同期一括出力取得（独自拡張） | [`IoResult`](../System.IO/types/IoError.md)`<`[`ProcessOutput`](./types/ProcessOutput.md)`>` | `stdout` / `stderr` を並行収集しながら非同期実行します | [例](../../examples/System.Diagnostics/Process.md#output_async) |
| `output_with_token_async` | キャンセル付き出力取得（独自拡張） | [`IoResult`](../System.IO/types/IoError.md)`<`[`ProcessOutput`](./types/ProcessOutput.md)`>` | キャンセル監視付きで非同期出力収集し、キャンセル時は強制終了します | [例](../../examples/System.Diagnostics/Process.md#output_with_token_async) |
| `id` | `Process.Id` | `u32` | OS が割り当てたプロセス ID (PID) を返します | [例](../../examples/System.Diagnostics/Process.md#id) |
| `current_resource_usage` | `GetCurrentProcess()` のメモリ/CPU 属性相当 | [`IoResult`](../System.IO/types/IoError.md)`<`[`ProcessResourceUsage`](./types/ProcessResourceUsage.md)`>` | 現在の自プロセスのメモリ・CPU リソース使用量を取得します | [例](../../examples/System.Diagnostics/Process.md#current_resource_usage) |
| `is_running` | `Process.GetProcessById` 生存確認相当 | `bool` | 指定された PID のプロセスが生存中であるかを確認します | [例](../../examples/System.Diagnostics/Process.md#is_running) |
| `try_wait` | `Process.HasExited` | [`IoResult`](../System.IO/types/IoError.md)`<Option<`[`ExitStatus`](./types/ExitStatus.md)`>>` | ブロックせずに終了状態を確認します | [例](../../examples/System.Diagnostics/Process.md#try_wait) |
| `wait` | `Process.WaitForExit()` | [`IoResult`](../System.IO/types/IoError.md)`<`[`ExitStatus`](./types/ExitStatus.md)`>` | 未取得の `stdin` を閉じて完了まで同期待機します | [例](../../examples/System.Diagnostics/Process.md#wait) |
| `wait_timeout` | `Process.WaitForExit(TimeSpan)` | [`IoResult`](../System.IO/types/IoError.md)`<Option<`[`ExitStatus`](./types/ExitStatus.md)`>>` | 指定時間だけ待機し、タイムアウト時は強制終了せず `Ok(None)` を返します | [例](../../examples/System.Diagnostics/Process.md#wait_timeout) |
| `wait_or_kill_timeout` | 独自拡張 | [`IoResult`](../System.IO/types/IoError.md)`<`[`ExitStatus`](./types/ExitStatus.md)`>` | 指定時間だけ待機し、タイムアウト時は強制終了して `TimedOut` を返します | [例](../../examples/System.Diagnostics/Process.md#wait_or_kill_timeout) |
| `kill` | `Process.Kill()` | [`IoResult`](../System.IO/types/IoError.md)`<()>` | 子プロセスを即座に強制終了します | [例](../../examples/System.Diagnostics/Process.md#kill) |
| `wait_with_output` | 独自拡張 | [`IoResult`](../System.IO/types/IoError.md)`<`[`ProcessOutput`](./types/ProcessOutput.md)`>` | `stdout` / `stderr` を並行読み取りして完了結果を返します | [例](../../examples/System.Diagnostics/Process.md#wait_with_output) |
| `wait_async` | `Process.WaitForExitAsync()` | [`IoResult`](../System.IO/types/IoError.md)`<`[`ExitStatus`](./types/ExitStatus.md)`>` | 非同期でプロセスの完了を待機します | [例](../../examples/System.Diagnostics/Process.md#wait_async) |
| `wait_with_token_async` | `WaitForExitAsync(CancellationToken)` | [`IoResult`](../System.IO/types/IoError.md)`<`[`ExitStatus`](./types/ExitStatus.md)`>` | キャンセル時はプロセスを殺さず待機のみ中断します | [例](../../examples/System.Diagnostics/Process.md#wait_with_token_async) |
| `wait_or_kill_async` | 独自拡張 | [`IoResult`](../System.IO/types/IoError.md)`<`[`ExitStatus`](./types/ExitStatus.md)`>` | キャンセル監視付きで待機し、キャンセル時は自動で強制終了します | [例](../../examples/System.Diagnostics/Process.md#wait_or_kill_async) |
| `wait_with_output_async` | 独自拡張 | [`IoResult`](../System.IO/types/IoError.md)`<`[`ProcessOutput`](./types/ProcessOutput.md)`>` | 非同期で `stdout` / `stderr` を並行読み取りして完了結果を返します | [例](../../examples/System.Diagnostics/Process.md#wait_with_output_async) |
| `wait_with_output_or_kill_async` | 独自拡張 | [`IoResult`](../System.IO/types/IoError.md)`<`[`ProcessOutput`](./types/ProcessOutput.md)`>` | キャンセル監視付きで非同期出力収集し、キャンセル時は強制終了します | [例](../../examples/System.Diagnostics/Process.md#wait_with_output_or_kill_async) |

## メソッド詳細

### start
[コード例を見る](../../examples/System.Diagnostics/Process.md#start)

```rust
pub fn start(info: &ProcessStartInfo) -> IoResult<Self>
```

[`ProcessStartInfo`](./types/ProcessStartInfo.md) の設定に従って外部プロセスを起動します。`info` 側で標準入出力が明示指定されていないストリームはすべて [`Stdio::Inherit`](./types/Stdio.md) として扱われます。

* **引数：** `info` — 起動設定を保持する [`ProcessStartInfo`](./types/ProcessStartInfo.md) への参照
* **戻り値：** 起動された子プロセスを表す `Process` ハンドル
* **エラー条件：** 実行ファイルが見つからない場合（`IoErrorKind::NotFound`）や権限不足、作業ディレクトリ不正、OS のプロセス生成エラー時に [`IoError`](../System.IO/types/IoError.md) を返します。

### run
[コード例を見る](../../examples/System.Diagnostics/Process.md#run)

```rust
pub fn run(info: &ProcessStartInfo) -> IoResult<ExitStatus>
```

`Process::start(info)` で子プロセスを起動し、そのまま `wait()` で完了まで同期ブロック待機して [`ExitStatus`](./types/ExitStatus.md) を返します。

* **引数：** `info` — 起動設定を保持する [`ProcessStartInfo`](./types/ProcessStartInfo.md)
* **戻り値：** 子プロセスの終了ステータス [`ExitStatus`](./types/ExitStatus.md)
* **エラー条件：** 起動失敗または待機中の OS エラー時に [`IoError`](../System.IO/types/IoError.md) を返します。

### run_async
[コード例を見る](../../examples/System.Diagnostics/Process.md#run_async)

```rust
pub async fn run_async(info: &ProcessStartInfo) -> IoResult<ExitStatus>
```

`Process::start(info)` で子プロセスを起動し、`wait_async().await` で完了まで非同期待機して [`ExitStatus`](./types/ExitStatus.md) を返します。

* **引数：** `info` — 起動設定を保持する [`ProcessStartInfo`](./types/ProcessStartInfo.md)
* **戻り値：** 子プロセスの終了ステータス [`ExitStatus`](./types/ExitStatus.md)
* **エラー条件：** 起動失敗または非同期待機中の OS エラー時に [`IoError`](../System.IO/types/IoError.md) を返します。

### run_with_token_async
[コード例を見る](../../examples/System.Diagnostics/Process.md#run_with_token_async)

```rust
pub async fn run_with_token_async(
    info: &ProcessStartInfo,
    token: &CancellationToken,
) -> IoResult<ExitStatus>
```

[`CancellationToken`](../System.Threading/types/CancellationToken.md) を監視しながら子プロセスを非同期実行します。起動前に `token.check()?` を検証するため、既にキャンセル済みのトークンを渡した場合は子プロセスを起動しません。実行中にキャンセルされた場合（および `Future` が完了前にドロップされた場合）は子プロセスを自動で強制終了して回収します。

* **引数：**
  * `info` — 起動設定を保持する [`ProcessStartInfo`](./types/ProcessStartInfo.md)
  * `token` — 中断監視用の [`CancellationToken`](../System.Threading/types/CancellationToken.md)
* **戻り値：** 子プロセスの終了ステータス [`ExitStatus`](./types/ExitStatus.md)
* **エラー条件：** キャンセル時は `IoErrorKind::OperationCanceled`、起動や OS 待機失敗時は対応する [`IoError`](../System.IO/types/IoError.md) を返します。

### output
[コード例を見る](../../examples/System.Diagnostics/Process.md#output)

```rust
pub fn output(info: &ProcessStartInfo) -> IoResult<ProcessOutput>
```

標準入出力が未指定の箇所について `stdin` を [`Stdio::Null`](./types/Stdio.md)、`stdout` と `stderr` を [`Stdio::Piped`](./types/Stdio.md) として子プロセスを起動し、両パイプを並行読み取りしながら完了まで同期待機して [`ProcessOutput`](./types/ProcessOutput.md) を返します。

* **引数：** `info` — 起動設定を保持する [`ProcessStartInfo`](./types/ProcessStartInfo.md)
* **戻り値：** 終了ステータスと `stdout` / `stderr` バイト列を格納した [`ProcessOutput`](./types/ProcessOutput.md)
* **エラー条件：** 起動失敗・スレッド生成失敗・読み取りまたは待機エラー時に [`IoError`](../System.IO/types/IoError.md) を返します。

### output_async
[コード例を見る](../../examples/System.Diagnostics/Process.md#output_async)

```rust
pub async fn output_async(info: &ProcessStartInfo) -> IoResult<ProcessOutput>
```

`output` の非同期版です。`stdin = Null`・`stdout = Piped`・`stderr = Piped` を既定値として起動し、`wait_with_output_async().await` により出力収集とプロセス完了待機を並行実行します。

* **引数：** `info` — 起動設定を保持する [`ProcessStartInfo`](./types/ProcessStartInfo.md)
* **戻り値：** [`ProcessOutput`](./types/ProcessOutput.md)
* **エラー条件：** 起動失敗・読み取りまたは非同期待機エラー時に [`IoError`](../System.IO/types/IoError.md) を返します。

### output_with_token_async
[コード例を見る](../../examples/System.Diagnostics/Process.md#output_with_token_async)

```rust
pub async fn output_with_token_async(
    info: &ProcessStartInfo,
    token: &CancellationToken,
) -> IoResult<ProcessOutput>
```

[`CancellationToken`](../System.Threading/types/CancellationToken.md) 監視付きの `output_async` です。先頭で `token.check()?` を検査し、待機中にキャンセルされた場合は子プロセスを自動で強制終了して `IoErrorKind::OperationCanceled` を返します。

* **引数：**
  * `info` — 起動設定を保持する [`ProcessStartInfo`](./types/ProcessStartInfo.md)
  * `token` — 中断監視用の [`CancellationToken`](../System.Threading/types/CancellationToken.md)
* **戻り値：** [`ProcessOutput`](./types/ProcessOutput.md)
* **エラー条件：** キャンセル時は `IoErrorKind::OperationCanceled`、その他の失敗時は [`IoError`](../System.IO/types/IoError.md) を返します。

### id
[コード例を見る](../../examples/System.Diagnostics/Process.md#id)

```rust
pub fn id(&self) -> u32
```

OS が子プロセスへ割り当てたプロセス ID（PID）を返します。

* **引数：** なし
* **戻り値：** プロセス ID（`u32`）

### current_resource_usage
[コード例を見る](../../examples/System.Diagnostics/Process.md#current_resource_usage)

```rust
pub fn current_resource_usage() -> IoResult<ProcessResourceUsage>
```

現在実行中の自プロセスの PID、ワーキングセット（物理メモリ使用量／RSS）およびピーク使用量、ユーザー／カーネル CPU 時間を取得します。

* **引数：** なし
* **戻り値：** [`ProcessResourceUsage`](./types/ProcessResourceUsage.md)
* **エラー条件：** OS からのプロセス統計情報取得に失敗した場合に [`IoError`](../System.IO/types/IoError.md) を返します。

### is_running
[コード例を見る](../../examples/System.Diagnostics/Process.md#is_running)

```rust
pub fn is_running(pid: u32) -> bool
```

指定された PID のプロセスが現在生存中であるかを判定します。

* **引数：** `pid` — 確認対象のプロセス ID（`u32`）
* **戻り値：** 生存中であれば `true`、存在しないか終了済みであれば `false`
* **境界挙動：** `0` や `u32::MAX` のような無効 PID を渡してもパニックせず `false` を返します。なお、子プロセスを `wait` で回収する前のゾンビ状態や PID 再利用には OS 側の挙動が反映されます。

### try_wait
[コード例を見る](../../examples/System.Diagnostics/Process.md#try_wait)

```rust
pub fn try_wait(&mut self) -> IoResult<Option<ExitStatus>>
```

ブロックせずに子プロセスの終了状態を確認します。

* **引数：** なし
* **戻り値：** 既に終了していれば `Ok(Some(`[`ExitStatus`](./types/ExitStatus.md)`))`、まだ実行中であれば `Ok(None)`
* **エラー条件：** OS への終了状態問い合わせに失敗した場合に [`IoError`](../System.IO/types/IoError.md) を返します。

### wait
[コード例を見る](../../examples/System.Diagnostics/Process.md#wait)

```rust
pub fn wait(&mut self) -> IoResult<ExitStatus>
```

未取得のまま残っている `self.stdin` を自動で閉じて（`drop(self.stdin.take())`）デッドロックを防いだ上で、子プロセスが完了するまで現在のスレッドを同期待機します。

* **引数：** なし
* **戻り値：** 子プロセスの終了ステータス [`ExitStatus`](./types/ExitStatus.md)
* **エラー条件：** OS の待機処理に失敗した場合に [`IoError`](../System.IO/types/IoError.md) を返します。

### wait_timeout
[コード例を見る](../../examples/System.Diagnostics/Process.md#wait_timeout)

```rust
pub fn wait_timeout(&mut self, timeout: TimeSpan) -> IoResult<Option<ExitStatus>>
```

最大 `timeout` の時間だけ子プロセスの完了を同期待機します。タイムアウトに達しても子プロセスは強制終了せず、生存したまま `Ok(None)` を返します（`self.stdin` も自動では閉じません）。

* **引数：** `timeout` — 最大待機時間を表す [`TimeSpan`](../System/TimeSpan.md)
* **戻り値：** 完了した場合は `Ok(Some(`[`ExitStatus`](./types/ExitStatus.md)`))`、タイムアウトした場合は `Ok(None)`
* **境界挙動：** `timeout` が `TimeSpan::ZERO` の場合は `try_wait()` と同じくノンブロッキング確認を行います。
* **エラー条件：** `timeout.is_negative()` が `true` の場合は `IoErrorKind::InvalidInput` を返します。OS 待機処理が失敗した場合も [`IoError`](../System.IO/types/IoError.md) を返します。

### wait_or_kill_timeout
[コード例を見る](../../examples/System.Diagnostics/Process.md#wait_or_kill_timeout)

```rust
pub fn wait_or_kill_timeout(&mut self, timeout: TimeSpan) -> IoResult<ExitStatus>
```

未取得の `self.stdin` を閉じた上で最大 `timeout` だけ待機し、時間内に終了すれば `Ok(status)` を返します。タイムアウトした場合は自動で `kill()` と終了回収を実行し、`IoErrorKind::TimedOut` エラーを返します。

* **引数：** `timeout` — 最大待機時間を表す [`TimeSpan`](../System/TimeSpan.md)
* **戻り値：** 期限内に完了した場合は [`ExitStatus`](./types/ExitStatus.md)
* **エラー条件：** タイムアウト時は `IoErrorKind::TimedOut`、`timeout` が負の場合は `IoErrorKind::InvalidInput`、その他の失敗時は対応する [`IoError`](../System.IO/types/IoError.md) を返します。

### kill
[コード例を見る](../../examples/System.Diagnostics/Process.md#kill)

```rust
pub fn kill(&mut self) -> IoResult<()>
```

子プロセスを即座に強制終了します。既にプロセスが終了済みであってもエラーにせず正常完了（`Ok(())`）します。なお、`kill()` 呼び出し後も OS リソース（ハンドル／ゾンビ状態）を回収するには `wait` または `try_wait` を呼び出してください。

* **引数：** なし
* **戻り値：** 終了要求の送信に成功した場合は `Ok(())`
* **エラー条件：** OS による強制終了要求が失敗した場合に [`IoError`](../System.IO/types/IoError.md) を返します。

### wait_with_output
[コード例を見る](../../examples/System.Diagnostics/Process.md#wait_with_output)

```rust
pub fn wait_with_output(mut self) -> IoResult<ProcessOutput>
```

未取得の `self.stdin` を閉じた上で、`stdout` と `stderr` をパイプバッファの詰まりによるデッドロックなしに並行読み取りし、最後に `wait()` で完了を待機して [`ProcessOutput`](./types/ProcessOutput.md) を返します。`stdout` と `stderr` の両方が `Some` の場合は専用ワーカースレッドを起動して並列に読み取ります。

* **引数：** なし（`self` を所有権で消費）
* **戻り値：** [`ProcessOutput`](./types/ProcessOutput.md)
* **エラー条件：** ワーカースレッドの起動失敗（`IoErrorKind::Other`）、パイプ読み取りエラー、またはプロセス待機エラー時に [`IoError`](../System.IO/types/IoError.md) を返します。

### wait_async
[コード例を見る](../../examples/System.Diagnostics/Process.md#wait_async)

```rust
pub async fn wait_async(&mut self) -> IoResult<ExitStatus>
```

未取得の `self.stdin` を閉じた上で、子プロセスが完了するまで非同期で待機します。待機 `Future` が途中でドロップされた場合でも、子プロセスは強制終了されず OS 待機キャンセルのみが行われます。

* **引数：** なし
* **戻り値：** [`ExitStatus`](./types/ExitStatus.md)
* **エラー条件：** OS 側の非同期待機準備または待機処理でエラーが発生した場合に [`IoError`](../System.IO/types/IoError.md) を返します。

### wait_with_token_async
[コード例を見る](../../examples/System.Diagnostics/Process.md#wait_with_token_async)

```rust
pub async fn wait_with_token_async(
    &mut self,
    token: &CancellationToken,
) -> IoResult<ExitStatus>
```

[`CancellationToken`](../System.Threading/types/CancellationToken.md) を監視しながら子プロセスの完了を非同期待機します。`token` がキャンセルされた場合は子プロセスを強制終了させずに待機のみを中断して `IoErrorKind::OperationCanceled` を返します（`self.stdin` も自動では閉じません）。

* **引数：** `token` — 待機中断用の [`CancellationToken`](../System.Threading/types/CancellationToken.md)
* **戻り値：** [`ExitStatus`](./types/ExitStatus.md)
* **エラー条件：** `token` によるキャンセル時は `IoErrorKind::OperationCanceled`、OS 待機失敗時は [`IoError`](../System.IO/types/IoError.md) を返します。

### wait_or_kill_async
[コード例を見る](../../examples/System.Diagnostics/Process.md#wait_or_kill_async)

```rust
pub async fn wait_or_kill_async(&mut self, token: &CancellationToken) -> IoResult<ExitStatus>
```

未取得の `self.stdin` を閉じた上で、[`CancellationToken`](../System.Threading/types/CancellationToken.md) を監視しながら子プロセスの完了を非同期待機します。`token` がキャンセルされた場合、またはこの `Future` が完了前にドロップされた場合は子プロセスを自動で強制終了して回収します。

* **引数：** `token` — 強制終了連動用の [`CancellationToken`](../System.Threading/types/CancellationToken.md)
* **戻り値：** [`ExitStatus`](./types/ExitStatus.md)
* **エラー条件：** キャンセル時は `IoErrorKind::OperationCanceled`、OS 待機失敗時は [`IoError`](../System.IO/types/IoError.md) を返します。

### wait_with_output_async
[コード例を見る](../../examples/System.Diagnostics/Process.md#wait_with_output_async)

```rust
pub async fn wait_with_output_async(self) -> IoResult<ProcessOutput>
```

未取得の `self.stdin` を閉じ、`stdout`・`stderr` の非同期読み取りとプロセス完了待機を `Task::when_all` で並行実行して [`ProcessOutput`](./types/ProcessOutput.md) を返します。

* **引数：** なし（`self` を所有権で消費）
* **戻り値：** [`ProcessOutput`](./types/ProcessOutput.md)
* **エラー条件：** 読み取りまたはプロセス待機でエラーが発生した場合に [`IoError`](../System.IO/types/IoError.md) を返します。

### wait_with_output_or_kill_async
[コード例を見る](../../examples/System.Diagnostics/Process.md#wait_with_output_or_kill_async)

```rust
pub async fn wait_with_output_or_kill_async(
    self,
    token: &CancellationToken,
) -> IoResult<ProcessOutput>
```

[`CancellationToken`](../System.Threading/types/CancellationToken.md) 監視付きで非同期出力収集を行います。待機開始時点で既に `token` がキャンセルされている場合や実行中にキャンセルされた場合は、子プロセスを自動で強制終了して回収し `IoErrorKind::OperationCanceled` を返します。

* **引数：** `token` — 強制終了連動用の [`CancellationToken`](../System.Threading/types/CancellationToken.md)
* **戻り値：** [`ProcessOutput`](./types/ProcessOutput.md)
* **エラー条件：** キャンセル時は `IoErrorKind::OperationCanceled`、読み取りまたは待機失敗時は [`IoError`](../System.IO/types/IoError.md) を返します。
