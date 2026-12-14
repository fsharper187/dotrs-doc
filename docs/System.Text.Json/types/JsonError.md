[仕様トップ](../../index.md) > [System.Text.Json](../index.md) > JsonError ｜ [この型のコード例一覧へ](../../../examples/System.Text.Json/types/JsonError.md)

# JsonError

JSON の構文解析・シリアライズ・デシリアライズ・JSON Pointer 解釈およびストリーミング I/O で発生するエラーと結果型を定義するモジュール要素群です。エラー原因を厳密に分類する [`JsonError`](./JsonError.md#jsonerror)、エラー種別列挙型 [`JsonErrorKind`](./JsonError.md#jsonerrorkind)、および結果型エイリアス [`JsonResult<T>`](./JsonError.md#jsonresult) を収録しています。

* **名前空間：** `dotrs::System::Text::Json`（`dotrs::prelude::*` でも再公開）
* **対応する .NET 11 型：** `System.Text.Json.JsonException`
* **必要な Cargo Feature：** `json`
* **導出・実装トレイト（`JsonError`）：** `Clone`, `Debug`, `PartialEq`, `Eq`, `core::fmt::Display`, `core::error::Error`, `From<IoError>`
* **導出トレイト（`JsonErrorKind`）：** `Clone`, `Debug`, `PartialEq`, `Eq`

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点**
> * **例外スローではなく `JsonResult<T>` による明示的エラー返却：** .NET の `JsonSerializer` や `Utf8JsonReader` は構文・変換エラー時に `JsonException` をスローしますが、`dotrs` では例外を使用せずすべての失敗可能操作が `JsonResult<T>`（`Result<T, JsonError>`）を返します。
> * **構造化されたエラー分類（`JsonErrorKind`）：** テキストメッセージ解析に頼らず、`kind()` で返る列挙型 `JsonErrorKind` を `match` することで、EOF・不正トークン・非有限数・深さ上限超過・型不一致・必須フィールド欠落・I/O エラーを型安全に判別できます。
> * **バイトオフセットと 1 始まり行・列番号の保持：** 構文解析時のエラーでは UTF-8 入力先頭からのバイト位置 `offset()` と 1 始まりの `line()` / `column()` を記録します。型変換やシリアライズなどの意味的エラー（`semantic`）ではこれらが `0` になり、[`JsonLinesReader`](../JsonLinesReader.md) 経由の場合は物理行番号が `line()` へ設定されます。
> * **`From<IoError>` による `?` 演算子統合：** [`IoError`](../../System.IO/types/IoError.md) からの `From` 変換を実装しているため、ストリーム読み書きを含む関数内で `?` 演算子を使ってシームレスにエラー伝播できます。
> * **すべて `const fn` による構築・参照：** `JsonError` のコンストラクタ群およびアクセサ群はすべて `const fn` であり、定数エラーやゼロアロケーションの検証にも利用できます。

## JsonResult

```rust
pub type JsonResult<T> = Result<T, JsonError>;
```

`dotrs::System::Text::Json` 名前空間全体で失敗し得る関数・メソッドが返す標準的な結果型エイリアスです。成功時は `Ok(T)`、失敗時は `Err(JsonError)` を返します。

## JsonErrorKind

```rust
#[derive(Clone, Debug, PartialEq, Eq)]
pub enum JsonErrorKind {
    UnexpectedEof,
    UnexpectedToken(char),
    UnexpectedControlChar,
    TrailingCharacters,
    TrailingComma,
    ExpectedColon,
    ExpectedPropertyName,
    ExpectedCommaOrEnd,
    InvalidEscape,
    InvalidUnicodeEscape,
    InvalidNumber,
    NonFiniteNumber,
    MaxDepthExceeded,
    InvalidUtf8,
    TypeMismatch { expected: &'static str },
    MissingField(&'static str),
    InvalidValue(&'static str),
    InvalidPointer,
    Io(IoError),
}
```

`JsonError` が保持する 19 種類のエラー原因を表す列挙型です。

| バリアント | ペイロード | 主な発生条件 |
| :--- | :--- | :--- |
| `UnexpectedEof` | なし | 文字列・配列・オブジェクト・リテラル・ブロックコメントの途中で入力が終了した |
| `UnexpectedToken` | `char` | JSON 文法上期待されない文字が出現した |
| `UnexpectedControlChar` | なし | 文字列リテラル内に未エスケープの ASCII 制御文字（`0x00..=0x1F`）が含まれていた |
| `TrailingCharacters` | なし | ルート JSON 値の後ろに空白・コメント以外の余分な文字が残っていた |
| `TrailingComma` | なし | `allow_trailing_commas = false` の状態で配列・オブジェクト末尾に `,` が出現した |
| `ExpectedColon` | なし | オブジェクトのプロパティ名の直後に `:` がなかった |
| `ExpectedPropertyName` | なし | オブジェクトのキー位置に文字列リテラル以外が出現した |
| `ExpectedCommaOrEnd` | なし | 配列要素またはオブジェクトフィールドの後に `,` または閉じ括弧がなかった |
| `InvalidEscape` | なし | 文字列内に未定義のエスケープシーケンス（`\x` 等）が含まれていた |
| `InvalidUnicodeEscape` | なし | `\uXXXX` の 16 進 4 桁不正、または不正な UTF-16 サロゲートペアが出現した |
| `InvalidNumber` | なし | 先行ゼロ（`01`）、小数点や指数部の桁欠落など数値リテラル形式が不正 |
| `NonFiniteNumber` | なし | シリアライズ・書き込み時に `NaN` または `Infinity` が渡された、あるいは表現範囲外の浮動小数点リテラル |
| `MaxDepthExceeded` | なし | 配列・オブジェクトのネスト深度が `JsonOptions::max_depth` に達した |
| `InvalidUtf8` | なし | 入力バイト列または行データが有効な UTF-8 シーケンスではない |
| `TypeMismatch` | `{ expected: &'static str }` | デシリアライズ時に期待される JSON 型（`"object"`, `"array"`, `"string"` 等）と一致しなかった |
| `MissingField` | `&'static str` | デシリアライズ時に必須オブジェクトプロパティが存在しなかった |
| `InvalidValue` | `&'static str` | 整数範囲外、`char` 長不正、`Guid` / 日時 / 列挙型文字列不正、タプル長不一致など値の変換に失敗した |
| `InvalidPointer` | なし | RFC 6901 JSON Pointer の構文が不正（`JsonErrorKind` 定義バリアント） |
| `Io` | [`IoError`](../../System.IO/types/IoError.md) | `Read` / `Write` / `AsyncRead` / `AsyncWrite` 操作中に下位 I/O エラーが発生した |

## JsonError 構造体

```rust
#[derive(Clone, Debug, PartialEq, Eq)]
pub struct JsonError { /* private fields */ }
```

エラー種別（[`JsonErrorKind`](#jsonerrorkind)）と、入力中の発生位置（UTF-8 バイトオフセット・1 始まり行番号・1 始まり列番号）を保持するエラー構造体です。`Display` 実装では日本語のエラー説明を出力し、`line() > 0` の場合は末尾に `" (line {line}, column {column})"` を付与します。

### トレイト実装

* `core::fmt::Display` — `JsonErrorKind` に応じた日本語メッセージを出力し、`line > 0` の場合は行・列情報を付記します。
* `core::error::Error` — 標準エラー型として `?` やエラーチェーンと連携します。
* `From<IoError>` — `IoError` を `JsonError::semantic(JsonErrorKind::Io(err))` へ自動変換します。

### メソッド一覧

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `jsonerror_new` (`JsonError::new`) | `JsonException(...)` | `Self` | 種別とバイトオフセット・行・列を指定してエラーを生成します | [例](../../../examples/System.Text.Json/types/JsonError.md#jsonerror_new) |
| `jsonerror_semantic` (`JsonError::semantic`) | `JsonException(string)` | `Self` | 位置情報なし（`0, 0, 0`）の意味的エラーを生成します | [例](../../../examples/System.Text.Json/types/JsonError.md#jsonerror_semantic) |
| `jsonerror_type_mismatch` (`JsonError::type_mismatch`) | 独自拡張 | `Self` | `TypeMismatch { expected }` エラーを生成します | [例](../../../examples/System.Text.Json/types/JsonError.md#jsonerror_type_mismatch) |
| `jsonerror_missing_field` (`JsonError::missing_field`) | 独自拡張 | `Self` | `MissingField(field)` エラーを生成します | [例](../../../examples/System.Text.Json/types/JsonError.md#jsonerror_missing_field) |
| `jsonerror_invalid_value` (`JsonError::invalid_value`) | 独自拡張 | `Self` | `InvalidValue(message)` エラーを生成します | [例](../../../examples/System.Text.Json/types/JsonError.md#jsonerror_invalid_value) |
| `jsonerror_kind` (`JsonError::kind`) | 独自拡張 | `&JsonErrorKind` | エラー分類 `JsonErrorKind` への参照を取得します | [例](../../../examples/System.Text.Json/types/JsonError.md#jsonerror_kind) |
| `jsonerror_offset` (`JsonError::offset`) | `BytePositionInLine` 相当 | `usize` | 入力先頭からのバイトオフセットを取得します | [例](../../../examples/System.Text.Json/types/JsonError.md#jsonerror_offset) |
| `jsonerror_line` (`JsonError::line`) | `LineNumber`（1 始まり）相当 | `usize` | エラー発生行番号（1 始まり、未設定時は `0`）を取得します | [例](../../../examples/System.Text.Json/types/JsonError.md#jsonerror_line) |
| `jsonerror_column` (`JsonError::column`) | `BytePositionInLine` 相当 | `usize` | エラー発生列番号（1 始まり、未設定時は `0`）を取得します | [例](../../../examples/System.Text.Json/types/JsonError.md#jsonerror_column) |

## メソッド詳細

### jsonerror_new
[コード例を見る](../../../examples/System.Text.Json/types/JsonError.md#jsonerror_new)

```rust
pub const fn new(kind: JsonErrorKind, offset: usize, line: usize, column: usize) -> Self
```

エラー分類 `kind` と発生位置（`offset`, `line`, `column`）をすべて明示して `JsonError` を構築します。

* **引数：**
  * `kind: JsonErrorKind` — エラーの分類
  * `offset: usize` — 入力先頭からの UTF-8 バイト位置（0 始まり）
  * `line: usize` — 発生行番号（1 始まり、位置不明時は `0`）
  * `column: usize` — 発生列番号（1 始まり、位置不明時は `0`）
* **戻り値：** 構築された `JsonError`

### jsonerror_semantic
[コード例を見る](../../../examples/System.Text.Json/types/JsonError.md#jsonerror_semantic)

```rust
pub const fn semantic(kind: JsonErrorKind) -> Self
```

位置情報（`offset`, `line`, `column`）をすべて `0` に設定した意味的エラーとして `JsonError` を構築します。カスタム `JsonSerialize` / `JsonDeserialize` 実装内でのエラー生成に使用します。

* **引数：**
  * `kind: JsonErrorKind` — エラーの分類
* **戻り値：** 位置情報 `0, 0, 0` の `JsonError`

### jsonerror_type_mismatch
[コード例を見る](../../../examples/System.Text.Json/types/JsonError.md#jsonerror_type_mismatch)

```rust
pub const fn type_mismatch(expected: &'static str) -> Self
```

`JsonErrorKind::TypeMismatch { expected }` を保持する `JsonError` を生成するヘルパーコンストラクタです。

* **引数：**
  * `expected: &'static str` — 期待していた型名を表す静的文字列（例: `"object"`, `"string"`, `"u32"`）
* **戻り値：** `TypeMismatch` 種別の `JsonError`

### jsonerror_missing_field
[コード例を見る](../../../examples/System.Text.Json/types/JsonError.md#jsonerror_missing_field)

```rust
pub const fn missing_field(field: &'static str) -> Self
```

`JsonErrorKind::MissingField(field)` を保持する `JsonError` を生成するヘルパーコンストラクタです。

* **引数：**
  * `field: &'static str` — 見つからなかった必須フィールド名
* **戻り値：** `MissingField` 種別の `JsonError`

### jsonerror_invalid_value
[コード例を見る](../../../examples/System.Text.Json/types/JsonError.md#jsonerror_invalid_value)

```rust
pub const fn invalid_value(message: &'static str) -> Self
```

`JsonErrorKind::InvalidValue(message)` を保持する `JsonError` を生成するヘルパーコンストラクタです。

* **引数：**
  * `message: &'static str` — 値の検証失敗理由を説明する静的文字列
* **戻り値：** `InvalidValue` 種別の `JsonError`

### jsonerror_kind
[コード例を見る](../../../examples/System.Text.Json/types/JsonError.md#jsonerror_kind)

```rust
pub const fn kind(&self) -> &JsonErrorKind
```

エラーの具体的原因を表す [`JsonErrorKind`](#jsonerrorkind) への参照を返します。

* **引数：** なし
* **戻り値：** `&JsonErrorKind`

### jsonerror_offset
[コード例を見る](../../../examples/System.Text.Json/types/JsonError.md#jsonerror_offset)

```rust
pub const fn offset(&self) -> usize
```

構文解析時の入力先頭からのバイトオフセット（0 始まり）を返します。意味的エラーや位置未設定の場合は `0` を返します。

* **引数：** なし
* **戻り値：** UTF-8 バイトオフセット `usize`

### jsonerror_line
[コード例を見る](../../../examples/System.Text.Json/types/JsonError.md#jsonerror_line)

```rust
pub const fn line(&self) -> usize
```

エラーが発生した行番号（1 始まり）を返します。位置情報を持たない意味的エラーの場合は `0` を返します。`Display` 出力では `line() > 0` のときにのみ行・列情報が付記されます。

* **引数：** なし
* **戻り値：** 1 始まりの行番号（未設定時は `0`）

### jsonerror_column
[コード例を見る](../../../examples/System.Text.Json/types/JsonError.md#jsonerror_column)

```rust
pub const fn column(&self) -> usize
```

エラーが発生した列番号（1 始まり）を返します。位置情報を持たない意味的エラーの場合は `0` を返します。なお、[`JsonLinesReader`](../JsonLinesReader.md) が型変換エラーや I/O エラーへ行番号を付与した際、列番号が `0` であった場合は既定で `1` が設定されます。

* **引数：** なし
* **戻り値：** 1 始まりの列番号（未設定時は `0`）
