[仕様トップ](../index.md) > [System.Text.Csv](./index.md) > CsvWriter ｜ [このクラスのコード例一覧へ](../../examples/System.Text.Csv/CsvWriter.md)

# CsvWriter

任意の `Write` ストリームまたはメモリ上の `String` へ、RFC 4180 準拠の CSV / TSV レコードを逐次書き出すジェネリックストリーミングライター `CsvWriter<W>` です。区切り文字・`"`・`\r`・`\n`・先頭または末尾の空白（`' '` / `'\t'`）を含むフィールドを自動検出し、`"` による囲みと `""` エスケープを適用して出力します。

* **名前空間：** `dotrs::System::Text::Csv`
* **対応する .NET 11 型：** なし（dotrs 独自拡張）
* **必要な Cargo Feature：** なし（常時有効）

```rust
pub struct CsvWriter<W> { /* 内部フィールド非公開 */ }
```

> [!NOTE]
> **`.NET 11` および一般的な CSV ライタとの仕様・設計ポイント**
> * **RFC 4180 自動クォート規則：** フィールド文字列に `options.delimiter`・`"`・`\r`・`\n` が含まれる場合に加えて、先頭または末尾のバイトが `' '`（`0x20`）または `'\t'`（`0x09`）である場合にも自動で引用符で囲みます。これにより `trim_whitespace` が有効なリーダーでも前後の空白が保護されます。
> * **遅延 UTF-8 BOM 書き込み：** `options.write_utf8_bom == true` の場合、最初の `write_record` 呼び出し時に 1 度だけ UTF-8 BOM（`EF BB BF`）が出力されます。1 件もレコードを書き込まない場合は BOM は書き込まれません。
> * **改行コードの選択：** 既定（`CsvOptions::new()` / `CsvOptions::tsv()`）では RFC 4180 推奨の `\r\n`（CRLF）を出力します。Unix 系 LF 出力にしたい場合は [`CsvOptions::with_write_crlf(false)`](./types/CsvOptions.md#with_write_crlf) を指定してください。
> * **一括文字列生成ショートカット：** `CsvWriter::<Vec<u8>>::write_to_string` により、ヘッダと行スライスから 1 回の呼び出しで `Result<String, CsvError>` を生成できます。

## メソッド一覧

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `new` | 独自拡張 | `Self` | 既定設定（`CsvOptions::new()`）でライターを生成します | [例](../../examples/System.Text.Csv/CsvWriter.md#new) |
| `with_options` | 独自拡張 | `Self` | 指定した [`CsvOptions`](./types/CsvOptions.md) でライターを生成します | [例](../../examples/System.Text.Csv/CsvWriter.md#with_options) |
| `write_record` | 独自拡張 | `Result<(), CsvError>` | イテレータから 1 レコード分のフィールド列を書き込みます | [例](../../examples/System.Text.Csv/CsvWriter.md#write_record) |
| `flush` | `TextWriter.Flush` 相当 | `Result<(), CsvError>` | 下位ライターのバッファをフラッシュします | [例](../../examples/System.Text.Csv/CsvWriter.md#flush) |
| `into_inner` | 独自拡張 | `W` | ライターを消費して内部の `W` を取り出します | [例](../../examples/System.Text.Csv/CsvWriter.md#into_inner) |
| `write_to_string` | 独自拡張 | `Result<String, CsvError>` | ヘッダと行スライスから直接 CSV / TSV 文字列を生成します | [例](../../examples/System.Text.Csv/CsvWriter.md#write_to_string) |

## メソッド詳細

### new
[コード例を見る](../../examples/System.Text.Csv/CsvWriter.md#new)

```rust
// impl<W: Write> CsvWriter<W>
pub fn new(writer: W) -> Self
```

既定のオプション [`CsvOptions::new()`](./types/CsvOptions.md#new)（カンマ区切り、CRLF 出力、UTF-8 BOM なし）で `CsvWriter<W>` を生成します。

* **引数：**
  * `writer: W` — `dotrs::System::IO::Write` を実装した出力ストリーム（`Vec<u8>`、`BufWriter`、`File` 等）
* **戻り値：** 新しい `CsvWriter<W>`

### with_options
[コード例を見る](../../examples/System.Text.Csv/CsvWriter.md#with_options)

```rust
// impl<W: Write> CsvWriter<W>
pub fn with_options(writer: W, options: CsvOptions) -> Self
```

区切り文字、CRLF / LF 出力、UTF-8 BOM 出力有無などを指定した [`CsvOptions`](./types/CsvOptions.md) でライターを生成します。

* **引数：**
  * `writer: W` — `Write` を実装した出力ストリーム
  * `options: CsvOptions` — CSV / TSV 出力設定
* **戻り値：** 指定設定の `CsvWriter<W>`

### write_record
[コード例を見る](../../examples/System.Text.Csv/CsvWriter.md#write_record)

```rust
// impl<W: Write> CsvWriter<W>
pub fn write_record<I, S>(&mut self, fields: I) -> Result<(), CsvError>
where
    I: IntoIterator<Item = S>,
    S: AsRef<str>,
```

任意の文字列イテレータ（`&[&str]`、`Vec<String>`、`&CsvRecord` 等）を受け取り、必要なクォート処理・エスケープおよび末尾の改行コードを含めて 1 レコード分を下位ライターへ書き込みます。

* **引数：**
  * `fields: I` — 各列の文字列を順に生成するイテレータ
* **戻り値：** 成功時は `Ok(())`
* **境界挙動：**
  * 初回呼び出し時のみ `options.write_utf8_bom == true` に応じて UTF-8 BOM を先行出力します。
  * 要素数 0 の空イテレータを渡した場合はフィールドを出力せず行末文字（`\r\n` または `\n`）のみを書き込みます。
  * 列数の整合性チェックは行いません（ヘッダと異なる列数を書き込むことも可能です）。
* **エラー条件：**
  * 下位ライターの書き込みが失敗した場合、現在のレコード番号（1 始まり、`line` は `0`）を含む [`CsvErrorKind::Io`](./types/CsvError.md) を返します。

### flush
[コード例を見る](../../examples/System.Text.Csv/CsvWriter.md#flush)

```rust
// impl<W: Write> CsvWriter<W>
pub fn flush(&mut self) -> Result<(), CsvError>
```

内部に保持している下位ライター `W` の `flush()` を呼び出します。

* **引数：** なし
* **戻り値：** 成功時は `Ok(())`
* **エラー条件：**
  * 下位ライターのフラッシュに失敗した場合、最後に書き込んだレコード番号（未書き込み時は `0`）付きの [`CsvErrorKind::Io`](./types/CsvError.md) を返します。

### into_inner
[コード例を見る](../../examples/System.Text.Csv/CsvWriter.md#into_inner)

```rust
// impl<W: Write> CsvWriter<W>
pub fn into_inner(self) -> W
```

`CsvWriter<W>` を消費し、内部の `W` インスタンスを取り出します。`BufWriter` 等をラップしている場合は、必要に応じて事前に `flush()` を呼び出してください。

* **引数：** なし
* **戻り値：** 内部ライター `W`

### write_to_string
[コード例を見る](../../examples/System.Text.Csv/CsvWriter.md#write_to_string)

```rust
// impl CsvWriter<Vec<u8>>
pub fn write_to_string(
    options: CsvOptions,
    headers: Option<&[&str]>,
    rows: &[&[&str]],
) -> Result<String, CsvError>
```

指定したオプション・任意ヘッダ・行スライスから直接メモリ上で CSV / TSV 文字列を生成します。内部で `CsvWriter<Vec<u8>>` を構築して全行を書き込み、`flush()` 後に UTF-8 文字列へ変換して返します。

* **引数：**
  * `options: CsvOptions` — CSV / TSV 出力設定
  * `headers: Option<&[&str]>` — 先頭に書き出すヘッダ行（ヘッダを付けない場合は `None`）
  * `rows: &[&[&str]]` — 書き出すデータ行のスライス
* **戻り値：** 生成された CSV / TSV 文字列（`Ok(String)`）
* **境界挙動：**
  * `headers` が `None` かつ `rows` が空スライスの場合、`write_utf8_bom` が有効でも空文字列 `""` を返します。
* **エラー条件：**
  * 生成バイト列が有効な UTF-8 にならない場合に [`CsvErrorKind::InvalidUtf8`](./types/CsvError.md) を返します（通常の有効な `&str` 入力では発生しません）。
