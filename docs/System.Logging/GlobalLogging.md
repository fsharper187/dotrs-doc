[仕様トップ](../index.md) > [System.Logging](./index.md) > GlobalLogging ｜ [このクラスのコード例一覧へ](../../examples/System.Logging/GlobalLogging.md)

# GlobalLogging

プロセス全体で共有されるグローバルロガーの登録・取得、高速なアトミックレベルフィルタの制御、および各重要度レベルでのログ出力を行う `dotrs::System::Logging` 名前空間直下の自由関数群です。

* **名前空間：** `dotrs::System::Logging`（エイリアス：`dotrs::System::Diagnostics::Logging`）
* **対応する .NET 11 型：** なし（dotrs 独自拡張）
* **必要な Cargo Feature：** なし（常時有効）

> [!NOTE]
> **.NET 11 からの仕様変更・相違点**
> * `GlobalLogging` は特定の構造体名ではなく、`dotrs::System::Logging` 直下に公開されている 13 個のグローバルロギング関数群を総称したリファレンスページです。
> * .NET 11 の `ILoggerFactory` / DI コンテナによるロガー解決に加え、`dotrs` ではプロセスグローバルの `Arc<dyn Logger>` スロット（初期値は [`NullLogger`](./types/NullLogger.md)）と `AtomicU8` によるロックフリー事前レベルフィルタ（初期値は [`LogLevel::None`](./types/LogLevel.md)）を備えています。
> * グローバルフィルタを通過しないログ呼び出しは、グローバルロガーの読み取りロック取得や [`LogRecord<'_>`](./types/LogRecord.md) の生成を行わずに即座に返却されるため、無効レベルでのオーバーヘッドを最小化できます。

## 公開関数一覧

