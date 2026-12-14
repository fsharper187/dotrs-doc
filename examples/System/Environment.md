[サンプル集トップ](../index.md) > [System](./index.md) > Environment ｜ [仕様リファレンスへ戻る](../../docs/System/Environment.md)

# Environment コード例

## new_line

[仕様を見る](../../docs/System/Environment.md#new_line)

```rust
use dotrs::prelude::*;

pub fn join_two_lines(a: &str, b: &str) -> String {
    let nl = Environment::new_line();
    // Environment::NEW_LINE 定数と同値
    format!("{a}{nl}{b}{}", Environment::NEW_LINE)
}
```

## command_line

[仕様を見る](../../docs/System/Environment.md#command_line)

```rust
use dotrs::prelude::*;

pub fn log_raw_command_line() -> String {
    let raw = Environment::command_line();
    Console::write_line(&format!("コマンドライン: {raw}"));
    raw
}
```

## args

[仕様を見る](../../docs/System/Environment.md#args)

```rust
use dotrs::prelude::*;

pub fn inspect_cli_args() -> Option<String> {
    let args = Environment::args();
    let exe_name = args.first().cloned()?;
    for (idx, arg) in args.iter().enumerate() {
        Console::write_line(&format!("arg[{idx}] = {arg}"));
    }
    Some(exe_name)
}
```

## parse_args

[仕様を見る](../../docs/System/Environment.md#parse_args)

```rust
use dotrs::prelude::*;

pub fn parse_sample_command_line() -> Vec<String> {
    let cmd = "\"/opt/tools/dotrs app\" --flag \"日本語 引数\" \"a\\\"b\" \"sub\\\\dir\\\\\"";
    let parsed = Environment::parse_args(cmd);
    if let Some(first) = parsed.first() {
        Console::write_line(&format!("先頭トークン: {first}"));
    }
    parsed
}
```

## get_var

[仕様を見る](../../docs/System/Environment.md#get_var)

```rust
use dotrs::prelude::*;

pub fn read_log_level_env() -> String {
    match Environment::get_var("APP_LOG_LEVEL") {
        Some(val) if !val.is_empty() => val,
        _ => String::from("info"),
    }
}
```

## set_var

[仕様を見る](../../docs/System/Environment.md#set_var)

```rust
use dotrs::prelude::*;

pub fn configure_temp_var() -> IoResult<()> {
    Environment::set_var("DOTRS_SAMPLE_MODE", "production")?;
    let val = Environment::get_var("DOTRS_SAMPLE_MODE").unwrap_or_default();
    Console::write_line(&format!("設定値: {val}"));
    Ok(())
}
```

## remove_var

[仕様を見る](../../docs/System/Environment.md#remove_var)

```rust
use dotrs::prelude::*;

pub fn cleanup_temp_var() -> IoResult<()> {
    Environment::set_var("DOTRS_TEMP_KEY", "1")?;
    Environment::remove_var("DOTRS_TEMP_KEY")?;
    Ok(())
}
```

## vars

[仕様を見る](../../docs/System/Environment.md#vars)

```rust
use dotrs::prelude::*;

pub fn count_prefixed_vars(prefix: &str) -> usize {
    Environment::vars()
        .iter()
        .filter(|(k, _)| k.starts_with(prefix))
        .count()
}
```

## current_dir

[仕様を見る](../../docs/System/Environment.md#current_dir)

```rust
use dotrs::prelude::*;

pub fn get_working_dir_str() -> IoResult<String> {
    let cwd = Environment::current_dir()?;
    Ok(String::from(cwd.as_str()))
}
```

## set_current_dir

[仕様を見る](../../docs/System/Environment.md#set_current_dir)

```rust
use dotrs::prelude::*;

pub fn run_in_temp_dir() -> IoResult<()> {
    let original = Environment::current_dir()?;
    let target = Path::temp_dir()?;
    Environment::set_current_dir(&target)?;
    // 元のディレクトリへ復元
    Environment::set_current_dir(&original)
}
```

## current_exe

[仕様を見る](../../docs/System/Environment.md#current_exe)

```rust
use dotrs::prelude::*;

pub fn current_exe_dir() -> IoResult<Option<PathBuf>> {
    let exe = Environment::current_exe()?;
    Ok(exe.parent().map(|p| p.to_path_buf()))
}
```

## process_id

[仕様を見る](../../docs/System/Environment.md#process_id)

```rust
use dotrs::prelude::*;

pub fn format_pid_tag() -> String {
    let pid = Environment::process_id();
    format!("worker-{pid}")
}
```

## processor_count

[仕様を見る](../../docs/System/Environment.md#processor_count)

```rust
use dotrs::prelude::*;

pub fn recommended_worker_threads() -> usize {
    Environment::processor_count().max(1)
}
```

## machine_name

[仕様を見る](../../docs/System/Environment.md#machine_name)

```rust
use dotrs::prelude::*;

pub fn host_label() -> IoResult<String> {
    let name = Environment::machine_name()?;
    Ok(format!("host:{name}"))
}
```

## os_name

[仕様を見る](../../docs/System/Environment.md#os_name)

```rust
use dotrs::prelude::*;

pub fn target_os_banner() -> &'static str {
    Environment::os_name()
}
```

## arch_name

[仕様を見る](../../docs/System/Environment.md#arch_name)

```rust
use dotrs::prelude::*;

pub fn platform_triple_summary() -> String {
    format!("{}-{}", Environment::os_name(), Environment::arch_name())
}
```

## is_windows

[仕様を見る](../../docs/System/Environment.md#is_windows)

```rust
use dotrs::prelude::*;

pub fn line_ending_label() -> &'static str {
    if Environment::is_windows() {
        "CRLF"
    } else {
        "LF"
    }
}
```

## is_linux

[仕様を見る](../../docs/System/Environment.md#is_linux)

```rust
use dotrs::prelude::*;

pub fn uses_posix_signals() -> bool {
    Environment::is_linux()
}
```

## is_privileged_process

[仕様を見る](../../docs/System/Environment.md#is_privileged_process)

```rust
use dotrs::prelude::*;

pub fn privilege_notice() -> &'static str {
    if Environment::is_privileged_process() {
        "管理者/特権権限で実行中"
    } else {
        "一般ユーザー権限で実行中"
    }
}
```

## tick_count64

[仕様を見る](../../docs/System/Environment.md#tick_count64)

```rust
use dotrs::prelude::*;

pub fn system_uptime_seconds() -> u64 {
    Environment::tick_count64() / 1_000
}
```

## uptime

[仕様を見る](../../docs/System/Environment.md#uptime)

```rust
use dotrs::prelude::*;

pub fn format_uptime_summary() -> String {
    let up = Environment::uptime();
    format!("OS 稼働時間: {} 秒", up.total_secs())
}
```

## home_dir

[仕様を見る](../../docs/System/Environment.md#home_dir)

```rust
use dotrs::prelude::*;

pub fn user_dotfile_path(name: &str) -> Option<PathBuf> {
    Environment::home_dir().map(|home| home.join(name))
}
```

## config_dir

[仕様を見る](../../docs/System/Environment.md#config_dir)

```rust
use dotrs::prelude::*;

pub fn app_config_file() -> Option<PathBuf> {
    Environment::config_dir().map(|dir| dir.join("my_app").join("config.json"))
}
```

## data_dir

[仕様を見る](../../docs/System/Environment.md#data_dir)

```rust
use dotrs::prelude::*;

pub fn app_data_db_path() -> Option<PathBuf> {
    Environment::data_dir().map(|dir| dir.join("my_app").join("state.dat"))
}
```

## cache_dir

[仕様を見る](../../docs/System/Environment.md#cache_dir)

```rust
use dotrs::prelude::*;

pub fn app_cache_file() -> Option<PathBuf> {
    Environment::cache_dir().map(|dir| dir.join("my_app").join("index.cache"))
}
```

## expand_vars

[仕様を見る](../../docs/System/Environment.md#expand_vars)

```rust
use dotrs::prelude::*;

pub fn render_app_paths() -> IoResult<String> {
    Environment::set_var("APP_ENV", "staging")?;
    let _ = Environment::remove_var("APP_REGION");
    let rendered = Environment::expand_vars(
        "env=%APP_ENV%, dir=$APP_ENV/logs, region=${APP_REGION:-ap-northeast-1}, literal=$100",
    );
    let _ = Environment::remove_var("APP_ENV");
    Ok(rendered)
}
```

## exit

[仕様を見る](../../docs/System/Environment.md#exit)

```rust
use dotrs::prelude::*;

pub fn exit_on_fatal_error(ok: bool) {
    if !ok {
        Console::write_error_line("終了条件を満たしたためプロセスを停止します");
        let _ = Console::flush_error();
        Environment::exit(1);
    }
}
```
