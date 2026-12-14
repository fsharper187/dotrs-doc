[仕様トップ](../../index.md) > [System.Text.Csv](../index.md) > CsvError ｜ [この型のコード例一覧へ](../../../examples/System.Text.Csv/types/CsvError.md)

# CsvError (`CsvError`, `CsvErrorKind`)

CSV / TSV の解析・出力時に発生するエラー情報を保持する構造体 [`CsvError`](#csverror) と、その原因分類を表す列挙型 [`CsvErrorKind`](#csverrorkind) です。エラー種別に加えて、発生時のレコード番号と入力行番号を保持し、デバッグやエラーレポートを容易にします。

* **名前空間：** `dotrs::System::Text::Csv`
* **対応する .NET 11 型：** なし（dotrs 独自拡張；`MalformedLineException` 等に相当）
* **必要な Cargo Feature：** なし（常時有効）

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点**
> * **構造化エラーの `Result` 返却：** 例外送出ではなく `Result<_, CsvError>` として返却され、エラー種別のパターンマッチや `core::error::Error` / `Display` による整形が統一的に行えます。
> * **レコード番号・行番号の保持：** `record_number()` は 1 始まりのレコード番号（ヘッダ行を含む通算番号、未特定時は `0`）、`line()` は 1 始まりの物理行番号（ライター側等で行管理を行わない場合は `0`）を返します。
> * **`IoError` からの自動変換：** `From<IoError> for CsvError` が実装されており、下位 I/O エラーを `CsvErrorKind::Io`（`record_number = 0`, `line = 0`）へ `?` 演算子で変換できます。

---

## 型定義一覧

### `CsvError`

```rust
#[derive(Clone, Debug, PartialEq, Eq)]
pub struct CsvError { /* 内部フィールド非公開 */ }
```

* **導出トレイト：** `Clone`, `Debug`, `PartialEq`, `Eq`
* **トレイト実装：**
  * `impl core::fmt::Display for CsvError` — 原因ごとの日本語メッセージに続き、`record_number > 0 || line > 0` の場合は `" (record {record_number}, line {line})"` を付加して出力します。
  * `impl core::error::Error for CsvError`
  * `impl From<IoError> for CsvError` — `CsvError::new(CsvErrorKind::Io(err), 0, 0)` へ変換します。

### `CsvErrorKind`

```rust
#[derive(Clone, Debug, PartialEq, Eq)]
pub enum CsvErrorKind {
    UnexpectedEofInQuote,
    InvalidQuote,
    ColumnCountMismatch { expected: usize, actual: usize },
    InvalidUtf8,
    Io(IoError),
}
```

* **導出トレイト：** `Clone`, `Debug`, `PartialEq`, `Eq`

#### バリアント一覧

| バリアント | ペイロード | 意味 / 発生条件 |
| :--- | :--- | :--- |
| `UnexpectedEofInQuote` | なし | 引用符 `"..."` が閉じられないままストリーム終端（EOF）に達した |
| `InvalidQuote` | なし | 非引用フィールド途中に `"` が現れた、または閉じ引用符の直後に区切り文字・改行・許容空白以外の文字が続いた |
| `ColumnCountMismatch` | `{ expected: usize, actual: usize }` | `flexible_column_count == false` の状態で、基準列数 `expected` と異なる列数 `actual` のレコードが読み取られた |
| `InvalidUtf8` | なし | 入力バイト列に有効な UTF-8 として解釈できないフィールドが含まれていた、または `CsvWriter::write_to_string` の結果が有効な UTF-8 でなかった |
| `Io` | [`IoError`](../../System.IO/types/IoError.md) | 下位の `Read` / `Write` ストリームで I/O エラーまたはバッファ超過が発生した |

---

## メソッド一覧 (`CsvError`)

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `new` | 独自拡張 | `Self` | 分類・レコード番号・行番号を指定して `CsvError` を生成します（`const fn`） | [例](../../../examples/System.Text.Csv/types/CsvError.md#csverror_new) |
| `kind` | 独自拡張 | `&CsvErrorKind` | エラーの原因分類への参照を返します（`const fn`） | [例](../../../examples/System.Text.Csv/types/CsvError.md#csverror_kind) |
| `record_number` | 独自拡張 | `usize` | エラー発生時のレコード番号（1 始まり、未設定時 `0`）を返します（`const fn`） | [例](../../../examples/System.Text.Csv/types/CsvError.md#csverror_record_number) |
| `line` | `MalformedLineException.LineNumber` 相当 | `usize` | エラー発生時の入力行番号（1 始まり、未設定時 `0`）を返します（`const fn`） | [例](../../../examples/System.Text.Csv/types/CsvError.md#csverror_line) |

## メソッド詳細 (`CsvError`)

### csverror_new
[コード例を見る](../../../examples/System.Text.Csv/types/CsvError.md#csverror_new)

```rust
pub const fn new(kind: CsvErrorKind, record_number: usize, line: usize) -> Self
```

エラー分類・レコード番号・行番号を指定して `CsvError` を構築します。

* **引数：**
  * `kind: CsvErrorKind` — エラー分類
  * `record_number: usize` — 発生レコード番号（1 始まり、不明・該当なしの場合は `0`）
  * `line: usize` — 発生物理行番号（1 始まり、不明・該当なしの場合は `0`）
* **戻り値：** 新しい `CsvError`

### csverror_kind
[コード例を見る](../../../examples/System.Text.Csv/types/CsvError.md#csverror_kind)

```rust
pub const fn kind(&self) -> &CsvErrorKind
```

このエラーの詳細分類 [`CsvErrorKind`](#csverrorkind) への参照を返します。

* **引数：** なし
* **戻り値：** `&CsvErrorKind`

### csverror_record_number
[コード例を見る](../../../examples/System.Text.Csv/types/CsvError.md#csverror_record_number)

```rust
pub const fn record_number(&self) -> usize
```

エラーが発生した 1 始まりのレコード番号を返します（ヘッダ行が 1 番目のレコードとして数えられます。BOM 検査時や `From<IoError>` 経由時は `0`）。

* **引数：** なし
* **戻り値：** レコード番号

### csverror_line
[コード例を見る](../../../examples/System.Text.Csv/types/CsvError.md#csverror_line)

```rust
pub const fn line(&self) -> usize
```

エラーが発生した入力上の 1 始まりの行番号を返します（`CsvWriter` や `From<IoError>` 由来のエラーでは `0`）。

* **引数：** なし
* **戻り値：** 物理行番号