| 関数 | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `set_global_logger` | なし（dotrs 独自拡張） | `()` | グローバルロガーを設定（または上書き）し、最小レベルフィルタを自動同期します | [例](../../examples/System.Logging/GlobalLogging.md#set_global_logger) |
| `try_set_global_logger` | なし（dotrs 独自拡張） | `Result<(), Arc<dyn Logger>>` | 未設定の場合のみ 1 回だけグローバルロガーを設定します | [例](../../examples/System.Logging/GlobalLogging.md#try_set_global_logger) |
| `global_logger` | なし（dotrs 独自拡張） | `Arc<dyn Logger>` | 現在登録されているグローバルロガーへの共有参照を取得します | [例](../../examples/System.Logging/GlobalLogging.md#global_logger) |
| `set_max_log_level` | なし（dotrs 独自拡張） | `()` | グローバルログの最小有効レベルフィルタを手動設定します | [例](../../examples/System.Logging/GlobalLogging.md#set_max_log_level) |
| `max_log_level` | なし（dotrs 独自拡張） | `LogLevel` | 現在のグローバルログ最小有効レベルフィルタを取得します | [例](../../examples/System.Logging/GlobalLogging.md#max_log_level) |
| `log_record` | `ILogger.Log` 相当 | `()` | 構築済みの [`LogRecord<'_>`](./types/LogRecord.md) をグローバルロガーへ出力します | [例](../../examples/System.Logging/GlobalLogging.md#log_record) |
| `log` | `ILogger.Log` 相当 | `()` | 指定されたレベル・ターゲット・メッセージでグローバルロガーへ出力します | [例](../../examples/System.Logging/GlobalLogging.md#log) |
| `log_trace` | `LoggerExtensions.LogTrace` | `()` | `Trace` レベルのログをグローバルロガーへ出力します | [例](../../examples/System.Logging/GlobalLogging.md#log_trace) |
| `log_debug` | `LoggerExtensions.LogDebug` | `()` | `Debug` レベルのログをグローバルロガーへ出力します | [例](../../examples/System.Logging/GlobalLogging.md#log_debug) |
| `log_info` | `LoggerExtensions.LogInformation` | `()` | `Information` レベルのログをグローバルロガーへ出力します | [例](../../examples/System.Logging/GlobalLogging.md#log_info) |
| `log_warn` | `LoggerExtensions.LogWarning` | `()` | `Warning` レベルのログをグローバルロガーへ出力します | [例](../../examples/System.Logging/GlobalLogging.md#log_warn) |
| `log_error` | `LoggerExtensions.LogError` | `()` | `Error` レベルのログをグローバルロガーへ出力します | [例](../../examples/System.Logging/GlobalLogging.md#log_error) |
| `log_critical` | `LoggerExtensions.LogCritical` | `()` | `Critical` レベルのログをグローバルロガーへ出力します | [例](../../examples/System.Logging/GlobalLogging.md#log_critical) |

## 関数詳細

### set_global_logger

[コード例を見る](../../examples/System.Logging/GlobalLogging.md#set_global_logger)

```rust
pub fn set_global_logger(logger: Arc<dyn Logger>)
```

プロセス全体のグローバルロガーを設定または上書きします。設定と同時に `logger.is_enabled(...)` を `Trace` から `Critical` まで順に問い合わせて最小有効レベルを推論し、グローバルレベルフィルタ（[`max_log_level`](#max_log_level)）も同期更新します。

* **引数：**
  * `logger: Arc<dyn Logger>`: グローバルロガーとして登録する共有ロガーインスタンス。
* **戻り値：** なし（`()`）。
* **境界挙動：**
  * 既に別のグローバルロガーが登録済みであっても新しいロガーで上書きします。
  * 渡されたロガーが `Trace` 〜 `Critical` のすべてで `is_enabled` が `false`（例：[`NullLogger`](./types/NullLogger.md)）の場合、[`max_log_level`](#max_log_level) は `LogLevel::None` に設定されます。

### try_set_global_logger

[コード例を見る](../../examples/System.Logging/GlobalLogging.md#try_set_global_logger)

```rust
pub fn try_set_global_logger(logger: Arc<dyn Logger>) -> Result<(), Arc<dyn Logger>>
```

グローバルロガーがまだ一度も設定されていない場合のみ 1 回だけ登録します。登録に成功した場合は [`set_global_logger`](#set_global_logger) と同様に最小有効レベルを推論してグローバルレベルフィルタを同期更新します。

* **引数：**
  * `logger: Arc<dyn Logger>`: 登録を試みる共有ロガーインスタンス。
* **戻り値：**
  * `Ok(())`: 初回登録に成功した場合。
  * `Err(Arc<dyn Logger>)`: 既に `set_global_logger` または `try_set_global_logger` によって登録済みだった場合、既存のロガーを保持したまま引数で渡された `logger` を返却します。
* **エラー条件：** 2 回目以降の呼び出し（`set_global_logger` 呼び出し後を含む）は常に `Err(logger)` を返します。

### global_logger

[コード例を見る](../../examples/System.Logging/GlobalLogging.md#global_logger)

```rust
pub fn global_logger() -> Arc<dyn Logger>
```

現在登録されているグローバルロガーへの共有参照（`Arc<dyn Logger>`）を複製して返します。

* **引数：** なし。
* **戻り値：** 現在のグローバルロガー。まだ一度も設定されていない初期状態では [`NullLogger`](./types/NullLogger.md) をラップした `Arc<dyn Logger>` を返します。

### set_max_log_level

[コード例を見る](../../examples/System.Logging/GlobalLogging.md#set_max_log_level)

```rust
pub fn set_max_log_level(level: LogLevel)
```

グローバルログの最小有効レベルフィルタ（閾値）をアトミックに更新します。[`set_global_logger`](#set_global_logger) 等によるロガー登録後に、実行時のログ出力詳細度を動的に絞る・広げる用途に使用します。

* **引数：**
  * `level: LogLevel`: 出力を許可する最小の重要度レベル。この値未満のレベルのログはロガーへ渡されません。`LogLevel::None` を指定するとすべてのグローバルログ出力が抑止されます。
* **戻り値：** なし（`()`）。
* **境界挙動：** グローバルフィルタを通過した後も個別のロガー自身の `is_enabled` 判定が適用されるため、ロガー側の最小レベルより低いレベルを設定しても、ロガー側で有効化されていないレベルは出力されません。

### max_log_level

[コード例を見る](../../examples/System.Logging/GlobalLogging.md#max_log_level)

```rust
pub fn max_log_level() -> LogLevel
```

現在設定されているグローバルログ最小有効レベルフィルタを返します。

* **引数：** なし。
* **戻り値：** 現在の最小有効 [`LogLevel`](./types/LogLevel.md)。ロガー未設定の初期状態では `LogLevel::None` を返します。

### log_record

[コード例を見る](../../examples/System.Logging/GlobalLogging.md#log_record)

```rust
pub fn log_record(record: &LogRecord<'_>)
```

呼び出し側が構築した [`LogRecord<'_>`](./types/LogRecord.md)（任意タイムスタンプや構造化キー・バリュー付き）をグローバルロガーへ出力します。

* **引数：**
  * `record: &LogRecord<'_>`: 出力対象のログレコード。
* **戻り値：** なし（`()`）。
* **境界挙動：** `record.level == LogLevel::None` または `record.level < max_log_level()` の場合はロガーロックを取得せず即座に返却します。フィルタ通過後も `logger.is_enabled(record.level)` を確認し、`true` の場合のみ `logger.log(record)` を呼び出します。

### log

[コード例を見る](../../examples/System.Logging/GlobalLogging.md#log)

```rust
pub fn log(level: LogLevel, target: &str, message: fmt::Arguments<'_>)
```

レベル・ターゲット・フォーマット済み本文を指定してグローバルロガーへログを出力します。

* **引数：**
  * `level: LogLevel`: 出力するログの重要度レベル。
  * `target: &str`: ログ発生元を識別するターゲット名（例：`"app.http"`）。空文字列も指定可能です。
  * `message: fmt::Arguments<'_>`: `core::format_args!(...)` で生成したメッセージ本文。
* **戻り値：** なし（`()`）。
* **境界挙動：** `level == LogLevel::None` または `level < max_log_level()` の場合、[`LogRecord::new`](./types/LogRecord.md#new) さえ呼び出さずに即座に返却します。

### log_trace

[コード例を見る](../../examples/System.Logging/GlobalLogging.md#log_trace)

```rust
pub fn log_trace(target: &str, message: fmt::Arguments<'_>)
```

`LogLevel::Trace` レベルでグローバルロガーへログを出力します（`log(LogLevel::Trace, target, message)` の糖衣関数）。

* **引数：**
  * `target: &str`: ログ発生元のターゲット名。
  * `message: fmt::Arguments<'_>`: `format_args!(...)` で生成したメッセージ本文。
* **戻り値：** なし（`()`）。

### log_debug

[コード例を見る](../../examples/System.Logging/GlobalLogging.md#log_debug)

```rust
pub fn log_debug(target: &str, message: fmt::Arguments<'_>)
```

`LogLevel::Debug` レベルでグローバルロガーへログを出力します（`log(LogLevel::Debug, target, message)` の糖衣関数）。

* **引数：**
  * `target: &str`: ログ発生元のターゲット名。
  * `message: fmt::Arguments<'_>`: `format_args!(...)` で生成したメッセージ本文。
* **戻り値：** なし（`()`）。

### log_info

[コード例を見る](../../examples/System.Logging/GlobalLogging.md#log_info)

```rust
pub fn log_info(target: &str, message: fmt::Arguments<'_>)
```

`LogLevel::Information` レベルでグローバルロガーへログを出力します（`log(LogLevel::Information, target, message)` の糖衣関数）。

* **引数：**
  * `target: &str`: ログ発生元のターゲット名。
  * `message: fmt::Arguments<'_>`: `format_args!(...)` で生成したメッセージ本文。
* **戻り値：** なし（`()`）。

### log_warn

[コード例を見る](../../examples/System.Logging/GlobalLogging.md#log_warn)

```rust
pub fn log_warn(target: &str, message: fmt::Arguments<'_>)
```

`LogLevel::Warning` レベルでグローバルロガーへログを出力します（`log(LogLevel::Warning, target, message)` の糖衣関数）。

* **引数：**
  * `target: &str`: ログ発生元のターゲット名。
  * `message: fmt::Arguments<'_>`: `format_args!(...)` で生成したメッセージ本文。
* **戻り値：** なし（`()`）。

### log_error

[コード例を見る](../../examples/System.Logging/GlobalLogging.md#log_error)

```rust
pub fn log_error(target: &str, message: fmt::Arguments<'_>)
```

`LogLevel::Error` レベルでグローバルロガーへログを出力します（`log(LogLevel::Error, target, message)` の糖衣関数）。

* **引数：**
  * `target: &str`: ログ発生元のターゲット名。
  * `message: fmt::Arguments<'_>`: `format_args!(...)` で生成したメッセージ本文。
* **戻り値：** なし（`()`）。

### log_critical

[コード例を見る](../../examples/System.Logging/GlobalLogging.md#log_critical)

```rust
pub fn log_critical(target: &str, message: fmt::Arguments<'_>)
```

`LogLevel::Critical` レベルでグローバルロガーへログを出力します（`log(LogLevel::Critical, target, message)` の糖衣関数）。

* **引数：**
  * `target: &str`: ログ発生元のターゲット名。
  * `message: fmt::Arguments<'_>`: `format_args!(...)` で生成したメッセージ本文。
* **戻り値：** なし（`()`）。
