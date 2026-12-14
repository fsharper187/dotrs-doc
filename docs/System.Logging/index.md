[仕様トップ](../index.md) > System.Logging ｜ [この名前空間のコード例一覧へ](../../examples/System.Logging/index.md)

# System.Logging

`dotrs` における構造化ログ出力基盤（抽象ロガー境界・コンソールロガー・プロセスグローバルロガー）を提供する名前空間です。`System::Logging` はすべての機能が **追加 Cargo Feature なし（常時有効）** で利用でき、`dotrs::prelude::*` には [`Logger`](./Logger.md) と `LogLevel` が含まれます。

> [!NOTE]
> `dotrs::System::Diagnostics::Logging` は `dotrs::System::Logging` の完全再公開エイリアスです。どちらの名前空間パスからでも、まったく同一の型・定数・関数を利用できます。

## 主役型・機能一覧

| 主役型 / 機能 | Rust パス | 対応する .NET 11 型 | 必要な Feature | 概要 |
| :--- | :--- | :--- | :--- | :--- |
| [Logger](./Logger.md) | `dotrs::System::Logging::Logger` | `Microsoft.Extensions.Logging.ILogger` | なし（常時有効） | `&dyn Logger` / `Arc<dyn Logger>` 共有可能なオブジェクト安全ロガートレイト |
| [ConsoleLogger](./ConsoleLogger.md) | `dotrs::System::Logging::ConsoleLogger` | `Microsoft.Extensions.Logging.Console` 相当 | なし（常時有効） | UTC / JST タイムスタンプ・ANSI カラー・構造化 KV 付き 1 行アトミック出力ロガー |
| [GlobalLogging](./GlobalLogging.md) | `dotrs::System::Logging::*`（関数群） | なし（dotrs 独自拡張） | なし（常時有効） | プロセス全体で共有するグローバルロガー登録・レベルフィルタ・各レベル出力関数群 |
