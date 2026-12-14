[サンプル集トップ](../index.md) > System.Logging ｜ [仕様リファレンスへ戻る](../../docs/System.Logging/index.md)

# System.Logging コード例一覧

`dotrs::System::Logging`（および完全再公開エイリアス `dotrs::System::Diagnostics::Logging`）は追加 Feature なしで常時利用可能です。

| 主役型 / 機能 | コード例 | 仕様リファレンス | 主な収録内容 |
| :--- | :--- | :--- | :--- |
| `Logger` | [Logger.md](./Logger.md) | [仕様](../../docs/System.Logging/Logger.md) | カスタム `Logger` 実装、`is_enabled` による事前判定、`&dyn Logger` / `Arc<dyn Logger>` 経由のログ出力 |
| `ConsoleLogger` | [ConsoleLogger.md](./ConsoleLogger.md) | [仕様](../../docs/System.Logging/ConsoleLogger.md) | stdout/stderr 切替、ANSI カラー制御、UTC/JST 時刻切替、`format_record`、構造化 KV エスケープ |
| `GlobalLogging` | [GlobalLogging.md](./GlobalLogging.md) | [仕様](../../docs/System.Logging/GlobalLogging.md) | `try_set_global_logger` / `set_global_logger`、動的フィルタ制御、`log_trace` 〜 `log_critical` |

## 補助型・列挙型のコード例

* [`LogLevel`](./types/LogLevel.md) — 重要度レベル比較・正式名称・3 文字短縮ラベル・`Display` 出力
* [`LogRecord`](./types/LogRecord.md) — ゼロ確保レコード構築・明示タイムスタンプ・構造化キー・バリュー設定
* [`ColorChoice`](./types/ColorChoice.md) — `Auto` / `Always` / `Never` のカラー出力ポリシー設定
* [`NullLogger`](./types/NullLogger.md) — 無操作ロガーおよび静的インスタンス `NULL_LOGGER` の利用
