[仕様トップ](../index.md) > [System.Logging](./index.md) > ConsoleLogger ｜ [このクラスのコード例一覧へ](../../examples/System.Logging/ConsoleLogger.md)

# ConsoleLogger

標準出力（stdout）または標準エラー出力（stderr）へ、1 件のログを 1 行単位のアトミックな文字列として整形出力する [`Logger`](./Logger.md) 実装です。

* **名前空間：** `dotrs::System::Logging`（エイリアス：`dotrs::System::Diagnostics::Logging`）
* **対応する .NET 11 型：** `Microsoft.Extensions.Logging.Console.ConsoleLogger` 相当
* **必要な Cargo Feature：** なし（常時有効）

> [!NOTE]
> **.NET 11 からの仕様変更・相違点**
> * `ConsoleLogger` は `Clone` / `Copy` / `Debug` / `Default` を実装する軽量な値型であり、`const fn` のビルダー風メソッド（[`with_stderr`](#with_stderr), [`with_color`](#with_color), [`with_jst`](#with_jst)）で定数文脈でも設定を組み立てられます。
> * 出力フォーマットは ISO 8601（UTC `Z` または JST `+09:00`）、3 文字短縮レベルラベル（ANSI カラー対応）、任意の `[target]`、本文、logfmt 風 `key=value` 属性を 1 行へ結合したうえで末尾に `Environment::NEW_LINE` を付与し、OS の標準出力または標準エラー出力書き込み関数へ一括送信するため、複数スレッドからの行混在を抑えます。
> * [`ColorChoice::Auto`](./types/ColorChoice.md) 指定時は環境変数 `NO_COLOR`（非空値で設定されている場合はカラー無効）と出力先ストリームの TTY 判定を自動参照します。

## 構造体定義・トレイト実装

```rust
#[derive(Clone, Copy, Debug)]
pub struct ConsoleLogger { /* 非公開フィールド */ }

impl Default for ConsoleLogger { /* ... */ }
impl Logger for ConsoleLogger { /* ... */ }
```

* すべての内部設定フィールドは非公開です。既定値（`Default::default()`）は `ConsoleLogger::new(LogLevel::Information)`（標準出力・[`ColorChoice::Auto`](./types/ColorChoice.md)・UTC 表記）と同一です。

## メソッド一覧

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `new` | コンストラクタ相当 | `Self` | 最小ログレベルを指定して既定構成の `ConsoleLogger` を生成します | [例](../../examples/System.Logging/ConsoleLogger.md#new) |
| `with_stderr` | `ConsoleLoggerOptions` 相当 | `Self` | 出力先を標準エラー出力（`true`）または標準出力（`false`）に設定します | [例](../../examples/System.Logging/ConsoleLogger.md#with_stderr) |
| `with_color` | `SimpleConsoleFormatterOptions.ColorBehavior` 相当 | `Self` | ANSI カラー出力ポリシー（[`ColorChoice`](./types/ColorChoice.md)）を設定します | [例](../../examples/System.Logging/ConsoleLogger.md#with_color) |
| `with_jst` | なし（dotrs 独自拡張） | `Self` | タイムスタンプを JST（`+09:00`）表記にするかを設定します | [例](../../examples/System.Logging/ConsoleLogger.md#with_jst) |
| `format_record` | なし（dotrs 独自拡張） | `String` | 1 件の [`LogRecord<'_>`](./types/LogRecord.md) を 1 行文字列（末尾改行なし）へ整形します | [例](../../examples/System.Logging/ConsoleLogger.md#format_record) |
| `default` | なし（`Default` トレイト） | `Self` | `LogLevel::Information`・stdout・Auto カラー・UTC で生成します | [例](../../examples/System.Logging/ConsoleLogger.md#default) |
| `is_enabled` | `ILogger.IsEnabled` | `bool` | 指定レベルが出力対象として有効かを判定します（`Logger` トレイト実装） | [例](../../examples/System.Logging/ConsoleLogger.md#is_enabled) |
| `log` | `ILogger.Log` | `()` | 有効レベルであれば整形して標準出力または標準エラー出力へ 1 行出力します | [例](../../examples/System.Logging/ConsoleLogger.md#log) |

## メソッド詳細

### new

[コード例を見る](../../examples/System.Logging/ConsoleLogger.md#new)

```rust
pub const fn new(min_level: LogLevel) -> Self
```

指定された最小ログレベルを閾値として新しい `ConsoleLogger` を生成します。

* **引数：**
  * `min_level: LogLevel`: 出力を許可する最小の重要度レベル。
* **戻り値：** 出力先 `stdout`、カラー [`ColorChoice::Auto`](./types/ColorChoice.md)、タイムスタンプ UTC（`use_jst = false`）に設定された `ConsoleLogger`。
* **境界挙動：** `min_level` に [`LogLevel::None`](./types/LogLevel.md) を指定した場合、すべてのレベルで [`is_enabled`](#is_enabled) が `false` になります。

### with_stderr

[コード例を見る](../../examples/System.Logging/ConsoleLogger.md#with_stderr)

```rust
pub const fn with_stderr(mut self, use_stderr: bool) -> Self
```

ログの出力先ストリームを標準エラー出力または標準出力へ切り替えます。

* **引数：**
  * `use_stderr: bool`: `true` で標準エラー出力（stderr）、`false` で標準出力（stdout）。
* **戻り値：** 設定を更新した新しい `ConsoleLogger`。
* **境界挙動：** [`ColorChoice::Auto`](./types/ColorChoice.md) 使用時の TTY 判定対象もこの設定に連動し、`true` 時は stderr、`false` 時は stdout の端末判定を参照します。

### with_color

[コード例を見る](../../examples/System.Logging/ConsoleLogger.md#with_color)

```rust
pub const fn with_color(mut self, color: ColorChoice) -> Self
```

短縮レベルラベルに対する ANSI カラー出力モードを設定します。

* **引数：**
  * `color: ColorChoice`: [`ColorChoice::Auto`](./types/ColorChoice.md)（既定）・[`ColorChoice::Always`](./types/ColorChoice.md)・[`ColorChoice::Never`](./types/ColorChoice.md)。
* **戻り値：** 設定を更新した新しい `ConsoleLogger`。
* **境界挙動：**
  * `ColorChoice::Auto` の場合、環境変数 `NO_COLOR` が空でない文字列として設定されていれば常にカラー無効となり、未設定または空文字のときは出力先ストリームが端末（TTY）の場合のみ有効になります。
  * カラー有効時のレベル別 ANSI 前景色は以下の通りです。
    * `Trace`: `BrightBlack`（`\x1b[90m`）
    * `Debug`: `Cyan`（`\x1b[36m`）
    * `Information`: `Green`（`\x1b[32m`）
    * `Warning`: `Yellow`（`\x1b[33m`）
    * `Error`: `Red`（`\x1b[31m`）
    * `Critical`: `BrightRed`（`\x1b[91m`）
    * `None`: `Default`（`\x1b[39m`）

### with_jst

[コード例を見る](../../examples/System.Logging/ConsoleLogger.md#with_jst)

```rust
pub const fn with_jst(mut self, use_jst: bool) -> Self
```

ログ行先頭のタイムスタンプを日本標準時（JST / `+09:00`）で出力するか、協定世界時（UTC / `Z`）で出力するかを設定します。

* **引数：**
  * `use_jst: bool`: `true` で `+09:00` 表記、`false` で `Z`（UTC）表記。
* **戻り値：** 設定を更新した新しい `ConsoleLogger`。

### format_record

[コード例を見る](../../examples/System.Logging/ConsoleLogger.md#format_record)

```rust
pub fn format_record(&self, record: &LogRecord<'_>) -> String
```

1 件の [`LogRecord<'_>`](./types/LogRecord.md) を 1 行分のログ文字列（末尾改行なし）へ整形します。出力先への書き込みを伴わないため、単体テストやカスタムバッファへの転記にも利用できます。

* **引数：**
  * `record: &LogRecord<'_>`: 整形対象のログレコード。
* **戻り値：** 以下の書式で整形された `String`（末尾に改行文字を含みません）。
  * UTC 時：`YYYY-MM-DDTHH:MM:SS.mmmZ [LVL] [target] message key=value`
  * JST 時：`YYYY-MM-DDTHH:MM:SS.mmm+09:00 [LVL] [target] message key=value`
* **境界挙動：**
  * `record.timestamp` が `None` の場合は現在時刻（`UtcDateTime::now()`）が自動補完されます。
  * `record.target` が空文字列（`""`）の場合、`[target]` ブロックは出力されません。
  * `record.key_values` の各 `(key, value)` について、`value` が空文字または空白・制御文字（`b <= 0x20`）・`"`・`\`・`=` を含む場合は二重引用符 `"..."` で囲み、`"`（`\"`）・`\`（`\\`）・`\n`・`\r`・`\t` をエスケープして出力します。
  * `format_record` 自体は `record.level` による最小レベルフィルタを行いません（呼び出し側または [`log`](#log) がフィルタを担います）。

### default

[コード例を見る](../../examples/System.Logging/ConsoleLogger.md#default)

```rust
fn default() -> Self
```

`Default::default()` 実装です。`ConsoleLogger::new(LogLevel::Information)` を返します。

* **引数：** なし。
* **戻り値：** 最小レベル `Information`、出力先 stdout、カラー `Auto`、タイムスタンプ UTC の `ConsoleLogger`。

### is_enabled

[コード例を見る](../../examples/System.Logging/ConsoleLogger.md#is_enabled)

```rust
fn is_enabled(&self, level: LogLevel) -> bool
```

[`Logger`](./Logger.md) トレイトの実装です。指定されたログレベルがこのロガーの最小レベル以上かつ有効かを返します。

* **引数：**
  * `level: LogLevel`: 判定対象の重要度レベル。
* **戻り値：** `level != LogLevel::None && level >= self.min_level` の評価結果。

### log

[コード例を見る](../../examples/System.Logging/ConsoleLogger.md#log)

```rust
fn log(&self, record: &LogRecord<'_>)
```

[`Logger`](./Logger.md) トレイトの実装です。[`is_enabled`](#is_enabled) が `true` の場合に限り、[`format_record`](#format_record) の結果へ `Environment::NEW_LINE` を連結し、`use_stderr` の設定に従って標準エラー出力または標準出力へ 1 回で書き込みます。

* **引数：**
  * `record: &LogRecord<'_>`: 出力対象のログレコード。
* **戻り値：** なし（`()`）。
* **エラー条件・境界挙動：** 出力先への書き込みが失敗した場合でもエラーを無視して安全に戻り、パニックしません。[`is_enabled`](#is_enabled) が `false` の場合はフォーマット処理を行わず即座に返却します。
