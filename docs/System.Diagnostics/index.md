[仕様トップ](../index.md) > System.Diagnostics ｜ [この名前空間のコード例一覧へ](../../examples/System.Diagnostics/index.md)

# System.Diagnostics

`dotrs::System::Diagnostics` は、高精度経過時間計測（`Stopwatch`）、OS 終了シグナルの統合捕捉（`ShutdownSignal`）、および外部プロセスの起動・パイプ入出力・リソース診断（`Process`）を提供する名前空間です。

* **必要な Cargo Feature：** `Stopwatch` および `ShutdownSignal` は常時有効です。外部プロセス操作機能（`Process` および関連型群）を利用するには `feature = "process"` が必要です（`ProcessEncoding` と `System::Text::Encoding` の相互変換を使う場合は `encoding` feature も併用します）。
* **prelude 再公開：** `use dotrs::prelude::*;` により常時 `Stopwatch` と `ShutdownSignal` がインポートされ、`feature = "process"` 有効時は加えて `Process`、`ProcessEncoding`、`ProcessResourceUsage`、`ProcessStartInfo`、`Stdio` がインポートされます。

> [!NOTE]
> `dotrs::System::Diagnostics::Logging` は [`dotrs::System::Logging`](../System.Logging/index.md) の完全再公開エイリアスです。どちらの名前空間パスからでも同一の `Logger`・`ConsoleLogger`・`NullLogger`・`LogLevel`・`LogRecord` およびグローバルロガー制御関数群を利用できます。

## 収録型一覧

| 主役型 / 機能 | Rust パス | 対応する .NET 11 型 | 必要な Feature | 概要 |
| :--- | :--- | :--- | :--- | :--- |
| [Stopwatch](./Stopwatch.md) | `dotrs::System::Diagnostics::Stopwatch` | `System.Diagnostics.Stopwatch` | なし（常時有効） | ナノ秒分解能のモノトニック経過時間計測タイマー |
| [ShutdownSignal](./ShutdownSignal.md) | `dotrs::System::Diagnostics::ShutdownSignal` | `PosixSignalRegistration` / `Console.CancelKeyPress` 相当（独自統合） | なし（常時有効） | Windows `Ctrl+C` や Linux `SIGINT`/`SIGTERM` を統合捕捉・同期/非同期待機する制御型 |
| [Process](./Process.md) | `dotrs::System::Diagnostics::Process` | `System.Diagnostics.Process` | `process` | 外部プロセスの起動・待機・強制終了・パイプ入出力・リソース使用量取得 |
