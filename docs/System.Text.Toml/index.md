[仕様トップ](../index.md) > System.Text.Toml ｜ [この名前空間のコード例一覧へ](../../examples/System.Text.Toml/index.md)

# System.Text.Toml

`dotrs::System::Text::Toml` は、外部クレート依存ゼロ・`#![no_std]`（`alloc` 使用）・`#![forbid(unsafe_code)]` で実装された TOML パーサ・シリアライザ・無損失ドキュメント操作名前空間です。TOML v1.0.0 厳格準拠を既定とし、オプトインで TOML v1.1.0 拡張にも対応します。

* **対応する .NET 11 名前空間：** なし（`dotrs` 独自名前空間）
* **必要な Cargo Feature：** `toml`（`fs` および `dotrs-toml/fs` を自動的に有効化します。`default` および `offline` feature に含まれます）
  * `dotrs` を `default-features = false` で利用する場合は、`Cargo.toml` で `features = ["toml"]` を有効にしてください。
* **prelude 再公開：** `dotrs::prelude` には**収録されていません**。利用時は `use dotrs::System::Text::Toml::*;` または必要な型・関数を明示的にインポートしてください。

> [!NOTE]
> `.NET 11` の標準ライブラリには TOML 処理用の名前空間は存在しないため、`System.Text.Toml` は `dotrs` 独自設計の名前空間です。
>
> **2 層設計：**
>
> * **第 1 層（高速値モデル）：** `TomlTable` / `TomlValue` を中心とした挿入順序保持（`OrderedDictionary` ベース）・O(1) キー検索・正規シリアライザ（常に TOML v1.0.0 準拠形式、スカラーキー優先出力で親キー吸い込みを防止）・`FromToml` / `ToToml` 型変換層を提供します。
> * **第 2 層（無損失ドキュメント）：** `TomlDocument` により、コメント・空白・クォート種別・改行コード（LF / CRLF / 末尾改行なし）・TOML v1.1.0 書式を保持したまま部分編集・書き戻しができます。
>
> **バージョン・セキュリティ設計：**
>
> * 既定では **TOML v1.0.0** に厳格準拠します。**TOML v1.1.0**（インラインテーブル内改行・末尾カンマ、`\e`、`\xHH`、秒省略時刻）は `ParseOptions::v1_1()` によるオプトイン方式です。
> * 非再帰パーサと `TomlQuota`（最大入力バイト数・最大ネスト深度・最大キー数・最大配列要素数）により、深いネストや過大入力によるスタックオーバーフロー・リソース枯渇を防止します。
> * `Read` ストリーム読み込み時は 4,096 バイト単位で `max_bytes` を検査し、上限超過時に即時 `QuotaExceeded` で遮断します。

## 収録型一覧

| 主役型 / 機能 | Rust パス | 対応する .NET 11 型 | 必要な Feature | 概要 |
| :--- | :--- | :--- | :--- | :--- |
| [TomlFunctions](./TomlFunctions.md) | `dotrs::System::Text::Toml::{parse, to_string, from_str, ...}` | なし（dotrs 独自拡張） | `toml` | 文字列・ストリーム・ファイルのパース/シリアライズおよび `FromToml` / `ToToml` 変換関数群 |
| [TomlValue](./TomlValue.md) | `dotrs::System::Text::Toml::TomlValue` | なし（dotrs 独自拡張） | `toml` | 文字列・整数・浮動小数点・真偽値・日時・配列・テーブルの 7 種を表す動的 TOML 値 |
| [TomlTable](./TomlTable.md) | `dotrs::System::Text::Toml::TomlTable` | なし（dotrs 独自拡張） | `toml` | キー定義順（挿入順）を保持し、ドットパス参照・編集・正規シリアライズに対応するテーブル |
| [TomlDocument](./TomlDocument.md) | `dotrs::System::Text::Toml::TomlDocument` | なし（dotrs 独自拡張） | `toml` | コメント・空白・改行コード・元書式を保持したまま部分編集できる第 2 層無損失ドキュメント |
| [TomlDateTime](./TomlDateTime.md) | `dotrs::System::Text::Toml::TomlDateTime` | なし（dotrs 独自拡張） | `toml` | RFC 3339 準拠の 4 種日時（オフセット付き日時・ローカル日時・日付・時刻）と閏秒保持・変換 |
