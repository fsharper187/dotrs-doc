[仕様トップ](../../index.md) > [System.Text.Csv](../index.md) > CsvOptions ｜ [この型のコード例一覧へ](../../../examples/System.Text.Csv/types/CsvOptions.md)

# CsvOptions

[`CsvReader`](../CsvReader.md) および [`CsvWriter`](../CsvWriter.md) における区切り文字・ヘッダ行有無・空白トリム・列数検証・出力改行コード・UTF-8 BOM 付与を制御する設定構造体です。全フィールドが公開されており、`const fn` ビルダーメソッドで定数文脈でも構築できます。

* **名前空間：** `dotrs::System::Text::Csv`
* **対応する .NET 11 型：** なし（dotrs 独自拡張）
* **必要な Cargo Feature：** なし（常時有効）
* **導出トレイト：** `Clone`, `Copy`, `Debug`（および `Default` 実装）

```rust
#[derive(Clone, Copy, Debug)]
pub struct CsvOptions {
    pub delimiter: u8,
    pub has_headers: bool,
    pub trim_whitespace: bool,
    pub flexible_column_count: bool,
    pub write_crlf: bool,
    pub write_utf8_bom: bool,
}
```

> [!NOTE]
> **`.NET 11` および一般的な CSV 設定との仕様・設計ポイント**
> * **単一 `Copy` 構造体での読み書き兼用：** リーダー向け設定（`has_headers`・`trim_whitespace`・`flexible_column_count`）とライター向け設定（`write_crlf`・`write_utf8_bom`）、共通設定（`delimiter`）を 1 つの `Copy` 構造体に統合しています。
> * **TSV プリセット `CsvOptions::tsv()`：** 区切り文字のみを `b'\t'` にした TSV（タブ区切り）用の既定設定を即座に生成できます。
> * **既定値（`new()` / `default()`）：** `delimiter = b','`、`has_headers = true`、`trim_whitespace = false`、`flexible_column_count = false`、`write_crlf = true`、`write_utf8_bom = false`。

## フィールド一覧

| フィールド | 型 | 既定値 | 対象 | 説明 |
| :--- | :--- | :--- | :--- | :--- |
| `delimiter` | `u8` | `b','` | 読・書 | フィールド区切りバイト（例：`b','`、TSV 時は `b'\t'`、`b';'`） |
| `has_headers` | `bool` | `true` | 読 | `true` の場合、先頭レコードをヘッダ行として分離します |
| `trim_whitespace` | `bool` | `false` | 読 | `true` の場合、引用符外の前後水平空白（`' '`・`'\t'`）をトリムします |
| `flexible_column_count` | `bool` | `false` | 読 | `false` の場合、基準列数と異なる行を `ColumnCountMismatch` エラーにします |
| `write_crlf` | `bool` | `true` | 書 | `true` で `\r\n`（CRLF）、`false` で `\n`（LF）を行末に出力します |
| `write_utf8_bom` | `bool` | `false` | 書 | `true` の場合、初回レコード書き込み前に UTF-8 BOM（`EF BB BF`）を出力します |

