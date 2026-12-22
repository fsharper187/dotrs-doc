[仕様トップ](../index.md) > System.Text.Yaml ｜ [この名前空間のコード例一覧へ](../../examples/System.Text.Yaml/index.md)

# System.Text.Yaml

`dotrs::System::Text::Yaml` は、外部クレート依存ゼロ・`#![no_std]`（`alloc` 使用）・`#![forbid(unsafe_code)]` で実装された YAML 1.2.2 パーサ・シリアライザ・無損失ドキュメント操作名前空間です。YAML 1.2.2 Core Schema 厳格準拠を既定とし、4 種の型解決スキーマ、`<<` マージキー解決、古い YAML 1.1 パーサでも型誤変換を起こさない安全クォート出力、および第 1 層／第 2 層の 2 層無損失設計を備えます。

* **対応する .NET 11 名前空間：** なし（`dotrs` 独自名前空間）
* **必要な Cargo Feature：** `yaml`（`fs` および `dotrs-yaml/fs` を自動的に有効化します。`default` および `offline` feature に含まれます）
  * `dotrs` を `default-features = false` で利用する場合は、`Cargo.toml` で `features = ["yaml"]` を有効にしてください。
* **prelude 再公開：** `dotrs::prelude` には**収録されていません**。利用時は `use dotrs::System::Text::Yaml::*;` または必要な型・関数を明示的にインポートしてください。

> [!NOTE]
> `.NET 11` の標準ライブラリには YAML 処理用の名前空間は存在しないため、`System.Text.Yaml` は `dotrs` 独自設計の名前空間です。
>
> **2 層無損失設計：**
>
> * **第 1 層（高速値モデル）：** `YamlMapping` / `YamlValue` を中心とした挿入順序保持・正規シリアライザ・`FromYaml` / `ToYaml` 型変換層を提供します。`YamlSchema`（4 種）の型解決、`<<` マージキー解決（既定有効）、`QuotePolicy::Yaml11CompatSafe` 既定出力に対応します。
> * **第 2 層（無損失ドキュメント）：** `YamlDocument`（単一文書）および `YamlDocumentStream`（マルチドキュメントストリーム）により、コメント・空白・インデント・スカラー表現スタイル（Plain / Single / Double / Literal `|` / Folded `>`）・改行コードを保持したまま部分編集・書き戻しができます。
>
> **YAML 1.2.2 スキーマ・`<<` マージ・安全クォート：**
>
> * 既定の **`YamlSchema::Core`** は `NO` / `yes` / `on` / `off` / `0123` / `10:30` 等をすべて文字列として保持し、いわゆるノルウェー問題を構造的に防止します。ほかに `CoreWithTimestamp`（RFC 3339 / YAML Timestamp 自動解決）、`Json`（未クォートの任意文字列や `~` を拒否）、`Failsafe`（未タグスカラーを全文字列保持）の計 4 スキーマを切り替え可能です。
> * **`MergeKeyPolicy::Enabled`（既定）** により、`<<: *base` および `<<: [*b1, *b2]` の継承解決に対応します。通常キーとして扱いたい場合は `MergeKeyPolicy::Disabled` を指定します。
> * **`QuotePolicy::Yaml11CompatSafe`（既定）** により、YAML 1.2.2 で曖昧な文字列だけでなく、YAML 1.1 パーサで誤変換されやすい `NO` / `on` / `0123` / `10:30` / `0b1010` / `1_000` / `<<` / `=` 等も自動で二重引用符クォートして出力します。
>
> **セキュリティ設計：**
>
> * 非再帰パーサと `YamlQuota`（最大入力バイト数・最大ネスト深度・最大ノード数・エイリアス展開累計上限・最大ドキュメント数・単一スカラー最大バイト数）により、Billion Laughs（多段エイリアス増幅）・深いネスト・過大入力によるリソース枯渇やスタックオーバーフローを防止します。
> * 自己循環・相互循環エイリアスは `CyclicAlias`、未定義エイリアスは `UndefinedAlias`、重複キーは既定の `DuplicateKeyPolicy::Reject` で `DuplicateKey`、字下げ領域のタブ文字は `InvalidTabIndentation`、生 NUL や禁止制御文字・非文字（`U+FFFE` / `U+FFFF`）は `InvalidControlChar` として即時遮断します。
> * `Read` ストリーム読み込み時は 4,096 バイト単位で `max_input_bytes` を監視し、上限超過時に即時 `QuotaExceeded` で停止します。UTF-16 / UTF-32 BOM は `BomPolicy` の設定にかかわらず常に `UnexpectedBom` で拒否されます。
> * 未知のカスタムタグ（`!Ref` 等）はコード実行を一切行わず、既定の `UnknownTagPolicy::Preserve` では `YamlValue::Tagged` に安全に保持し、`UnknownTagPolicy::Reject` では `UnknownTag` で拒否します。

## 収録型一覧

| 主役型 / 機能 | Rust パス | 対応する .NET 11 型 | 必要な Feature | 概要 |
| :--- | :--- | :--- | :--- | :--- |
| [YamlFunctions](./YamlFunctions.md) | `dotrs::System::Text::Yaml::{parse, parse_all, to_string, from_str, ...}` | なし（dotrs 独自拡張） | `yaml` | 文字列・ストリーム・ファイルのパース／シリアライズ、原子的保存、および `FromYaml` / `ToYaml` 変換関数群 |
| [YamlValue](./YamlValue.md) | `dotrs::System::Text::Yaml::{YamlValue, YamlValueKind, YamlTagged}` | なし（dotrs 独自拡張） | `yaml` | Null・真偽値・符号付き/符号なし整数・浮動小数点・文字列・日時・シーケンス・マッピング・タグ付き値の動的 YAML 値 |
| [YamlMapping](./YamlMapping.md) | `dotrs::System::Text::Yaml::YamlMapping` | なし（dotrs 独自拡張） | `yaml` | 挿入順序を保持し、ドット＋配列インデックスパス参照・編集に対応する YAML マッピング |
| [YamlDocument](./YamlDocument.md) | `dotrs::System::Text::Yaml::YamlDocument` | なし（dotrs 独自拡張） | `yaml` | コメント・空白・スカラー表現・改行コードを保持したまま部分編集できる第 2 層無損失単一ドキュメント |
| [YamlDocumentStream](./YamlDocumentStream.md) | `dotrs::System::Text::Yaml::YamlDocumentStream` | なし（dotrs 独自拡張） | `yaml` | 複数 YAML ドキュメントを境界・ディレクティブ・装飾情報ごと無損失で保持・編集するストリーム型 |
| [YamlDateTime](./YamlDateTime.md) | `dotrs::System::Text::Yaml::{YamlDateTime, YamlDate, YamlTime, YamlOffset}` | なし（dotrs 独自拡張） | `yaml` | RFC 3339 / YAML Timestamp を扱う日時型および日付・時刻・オフセット構成型 |
