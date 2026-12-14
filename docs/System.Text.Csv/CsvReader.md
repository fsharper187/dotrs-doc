[仕様トップ](../index.md) > [System.Text.Csv](./index.md) > CsvReader ｜ [このクラスのコード例一覧へ](../../examples/System.Text.Csv/CsvReader.md)

# CsvReader

任意の `Read` ストリームまたは UTF-8 文字列スライスから CSV / TSV データを 1 レコードずつ逐次解析する、RFC 4180 準拠のジェネリックストリーミングリーダー `CsvReader<R>` です。内部に 4,096 バイトの読み取りバッファを保持しており、下位リーダーの `read` がマルチバイト UTF-8 文字・`""` エスケープ・`\r\n` 改行・先頭 UTF-8 BOM の途中で分割された場合でも状態を維持して正しく復元します。

* **名前空間：** `dotrs::System::Text::Csv`
* **対応する .NET 11 型：** なし（dotrs 独自拡張；`Microsoft.VisualBasic.FileIO.TextFieldParser` 等に相当）
* **必要な Cargo Feature：** なし（常時有効）

```rust
pub struct CsvReader<R> { /* 内部フィールド非公開 */ }
```

> [!NOTE]
> **`.NET 11` および一般的な CSV パーサとの仕様・設計ポイント**
> * **UTF-8 BOM の自動検出と除去：** `has_headers` の有無にかかわらず、入力先頭に UTF-8 BOM（`EF BB BF`）が存在する場合は自動で読み飛ばします。入力が 3 バイト未満で BOM に一致しない場合も、先頭データを失わず通常レコードとして解析します。
> * **柔軟な改行とクォート内改行の保持：** レコード区切りとして `\r\n`（CRLF）・`\n`（LF）・`\r`（CR）のすべてを受け入れます。`"..."` で囲まれたフィールド内の改行は値の一部として保持され、エラー位置報告用の行番号カウンタも正確に更新されます。
> * **既定の厳密な列数検証：** `CsvOptions::flexible_column_count` が `false`（既定）の場合、`has_headers == true` 時はヘッダ行の列数、`has_headers == false` 時は最初のデータレコードの列数を基準とし、後続行の列数が一致しなければ [`CsvErrorKind::ColumnCountMismatch`](./types/CsvError.md) を返します。
> * **省アロケーションの `read_record_into`：** 呼び出し側が用意した [`CsvRecord`](./types/CsvRecord.md) の内部 `Vec<String>` と各フィールドの `String` 容量を再利用して読み取るため、大量行処理時のヒープ再確保を抑制できます。
> * **読み取りサイズ異常の防御：** 下位 `R::read` が内部バッファ空き容量を超える戻り値を返した場合、パニックせず `CsvErrorKind::Io(IoErrorKind::InvalidData)` を返します。

