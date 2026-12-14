[仕様トップ](../index.md) > [System.Logging](./index.md) > Logger ｜ [このクラスのコード例一覧へ](../../examples/System.Logging/Logger.md)

# Logger

上位クレートや外部ライブラリ（`dotrs-kestrel`, `dotrs-webjob`, `dotrs-sqlclient` 等）とアプリケーション間で共通のロギング境界を提供するオブジェクト安全な公開トレイトです。

* **名前空間：** `dotrs::System::Logging`（エイリアス：`dotrs::System::Diagnostics::Logging`）
* **対応する .NET 11 型：** `Microsoft.Extensions.Logging.ILogger`
* **必要な Cargo Feature：** なし（常時有効、`dotrs::prelude::*` に含まれます）

> [!NOTE]
> **.NET 11 からの仕様変更・相違点**
> * .NET 11 の `ILogger` はジェネリックな `Log<TState>(..., TState state, Exception? exception, Func<TState, Exception?, string> formatter)` とスコープ生成 `BeginScope<TState>` を持ちますが、`dotrs` の `Logger` はオブジェクト安全性（`&dyn Logger` / `Arc<dyn Logger>` での受け渡し）とゼロヒープ確保を最優先し、非ジェネリックな `is_enabled` と `log(&self, record: &LogRecord<'_>)` の 2 メソッドに集約しています。
> * `Send + Sync` スーパートレイトを要求するため、マルチスレッドや非同期タスク間で安全に共有できます。
> * 既存の標準実装として [`ConsoleLogger`](./ConsoleLogger.md) と [`NullLogger`](./types/NullLogger.md) が提供されています。

## トレイト定義

```rust
pub trait Logger: Send + Sync {
    fn is_enabled(&self, level: LogLevel) -> bool;
    fn log(&self, record: &LogRecord<'_>);
}
```

## 関連型・標準実装

| 項目 | 種別 | 説明 |
| :--- | :--- | :--- |
| [`LogLevel`](./types/LogLevel.md) | 引数型 | ログイベントの重要度レベル（`Trace` 〜 `Critical`、`None`） |
| [`LogRecord<'a>`](./types/LogRecord.md) | 引数型 | ゼロ確保で構築・受け渡し可能な構造化ログレコード |
| [`ConsoleLogger`](./ConsoleLogger.md) | 標準実装 | 標準出力・標準エラー出力へ 1 行単位で整形出力するロガー |
| [`NullLogger`](./types/NullLogger.md) | 標準実装 | すべてのログを破棄する無操作ロガー（静的インスタンス [`NULL_LOGGER`](./types/NullLogger.md) あり） |

## メソッド一覧（必須実装）

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `is_enabled` | `ILogger.IsEnabled(LogLevel)` | `bool` | 指定された [`LogLevel`](./types/LogLevel.md) が出力対象として有効かを判定します | [例](../../examples/System.Logging/Logger.md#is_enabled) |
| `log` | `ILogger.Log(...)` | `()` | 1 件の [`LogRecord<'_>`](./types/LogRecord.md) を出力先へ記録します | [例](../../examples/System.Logging/Logger.md#log) |

## メソッド詳細

### is_enabled

[コード例を見る](../../examples/System.Logging/Logger.md#is_enabled)

```rust
fn is_enabled(&self, level: LogLevel) -> bool
```

指定されたログレベルがこのロガーで出力対象として有効かどうかを返します。呼び出し側がフォーマット処理や [`LogRecord<'_>`](./types/LogRecord.md) の構築コストを支払う前に事前判定するためにも利用されます。

* **引数：**
  * `level: LogLevel`: 判定対象の重要度レベル。
* **戻り値：** 指定レベルを出力する場合は `true`、フィルタ対象外または無効の場合は `false`。
* **境界挙動：** 慣例として `LogLevel::None` に対しては `false` を返す実装が推奨されます（[`ConsoleLogger`](./ConsoleLogger.md) および [`NullLogger`](./types/NullLogger.md) は `LogLevel::None` に対して常に `false` を返します）。また [`GlobalLogging`](./GlobalLogging.md) の登録関数は `Trace` から `Critical` まで順に `is_enabled` を呼び出して最小有効レベルを推論します。

### log

[コード例を見る](../../examples/System.Logging/Logger.md#log)

```rust
fn log(&self, record: &LogRecord<'_>)
```

1 件の構造化ログイベント [`LogRecord<'_>`](./types/LogRecord.md) を出力します。

* **引数：**
  * `record: &LogRecord<'_>`: レベル・ターゲット・フォーマット済みメッセージ・任意タイムスタンプ・構造化キー・バリューを持つログレコードへの参照。
* **戻り値：** なし（`()`）。
* **境界挙動：** I/O エラーやロック競合等が発生してもパニックしてはなりません。出力対象外のレベルが渡された場合は、ロガー実装側でも [`is_enabled`](#is_enabled) 等で再確認し、不要な出力を抑止することが推奨されます。
