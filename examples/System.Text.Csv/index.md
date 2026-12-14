[サンプル集トップ](../index.md) > System.Text.Csv ｜ [仕様リファレンスへ戻る](../../docs/System.Text.Csv/index.md)

# System.Text.Csv コード例一覧

`dotrs::System::Text::Csv` 名前空間の主役 2 型に対応するコンパイル可能な Panic-Free コード例ページ一覧です。

| 主役型 / 機能 | コード例 | 仕様リファレンス | 主な収録内容 |
| :--- | :--- | :--- | :--- |
| `CsvReader<R>` | [CsvReader](./CsvReader.md) | [仕様](../../docs/System.Text.Csv/CsvReader.md) | ヘッダ取得、チャンク跨ぎストリーミング読み取り、バッファ再利用 `read_record_into`、文字列スライス入力 |
| `CsvWriter<W>` | [CsvWriter](./CsvWriter.md) | [仕様](../../docs/System.Text.Csv/CsvWriter.md) | レコード単位出力、自動クォート・エスケープ、`flush`、`write_to_string` による CSV/TSV 生成 |

## 補助型のコード例

* [`CsvRecord`](./types/CsvRecord.md) — インデックス・ヘッダ名によるフィールド参照、`try_get`、反復・再利用
* [`CsvOptions`](./types/CsvOptions.md) — CSV / TSV 設定、区切り文字・ヘッダ有無・空白トリム・柔軟列数・BOM/改行指定
* [`CsvError` / `CsvErrorKind`](./types/CsvError.md) — エラー分類・レコード番号・行番号の検査と `IoError` からの変換
