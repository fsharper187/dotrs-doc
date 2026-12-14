[サンプル集トップ](../index.md) > [System](./index.md) > Console ｜ [仕様リファレンスへ戻る](../../docs/System/Console.md)

# Console コード例

## write

[仕様を見る](../../docs/System/Console.md#write)

```rust
use dotrs::prelude::*;

pub fn print_progress_dot() {
    Console::write("処理中...");
    let _ = Console::flush();
}
```

## write_line

[仕様を見る](../../docs/System/Console.md#write_line)

```rust
use dotrs::prelude::*;

pub fn greet_user(name: &str) {
    Console::write_line(&format!("こんにちは、{name} さん"));
}
```

## write_error

[仕様を見る](../../docs/System/Console.md#write_error)

```rust
use dotrs::prelude::*;

pub fn print_err_prefix(code: u32) {
    Console::write_error(&format!("[E{code:04}] "));
}
```

## write_error_line

[仕様を見る](../../docs/System/Console.md#write_error_line)

```rust
use dotrs::prelude::*;

pub fn log_stderr_message(detail: &str) {
    Console::write_error_line(&format!("エラーが発生しました: {detail}"));
}
```

## read_line

[仕様を見る](../../docs/System/Console.md#read_line)

```rust
use dotrs::prelude::*;

pub fn prompt_single_line() -> IoResult<Option<String>> {
    Console::write("名前を入力してください: ");
    Console::flush()?;
    Console::read_line()
}
```

## read_line_async

[仕様を見る](../../docs/System/Console.md#read_line_async)

```rust
use dotrs::prelude::*;

pub async fn prompt_single_line_async() -> IoResult<Option<String>> {
    Console::write("入力待機中: ");
    Console::flush()?;
    Console::read_line_async().await
}
```

## flush

[仕様を見る](../../docs/System/Console.md#flush)

```rust
use dotrs::prelude::*;

pub fn write_prompt_immediately(text: &str) -> IoResult<()> {
    Console::write(text);
    Console::flush()
}
```

## flush_error

[仕様を見る](../../docs/System/Console.md#flush_error)

```rust
use dotrs::prelude::*;

pub fn write_err_immediately(text: &str) -> IoResult<()> {
    Console::write_error_line(text);
    Console::flush_error()
}
```

## stdin

[仕様を見る](../../docs/System/Console.md#stdin)

```rust
use dotrs::prelude::*;

pub fn read_all_stdin_text() -> IoResult<String> {
    let mut text = String::new();
    Console::stdin().read_to_string(&mut text)?;
    Ok(text)
}
```

## stdout

[仕様を見る](../../docs/System/Console.md#stdout)

```rust
use dotrs::prelude::*;

pub fn write_stdout_bytes_checked(payload: &[u8]) -> IoResult<()> {
    let mut out = Console::stdout();
    out.write_all(payload)?;
    out.flush()
}
```

## stderr

[仕様を見る](../../docs/System/Console.md#stderr)

```rust
use dotrs::prelude::*;

pub fn write_stderr_bytes_checked(payload: &[u8]) -> IoResult<()> {
    let mut err = Console::stderr();
    err.write_all(payload)?;
    err.flush()
}
```

## is_stdin_terminal

[仕様を見る](../../docs/System/Console.md#is_stdin_terminal)

```rust
use dotrs::prelude::*;

pub fn stdin_mode_label() -> &'static str {
    if Console::is_stdin_terminal() {
        "対話端末からの入力"
    } else {
        "パイプまたはファイル入力"
    }
}
```

## is_stdout_terminal

[仕様を見る](../../docs/System/Console.md#is_stdout_terminal)

```rust
use dotrs::prelude::*;

pub fn should_use_ansi_color() -> bool {
    Console::is_stdout_terminal()
}
```

## is_stderr_terminal

[仕様を見る](../../docs/System/Console.md#is_stderr_terminal)

```rust
use dotrs::prelude::*;

pub fn is_stderr_interactive() -> bool {
    Console::is_stderr_terminal()
}
```

## is_terminal

[仕様を見る](../../docs/System/Console.md#is_terminal)

```rust
use dotrs::prelude::*;

pub fn can_start_interactive_tui() -> bool {
    Console::is_terminal()
}
```

## terminal_size

[仕様を見る](../../docs/System/Console.md#terminal_size)

```rust
use dotrs::prelude::*;

pub fn terminal_columns_or_default() -> u16 {
    match Console::terminal_size() {
        Some((cols, _rows)) => cols,
        None => 80,
    }
}
```

## enable_virtual_terminal

[仕様を見る](../../docs/System/Console.md#enable_virtual_terminal)

```rust
use dotrs::prelude::*;

pub fn init_ansi_terminal() -> IoResult<bool> {
    Console::enable_virtual_terminal()
}
```

## set_foreground_color

[仕様を見る](../../docs/System/Console.md#set_foreground_color)

```rust
use dotrs::prelude::*;

pub fn print_success_badge(msg: &str) {
    Console::set_foreground_color(ConsoleColor::BrightGreen);
    Console::write("[OK] ");
    Console::reset_color();
    Console::write_line(msg);
}
```

## set_background_color

[仕様を見る](../../docs/System/Console.md#set_background_color)

```rust
use dotrs::prelude::*;

pub fn print_rgb_highlight(text: &str) {
    Console::set_foreground_color(ConsoleColor::White);
    Console::set_background_color(ConsoleColor::Rgb(12, 34, 56));
    Console::write(text);
    Console::reset_color();
    Console::write_line("");
}
```

## reset_color

[仕様を見る](../../docs/System/Console.md#reset_color)

```rust
use dotrs::prelude::*;

pub fn print_colored_warning(msg: &str) {
    Console::set_foreground_color(ConsoleColor::Ansi256(208));
    Console::write(msg);
    Console::reset_color();
}
```

## set_cursor_position

[仕様を見る](../../docs/System/Console.md#set_cursor_position)

```rust
use dotrs::prelude::*;

pub fn draw_header_at_origin(title: &str) {
    Console::set_cursor_position(0, 0);
    Console::write(title);
}
```

## move_cursor_up

[仕様を見る](../../docs/System/Console.md#move_cursor_up)

```rust
use dotrs::prelude::*;

pub fn rewrite_previous_two_lines(line1: &str, line2: &str) {
    Console::move_cursor_up(2);
    Console::clear_line();
    Console::write_line(line1);
    Console::clear_line();
    Console::write_line(line2);
}
```

## move_cursor_down

[仕様を見る](../../docs/System/Console.md#move_cursor_down)

```rust
use dotrs::prelude::*;

pub fn skip_lines_down(rows: u16) {
    Console::move_cursor_down(rows);
}
```

## move_cursor_right

[仕様を見る](../../docs/System/Console.md#move_cursor_right)

```rust
use dotrs::prelude::*;

pub fn indent_cursor(cols: u16, label: &str) {
    Console::move_cursor_right(cols);
    Console::write(label);
}
```

## move_cursor_left

[仕様を見る](../../docs/System/Console.md#move_cursor_left)

```rust
use dotrs::prelude::*;

pub fn step_back_and_overwrite(ch: &str) {
    Console::move_cursor_left(1);
    Console::write(ch);
}
```

## set_cursor_visible

[仕様を見る](../../docs/System/Console.md#set_cursor_visible)

```rust
use dotrs::prelude::*;

pub fn draw_without_cursor() {
    Console::set_cursor_visible(false);
    Console::write("描画処理中...");
    Console::set_cursor_visible(true);
}
```

## clear_screen

[仕様を見る](../../docs/System/Console.md#clear_screen)

```rust
use dotrs::prelude::*;

pub fn reset_terminal_canvas() {
    Console::clear_screen();
    Console::write_line("画面を初期化しました");
}
```

## clear_line

[仕様を見る](../../docs/System/Console.md#clear_line)

```rust
use dotrs::prelude::*;

pub fn update_status_line(status: &str) {
    Console::write("\r");
    Console::clear_line();
    Console::write(status);
    let _ = Console::flush();
}
```

## enter_alternate_screen

[仕様を見る](../../docs/System/Console.md#enter_alternate_screen)

```rust
use dotrs::prelude::*;

pub fn open_tui_screen() {
    let _ = Console::enable_virtual_terminal();
    Console::enter_alternate_screen();
    Console::clear_screen();
}
```

## leave_alternate_screen

[仕様を見る](../../docs/System/Console.md#leave_alternate_screen)

```rust
use dotrs::prelude::*;

pub fn close_tui_screen() {
    Console::set_cursor_visible(true);
    Console::reset_color();
    Console::leave_alternate_screen();
    let _ = Console::flush();
}
```

## enable_raw_mode

[仕様を見る](../../docs/System/Console.md#enable_raw_mode)

```rust
use dotrs::prelude::*;
use dotrs::System::KeyCode;

pub fn wait_escape_in_raw_mode() -> IoResult<()> {
    // ガードがスコープを抜けると自動的に元の端末モードへ復元される
    let _raw = Console::enable_raw_mode()?;
    loop {
        let ev = Console::read_key()?;
        if ev.code == KeyCode::Escape {
            break;
        }
    }
    Ok(())
}
```

## try_read_key

[仕様を見る](../../docs/System/Console.md#try_read_key)

```rust
use dotrs::prelude::*;
use dotrs::System::KeyCode;

pub fn drain_pending_keys() -> IoResult<usize> {
    let _raw = Console::enable_raw_mode()?;
    let mut count = 0usize;
    while let Some(ev) = Console::try_read_key()? {
        count = count.saturating_add(1);
        if ev.code == KeyCode::Escape {
            break;
        }
    }
    Ok(count)
}
```

## poll_key

[仕様を見る](../../docs/System/Console.md#poll_key)

```rust
use dotrs::prelude::*;
use dotrs::System::{KeyCode, KeyModifiers};

pub fn wait_for_key_with_timeout() -> IoResult<bool> {
    let _raw = Console::enable_raw_mode()?;
    if let Some(ev) = Console::poll_key(TimeSpan::from_millis(500))? {
        let is_ctrl_c =
            ev.code == KeyCode::Char('c') && ev.modifiers.contains(KeyModifiers::CONTROL);
        return Ok(!is_ctrl_c);
    }
    Ok(false)
}
```

## read_key

[仕様を見る](../../docs/System/Console.md#read_key)

```rust
use dotrs::prelude::*;
use dotrs::System::KeyCode;

pub fn wait_enter_or_char() -> IoResult<Option<char>> {
    let _raw = Console::enable_raw_mode()?;
    let ev = Console::read_key()?;
    match ev.code {
        KeyCode::Char(ch) => Ok(Some(ch)),
        KeyCode::Enter => Ok(None),
        _ => Ok(None),
    }
}
```

## read_password

[仕様を見る](../../docs/System/Console.md#read_password)

```rust
use dotrs::prelude::*;

pub fn authenticate_password() -> IoResult<bool> {
    let secret = Console::read_password(Some("パスワード: "))?;
    Ok(!secret.is_empty())
}
```
