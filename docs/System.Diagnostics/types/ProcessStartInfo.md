[仕様トップ](../../index.md) > [System.Diagnostics](../index.md) > ProcessStartInfo ｜ [この型のコード例一覧へ](../../../examples/System.Diagnostics/types/ProcessStartInfo.md)

# ProcessStartInfo

外部プロセスの実行ファイル、引数、作業ディレクトリ、環境変数、標準入出力のリダイレクト方針、および OS 固有起動オプション（`create_no_window` / `kill_on_parent_exit`）を構成するビルダー型です。`Clone` 可能であり、`start`・`run`・`output` などは `&self` で受け取るため、同じ設定を複数回の起動へ再利用できます。

* **名前空間：** `dotrs::System::Diagnostics`（`dotrs::prelude::ProcessStartInfo` でも再公開）
* **対応する .NET 11 型：** `System.Diagnostics.ProcessStartInfo`
* **必要な Cargo Feature：** `process`
* **導出トレイト：** `Clone`, `Debug`

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点**
> * **イミュータブル風の消費ビルダー（Fluent API）：** .NET ではミュータブルなプロパティ代入が中心ですが、`dotrs` では Rust の `std::process::Command` と同様にメソッドチェーンで構築し、さらに `stdin`・`stdout`・`stderr`・`create_no_window`・`kill_on_parent_exit` は `const fn` として定義されています。
> * **安全なエスケープと `raw_args` の併用：** `arg` / `args` で渡された引数は OS に応じて安全にクォート・エスケープされ、Windows の `cmd.exe /c` などの特殊構文向けにエスケープなしで末尾へ渡す `raw_args` も備えています。
> * **環境変数の大文字・小文字無視マージと `env_clear`：** `env`・`envs`・`env_remove` は環境変数名を ASCII 大文字・小文字無視（`eq_ignore_ascii_case`）で照合して上書きまたは削除します。`env_clear` は親環境変数の継承フラグを無効化すると同時に、それ以前に積まれた変更リストもクリアします。
> * **親プロセス道連れ終了（`kill_on_parent_exit`）：** 親プロセス終了・クラッシュ時に OS の仕組み（Windows では Job Object 等）で子プロセスを自動終了させる設定を標準搭載しています。
> * **`&self` での起動・実行メソッド：** `start`・`run`・`output` および各 `*_async` メソッドを `ProcessStartInfo` 側から直接呼び出せます。