## メソッド一覧

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `new` | 独自拡張 | `Self` | 既定設定（`CsvOptions::new()`）でリーダーを生成します | [例](../../examples/System.Text.Csv/CsvReader.md#new) |
| `with_options` | 独自拡張 | `Self` | 指定した [`CsvOptions`](./types/CsvOptions.md) でリーダーを生成します | [例](../../examples/System.Text.Csv/CsvReader.md#with_options) |
| `from_str_slice` | 独自拡張 | `Self` | `&str` から直接 `CsvReader<&[u8]>` を生成します | [例](../../examples/System.Text.Csv/CsvReader.md#from_str_slice) |
| `headers` | 独自拡張 | `Result<Option<&CsvRecord>, CsvError>` | ヘッダ行を取得します（未設定・空入力時は `Ok(None)`） | [例](../../examples/System.Text.Csv/CsvReader.md#headers) |
| `read_record` | 独自拡張 | `Result<Option<CsvRecord>, CsvError>` | 次の 1 レコードを新しく確保して読み取ります | [例](../../examples/System.Text.Csv/CsvReader.md#read_record) |
| `read_record_into` | 独自拡張 | `Result<bool, CsvError>` | 既存の [`CsvRecord`](./types/CsvRecord.md) を再利用して次の 1 レコードを読み取ります | [例](../../examples/System.Text.Csv/CsvReader.md#read_record_into) |
| `read_all` | 独自拡張 | `Result<Vec<CsvRecord>, CsvError>` | 残りの全レコードを一括で読み取ります | [例](../../examples/System.Text.Csv/CsvReader.md#read_all) |
| `into_inner` | 独自拡張 | `R` | リーダーを消費して内部の `R` を取り出します | [例](../../examples/System.Text.Csv/CsvReader.md#into_inner) |

## メソッド詳細

### new
[コード例を見る](../../examples/System.Text.Csv/CsvReader.md#new)

```rust
// impl<R: Read> CsvReader<R>
pub fn new(reader: R) -> Self
```

既定のオプション [`CsvOptions::new()`](./types/CsvOptions.md#new)（カンマ区切り、ヘッダあり、空白トリムなし、厳密列数検証）で `CsvReader<R>` を生成します。

* **引数：**
  * `reader: R` — `dotrs::System::IO::Read` を実装した入力ストリーム（`&[u8]`、`Cursor`、`BufReader`、`File` 等）
* **戻り値：** 新しい `CsvReader<R>`

### with_options
[コード例を見る](../../examples/System.Text.Csv/CsvReader.md#with_options)

```rust
// impl<R: Read> CsvReader<R>
pub fn with_options(reader: R, options: CsvOptions) -> Self
```

区切り文字（TSV 用の `\t` や `;` 等）、ヘッダ有無、空白トリム、柔軟列数許可などを指定した [`CsvOptions`](./types/CsvOptions.md) でリーダーを生成します。

* **引数：**
  * `reader: R` — `Read` を実装した入力ストリーム
  * `options: CsvOptions` — CSV / TSV 解析設定
* **戻り値：** 指定設定の `CsvReader<R>`

### from_str_slice
[コード例を見る](../../examples/System.Text.Csv/CsvReader.md#from_str_slice)

```rust
// impl<'a> CsvReader<&'a [u8]>
pub fn from_str_slice(text: &'a str, options: CsvOptions) -> Self
```

メモリ上の UTF-8 文字列スライス `&'a str` から直接 `CsvReader<&'a [u8]>` を生成します。内部では `Self::with_options(text.as_bytes(), options)` と同等に動作します。

* **引数：**
  * `text: &'a str` — 解析対象の CSV / TSV 文字列
  * `options: CsvOptions` — CSV / TSV 解析設定
* **戻り値：** 文字列スライスを参照する `CsvReader<&'a [u8]>`

### headers
[コード例を見る](../../examples/System.Text.Csv/CsvReader.md#headers)

```rust
// impl<R: Read> CsvReader<R>
pub fn headers(&mut self) -> Result<Option<&CsvRecord>, CsvError>
```

先頭のヘッダ行を読み込んでキャッシュし、参照を返します。既にヘッダ読み込み済みの場合はストリームを追加読み取りせずキャッシュ済みの参照を返します。

* **引数：** なし
* **戻り値：**
  * `Ok(Some(&CsvRecord))` — `options.has_headers == true` かつ 1 行以上の入力がある場合
  * `Ok(None)` — `options.has_headers == false`、または入力が完全に空（BOM のみを含む）の場合
* **境界挙動：**
  * `headers()` を明示的に呼び出さずに `read_record` / `read_record_into` / `read_all` を呼び出した場合も、初回呼び出し時にヘッダ行が自動で消費されます（ヘッダ行がデータレコードとして返されることはありません）。
* **エラー条件：**
  * ヘッダ行に不正な引用符・未閉じ引用符・不正 UTF-8・I/O エラーが含まれる場合、対応する [`CsvError`](./types/CsvError.md) を返します。

### read_record
[コード例を見る](../../examples/System.Text.Csv/CsvReader.md#read_record)

```rust
// impl<R: Read> CsvReader<R>
pub fn read_record(&mut self) -> Result<Option<CsvRecord>, CsvError>
```

次の 1 レコードを読み取り、新しい [`CsvRecord`](./types/CsvRecord.md) として返します。`options.has_headers == true` かつヘッダ未読み込みの場合は、内部でヘッダ行を読み飛ばしたうえで最初のデータレコードを返します。

* **引数：** なし
* **戻り値：**
  * `Ok(Some(CsvRecord))` — 1 レコード読み取り成功時
  * `Ok(None)` — 入力終端（EOF）到達時
* **境界挙動：**
  * 最終行の末尾に改行がない場合でも、最終レコードは正常に読み取られます。
  * 最終行が改行で終わっている場合、その後に空レコードが余分に生成されることはありません。
  * 行内に空行（例：`"\n"` のみの行）がある場合は、1 列目が空文字列 `""` の 1 フィールドレコードとして扱われます。
* **エラー条件：**
  * [`CsvErrorKind::UnexpectedEofInQuote`](./types/CsvError.md)、[`CsvErrorKind::InvalidQuote`](./types/CsvError.md)、[`CsvErrorKind::ColumnCountMismatch`](./types/CsvError.md)、[`CsvErrorKind::InvalidUtf8`](./types/CsvError.md)、[`CsvErrorKind::Io`](./types/CsvError.md) を返す可能性があります。

### read_record_into
[コード例を見る](../../examples/System.Text.Csv/CsvReader.md#read_record_into)

```rust
// impl<R: Read> CsvReader<R>
pub fn read_record_into(&mut self, record: &mut CsvRecord) -> Result<bool, CsvError>
```

呼び出し側が用意した `record` 内の既存バッファを再利用して次の 1 レコードを読み取ります。各フィールド文字列領域と `Vec<String>` スロットを上書き再利用し、今回の列数を超える余剰スロットのみ切り詰めるため、反復処理でのメモリアロケーションを最小限に抑えます。

* **引数：**
  * `record: &mut CsvRecord` — 読み取り結果を書き込む再利用可能レコードバッファ
* **戻り値：**
  * `Ok(true)` — 1 レコード読み取り成功時（`record` の内容が更新されます）
  * `Ok(false)` — EOF 到達時
* **境界挙動：**
  * 入力先頭に不要なデータが残らないよう、事前に `record` を手動で `clear()` しておく必要はありません。
  * 読み取り途中でエラーが発生した場合、`record` の内容は途中状態のまま書き換えられている可能性があります。
* **エラー条件：**
  * `read_record` と同一の [`CsvError`](./types/CsvError.md) 条件で失敗します。

### read_all
[コード例を見る](../../examples/System.Text.Csv/CsvReader.md#read_all)

```rust
// impl<R: Read> CsvReader<R>
pub fn read_all(&mut self) -> Result<Vec<CsvRecord>, CsvError>
```

現在位置からストリーム終端までの残り全データレコードを読み取り、`Vec<CsvRecord>` として返します。`has_headers == true` 時はヘッダ行を除いたデータ行のみが含まれます。

* **引数：** なし
* **戻り値：** 全データレコードのベクタ（残レコードがない場合は空の `Vec`）
* **エラー条件：**
  * いずれかの行の解析に失敗した時点で即座にエラー [`CsvError`](./types/CsvError.md) を返します。

### into_inner
[コード例を見る](../../examples/System.Text.Csv/CsvReader.md#into_inner)

```rust
// impl<R: Read> CsvReader<R>
pub fn into_inner(self) -> R
```

`CsvReader<R>` を消費し、内部に保持していた下位リーダー `R` を取り出します。

* **引数：** なし
* **戻り値：** 内部リーダー `R`
* **境界挙動：** `CsvReader` の 4,096 バイト内部バッファに先読みされていた未解析バイト列がある場合は破棄されます。
