[仕様トップ](../index.md) > System.Text ｜ [この名前空間のコード例一覧へ](../../examples/System.Text/index.md)

# System.Text

`dotrs::System::Text` は、外部クレート依存ゼロ・`#![no_std]` + `alloc` 環境で動作するテキスト解析・パターン照合・文字表示幅計算・文字コード変換機能を提供する名前空間です。設定ファイル向け非破壊キー・値編集、非再帰グロブ照合、東アジア表示幅・全角半角/かな変換は常時有効であり、`encoding` Feature を有効化することで Pure Safe Rust による全 13 種の文字エンコーディング変換およびストリーミングリーダー・ライターを利用できます。

* **必要な Cargo Feature：** 基本機能はなし（常時有効）。`Encoding`・`EncodingReader`・`EncodingWriter` および関連型・`normalize_japanese_symbols` は `encoding` Feature が必要（既定 Feature に含まれます）。
* **prelude 再公開：** `use dotrs::prelude::*;` により、常時有効な `AmbiguousWidth`, `WidthTargets` および `encoding` 有効時の `Encoding`, `EncodingError`, `EncodingReader`, `EncodingWriter` がインポートされます。

## 収録型・機能一覧

| 主役型 / 機能 | Rust パス | 対応する .NET 11 型 | 必要な Feature | 概要 |
| :--- | :--- | :--- | :--- | :--- |
| [KeyValueDocument](./KeyValueDocument.md) | `dotrs::System::Text::KeyValueDocument` / `KeyValueText` | なし（dotrs 独自拡張） | なし（常時有効） | INI / `.env` / `.properties` をコメント・空行・構造保持のまま非破壊編集するパーサ・シリアライザ |
| [GlobMatch](./GlobMatch.md) | `dotrs::System::Text::{glob_match*, path_glob_match*}` | `System.IO.Enumeration.FileSystemName` 相当 | なし（常時有効） | 非再帰・追加ヒープ確保ゼロで動作するワイルドカードおよびパス区切り対応グロブ照合関数群 |
| [DisplayWidth](./DisplayWidth.md) | `dotrs::System::Text::{char_width*, display_width*, truncate_by_width}` | なし（dotrs 独自拡張） | なし（常時有効） | Unicode East Asian Width (UAX #11) に基づく文字・文字列表示幅計測およびカラム幅安全切り詰め |
| [WidthAndKanaConvert](./WidthAndKanaConvert.md) | `dotrs::System::Text::{to_halfwidth*, to_fullwidth*, *katakana*, *hiragana*}` | なし（dotrs 独自拡張） | なし（常時有効） | ビットフラグ指定対応の半角⇔全角変換およびひらがな⇔カタカナ変換関数群 |
| [Encoding](./Encoding.md) | `dotrs::System::Text::Encoding` / `normalize_japanese_symbols` | `System.Text.Encoding` | `encoding` | UTF-8/16/32・ASCII・Latin1・Shift_JIS (CP932)・EUC-JP・ISO-2022-JP・EBCDIC (CP930/939) 全 13 種の変換・判定・固定長整形 |
| [EncodingReader](./EncodingReader.md) | `dotrs::System::Text::EncodingReader<R>` | `System.IO.StreamReader` 相当 | `encoding` | 任意の `Read` から指定エンコーディングをチャンク境界またぎで逐次デコードする UTF-8 リーダー |
| [EncodingWriter](./EncodingWriter.md) | `dotrs::System::Text::EncodingWriter<W>` | `System.IO.StreamWriter` 相当 | `encoding` | UTF-8 入力を指定エンコーディングへ逐次エンコードしシフト状態も安全に閉じて書き出すライター |

> [!NOTE]
> **サブ名前空間・補助型について**
> * CSV、JSON、TOML、YAML、正規表現機能はそれぞれ配下のサブ名前空間 [`System.Text.Csv`](../System.Text.Csv/index.md)・[`System.Text.Json`](../System.Text.Json/index.md)・[`System.Text.Toml`](../System.Text.Toml/index.md)（`toml` Feature）・[`System.Text.Yaml`](../System.Text.Yaml/index.md)（`yaml` Feature）・[`System.Text.RegularExpressions`](../System.Text.RegularExpressions/index.md) に分離されています。
> * 文字コード変換オプション・エラー・置換マップ・パディング設定などの補助型は、各主役ページ（[Encoding](./Encoding.md)・[EncodingReader](./EncodingReader.md)・[EncodingWriter](./EncodingWriter.md)）から詳細ページへリンクされています。