## メソッド一覧

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `new` | `new ProcessStartInfo(string)` | `Self` | 実行ファイル名を指定して設定を生成します | [例](../../../examples/System.Diagnostics/types/ProcessStartInfo.md#new) |
| `arg` | `ArgumentList.Add(string)` | `Self` | 単一のコマンドライン引数を追加します | [例](../../../examples/System.Diagnostics/types/ProcessStartInfo.md#arg) |
| `args` | `ArgumentList` 複数追加 | `Self` | イテレータから複数の引数を一括追加します | [例](../../../examples/System.Diagnostics/types/ProcessStartInfo.md#args) |
| `raw_args` | `Arguments` 生文字列指定 | `Self` | エスケープなしで生のコマンドライン文字列を設定します | [例](../../../examples/System.Diagnostics/types/ProcessStartInfo.md#raw_args) |
| `working_dir` | `WorkingDirectory` | `Self` | 子プロセスの作業ディレクトリを設定します | [例](../../../examples/System.Diagnostics/types/ProcessStartInfo.md#working_dir) |
| `env` | `Environment[key] = value` | `Self` | 子プロセス用の環境変数を追加・上書きします | [例](../../../examples/System.Diagnostics/types/ProcessStartInfo.md#env) |
| `envs` | `Environment` 一括設定 | `Self` | キーと値のイテレータから環境変数を一括設定します | [例](../../../examples/System.Diagnostics/types/ProcessStartInfo.md#envs) |
| `env_remove` | `Environment.Remove(key)` | `Self` | 引き継ぐ環境変数から指定キーを削除します | [例](../../../examples/System.Diagnostics/types/ProcessStartInfo.md#env_remove) |
| `env_clear` | `Environment.Clear()` | `Self` | 親環境変数の引き継ぎと既存設定をクリアします | [例](../../../examples/System.Diagnostics/types/ProcessStartInfo.md#env_clear) |
| `stdin` | `RedirectStandardInput` | `Self` | 標準入力の接続モードを指定します（`const fn`） | [例](../../../examples/System.Diagnostics/types/ProcessStartInfo.md#stdin) |
| `stdout` | `RedirectStandardOutput` | `Self` | 標準出力の接続モードを指定します（`const fn`） | [例](../../../examples/System.Diagnostics/types/ProcessStartInfo.md#stdout) |
| `stderr` | `RedirectStandardError` | `Self` | 標準エラー出力の接続モードを指定します（`const fn`） | [例](../../../examples/System.Diagnostics/types/ProcessStartInfo.md#stderr) |
| `create_no_window` | `CreateNoWindow` | `Self` | 新しいコンソールウィンドウを作らず起動するか指定します（`const fn`） | [例](../../../examples/System.Diagnostics/types/ProcessStartInfo.md#create_no_window) |
| `kill_on_parent_exit` | 独自拡張 | `Self` | 親プロセス終了時に子プロセスを自動終了させるか指定します（`const fn`） | [例](../../../examples/System.Diagnostics/types/ProcessStartInfo.md#kill_on_parent_exit) |
| `program` | `FileName` | `&str` | 設定されている実行プログラム名を取得します | [例](../../../examples/System.Diagnostics/types/ProcessStartInfo.md#program) |
| `get_args` | `ArgumentList` 参照 | `&[String]` | `arg` / `args` で追加された引数スライスを取得します | [例](../../../examples/System.Diagnostics/types/ProcessStartInfo.md#get_args) |
| `get_working_dir` | `WorkingDirectory` 参照 | `Option<&PathBuf>` | 設定されている作業ディレクトリを取得します（`const fn`） | [例](../../../examples/System.Diagnostics/types/ProcessStartInfo.md#get_working_dir) |
| `start` | [`Process::start`](../Process.md#start) | [`IoResult`](../../System.IO/types/IoError.md)`<`[`Process`](../Process.md)`>` | 子プロセスを起動して [`Process`](../Process.md) を返します | [例](../../../examples/System.Diagnostics/types/ProcessStartInfo.md#start) |
| `run` | [`Process::run`](../Process.md#run) | [`IoResult`](../../System.IO/types/IoError.md)`<`[`ExitStatus`](./ExitStatus.md)`>` | 子プロセスを起動し完了まで同期待機します | [例](../../../examples/System.Diagnostics/types/ProcessStartInfo.md#run) |
| `output` | [`Process::output`](../Process.md#output) | [`IoResult`](../../System.IO/types/IoError.md)`<`[`ProcessOutput`](./ProcessOutput.md)`>` | `stdout` / `stderr` を並行収集して同期待機します | [例](../../../examples/System.Diagnostics/types/ProcessStartInfo.md#output) |
| `run_async` | [`Process::run_async`](../Process.md#run_async) | [`IoResult`](../../System.IO/types/IoError.md)`<`[`ExitStatus`](./ExitStatus.md)`>` | 子プロセスを起動し完了まで非同期待機します | [例](../../../examples/System.Diagnostics/types/ProcessStartInfo.md#run_async) |
| `run_with_token_async` | [`Process::run_with_token_async`](../Process.md#run_with_token_async) | [`IoResult`](../../System.IO/types/IoError.md)`<`[`ExitStatus`](./ExitStatus.md)`>` | キャンセル監視付きで非同期実行します | [例](../../../examples/System.Diagnostics/types/ProcessStartInfo.md#run_with_token_async) |
| `output_async` | [`Process::output_async`](../Process.md#output_async) | [`IoResult`](../../System.IO/types/IoError.md)`<`[`ProcessOutput`](./ProcessOutput.md)`>` | `stdout` / `stderr` を並行収集して非同期待機します | [例](../../../examples/System.Diagnostics/types/ProcessStartInfo.md#output_async) |
| `output_with_token_async` | [`Process::output_with_token_async`](../Process.md#output_with_token_async) | [`IoResult`](../../System.IO/types/IoError.md)`<`[`ProcessOutput`](./ProcessOutput.md)`>` | キャンセル監視付きで非同期出力収集を行います | [例](../../../examples/System.Diagnostics/types/ProcessStartInfo.md#output_with_token_async) |

## メソッド詳細

### new
[コード例を見る](../../../examples/System.Diagnostics/types/ProcessStartInfo.md#new)

```rust
pub fn new(program: impl AsRef<str>) -> Self
```

実行対象のプログラム名またはパスを指定して新しい `ProcessStartInfo` を生成します。既定では引数なし・作業ディレクトリ未指定（親プロセス継承）・親環境変数継承あり・`create_no_window = false`・`kill_on_parent_exit = false`・各標準入出力未指定（呼び出す起動メソッドの既定値に従う）となります。

* **引数：** `program` — 実行ファイルパスまたは `PATH` 上のコマンド名
* **戻り値：** 初期化された `ProcessStartInfo`

### arg
[コード例を見る](../../../examples/System.Diagnostics/types/ProcessStartInfo.md#arg)

```rust
pub fn arg(mut self, arg: impl AsRef<str>) -> Self
```

コマンドライン引数を末尾に 1 つ追加します。空白・引用符・バックスラッシュを含む文字列も OS 規約に沿って適切にエスケープされます。

* **引数：** `arg` — 追加する引数文字列
* **戻り値：** 更新された `ProcessStartInfo`

### args
[コード例を見る](../../../examples/System.Diagnostics/types/ProcessStartInfo.md#args)

```rust
pub fn args<I, S>(mut self, args: I) -> Self
where
    I: IntoIterator<Item = S>,
    S: AsRef<str>,
```

配列・スライス・ベクタ等のイテレータから複数の引数を順番に末尾へ追加します。

* **引数：** `args` — 追加する引数群のイテレータ
* **戻り値：** 更新された `ProcessStartInfo`

### raw_args
[コード例を見る](../../../examples/System.Diagnostics/types/ProcessStartInfo.md#raw_args)

```rust
pub fn raw_args(mut self, raw: impl AsRef<str>) -> Self
```

エスケープを行わずに末尾へ付与する生のコマンドライン文字列を設定します。主に Windows の `cmd.exe /c ...` のように独自の構文解釈を行うプログラム向けです。複数回呼び出した場合は後の指定で上書きされます。

* **引数：** `raw` — 生のコマンドライン文字列
* **戻り値：** 更新された `ProcessStartInfo`

### working_dir
[コード例を見る](../../../examples/System.Diagnostics/types/ProcessStartInfo.md#working_dir)

```rust
pub fn working_dir(mut self, dir: impl AsPath) -> Self
```

子プロセスのカレントディレクトリを設定します。未指定の場合は親プロセスのカレントディレクトリが引き継がれます。

* **引数：** `dir` — `AsPath` を実装するディレクトリパス（`&str`, `&Path`, `&PathBuf` 等）
* **戻り値：** 更新された `ProcessStartInfo`

### env
[コード例を見る](../../../examples/System.Diagnostics/types/ProcessStartInfo.md#env)

```rust
pub fn env(mut self, key: impl AsRef<str>, value: impl AsRef<str>) -> Self
```

子プロセスへ渡す環境変数を追加または上書き設定します。起動時の環境変数解決ではキー名が ASCII 大文字・小文字を区別せずに照合されます。

* **引数：**
  * `key` — 環境変数名
  * `value` — 設定する値
* **戻り値：** 更新された `ProcessStartInfo`

### envs
[コード例を見る](../../../examples/System.Diagnostics/types/ProcessStartInfo.md#envs)

```rust
pub fn envs<I, K, V>(mut self, vars: I) -> Self
where
    I: IntoIterator<Item = (K, V)>,
    K: AsRef<str>,
    V: AsRef<str>,
```

`(key, value)` ペアのイテレータから複数の環境変数を一括で追加・上書き設定します。

* **引数：** `vars` — 環境変数キー・値ペアのイテレータ
* **戻り値：** 更新された `ProcessStartInfo`

### env_remove
[コード例を見る](../../../examples/System.Diagnostics/types/ProcessStartInfo.md#env_remove)

```rust
pub fn env_remove(mut self, key: impl AsRef<str>) -> Self
```

親プロセスから引き継ぐ環境変数（または直前までの `env` 設定）から、指定したキー（ASCII 大文字・小文字無視）を除去します。

* **引数：** `key` — 除去する環境変数名
* **戻り値：** 更新された `ProcessStartInfo`

### env_clear
[コード例を見る](../../../examples/System.Diagnostics/types/ProcessStartInfo.md#env_clear)

```rust
pub fn env_clear(mut self) -> Self
```

親プロセスからの環境変数の引き継ぎを無効化し、かつそれまでに積み上げた `env` / `envs` / `env_remove` の変更履歴もクリアします。必要な変数だけを渡したい場合は、まず `env_clear()` を呼んでから `env()` / `envs()` を呼び出してください。

* **引数：** なし
* **戻り値：** 更新された `ProcessStartInfo`

### stdin
[コード例を見る](../../../examples/System.Diagnostics/types/ProcessStartInfo.md#stdin)

```rust
pub const fn stdin(mut self, stdio: Stdio) -> Self
```

子プロセスの標準入力（`stdin`）の接続方法を [`Stdio`](./Stdio.md) で明示指定します。

* **引数：** `stdio` — 標準入力の [`Stdio`](./Stdio.md) モード
* **戻り値：** 更新された `ProcessStartInfo`

### stdout
[コード例を見る](../../../examples/System.Diagnostics/types/ProcessStartInfo.md#stdout)

```rust
pub const fn stdout(mut self, stdio: Stdio) -> Self
```

子プロセスの標準出力（`stdout`）の接続方法を [`Stdio`](./Stdio.md) で明示指定します。

* **引数：** `stdio` — 標準出力の [`Stdio`](./Stdio.md) モード
* **戻り値：** 更新された `ProcessStartInfo`

### stderr
[コード例を見る](../../../examples/System.Diagnostics/types/ProcessStartInfo.md#stderr)

```rust
pub const fn stderr(mut self, stdio: Stdio) -> Self
```

子プロセスの標準エラー出力（`stderr`）の接続方法を [`Stdio`](./Stdio.md) で明示指定します。

* **引数：** `stdio` — 標準エラー出力の [`Stdio`](./Stdio.md) モード
* **戻り値：** 更新された `ProcessStartInfo`

### create_no_window
[コード例を見る](../../../examples/System.Diagnostics/types/ProcessStartInfo.md#create_no_window)

```rust
pub const fn create_no_window(mut self, no_window: bool) -> Self
```

Windows 環境で新しいコンソールウィンドウを表示せずにバックグラウンドでプロセスを起動するかどうか（`CREATE_NO_WINDOW` フラグ）を設定します。

* **引数：** `no_window` — ウィンドウ生成を抑止する場合は `true`
* **戻り値：** 更新された `ProcessStartInfo`

### kill_on_parent_exit
[コード例を見る](../../../examples/System.Diagnostics/types/ProcessStartInfo.md#kill_on_parent_exit)

```rust
pub const fn kill_on_parent_exit(mut self, enable: bool) -> Self
```

親プロセスが終了または異常終了した際に、OS の Job Object 等の機構によって子プロセスも道連れで自動終了させるかどうかを設定します。

* **引数：** `enable` — 親終了時の自動終了を有効にする場合は `true`
* **戻り値：** 更新された `ProcessStartInfo`

### program
[コード例を見る](../../../examples/System.Diagnostics/types/ProcessStartInfo.md#program)

```rust
pub fn program(&self) -> &str
```

現在設定されている実行プログラム名（またはパス）を文字列スライスとして返します。

* **引数：** なし
* **戻り値：** プログラム名を表す `&str`

### get_args
[コード例を見る](../../../examples/System.Diagnostics/types/ProcessStartInfo.md#get_args)

```rust
pub fn get_args(&self) -> &[String]
```

`arg` / `args` で追加されたコマンドライン引数のスライスを返します（`raw_args` の文字列は含まれません）。

* **引数：** なし
* **戻り値：** 引数一覧の `&[String]`

### get_working_dir
[コード例を見る](../../../examples/System.Diagnostics/types/ProcessStartInfo.md#get_working_dir)

```rust
pub const fn get_working_dir(&self) -> Option<&PathBuf>
```

`working_dir` で設定された作業ディレクトリを返します。未設定の場合は `None` です。

* **引数：** なし
* **戻り値：** 作業ディレクトリが設定されていれば `Some(&PathBuf)`、未設定であれば `None`

### start
[コード例を見る](../../../examples/System.Diagnostics/types/ProcessStartInfo.md#start)

```rust
pub fn start(&self) -> IoResult<Process>
```

この設定を用いて [`Process::start(self)`](../Process.md#start) を呼び出し、子プロセスを起動します。

* **引数：** なし
* **戻り値：** 起動した子プロセスハンドル [`Process`](../Process.md)
* **エラー条件：** 起動失敗時に [`IoError`](../../System.IO/types/IoError.md) を返します。

### run
[コード例を見る](../../../examples/System.Diagnostics/types/ProcessStartInfo.md#run)

```rust
pub fn run(&self) -> IoResult<ExitStatus>
```

この設定を用いて [`Process::run(self)`](../Process.md#run) を呼び出し、完了まで同期実行して [`ExitStatus`](./ExitStatus.md) を返します。

* **引数：** なし
* **戻り値：** [`ExitStatus`](./ExitStatus.md)
* **エラー条件：** 起動または待機失敗時に [`IoError`](../../System.IO/types/IoError.md) を返します。

### output
[コード例を見る](../../../examples/System.Diagnostics/types/ProcessStartInfo.md#output)

```rust
pub fn output(&self) -> IoResult<ProcessOutput>
```

この設定を用いて [`Process::output(self)`](../Process.md#output) を呼び出し、標準出力・標準エラーを収集して [`ProcessOutput`](./ProcessOutput.md) を返します。

* **引数：** なし
* **戻り値：** [`ProcessOutput`](./ProcessOutput.md)
* **エラー条件：** 起動、出力読み取り、または待機失敗時に [`IoError`](../../System.IO/types/IoError.md) を返します。

### run_async
[コード例を見る](../../../examples/System.Diagnostics/types/ProcessStartInfo.md#run_async)

```rust
pub async fn run_async(&self) -> IoResult<ExitStatus>
```

この設定を用いて [`Process::run_async(self)`](../Process.md#run_async) を呼び出し、完了まで非同期実行して [`ExitStatus`](./ExitStatus.md) を返します。

* **引数：** なし
* **戻り値：** [`ExitStatus`](./ExitStatus.md)
* **エラー条件：** 起動または非同期待機失敗時に [`IoError`](../../System.IO/types/IoError.md) を返します。

### run_with_token_async
[コード例を見る](../../../examples/System.Diagnostics/types/ProcessStartInfo.md#run_with_token_async)

```rust
pub async fn run_with_token_async(&self, token: &CancellationToken) -> IoResult<ExitStatus>
```

この設定を用いて [`Process::run_with_token_async(self, token)`](../Process.md#run_with_token_async) を呼び出し、キャンセル監視付きで非同期実行します。キャンセル時は子プロセスが自動強制終了されます。

* **引数：** `token` — [`CancellationToken`](../../System.Threading/types/CancellationToken.md)
* **戻り値：** [`ExitStatus`](./ExitStatus.md)
* **エラー条件：** キャンセル時は `IoErrorKind::OperationCanceled`、その他の失敗時は [`IoError`](../../System.IO/types/IoError.md) を返します。

### output_async
[コード例を見る](../../../examples/System.Diagnostics/types/ProcessStartInfo.md#output_async)

```rust
pub async fn output_async(&self) -> IoResult<ProcessOutput>
```

この設定を用いて [`Process::output_async(self)`](../Process.md#output_async) を呼び出し、非同期で出力収集を行います。

* **引数：** なし
* **戻り値：** [`ProcessOutput`](./ProcessOutput.md)
* **エラー条件：** 起動、出力読み取り、または非同期待機失敗時に [`IoError`](../../System.IO/types/IoError.md) を返します。

### output_with_token_async
[コード例を見る](../../../examples/System.Diagnostics/types/ProcessStartInfo.md#output_with_token_async)

```rust
pub async fn output_with_token_async(
    &self,
    token: &CancellationToken,
) -> IoResult<ProcessOutput>
```

この設定を用いて [`Process::output_with_token_async(self, token)`](../Process.md#output_with_token_async) を呼び出し、キャンセル監視付きで非同期出力収集を行います。キャンセル時は子プロセスが自動強制終了されます。

* **引数：** `token` — [`CancellationToken`](../../System.Threading/types/CancellationToken.md)
* **戻り値：** [`ProcessOutput`](./ProcessOutput.md)
* **エラー条件：** キャンセル時は `IoErrorKind::OperationCanceled`、その他の失敗時は [`IoError`](../../System.IO/types/IoError.md) を返します。
