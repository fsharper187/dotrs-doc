[仕様トップ](../index.md) > [System](./index.md) > Console ｜ [このクラスのコード例一覧へ](../../examples/System/Console.md)

# Console

標準入出力（`stdin` / `stdout` / `stderr`）および対話コンソール端末のカラー出力・カーソル移動・代替スクリーン・Raw モード・非ブロッキングキー読み取り・パスワード入力への統合アクセスを提供する構造体です。

* **名前空間：** `dotrs::System`
* **対応する .NET 11 型：** `System.Console`
* **必要な Cargo Feature：** なし（常時有効）

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点**
> * **UTF-8 基準と ANSI/VT 出力：** すべての文字列入出力は UTF-8（`&str` / `String`）で行われ、色変更（`ConsoleColor::Ansi256` / `Rgb` 含む）およびカーソル・画面制御は ANSI SGR / CSI エスケープシーケンスを標準出力へ送信します。Windows で Virtual Terminal 処理が必要な場合は事前に [`enable_virtual_terminal`](#enable_virtual_terminal) を呼び出してください。
> * **0 始まりカーソル座標と境界安全性：** `set_cursor_position(col, row)` は 0 始まりの `(col, row)` を `saturating_add(1)` により 1 始まりの ANSI シーケンス `\x1b[{row+1};{col+1}H` へ変換し、範囲外例外を投げません。`move_cursor_*` に `0` を渡した場合は何も送信しません。
> * **エラー返却設計：** `read_line`・`read_line_async`・`flush`・`flush_error`・`enable_virtual_terminal`・`enable_raw_mode`・`try_read_key`・`poll_key`・`read_key`・`read_password` は例外ではなく `IoResult`（[`IoError`](../System.IO/types/IoError.md)）を返します。`terminal_size` は非端末時に `None` を返します。`write`・`write_line`・`write_error`・`write_error_line` および ANSI 制御出力はパニックせず戻り値なしのベストエフォート出力を行います（書き込みエラー検知が必要な場合は [`Stdout`](./types/Stdout.md) / [`Stderr`](./types/Stderr.md) を使用してください）。
> * **独立ストリームと端末入力拡張：** `stdin()`, `stdout()`, `stderr()` はそれぞれ [`Stdin`](./types/Stdin.md), [`Stdout`](./types/Stdout.md), [`Stderr`](./types/Stderr.md) を返します。また `read_line_async`、`enable_raw_mode`（[`RawModeGuard`](./types/RawModeGuard.md)）、`try_read_key` / `poll_key`（[`KeyEvent`](./types/KeyEvent.md)）、`read_password`、代替スクリーン制御（`enter_alternate_screen` / `leave_alternate_screen`）、TTY 個別判定などの独自拡張を備えます。

## メソッド一覧

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `write` | `Console.Write(string)` | `()` | 標準出力へ文字列を出力（改行なし） | [例](../../examples/System/Console.md#write) |
| `write_line` | `Console.WriteLine(string)` | `()` | 標準出力へ改行付きで文字列を出力 | [例](../../examples/System/Console.md#write_line) |
| `write_error` | `Console.Error.Write(string)` | `()` | 標準エラー出力へ文字列を出力（改行なし） | [例](../../examples/System/Console.md#write_error) |
| `write_error_line` | `Console.Error.WriteLine(string)` | `()` | 標準エラー出力へ改行付きで文字列を出力 | [例](../../examples/System/Console.md#write_error_line) |
| `read_line` | `Console.ReadLine` | `IoResult<Option<String>>` | 標準入力から 1 行を同期読み取り（EOF 時 `Ok(None)`） | [例](../../examples/System/Console.md#read_line) |
| `read_line_async` | `Console.In.ReadLineAsync` | `IoResult<Option<String>>` | 標準入力から 1 行を非同期読み取り | [例](../../examples/System/Console.md#read_line_async) |
| `flush` | `Console.Out.Flush` | `IoResult<()>` | 標準出力をフラッシュ | [例](../../examples/System/Console.md#flush) |
| `flush_error` | `Console.Error.Flush` | `IoResult<()>` | 標準エラー出力をフラッシュ | [例](../../examples/System/Console.md#flush_error) |
| `stdin` | `Console.OpenStandardInput` / `In` | `Stdin` | 標準入力ストリームを取得 | [例](../../examples/System/Console.md#stdin) |
| `stdout` | `Console.OpenStandardOutput` / `Out` | `Stdout` | 標準出力ストリームを取得 | [例](../../examples/System/Console.md#stdout) |
| `stderr` | `Console.OpenStandardError` / `Error` | `Stderr` | 標準エラー出力ストリームを取得 | [例](../../examples/System/Console.md#stderr) |
| `is_stdin_terminal` | `Console.IsInputRedirected` (反転) | `bool` | 標準入力が対話端末（TTY）か判定 | [例](../../examples/System/Console.md#is_stdin_terminal) |
| `is_stdout_terminal` | `Console.IsOutputRedirected` (反転) | `bool` | 標準出力が対話端末（TTY）か判定 | [例](../../examples/System/Console.md#is_stdout_terminal) |
| `is_stderr_terminal` | `Console.IsErrorRedirected` (反転) | `bool` | 標準エラー出力が対話端末（TTY）か判定 | [例](../../examples/System/Console.md#is_stderr_terminal) |
| `is_terminal` | なし（dotrs 拡張） | `bool` | 標準入力と標準出力の双方が TTY か判定 | [例](../../examples/System/Console.md#is_terminal) |
| `terminal_size` | `Console.WindowWidth` / `WindowHeight` | `Option<(u16, u16)>` | 現在の端末サイズ `(cols, rows)` を取得 | [例](../../examples/System/Console.md#terminal_size) |
| `enable_virtual_terminal` | なし（dotrs 拡張） | `IoResult<bool>` | Virtual Terminal (ANSI) 処理を有効化 | [例](../../examples/System/Console.md#enable_virtual_terminal) |
| `set_foreground_color` | `Console.ForegroundColor` (set) | `()` | 標準出力の前景色を変更 | [例](../../examples/System/Console.md#set_foreground_color) |
| `set_background_color` | `Console.BackgroundColor` (set) | `()` | 標準出力の背景色を変更 | [例](../../examples/System/Console.md#set_background_color) |
| `reset_color` | `Console.ResetColor` | `()` | 標準出力の色・文字装飾を既定へリセット | [例](../../examples/System/Console.md#reset_color) |
| `set_cursor_position` | `Console.SetCursorPosition` | `()` | カーソルを 0 始まり `(col, row)` へ移動 | [例](../../examples/System/Console.md#set_cursor_position) |
| `move_cursor_up` | なし（dotrs 拡張） | `()` | カーソルを上へ `n` 行移動 | [例](../../examples/System/Console.md#move_cursor_up) |
| `move_cursor_down` | なし（dotrs 拡張） | `()` | カーソルを下へ `n` 行移動 | [例](../../examples/System/Console.md#move_cursor_down) |
| `move_cursor_right` | なし（dotrs 拡張） | `()` | カーソルを右へ `n` 列移動 | [例](../../examples/System/Console.md#move_cursor_right) |
| `move_cursor_left` | なし（dotrs 拡張） | `()` | カーソルを左へ `n` 列移動 | [例](../../examples/System/Console.md#move_cursor_left) |
| `set_cursor_visible` | `Console.CursorVisible` (set) | `()` | カーソルの表示・非表示を切り替え | [例](../../examples/System/Console.md#set_cursor_visible) |
| `clear_screen` | `Console.Clear` | `()` | 画面全体を消去し左上原点へ移動 | [例](../../examples/System/Console.md#clear_screen) |
| `clear_line` | なし（dotrs 拡張） | `()` | 現在行全体を消去 | [例](../../examples/System/Console.md#clear_line) |
| `enter_alternate_screen` | なし（dotrs 拡張） | `()` | 代替スクリーンバッファへ切り替え | [例](../../examples/System/Console.md#enter_alternate_screen) |
| `leave_alternate_screen` | なし（dotrs 拡張） | `()` | 通常のスクリーンバッファへ復帰 | [例](../../examples/System/Console.md#leave_alternate_screen) |
| `enable_raw_mode` | なし（dotrs 拡張） | `IoResult<RawModeGuard>` | 標準入力を Raw モードへ切り替え RAII ガードを返却 | [例](../../examples/System/Console.md#enable_raw_mode) |
| `try_read_key` | `Console.KeyAvailable` + `ReadKey` | `IoResult<Option<KeyEvent>>` | 待機せず入力バッファからキーを 1 件読み取り | [例](../../examples/System/Console.md#try_read_key) |
| `poll_key` | なし（dotrs 拡張） | `IoResult<Option<KeyEvent>>` | 指定時間内のキー入力を 1 件待機して読み取り | [例](../../examples/System/Console.md#poll_key) |
| `read_key` | `Console.ReadKey` | `IoResult<KeyEvent>` | 次のキー入力までブロッキング待機して読み取り | [例](../../examples/System/Console.md#read_key) |
| `read_password` | なし（dotrs 拡張） | `IoResult<String>` | 端末エコーを抑止してパスワードを 1 行読み取り | [例](../../examples/System/Console.md#read_password) |

## メソッド詳細

### write

[コード例を見る](../../examples/System/Console.md#write)

```rust
pub fn write(text: &str)
```

標準出力へ `text` を改行なしで書き込みます。

* **引数：**
  * `text: &str` — 出力する UTF-8 文字列。
* **戻り値：** なし（`()`）。
* **エラー条件 / 境界挙動：**
  * 内部の書き込みエラーは無視されます。エラー検査が必要な場合は [`Stdout::write_str`](./types/Stdout.md#write_str) を使用してください。

### write_line

[コード例を見る](../../examples/System/Console.md#write_line)

```rust
pub fn write_line(text: &str)
```

標準出力へ `text` に続けて [`Environment::NEW_LINE`](./Environment.md#定数一覧)（Windows では `"\r\n"`、Linux では `"\n"`）を出力します。

* **引数：**
  * `text: &str` — 出力する UTF-8 文字列。
* **戻り値：** なし（`()`）。
* **エラー条件 / 境界挙動：** 空行のみを出力する場合は `Console::write_line("")` を指定します。

### write_error

[コード例を見る](../../examples/System/Console.md#write_error)

```rust
pub fn write_error(text: &str)
```

標準エラー出力へ `text` を改行なしで書き込みます。

* **引数：**
  * `text: &str` — 出力する UTF-8 文字列。
* **戻り値：** なし（`()`）。
* **エラー条件 / 境界挙動：** 書き込みエラーは無視されます。エラー検査が必要な場合は [`Stderr::write_str`](./types/Stderr.md#write_str) を使用してください。

### write_error_line

[コード例を見る](../../examples/System/Console.md#write_error_line)

```rust
pub fn write_error_line(text: &str)
```

標準エラー出力へ `text` と [`Environment::NEW_LINE`](./Environment.md#定数一覧) を出力します。

* **引数：**
  * `text: &str` — 出力する UTF-8 文字列。
* **戻り値：** なし（`()`）。
* **エラー条件 / 境界挙動：** 書き込みエラーは無視されます。

### read_line

[コード例を見る](../../examples/System/Console.md#read_line)

```rust
pub fn read_line() -> IoResult<Option<String>>
```

標準入力から 1 行を同期的に読み取り、末尾の `\r\n` または `\n` を除去して返します。

* **引数：** なし。
* **戻り値：**
  * `Ok(Some(line))` — 読み取った行文字列。
  * `Ok(None)` — 1 バイトも読み取れないまま入力終端（EOF）に到達した場合。
* **エラー条件 / 境界挙動：**
  * 詳細は [`Stdin::read_line`](./types/Stdin.md#read_line) と同一です。不正な UTF-8 バイト列を含む場合は `IoErrorKind::InvalidUtf8` を返します。

### read_line_async

[コード例を見る](../../examples/System/Console.md#read_line_async)

```rust
pub async fn read_line_async() -> IoResult<Option<String>>
```

標準入力から非同期で 1 行を読み取ります。

* **引数：** なし。
* **戻り値：** `IoResult<Option<String>>` へ解決される `Future`。
* **エラー条件 / 境界挙動：** 内部で [`Stdin::read_line_async`](./types/Stdin.md#read_line_async) に委譲します。

### flush

[コード例を見る](../../examples/System/Console.md#flush)

```rust
pub fn flush() -> IoResult<()>
```

標準出力のバッファをフラッシュします（[`Stdout::flush`](./types/Stdout.md#flush) へ委譲）。

* **引数：** なし。
* **戻り値：** 成功時は `Ok(())`、OS フラッシュ失敗時は [`IoError`](../System.IO/types/IoError.md)。
* **エラー条件 / 境界挙動：** コンソール端末・TTY・パイプ・NUL デバイスではエラーにならず `Ok(())` を返します。

### flush_error

[コード例を見る](../../examples/System/Console.md#flush_error)

```rust
pub fn flush_error() -> IoResult<()>
```

標準エラー出力のバッファをフラッシュします（[`Stderr::flush`](./types/Stderr.md#flush) へ委譲）。

* **引数：** なし。
* **戻り値：** 成功時は `Ok(())`、OS フラッシュ失敗時は [`IoError`](../System.IO/types/IoError.md)。
* **エラー条件 / 境界挙動：** コンソール端末・TTY・パイプ・NUL デバイスではエラーにならず `Ok(())` を返します。

### stdin

[コード例を見る](../../examples/System/Console.md#stdin)

```rust
pub const fn stdin() -> Stdin
```

標準入力ストリーム [`Stdin`](./types/Stdin.md) を取得します。

* **引数：** なし。
* **戻り値：** `Stdin` 値（`Read` / `AsyncRead` 実装）。
* **エラー条件 / 境界挙動：** `const fn` であり失敗しません。

### stdout

[コード例を見る](../../examples/System/Console.md#stdout)

```rust
pub const fn stdout() -> Stdout
```

標準出力ストリーム [`Stdout`](./types/Stdout.md) を取得します。

* **引数：** なし。
* **戻り値：** `Stdout` 値（`Write` / `AsyncWrite` 実装）。
* **エラー条件 / 境界挙動：** `const fn` であり失敗しません。

### stderr

[コード例を見る](../../examples/System/Console.md#stderr)

```rust
pub const fn stderr() -> Stderr
```

標準エラー出力ストリーム [`Stderr`](./types/Stderr.md) を取得します。

* **引数：** なし。
* **戻り値：** `Stderr` 値（`Write` / `AsyncWrite` 実装）。
* **エラー条件 / 境界挙動：** `const fn` であり失敗しません。

### is_stdin_terminal

[コード例を見る](../../examples/System/Console.md#is_stdin_terminal)

```rust
pub fn is_stdin_terminal() -> bool
```

標準入力が対話端末（Windows コンソールまたは Linux TTY）に接続されているかを判定します。

* **引数：** なし。
* **戻り値：** 対話端末であれば `true`、パイプやファイルへリダイレクトされている場合は `false`。
* **エラー条件 / 境界挙動：** パイプ環境や標準ハンドル未接続時もパニックせず `false` を返します。

### is_stdout_terminal

[コード例を見る](../../examples/System/Console.md#is_stdout_terminal)

```rust
pub fn is_stdout_terminal() -> bool
```

標準出力が対話端末（TTY）に接続されているかを判定します。

* **引数：** なし。
* **戻り値：** 対話端末であれば `true`、それ以外は `false`。
* **エラー条件 / 境界挙動：** パイプ・ファイルリダイレクト時は `false` を返します。

### is_stderr_terminal

[コード例を見る](../../examples/System/Console.md#is_stderr_terminal)

```rust
pub fn is_stderr_terminal() -> bool
```

標準エラー出力が対話端末（TTY）に接続されているかを判定します。

* **引数：** なし。
* **戻り値：** 対話端末であれば `true`、それ以外は `false`。
* **エラー条件 / 境界挙動：** パイプ・ファイルリダイレクト時は `false` を返します。

### is_terminal

[コード例を見る](../../examples/System/Console.md#is_terminal)

```rust
pub fn is_terminal() -> bool
```

標準入力と標準出力の**双方**が対話端末（TTY）に接続されているかを判定します（`is_stdin_terminal() && is_stdout_terminal()`）。

* **引数：** なし。
* **戻り値：** 双方が TTY の場合に `true`、片方でも非 TTY なら `false`。
* **エラー条件 / 境界挙動：** TUI モードへの移行可否判定等に利用できます。

### terminal_size

[コード例を見る](../../examples/System/Console.md#terminal_size)

```rust
pub fn terminal_size() -> Option<(u16, u16)>
```

現在の端末ウィンドウサイズを `(cols, rows)`（列数, 行数）で取得します。

* **引数：** なし。
* **戻り値：** 端末サイズを取得できた場合は `Some((cols, rows))`（いずれも `1` 以上）、非端末環境または取得不可時は `None`。
* **エラー条件 / 境界挙動：**
  * Windows では `STD_OUTPUT_HANDLE` → `STD_ERROR_HANDLE` の順に `GetConsoleScreenBufferInfo` を試みます。
  * Linux では `STDOUT_FILENO` → `STDERR_FILENO` → `STDIN_FILENO` の順に `ioctl(TIOCGWINSZ)` を試みます。

### enable_virtual_terminal

[コード例を見る](../../examples/System/Console.md#enable_virtual_terminal)

```rust
pub fn enable_virtual_terminal() -> IoResult<bool>
```

標準出力および標準エラー出力における Virtual Terminal（ANSI エスケープシーケンス）処理を有効化します。

* **引数：** なし。
* **戻り値：**
  * `Ok(true)` — 1 つ以上の対話端末出力ハンドルで VT 処理が有効化されている場合。
  * `Ok(false)` — 標準出力・標準エラー出力がいずれも端末ではなくリダイレクトされている場合。
* **エラー条件 / 境界挙動：**
  * 非端末リダイレクト時はエラーとせず `Ok(false)` を返します。
  * Windows で端末ハンドルの `SetConsoleMode` が失敗した場合は [`IoError`](../System.IO/types/IoError.md) を返します。

### set_foreground_color

[コード例を見る](../../examples/System/Console.md#set_foreground_color)

```rust
pub fn set_foreground_color(color: ConsoleColor)
```

[`ConsoleColor`](./types/ConsoleColor.md) に対応する ANSI SGR 前景色シーケンスを標準出力へ書き込みます。

* **引数：**
  * `color: ConsoleColor` — 前景色指定（標準 16 色、`Default`、`Ansi256(u8)`、`Rgb(u8, u8, u8)`）。
* **戻り値：** なし（`()`）。
* **エラー条件 / 境界挙動：** Windows の旧来コンソール環境で色を有効にするには事前に [`enable_virtual_terminal`](#enable_virtual_terminal) を呼び出してください。

### set_background_color

[コード例を見る](../../examples/System/Console.md#set_background_color)

```rust
pub fn set_background_color(color: ConsoleColor)
```

[`ConsoleColor`](./types/ConsoleColor.md) に対応する ANSI SGR 背景色シーケンスを標準出力へ書き込みます。

* **引数：**
  * `color: ConsoleColor` — 背景色指定。
* **戻り値：** なし（`()`）。
* **エラー条件 / 境界挙動：** `Default` 指定時は `\x1b[49m` を送信します。

### reset_color

[コード例を見る](../../examples/System/Console.md#reset_color)

```rust
pub fn reset_color()
```

標準出力の前景色・背景色および文字装飾を既定状態へリセットする ANSI シーケンス（`\x1b[0m`）を出力します。

* **引数：** なし。
* **戻り値：** なし（`()`）。
* **エラー条件 / 境界挙動：** パイプ環境でもパニックせずそのままバイト出力を行います。

### set_cursor_position

[コード例を見る](../../examples/System/Console.md#set_cursor_position)

```rust
pub fn set_cursor_position(col: u16, row: u16)
```

カーソル位置を 0 始まりの `(col, row)` へ移動します（`\x1b[{row+1};{col+1}H` を出力）。

* **引数：**
  * `col: u16` — 0 始まりの列位置（左端が `0`）。
  * `row: u16` — 0 始まりの行位置（上端が `0`）。
* **戻り値：** なし（`()`）。
* **エラー条件 / 境界挙動：** `row` と `col` は `u32` へ拡張して `saturating_add(1)` するため、`u16::MAX` 指定時もオーバーフローしません。

### move_cursor_up

[コード例を見る](../../examples/System/Console.md#move_cursor_up)

```rust
pub fn move_cursor_up(n: u16)
```

現在のカーソル位置を上へ `n` 行移動します（`\x1b[{n}A`）。

* **引数：**
  * `n: u16` — 上方向への移動行数。
* **戻り値：** なし（`()`）。
* **エラー条件 / 境界挙動：** `n == 0` を指定した場合はエスケープシーケンスを送信せず何もしません。

### move_cursor_down

[コード例を見る](../../examples/System/Console.md#move_cursor_down)

```rust
pub fn move_cursor_down(n: u16)
```

現在のカーソル位置を下へ `n` 行移動します（`\x1b[{n}B`）。

* **引数：**
  * `n: u16` — 下方向への移動行数。
* **戻り値：** なし（`()`）。
* **エラー条件 / 境界挙動：** `n == 0` を指定した場合はエスケープシーケンスを送信せず何もしません。

### move_cursor_right

[コード例を見る](../../examples/System/Console.md#move_cursor_right)

```rust
pub fn move_cursor_right(n: u16)
```

現在のカーソル位置を右へ `n` 列移動します（`\x1b[{n}C`）。

* **引数：**
  * `n: u16` — 右方向への移動列数。
* **戻り値：** なし（`()`）。
* **エラー条件 / 境界挙動：** `n == 0` を指定した場合はエスケープシーケンスを送信せず何もしません。

### move_cursor_left

[コード例を見る](../../examples/System/Console.md#move_cursor_left)

```rust
pub fn move_cursor_left(n: u16)
```

現在のカーソル位置を左へ `n` 列移動します（`\x1b[{n}D`）。

* **引数：**
  * `n: u16` — 左方向への移動列数。
* **戻り値：** なし（`()`）。
* **エラー条件 / 境界挙動：** `n == 0` を指定した場合はエスケープシーケンスを送信せず何もしません。

### set_cursor_visible

[コード例を見る](../../examples/System/Console.md#set_cursor_visible)

```rust
pub fn set_cursor_visible(visible: bool)
```

端末カーソルの表示（`\x1b[?25h`）・非表示（`\x1b[?25l`）を切り替えます。

* **引数：**
  * `visible: bool` — `true` で表示、`false` で非表示。
* **戻り値：** なし（`()`）。
* **エラー条件 / 境界挙動：** TUI 描画終了時には `Console::set_cursor_visible(true)` で表示状態を復元することを推奨します。

### clear_screen

[コード例を見る](../../examples/System/Console.md#clear_screen)

```rust
pub fn clear_screen()
```

画面全体を消去し、カーソルを左上原点 `(0, 0)` へ移動するシーケンス（`\x1b[2J\x1b[H`）を出力します。

* **引数：** なし。
* **戻り値：** なし（`()`）。
* **エラー条件 / 境界挙動：** 標準出力へ直接 ANSI シーケンスを送信します。

### clear_line

[コード例を見る](../../examples/System/Console.md#clear_line)

```rust
pub fn clear_line()
```

現在カーソルが存在する行全体を消去するシーケンス（`\x1b[2K`）を出力します。

* **引数：** なし。
* **戻り値：** なし（`()`）。
* **エラー条件 / 境界挙動：** カーソル列位置自体はリセットしないため、行頭へ戻す場合は `\r` や `set_cursor_position` と併用します。

### enter_alternate_screen

[コード例を見る](../../examples/System/Console.md#enter_alternate_screen)

```rust
pub fn enter_alternate_screen()
```

端末の代替スクリーンバッファへ切り替えるシーケンス（`\x1b[?1049h`）を出力します。

* **引数：** なし。
* **戻り値：** なし（`()`）。
* **エラー条件 / 境界挙動：** フルスクリーン TUI アプリケーション終了時は必ず [`leave_alternate_screen`](#leave_alternate_screen) で通常画面へ戻してください。

### leave_alternate_screen

[コード例を見る](../../examples/System/Console.md#leave_alternate_screen)

```rust
pub fn leave_alternate_screen()
```

代替スクリーンバッファから通常のスクリーンバッファへ復帰するシーケンス（`\x1b[?1049l`）を出力します。

* **引数：** なし。
* **戻り値：** なし（`()`）。
* **エラー条件 / 境界挙動：** `enter_alternate_screen` と対で使用します。

### enable_raw_mode

[コード例を見る](../../examples/System/Console.md#enable_raw_mode)

```rust
pub fn enable_raw_mode() -> IoResult<RawModeGuard>
```

標準入力を Raw モード（行バッファリングなし・エコー無効・Ctrl+C 等のシグナル文字透過）へ切り替え、スコープ終了時（`Drop`）に元の端末モードへ自動復元する RAII ガード [`RawModeGuard`](./types/RawModeGuard.md) を返します。

* **引数：** なし。
* **戻り値：** `IoResult<RawModeGuard>`。
* **エラー条件 / 境界挙動：**
  * 標準入力が対話端末でない場合（パイプ・ファイル・`/dev/null` 等）は `IoErrorKind::InvalidInput` を返します。
  * Windows では標準出力も同時に Virtual Terminal 処理有効化を試み、`Drop` 時に元の出力モードも復元します。Linux では `Termios` の原設定を復元し内部キーバッファをクリアします。

### try_read_key

[コード例を見る](../../examples/System/Console.md#try_read_key)

```rust
pub fn try_read_key() -> IoResult<Option<KeyEvent>>
```

待機せずに現在の入力バッファからキー入力を 1 件読み取ります（非ブロッキング読み取り）。

* **引数：** なし。
* **戻り値：**
  * `Ok(Some(event))` — [`KeyEvent`](./types/KeyEvent.md) を 1 件取得した場合。
  * `Ok(None)` — 現在読み取り可能なキーイベントが存在しない場合。
* **エラー条件 / 境界挙動：**
  * 標準入力が対話端末でない場合は `IoErrorKind::InvalidInput` を返します。

### poll_key

[コード例を見る](../../examples/System/Console.md#poll_key)

```rust
pub fn poll_key(timeout: TimeSpan) -> IoResult<Option<KeyEvent>>
```

指定したタイムアウト時間 [`TimeSpan`](./TimeSpan.md) 内に到着したキーイベントを 1 件待機して読み取ります。

* **引数：**
  * `timeout: TimeSpan` — 最大待機時間。
* **戻り値：**
  * `Ok(Some(event))` — 期限内にキーイベントを受信した場合。
  * `Ok(None)` — タイムアウトまでにキー入力がなかった場合。
* **エラー条件 / 境界挙動：**
  * `timeout.total_nanos() <= 0`（負数または `TimeSpan::ZERO`）の場合は非ブロッキングポーリング（[`try_read_key`](#try_read_key) 相当）として動作します。
  * 非常に長い待機時間が指定された場合は内部で `u32::MAX - 1` ミリ秒ごとのチャンクに分割して安全に待機します。
  * 標準入力が対話端末でない場合は `IoErrorKind::InvalidInput` を返します。
  * Linux 環境では単独 `Esc` や分割到着する CSI / UTF-8 マルチバイト列を最大 2 回 × 12ms 追従待機してデコードします。

### read_key

[コード例を見る](../../examples/System/Console.md#read_key)

```rust
pub fn read_key() -> IoResult<KeyEvent>
```

次のキー入力が到着するまで無期限にブロッキング待機し、[`KeyEvent`](./types/KeyEvent.md) を 1 件読み取ります。

* **引数：** なし。
* **戻り値：** 読み取った `KeyEvent`（`IoResult<KeyEvent>`）。
* **エラー条件 / 境界挙動：**
  * 標準入力が対話端末でない場合は `IoErrorKind::InvalidInput` を返します。
  * 入力終端到達等によりイベントが返らない場合は `IoErrorKind::UnexpectedEof` を返します。

### read_password

[コード例を見る](../../examples/System/Console.md#read_password)

```rust
pub fn read_password(prompt: Option<&str>) -> IoResult<String>
```

必要に応じてプロンプトを出力・フラッシュしたうえで、対話端末時はエコーを抑止してパスワードを 1 行読み取ります。

* **引数：**
  * `prompt: Option<&str>` — 入力前に標準出力へ表示するプロンプト文字列。表示しない場合は `None`（または空文字列）。
* **戻り値：** 末尾の `\r\n` または `\n` を除去したパスワード文字列 `IoResult<String>`。
* **エラー条件 / 境界挙動：**
  * `prompt` に非空文字列が渡された場合は、標準出力へ出力して即座に `flush_stdout()` を実行します。
  * 標準入力が対話端末の場合はエコーを無効化し、入力完了後に改行を標準出力へ補って元の端末モードへ復元します（途中エラー時も RAII ガードによりエコー設定が確実に復元されます）。
  * 標準入力がパイプ等にリダイレクトされている場合はエコー制御を行わず 1 行読み取ります。
  * 入力終端（EOF）到達時は `IoErrorKind::UnexpectedEof`、不正な UTF-8 バイト列を含む場合は `IoErrorKind::InvalidUtf8` を返します。