## メソッド一覧

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `new` | 独自拡張 | `Self` | RFC 4180 既定の CSV 設定を生成します（`const fn`） | [例](../../../examples/System.Text.Csv/types/CsvOptions.md#new) |
| `tsv` | 独自拡張 | `Self` | タブ区切り（TSV）用の既定設定を生成します（`const fn`） | [例](../../../examples/System.Text.Csv/types/CsvOptions.md#tsv) |
| `with_delimiter` | 独自拡張 | `Self` | 区切りバイトを設定します（`const fn`） | [例](../../../examples/System.Text.Csv/types/CsvOptions.md#with_delimiter) |
| `with_has_headers` | 独自拡張 | `Self` | ヘッダ行の有無を設定します（`const fn`） | [例](../../../examples/System.Text.Csv/types/CsvOptions.md#with_has_headers) |
| `with_trim_whitespace` | 独自拡張 | `Self` | 空白トリムの有効/無効を設定します（`const fn`） | [例](../../../examples/System.Text.Csv/types/CsvOptions.md#with_trim_whitespace) |
| `with_flexible_column_count` | 独自拡張 | `Self` | 可変列数の許容有無を設定します（`const fn`） | [例](../../../examples/System.Text.Csv/types/CsvOptions.md#with_flexible_column_count) |
| `with_write_crlf` | 独自拡張 | `Self` | 出力時の CRLF / LF を切り替えます（`const fn`） | [例](../../../examples/System.Text.Csv/types/CsvOptions.md#with_write_crlf) |
| `with_write_utf8_bom` | 独自拡張 | `Self` | 出力時の先頭 UTF-8 BOM 付与を設定します（`const fn`） | [例](../../../examples/System.Text.Csv/types/CsvOptions.md#with_write_utf8_bom) |

## メソッド詳細

### new
[コード例を見る](../../../examples/System.Text.Csv/types/CsvOptions.md#new)

```rust
pub const fn new() -> Self
```

RFC 4180 既定の CSV 設定（カンマ区切り・ヘッダあり・空白トリム無効・厳密列数検証・CRLF 出力・BOM 出力なし）を生成します。`Default::default()` も同じ値を返します。

* **引数：** なし
* **戻り値：** 既定設定の `CsvOptions`

### tsv
[コード例を見る](../../../examples/System.Text.Csv/types/CsvOptions.md#tsv)

```rust
pub const fn tsv() -> Self
```

区切りバイトを `b'\t'` とし、その他のフラグを `CsvOptions::new()` と同じ既定値に設定した TSV 用オプションを生成します。

* **引数：** なし
* **戻り値：** TSV 用の `CsvOptions`

### with_delimiter
[コード例を見る](../../../examples/System.Text.Csv/types/CsvOptions.md#with_delimiter)

```rust
pub const fn with_delimiter(mut self, delimiter: u8) -> Self
```

フィールドの区切り文字となる 1 バイトを指定します（例：`b','`、`b'\t'`、`b';'`、`b'|'`）。

* **引数：**
  * `delimiter: u8` — 区切りバイト
* **戻り値：** 更新された `CsvOptions`

### with_has_headers
[コード例を見る](../../../examples/System.Text.Csv/types/CsvOptions.md#with_has_headers)

```rust
pub const fn with_has_headers(mut self, has_headers: bool) -> Self
```

読み取り時に先頭レコードをヘッダ行として扱うかを設定します。`false` にすると [`CsvReader::headers`](../CsvReader.md#headers) は `Ok(None)` を返し、1 行目からデータレコードとして読み取られます。

* **引数：**
  * `has_headers: bool` — ヘッダ行がある場合は `true`
* **戻り値：** 更新された `CsvOptions`

### with_trim_whitespace
[コード例を見る](../../../examples/System.Text.Csv/types/CsvOptions.md#with_trim_whitespace)

```rust
pub const fn with_trim_whitespace(mut self, trim: bool) -> Self
```

読み取り時に、非引用フィールド前後の `' '` / `'\t'`、引用符開始前の `' '` / `'\t'`、および閉じ引用符後の `' '` / `'\t'` を除去するかを設定します。引用符 `"..."` の内部にある空白は保持されます。

* **引数：**
  * `trim: bool` — トリムを行う場合は `true`
* **戻り値：** 更新された `CsvOptions`

### with_flexible_column_count
[コード例を見る](../../../examples/System.Text.Csv/types/CsvOptions.md#with_flexible_column_count)

```rust
pub const fn with_flexible_column_count(mut self, flexible: bool) -> Self
```

読み取り時に各行の列数不一致を許容するかを設定します。`false`（既定）の場合は基準列数と異なる行で [`CsvErrorKind::ColumnCountMismatch`](./CsvError.md) が返り、`true` の場合は異なる列数の行もそのまま読み取られます。

* **引数：**
  * `flexible: bool` — 可変列数を許容する場合は `true`
* **戻り値：** 更新された `CsvOptions`

### with_write_crlf
[コード例を見る](../../../examples/System.Text.Csv/types/CsvOptions.md#with_write_crlf)

```rust
pub const fn with_write_crlf(mut self, crlf: bool) -> Self
```

[`CsvWriter`](../CsvWriter.md) でのレコード末尾の改行コードを選択します。

* **引数：**
  * `crlf: bool` — `true` で `\r\n`（CRLF）、`false` で `\n`（LF）
* **戻り値：** 更新された `CsvOptions`

### with_write_utf8_bom
[コード例を見る](../../../examples/System.Text.Csv/types/CsvOptions.md#with_write_utf8_bom)

```rust
pub const fn with_write_utf8_bom(mut self, bom: bool) -> Self
```

[`CsvWriter`](../CsvWriter.md) で最初のレコードを書き込む直前に UTF-8 BOM（`[0xEF, 0xBB, 0xBF]`）を出力するかを設定します。Excel 向けの UTF-8 CSV 出力などで有用です。

* **引数：**
  * `bom: bool` — BOM を付与する場合は `true`
* **戻り値：** 更新された `CsvOptions`
