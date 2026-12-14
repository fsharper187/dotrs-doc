[仕様トップ](../index.md) > System.Text.Csv ｜ [この名前空間のコード例一覧へ](../../examples/System.Text.Csv/index.md)

# System.Text.Csv

`dotrs::System::Text::Csv` は、外部クレート依存ゼロ・`#![no_std]` + `alloc` 環境で動作する RFC 4180 準拠のストリーミング CSV / TSV リーダー・ライターを提供する名前空間です。任意の `Read` / `Write` ストリームに対して 4,096 バイト内部バッファによるチャンク跨ぎ解析・UTF-8 BOM 処理・引用符エスケープ・列数検証を行い、1 レコード単位の省アロケーション読み取りと一括文字列出力の両方をサポートします。

* **必要な Cargo Feature：** なし（常時有効）
* **prelude 再公開：** 含まれません（`use dotrs::System::Text::Csv::*;` 等でインポートしてください）

## 収録型・機能一覧

| 主役型 / 機能 | Rust パス | 対応する .NET 11 型 | 必要な Feature | 概要 |
| :--- | :--- | :--- | :--- | :--- |
| [CsvReader](./CsvReader.md) | `dotrs::System::Text::Csv::CsvReader<R>` | なし（dotrs 独自拡張；`TextFieldParser` 等に相当） | なし（常時有効） | RFC 4180 準拠のストリーミング CSV / TSV リーダー。BOM 自動除去・クォート内改行・列数検証・バッファ再利用に対応 |
| [CsvWriter](./CsvWriter.md) | `dotrs::System::Text::Csv::CsvWriter<W>` | なし（dotrs 独自拡張） | なし（常時有効） | RFC 4180 準拠のストリーミング CSV / TSV ライター。自動クォート・CRLF/LF 切替・BOM 付与・文字列直接生成に対応 |

> [!NOTE]
> **補助型について**
> * レコードデータ・オプション設定・エラー分類（`CsvRecord`・`CsvOptions`・`CsvError` / `CsvErrorKind`）は、[CsvReader](./CsvReader.md) および [CsvWriter](./CsvWriter.md) の各ページから詳細ページへリンクされています。
