[仕様トップ](../index.md) > System ｜ [この名前空間のコード例一覧へ](../../examples/System/index.md)

# System

`dotrs::System` 名前空間は、コンソール入出力・プロセス環境・一意識別子・乱数・バイナリ/テキスト変換・10 進固定小数点・初等・超越数学・バージョン表現・URI 解析および日時・暦計算といった中核ユーティリティ群を提供します。

* **Rust パス：** `dotrs::System`（主要な型は `dotrs::prelude` にも再公開されています）
* **Cargo Feature：** [`Uri`](./Uri.md) および [`UriBuilder`](./UriBuilder.md) は `net` Feature（`json` 連携を伴う [`Decimal`](./Decimal.md) の一部トレイト実装は `json` Feature）が必要ですが、それ以外の機能はすべて常時有効です。

各主役型に関連するオプション・列挙型・エラー型・補助関数（`types/` 配下）は、該当する主役型の仕様ページ内リンクから参照できます。

## 主役型 / 機能一覧

| 主役型 / 機能 | Rust パス | 対応する .NET 11 型 | 必要な Feature | 概要 |
| :--- | :--- | :--- | :--- | :--- |
| [Console](./Console.md) | `dotrs::System::Console` | `System.Console` | なし（常時有効） | 標準入出力、ANSI カラー・カーソル制御、Raw モード、キー入力、パスワード入力 |
| [Environment](./Environment.md) | `dotrs::System::Environment` | `System.Environment` | なし（常時有効） | 環境変数、コマンドライン引数、OS・CPU 情報、稼働時間、標準ディレクトリ、変数展開 |
| [Guid](./Guid.md) | `dotrs::System::Guid` | `System.Guid` | なし（常時有効） | 128 bit 一意識別子（UUID v4 / 単調増加 UUID v7 の生成・書式変換・パース） |
| [Random](./Random.md) | `dotrs::System::Random` | `System.Random` | なし（常時有効） | Xoshiro256** 疑似乱数、シャッフル・選択・文字列生成、CSPRNG 静的メソッド |
| [Convert](./Convert.md) | `dotrs::System::Convert` | `System.Convert` | なし（常時有効） | バイト列と標準 Base64・URL 安全 Base64Url・16 進文字列（Hex）の相互変換 |
| [Decimal](./Decimal.md) | `dotrs::System::Decimal` | `System.Decimal` | なし（JSON 連携は `json`） | 96 bit 整数仮数＋スケール `0..=28` の厳密 10 進固定小数点数値と丸め・チェック演算 |
| [Math](./Math.md) | `dotrs::System::Math` | `System.Math` | なし（常時有効） | 初等・超越関数・IEEE 754 操作・整数補助フルセット（10 定数・63 メソッド） |
| [MathF](./MathF.md) | `dotrs::System::MathF` | `System.MathF` | なし（常時有効） | `f32` 向け定数・初等・超越関数・IEEE 754 操作フルセット（10 定数・56 メソッド） |
| [Version](./Version.md) | `dotrs::System::Version` | `System.Version` | なし（常時有効） | 2〜4 要素の数値バージョン（`major.minor[.build[.revision]]`）の構築・比較・パース |
| [SemVer](./SemVer.md) | `dotrs::System::SemVer` | なし（dotrs 独自拡張） | なし（常時有効） | Semantic Versioning 2.0.0 準拠のバージョン表現・優先順位比較・互換性判定 |
| [Uri](./Uri.md) | `dotrs::System::Uri` | `System.Uri` | `net` | RFC 3986 正規化済み絶対 URI、相対解決、パーセント変換、`file://` パス相互変換 |
| [UriBuilder](./UriBuilder.md) | `dotrs::System::UriBuilder` | `System.UriBuilder` | `net` | 既存 `Uri` の部分編集、安全なパスセグメント結合、クエリパラメータ組み立てビルダー |
| [TimeSpan](./TimeSpan.md) | `dotrs::System::TimeSpan` | `System.TimeSpan` | なし（常時有効） | 符号付きナノ秒精度の時間間隔、加減算・要素分解・コロン/単位記法パース |
| [UtcDateTime](./UtcDateTime.md) | `dotrs::System::UtcDateTime` | `System.DateTime` (`Utc`) | なし（常時有効） | UTC 専用の絶対時刻、ISO 8601 / RFC 9110 HTTP-date 相互変換、暦計算 |
| [JstDateTime](./JstDateTime.md) | `dotrs::System::JstDateTime` | なし（dotrs 独自拡張） | なし（常時有効） | 日本標準時（JST, `+09:00`）固定の絶対時刻、UTC 変換、ローカル時刻パース |
| [OffsetDateTime](./OffsetDateTime.md) | `dotrs::System::{OffsetDateTime, local_utc_offset, local_utc_offset_minutes}` | `System.DateTimeOffset` | なし（常時有効） | 固定 UTC オフセット（`-14:00..=+14:00`）付き日時、および OS ローカルオフセット取得関数群（`local_utc_offset*`） |
| [DateOnly](./DateOnly.md) | `dotrs::System::DateOnly` | `System.DateOnly` | なし（常時有効） | 1〜9999 年の時刻を持たない暦日、月末クランプ加算、曜日・年内通算日、日時結合 |
| [TimeOnly](./TimeOnly.md) | `dotrs::System::TimeOnly` | `System.TimeOnly` | なし（常時有効） | ナノ秒精度の日付を持たない時刻（`00:00:00`〜`23:59:59.999999999`）、24 時間折り返し計算 |
