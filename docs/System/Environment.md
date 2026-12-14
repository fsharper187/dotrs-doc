[仕様トップ](../index.md) > [System](./index.md) > Environment ｜ [このクラスのコード例一覧へ](../../examples/System/Environment.md)

# Environment

現在の実行プロセス、環境変数、コマンドライン引数、OS・CPU アーキテクチャ情報、稼働時間、標準ベースディレクトリ（ホーム・設定・データ・キャッシュ）、および環境変数テンプレート展開への静的アクセスを提供する構造体です。

* **名前空間：** `dotrs::System`
* **対応する .NET 11 型：** `System.Environment`
* **必要な Cargo Feature：** なし（常時有効）

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点**
> * **例外廃止と型表現：** 環境変数の読み取り（`get_var`）や標準ディレクトリ取得（`home_dir`, `config_dir`, `data_dir`, `cache_dir`）は `Option`、I/O や OS API 失敗の可能性がある操作（`set_var`, `remove_var`, `current_dir`, `set_current_dir`, `current_exe`, `machine_name`）は `IoResult`（[`IoError`](../System.IO/types/IoError.md)）を返します。
> * **パス型の統一：** `current_dir` や `current_exe`、各種ディレクトリ関数は [`PathBuf`](../System.IO/types/PathBuf.md) を返し、`set_current_dir` は任意の [`AsPath`](../System.IO/types/AsPath.md) 実装型を受け取ります。
> * **コマンドライン引数と解析：** `args()` の先頭要素は常に実行バイナリパス（`argv[0]` 相当）を含みます（.NET の `GetCommandLineArgs()` と同等の規則）。また任意の文字列を Windows 標準規則で分割する `parse_args()` を提供します。
> * **`.NET` 拡張機能：** OS・CPU 判定（`os_name`, `arch_name`, `is_windows`, `is_linux`）、`uptime() -> TimeSpan`、XDG/Windows 対応の標準ディレクトリ取得群、`%VAR%` と `$VAR` / `${VAR}` / `${VAR:-default}` の双方を処理できる `expand_vars()` を備えています。

## 定数一覧

| 定数 | 型 | 値 / 説明 |
| :--- | :--- | :--- |
| `NEW_LINE` | `&'static str` | 現在のプラットフォームの標準改行文字列（Windows では `"\r\n"`、Linux では `"\n"`） |

## メソッド一覧

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `new_line` | `Environment.NewLine` | `&'static str` | プラットフォーム標準改行文字列を取得 | [例](../../examples/System/Environment.md#new_line) |
| `command_line` | `Environment.CommandLine` | `String` | 生のコマンドライン文字列を取得 | [例](../../examples/System/Environment.md#command_line) |
| `args` | `Environment.GetCommandLineArgs` | `Vec<String>` | コマンドライン引数一覧を取得（先頭は実行パス） | [例](../../examples/System/Environment.md#args) |
| `parse_args` | なし（dotrs 拡張） | `Vec<String>` | コマンドライン文字列を Windows 標準規則で分割 | [例](../../examples/System/Environment.md#parse_args) |
| `get_var` | `Environment.GetEnvironmentVariable` | `Option<String>` | 指定名の環境変数を取得 | [例](../../examples/System/Environment.md#get_var) |
| `set_var` | `Environment.SetEnvironmentVariable` | `IoResult<()>` | 現在プロセスに環境変数を設定 | [例](../../examples/System/Environment.md#set_var) |
| `remove_var` | `Environment.SetEnvironmentVariable(..., null)` | `IoResult<()>` | 現在プロセスから環境変数を削除 | [例](../../examples/System/Environment.md#remove_var) |
| `vars` | `Environment.GetEnvironmentVariables` | `Vec<(String, String)>` | 現在プロセスの全環境変数を取得 | [例](../../examples/System/Environment.md#vars) |
| `current_dir` | `Environment.CurrentDirectory` (get) | `IoResult<PathBuf>` | カレントディレクトリのパスを取得 | [例](../../examples/System/Environment.md#current_dir) |
| `set_current_dir` | `Environment.CurrentDirectory` (set) | `IoResult<()>` | カレントディレクトリを変更 | [例](../../examples/System/Environment.md#set_current_dir) |
| `current_exe` | `Environment.ProcessPath` | `IoResult<PathBuf>` | 実行中のバイナリ自身のパスを取得 | [例](../../examples/System/Environment.md#current_exe) |
| `process_id` | `Environment.ProcessId` | `u32` | 現在のプロセス ID を取得 | [例](../../examples/System/Environment.md#process_id) |
| `processor_count` | `Environment.ProcessorCount` | `usize` | 論理プロセッサ数を取得 | [例](../../examples/System/Environment.md#processor_count) |
| `machine_name` | `Environment.MachineName` | `IoResult<String>` | コンピューター名（ホスト名）を取得 | [例](../../examples/System/Environment.md#machine_name) |
| `os_name` | `OperatingSystem` / `RuntimeInformation` | `&'static str` | 現在の OS 名（`"windows"` / `"linux"`）を取得 | [例](../../examples/System/Environment.md#os_name) |
| `arch_name` | `RuntimeInformation.ProcessArchitecture` | `&'static str` | 現在の CPU アーキテクチャ名を取得 | [例](../../examples/System/Environment.md#arch_name) |
| `is_windows` | `OperatingSystem.IsWindows` | `bool` | 実行環境が Windows の場合に `true` | [例](../../examples/System/Environment.md#is_windows) |
| `is_linux` | `OperatingSystem.IsLinux` | `bool` | 実行環境が Linux の場合に `true` | [例](../../examples/System/Environment.md#is_linux) |
| `is_privileged_process` | `Environment.IsPrivilegedProcess` | `bool` | 特権権限（昇格トークン / `euid == 0`）で動作中か判定 | [例](../../examples/System/Environment.md#is_privileged_process) |
| `tick_count64` | `Environment.TickCount64` | `u64` | OS 起動からの経過ミリ秒を取得 | [例](../../examples/System/Environment.md#tick_count64) |
| `uptime` | `Environment.TickCount64` | `TimeSpan` | OS 起動からの経過時間を `TimeSpan` として取得 | [例](../../examples/System/Environment.md#uptime) |
| `home_dir` | `SpecialFolder.UserProfile` | `Option<PathBuf>` | ユーザーホームディレクトリを取得 | [例](../../examples/System/Environment.md#home_dir) |
| `config_dir` | `SpecialFolder.ApplicationData` | `Option<PathBuf>` | 設定ファイル保存ベースディレクトリを取得 | [例](../../examples/System/Environment.md#config_dir) |
| `data_dir` | `SpecialFolder.LocalApplicationData` | `Option<PathBuf>` | アプリデータ保存ベースディレクトリを取得 | [例](../../examples/System/Environment.md#data_dir) |
| `cache_dir` | `SpecialFolder.LocalApplicationData` | `Option<PathBuf>` | キャッシュ保存ベースディレクトリを取得 | [例](../../examples/System/Environment.md#cache_dir) |
| `expand_vars` | `Environment.ExpandEnvironmentVariables` | `String` | `%VAR%`・`$VAR`・`${VAR}`・`${VAR:-default}` を展開 | [例](../../examples/System/Environment.md#expand_vars) |
| `exit` | `Environment.Exit` | `!` | 指定した終了コードでプロセスを即座に終了 | [例](../../examples/System/Environment.md#exit) |

## メソッド詳細

### new_line

[コード例を見る](../../examples/System/Environment.md#new_line)

```rust
pub const fn new_line() -> &'static str
```

定数 `Environment::NEW_LINE`（Windows では `"\r\n"`、Linux では `"\n"`）を返す定数関数です。

* **引数：** なし。
* **戻り値：** プラットフォーム標準改行文字列 `&'static str`。
* **エラー条件 / 境界挙動：** コンパイル時定数として評価可能です。

### command_line

[コード例を見る](../../examples/System/Environment.md#command_line)

```rust
pub fn command_line() -> String
```

現在のプロセスを起動した生のコマンドライン文字列を取得します。

* **引数：** なし。
* **戻り値：** コマンドライン文字列 `String`。
* **エラー条件 / 境界挙動：**
  * Windows では `GetCommandLineW` の結果を UTF-16 から損失置換付きで UTF-8 へ変換して返します。
  * Linux では `/proc/self/cmdline` から取得した引数群をスペース区切りで再構成（空白・タブ・`"` を含む要素や空文字列は `"` でクォートし内部の `"` を `\"` にエスケープ）して返します。取得不能時は `current_exe()` または `"dotrs"` へフォールバックします。

### args

[コード例を見る](../../examples/System/Environment.md#args)

```rust
pub fn args() -> Vec<String>
```

現在のプロセスのコマンドライン引数一覧を取得します。先頭要素（インデックス `0`）は実行バイナリパスです。

* **引数：** なし。
* **戻り値：** 引数文字列のベクタ `Vec<String>`。
* **エラー条件 / 境界挙動：**
  * Windows では `GetCommandLineW` を Windows 標準のコマンドライン分割規則（`parse_command_line_utf16`）で解析します。
  * Linux では `/proc/self/cmdline` を NUL バイト区切りで分割し、UTF-8 として解釈（不正バイトは置換文字）します。`/proc/self/cmdline` が開けない場合等は空の `Vec` を返します。

### parse_args

[コード例を見る](../../examples/System/Environment.md#parse_args)

```rust
pub fn parse_args(command_line: &str) -> Vec<String>
```

任意のコマンドライン文字列を Windows 標準の引数解析規則（`argv[0]` のクォート処理、以降の引数でのバックスラッシュとダブルクォートのエスケープ規則）に従って引数配列へ分割します。

* **引数：**
  * `command_line: &str` — 解析対象のコマンドライン文字列。
* **戻り値：** 分割後の引数文字列一覧 `Vec<String>`。
* **エラー条件 / 境界挙動：**
  * 空文字列 `""` を渡した場合は空の `Vec` を返します。
  * プラットフォームを問わず同一の Windows 標準分割規則で動作するため、設定ファイルやサブコマンド文字列の解析に利用できます。

### get_var

[コード例を見る](../../examples/System/Environment.md#get_var)

```rust
pub fn get_var(name: &str) -> Option<String>
```

現在のプロセス環境から指定した名前の環境変数の値を取得します。

* **引数：**
  * `name: &str` — 取得する環境変数名。
* **戻り値：** 存在する場合は `Some(String)`（値が空文字列の場合も `Some("")`）、存在しない場合や名前が不正な場合は `None`。
* **エラー条件 / 境界挙動：**
  * `name` が空文字列、`=` を含む、または NUL バイト (`\0`) を含む場合は常に `None` を返します。
  * Linux では `getenv` がスレッド非安全であるため、PAL 内部の専用排他ロック（`ENV_LOCK`）で直列化して読み取ります。

### set_var

[コード例を見る](../../examples/System/Environment.md#set_var)

```rust
pub fn set_var(name: &str, value: &str) -> IoResult<()>
```

現在のプロセス環境に環境変数を設定（既に存在する場合は上書き）します。

* **引数：**
  * `name: &str` — 設定する環境変数名。
  * `value: &str` — 設定する値（空文字列 `""` も許可されます）。
* **戻り値：** 成功時は `Ok(())`、失敗時は [`IoError`](../System.IO/types/IoError.md)。
* **エラー条件 / 境界挙動：**
  * `name` が空文字列、`=` を含む、または `name` / `value` に NUL バイト (`\0`) が含まれる場合は `IoErrorKind::InvalidInput` を返します。
  * Linux では内部ロック（`ENV_LOCK`）により他スレッドの `getenv` / `setenv` / `unsetenv` / `vars` と直列化されます。

### remove_var

[コード例を見る](../../examples/System/Environment.md#remove_var)

```rust
pub fn remove_var(name: &str) -> IoResult<()>
```

現在のプロセス環境から指定した名前の環境変数を削除します。

* **引数：**
  * `name: &str` — 削除する環境変数名。
* **戻り値：** 成功時は `Ok(())`、失敗時は [`IoError`](../System.IO/types/IoError.md)。
* **エラー条件 / 境界挙動：**
  * `name` が空文字列、`=` を含む、または NUL バイト (`\0`) を含む場合は `IoErrorKind::InvalidInput` を返します。
  * 変数名が有効であれば、対象が未定義であっても正常（`Ok(())`）として扱われます。

### vars

[コード例を見る](../../examples/System/Environment.md#vars)

```rust
pub fn vars() -> Vec<(String, String)>
```

現在のプロセスに設定されているすべての環境変数を `(変数名, 値)` のペア一覧として取得します。

* **引数：** なし。
* **戻り値：** 環境変数ペアのベクタ `Vec<(String, String)>`。
* **エラー条件 / 境界挙動：**
  * Windows では先頭が `=` で始まる OS 内部用の隠しエントリを除外します。
  * Linux では `ENV_LOCK` で保護しながら `environ` ポインタ配列を走査します。

### current_dir

[コード例を見る](../../examples/System/Environment.md#current_dir)

```rust
pub fn current_dir() -> IoResult<PathBuf>
```

現在のプロセスの作業ディレクトリ（カレントディレクトリ）を取得します。

* **引数：** なし。
* **戻り値：** カレントディレクトリを表す [`PathBuf`](../System.IO/types/PathBuf.md)（`IoResult<PathBuf>`）。
* **エラー条件 / 境界挙動：**
  * 作業ディレクトリが削除済み等の理由で OS API（Windows `GetCurrentDirectoryW` / Linux `getcwd`）が失敗した場合は対応する [`IoError`](../System.IO/types/IoError.md) を返します。

### set_current_dir

[コード例を見る](../../examples/System/Environment.md#set_current_dir)

```rust
pub fn set_current_dir(path: impl AsPath) -> IoResult<()>
```

現在のプロセスのカレントディレクトリを指定したパスへ変更します。

* **引数：**
  * `path: impl AsPath` — 移動先ディレクトリのパス（`&str`, `String`, `&Path`, `PathBuf` 等 [`AsPath`](../System.IO/types/AsPath.md) 実装型）。
* **戻り値：** 成功時は `Ok(())`、失敗時は [`IoError`](../System.IO/types/IoError.md)。
* **エラー条件 / 境界挙動：**
  * 対象が存在しない場合は `IoErrorKind::NotFound`、NUL バイト含有や Linux での空パス指定時は `IoErrorKind::InvalidInput`、権限不足時は `IoErrorKind::PermissionDenied` を返します。

### current_exe

[コード例を見る](../../examples/System/Environment.md#current_exe)

```rust
pub fn current_exe() -> IoResult<PathBuf>
```

現在実行中のバイナリ自身の実行ファイルパスを取得します。

* **引数：** なし。
* **戻り値：** 実行ファイルパス [`PathBuf`](../System.IO/types/PathBuf.md)（`IoResult<PathBuf>`）。
* **エラー条件 / 境界挙動：**
  * Windows では `GetModuleFileNameW`（バッファ上限 65,536 UTF-16 単位）、Linux では `/proc/self/exe` の `readlink`（バッファ上限 65,536 バイト）で取得します。上限超過時や取得失敗時は `IoError` を返します。

### process_id

[コード例を見る](../../examples/System/Environment.md#process_id)

```rust
pub fn process_id() -> u32
```

現在のプロセスの OS プロセス ID（PID）を取得します。

* **引数：** なし。
* **戻り値：** プロセス ID `u32`。
* **エラー条件 / 境界挙動：** Windows は `GetCurrentProcessId()`、Linux は `getpid() as u32` を返し、失敗しません。

### processor_count

[コード例を見る](../../examples/System/Environment.md#processor_count)

```rust
pub fn processor_count() -> usize
```

現在のシステムで利用可能な論理プロセッサ数を取得します。

* **引数：** なし。
* **戻り値：** 論理プロセッサ数 `usize`。
* **エラー条件 / 境界挙動：** Windows では `GetSystemInfo`、Linux では `sysconf(_SC_NPROCESSORS_ONLN)` を使用し、取得値が `0` 以下であっても `.max(1)` により常に `1` 以上を返します。

### machine_name

[コード例を見る](../../examples/System/Environment.md#machine_name)

```rust
pub fn machine_name() -> IoResult<String>
```

現在のコンピューター名（Windows NetBIOS 名 / Linux ホスト名）を取得します。

* **引数：** なし。
* **戻り値：** マシン名文字列 `IoResult<String>`。
* **エラー条件 / 境界挙動：** OS API（Windows `GetComputerNameW` / Linux `gethostname`）が失敗した場合は [`IoError`](../System.IO/types/IoError.md) を返します。

### os_name

[コード例を見る](../../examples/System/Environment.md#os_name)

```rust
pub const fn os_name() -> &'static str
```

現在のターゲット OS 名を静的文字列として返します。

* **引数：** なし。
* **戻り値：** Windows ビルドでは `"windows"`、Linux ビルドでは `"linux"`。
* **エラー条件 / 境界挙動：** `const fn` でありコンパイル時に確定します。

### arch_name

[コード例を見る](../../examples/System/Environment.md#arch_name)

```rust
pub const fn arch_name() -> &'static str
```

現在のターゲット CPU アーキテクチャ名を静的文字列として返します。

* **引数：** なし。
* **戻り値：** `"x86_64"`, `"aarch64"`, `"x86"`, `"arm"`, または `"unknown"`。
* **エラー条件 / 境界挙動：** `const fn` でありコンパイル時に確定します。

### is_windows

[コード例を見る](../../examples/System/Environment.md#is_windows)

```rust
pub const fn is_windows() -> bool
```

現在の実行環境が Windows ターゲットかどうかを返します。

* **引数：** なし。
* **戻り値：** Windows 環境なら `true`、それ以外は `false`。
* **エラー条件 / 境界挙動：** `const fn` でありコンパイル時に確定します。

### is_linux

[コード例を見る](../../examples/System/Environment.md#is_linux)

```rust
pub const fn is_linux() -> bool
```

現在の実行環境が Linux ターゲットかどうかを返します。

* **引数：** なし。
* **戻り値：** Linux 環境なら `true`、それ以外は `false`。
* **エラー条件 / 境界挙動：** `const fn` でありコンパイル時に確定します。

### is_privileged_process

[コード例を見る](../../examples/System/Environment.md#is_privileged_process)

```rust
pub fn is_privileged_process() -> bool
```

現在のプロセスが特権権限で動作しているかを判定します。

* **引数：** なし。
* **戻り値：** 特権権限で動作中であれば `true`、通常ユーザー権限またはトークン情報取得失敗時は `false`。
* **エラー条件 / 境界挙動：**
  * Windows では `OpenProcessToken` + `GetTokenInformation(TokenElevation)` により昇格トークンか判定します。
  * Linux では `geteuid() == 0`（実効ユーザー ID が `root` か）を判定します。

### tick_count64

[コード例を見る](../../examples/System/Environment.md#tick_count64)

```rust
pub fn tick_count64() -> u64
```

OS 起動からの経過時間（ミリ秒）を返します。

* **引数：** なし。
* **戻り値：** 経過ミリ秒 `u64`（`uptime_nanos() / 1_000_000`）。
* **エラー条件 / 境界挙動：** Windows は `GetTickCount64`、Linux は `CLOCK_BOOTTIME`（非対応時は `CLOCK_MONOTONIC`）を使用します。クロック取得失敗時は `0` を返します。

### uptime

[コード例を見る](../../examples/System/Environment.md#uptime)

```rust
pub fn uptime() -> TimeSpan
```

OS 起動からの経過時間を [`TimeSpan`](./TimeSpan.md) として返します。

* **引数：** なし。
* **戻り値：** ナノ秒精度で構築された `TimeSpan`。
* **エラー条件 / 境界挙動：** `tick_count64` と同じ OS 稼働時間ソースを使用するため、サスペンド/ハイバネーション経過時間もプラットフォーム仕様に準じて反映されます。

### home_dir

[コード例を見る](../../examples/System/Environment.md#home_dir)

```rust
pub fn home_dir() -> Option<PathBuf>
```

現在のユーザーのホームディレクトリパスを取得します。

* **引数：** なし。
* **戻り値：** ホームディレクトリの [`PathBuf`](../System.IO/types/PathBuf.md)。該当環境変数がすべて未設定または空文字列の場合は `None`。
* **エラー条件 / 境界挙動：**
  * **Windows：** 非空の `USERPROFILE`、未設定・空の場合は非空の `HOMEDRIVE` と `HOMEPATH` の連結値を使用します。
  * **Linux：** 非空の `HOME` を使用します。

### config_dir

[コード例を見る](../../examples/System/Environment.md#config_dir)

```rust
pub fn config_dir() -> Option<PathBuf>
```

アプリケーション設定ファイルの保存ベースディレクトリを取得します。

* **引数：** なし。
* **戻り値：** 設定ディレクトリの [`PathBuf`](../System.IO/types/PathBuf.md)。解決できない場合は `None`。
* **エラー条件 / 境界挙動：**
  * **Windows：** 非空の `APPDATA`、フォールバックとして [`home_dir`](#home_dir)。
  * **Linux：** 非空の `XDG_CONFIG_HOME`、フォールバックとして `$HOME/.config`（`home_dir().map(|h| h.join(".config"))`）。

### data_dir

[コード例を見る](../../examples/System/Environment.md#data_dir)

```rust
pub fn data_dir() -> Option<PathBuf>
```

アプリケーションデータファイルの保存ベースディレクトリを取得します。

* **引数：** なし。
* **戻り値：** データディレクトリの [`PathBuf`](../System.IO/types/PathBuf.md)。解決できない場合は `None`。
* **エラー条件 / 境界挙動：**
  * **Windows：** 非空の `LOCALAPPDATA`、フォールバックとして非空の `APPDATA`。
  * **Linux：** 非空の `XDG_DATA_HOME`、フォールバックとして `$HOME/.local/share`（`home_dir().map(|h| h.join(".local").join("share"))`）。

### cache_dir

[コード例を見る](../../examples/System/Environment.md#cache_dir)

```rust
pub fn cache_dir() -> Option<PathBuf>
```

一時キャッシュファイルの保存ベースディレクトリを取得します。

* **引数：** なし。
* **戻り値：** キャッシュディレクトリの [`PathBuf`](../System.IO/types/PathBuf.md)。解決できない場合は `None`。
* **エラー条件 / 境界挙動：**
  * **Windows：** 非空の `LOCALAPPDATA`、フォールバックとして `fs` Feature 有効時は `Path::temp_dir()`、それ以外は非空の `TMP` または `TEMP`。
  * **Linux：** 非空の `XDG_CACHE_HOME`、フォールバックとして `$HOME/.cache`（`home_dir().map(|h| h.join(".cache"))`）。

### expand_vars

[コード例を見る](../../examples/System/Environment.md#expand_vars)

```rust
pub fn expand_vars(template: &str) -> String
```

テンプレート文字列内の環境変数プレースホルダを展開した新しい文字列を返します。Windows 形式と POSIX シェル形式の双方にクロスプラットフォームで対応します。

* **引数：**
  * `template: &str` — 展開対象テンプレート文字列。
* **戻り値：** 展開後の `String`。
* **エラー条件 / 境界挙動：**
  * **対応構文：**
    * `%VAR%`：先頭 ASCII 英字または `_`、後続 ASCII 英数字・`_`・`(`・`)` からなる変数名（例：`%ProgramFiles(x86)%`）。
    * `$VAR`：先頭 ASCII 英字または `_`、後続 ASCII 英数字・`_` からなる変数名。
    * `${VAR}`：波括弧で囲まれた変数名。
    * `${VAR:-default}`：`VAR` が**未定義または空文字列**の場合に `default` を展開（`default` が空の `${VAR:-}` も有効）。
  * `:-default` を伴わない未定義変数（例：`%MISSING%`、`$MISSING`、`${MISSING}`）は元の表記のまま保持されます。
  * `$100` や `50%` のように変数名規則に合致しない表記や閉じ記号が欠けた表記はリテラル文字としてそのまま保持されます。

### exit

[コード例を見る](../../examples/System/Environment.md#exit)

```rust
pub fn exit(code: i32) -> !
```

指定した符号付き終了コードで現在のプロセスを即座に終了します（内部で `dotrs::runtime::exit_process(code as u32)` を呼び出します）。

* **引数：**
  * `code: i32` — プロセス終了コード。
* **戻り値：** 呼び出し元へ戻らない発散型（`!`）。
* **エラー条件 / 境界挙動：** デストラクタ（`Drop`）や未フラッシュの出力バッファは自動処理されないため、終了前に明示的なフラッシュを行ってください。
