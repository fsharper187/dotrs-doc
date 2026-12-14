[仕様トップ](../index.md) > [System.Text.Json](./index.md) > JsonSerializer ｜ [このクラスのコード例一覧へ](../../examples/System.Text.Json/JsonSerializer.md)

# JsonSerializer

Rust の型と JSON 表現（文字列・UTF-8 バイト列・同期/非同期ストリーム・NDJSON 行）の相互変換を統括するシリアライズ/デシリアライズ用エントリ型です。

* **名前空間：** `dotrs::System::Text::Json`（`dotrs::prelude::JsonSerializer` でも再公開）
* **対応する .NET 11 型：** `System.Text.Json.JsonSerializer`
* **必要な Cargo Feature：** `json`（デフォルト有効）

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点**
> * **トレイトベース変換（リフレクション・`TypeInfo` 廃止）：** .NET のような実行時リフレクションや `JsonTypeInfo` は使用せず、[`JsonSerialize`](./types/JsonTraits.md) および [`JsonDeserialize`](./types/JsonTraits.md) トレイトの静的ディスパッチで高速に直列化・復元を行います。ユーザー定義型には [`impl_json_struct!`](./JsonMacros.md#impl_json_struct) や [`impl_json_enum!`](./JsonMacros.md#impl_json_enum) を利用します。
> * **例外ではなく [`JsonResult<T>`](./types/JsonError.md) を返却：** 構文不正・非有限浮動小数点数（`NaN` / `Infinity`）・型不一致・必須キー欠落・I/O 失敗時はパニックや例外を起こさず、`Err(JsonError)` を返します。
> * **UTF-8 文字列と非同期命名規約：** .NET の `SerializeAsync` / `DeserializeAsync` に対して、同期/非同期を明確に区別するため `_async` 接尾辞（`serialize_to_writer_async` / `deserialize_from_reader_async` 等）を採用しています。
> * **NDJSON（JSON Lines）1 行書き込み API の内蔵：** .NET にはない独自機能として、`write_line` 系 4 メソッドを備え、`write_indented` を自動的に無効化したコンパクト JSON + `\n` を書き込めます。
> * **`deserialize_from_reader` と UTF-8 BOM の扱い：** `deserialize_from_reader_with_options` および非同期版（`deserialize_from_reader_async` / `deserialize_from_reader_with_options_async`）は先頭の UTF-8 BOM (`\u{FEFF}`) を自動除去してから解析しますが、`deserialize_from_reader` は入力文字列をそのまま `deserialize` へ渡します。

## 組み込み対応型（標準トレイト実装一覧）

[`JsonSerialize`](./types/JsonTraits.md) / [`JsonDeserialize`](./types/JsonTraits.md) が標準で実装されている型は以下の通りです。

| 分類 | 対応型 | `JsonSerialize` | `JsonDeserialize` | JSON 表現と境界挙動 |
| :--- | :--- | :---: | :---: | :--- |
| 参照・スマートポインタ | `&T` (`?Sized`) | ○ | − | 委譲して直列化 |
| 参照・スマートポインタ | `Box<T>`, `Arc<T>` | ○ | ○ | 内部型 `T` を透過的に直列化・復元（`Option` 時の `is_json_null` も委譲） |
| 動的 JSON 型 | [`JsonValue`](./JsonValue.md), [`JsonObject`](./JsonObject.md), [`JsonNumber`](./types/JsonNumber.md) | ○ | ○ | JSON 値・オブジェクト・数値としてそのまま相互変換 |
| 真偽・文字 | `bool`, `char` | ○ | ○ | `char` は 1 文字の JSON 文字列。空文字・2 文字以上は `InvalidValue` |
| 符号付き整数 | `i8`, `i16`, `i32`, `i64`, `isize` | ○ | ○ | 復元時は `as_i64` + `try_from` で範囲検査（小数・範囲外はエラー） |
| 符号なし整数 | `u8`, `u16`, `u32`, `u64`, `usize` | ○ | ○ | 復元時は `as_u64` + `try_from` で範囲検査（負数・小数・範囲外はエラー） |
| 浮動小数点数 | `f32`, `f64` | ○ | ○ | `NaN` / `Infinity` 直列化は `NonFiniteNumber`、`f32` 復元時のオーバーフローは `InvalidValue` |
| 文字列 | `str` | ○ | − | UTF-8 JSON 文字列としてエスケープ書き出し |
| 文字列 | `String` | ○ | ○ | UTF-8 JSON 文字列 |
| 識別子・日時・期間 | `Guid`, `UtcDateTime`, `DateOnly`, `TimeOnly`, `OffsetDateTime`, `TimeSpan` | ○ | ○ | ハイフン付き GUID / ISO 8601 / `TimeSpan` 文字列表現 |
| 日本時間 | `JstDateTime` | ○ | ○ | 直列化は ISO 8601、復元は ISO 8601 とローカル表記（`"YYYY-MM-DD HH:MM:SS"`）を受理 |
| バージョン・パス | `Version`, `SemVer`, `PathBuf` | ○ | ○ | 文字列表現（`Path<'_>` は `JsonSerialize` のみ実装） |
| Nullable | `Option<T>` | ○ | ○ | `None` は `null`。オブジェクト内のキー不在時は `missing_field_value()` により `Ok(None)` として復元 |
| 配列・集合 | `[T]`, `[T; N]` | ○ | − | JSON 配列として書き出し |
| 配列・集合 | `Vec<T>`, `VecDeque<T>`, `HashSet<T>`, `BTreeSet<T>` | ○ | ○ | JSON 配列として相互変換 |
| 連想配列 | `Dictionary<String, V>`, `BTreeMap<String, V>`, `OrderedDictionary<String, V>` | ○ | ○ | JSON オブジェクトとして相互変換（`OrderedDictionary` は挿入順序を保持） |
| 固定長タプル | `(A, B)`, `(A, B, C)`, `(A, B, C, D)` | ○ | ○ | 要素数一致を検証する固定長 JSON 配列（要素数不一致は `InvalidValue`） |

## メソッド一覧

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `serialize` | `JsonSerializer.Serialize<T>(T)` | `JsonResult<String>` | 既定設定（コンパクト）で JSON 文字列へ直列化します | [例](../../examples/System.Text.Json/JsonSerializer.md#serialize) |
| `serialize_pretty` | `JsonSerializer.Serialize<T>(T, WriteIndented)` | `JsonResult<String>` | 2 スペースインデント付きで整形 JSON 文字列へ直列化します | [例](../../examples/System.Text.Json/JsonSerializer.md#serialize_pretty) |
| `serialize_with_options` | `JsonSerializer.Serialize<T>(T, JsonSerializerOptions)` | `JsonResult<String>` | 指定した [`JsonOptions`](./types/JsonOptions.md) で JSON 文字列へ直列化します | [例](../../examples/System.Text.Json/JsonSerializer.md#serialize_with_options) |
| `serialize_to_vec` | `JsonSerializer.SerializeToUtf8Bytes<T>(T)` | `JsonResult<Vec<u8>>` | 既定設定で UTF-8 バイト列へ直列化します | [例](../../examples/System.Text.Json/JsonSerializer.md#serialize_to_vec) |
| `serialize_to_writer` | `JsonSerializer.Serialize<T>(Stream, T)` | `JsonResult<()>` | 同期ライター `W: Write` へ直列化してフラッシュします | [例](../../examples/System.Text.Json/JsonSerializer.md#serialize_to_writer) |
| `serialize_to_writer_with_options` | `JsonSerializer.Serialize<T>(Stream, T, Options)` | `JsonResult<()>` | オプション付きで同期ライター `W: Write` へ書き出します | [例](../../examples/System.Text.Json/JsonSerializer.md#serialize_to_writer_with_options) |
| `serialize_to_writer_async` | `JsonSerializer.SerializeAsync<T>(Stream, T)` | `JsonResult<()>` | 非同期ライター `W: AsyncWrite` へ直列化してフラッシュします | [例](../../examples/System.Text.Json/JsonSerializer.md#serialize_to_writer_async) |
| `serialize_to_writer_with_options_async` | `JsonSerializer.SerializeAsync<T>(Stream, T, Options)` | `JsonResult<()>` | オプション付きで非同期ライター `W: AsyncWrite` へ書き出します | [例](../../examples/System.Text.Json/JsonSerializer.md#serialize_to_writer_with_options_async) |
| `deserialize` | `JsonSerializer.Deserialize<T>(string)` | `JsonResult<T>` | RFC 8259 準拠の JSON 文字列から型 `T` を復元します | [例](../../examples/System.Text.Json/JsonSerializer.md#deserialize) |
| `deserialize_with_options` | `JsonSerializer.Deserialize<T>(string, Options)` | `JsonResult<T>` | 指定した [`JsonOptions`](./types/JsonOptions.md) で JSON 文字列から型 `T` を復元します | [例](../../examples/System.Text.Json/JsonSerializer.md#deserialize_with_options) |
| `deserialize_bytes` | `JsonSerializer.Deserialize<T>(ReadOnlySpan<byte>)` | `JsonResult<T>` | UTF-8 バイトスライスから型 `T` を復元します | [例](../../examples/System.Text.Json/JsonSerializer.md#deserialize_bytes) |
| `deserialize_from_reader` | `JsonSerializer.Deserialize<T>(Stream)` | `JsonResult<T>` | 同期リーダー `R: Read` を終端まで読み取り型 `T` を復元します | [例](../../examples/System.Text.Json/JsonSerializer.md#deserialize_from_reader) |
| `deserialize_from_reader_with_options` | `JsonSerializer.Deserialize<T>(Stream, Options)` | `JsonResult<T>` | BOM 除去とオプション指定付きで同期リーダーから復元します | [例](../../examples/System.Text.Json/JsonSerializer.md#deserialize_from_reader_with_options) |
| `deserialize_from_reader_async` | `JsonSerializer.DeserializeAsync<T>(Stream)` | `JsonResult<T>` | BOM 除去付きで非同期リーダー `R: AsyncRead` から復元します | [例](../../examples/System.Text.Json/JsonSerializer.md#deserialize_from_reader_async) |
| `deserialize_from_reader_with_options_async` | `JsonSerializer.DeserializeAsync<T>(Stream, Options)` | `JsonResult<T>` | BOM 除去とオプション指定付きで非同期リーダーから復元します | [例](../../examples/System.Text.Json/JsonSerializer.md#deserialize_from_reader_with_options_async) |
| `write_line` | 独自拡張 | `JsonResult<()>` | NDJSON として 1 行のコンパクト JSON + `\n` を同期書き出しします | [例](../../examples/System.Text.Json/JsonSerializer.md#write_line) |
| `write_line_with_options` | 独自拡張 | `JsonResult<()>` | オプション付きで NDJSON 1 行を同期書き出しします（改行出力を強制抑制） | [例](../../examples/System.Text.Json/JsonSerializer.md#write_line_with_options) |
| `write_line_async` | 独自拡張 | `JsonResult<()>` | NDJSON として 1 行のコンパクト JSON + `\n` を非同期書き出しします | [例](../../examples/System.Text.Json/JsonSerializer.md#write_line_async) |
| `write_line_with_options_async` | 独自拡張 | `JsonResult<()>` | オプション付きで NDJSON 1 行を非同期書き出しします（改行出力を強制抑制） | [例](../../examples/System.Text.Json/JsonSerializer.md#write_line_with_options_async) |

## メソッド詳細

### serialize
[コード例を見る](../../examples/System.Text.Json/JsonSerializer.md#serialize)

```rust
pub fn serialize<T: JsonSerialize + ?Sized>(value: &T) -> JsonResult<String>
```

既定の [`JsonOptions::new()`](./types/JsonOptions.md) を使用し、余分な空白・改行を含めない最小サイズの JSON 文字列へシリアライズします。

* **引数：**
  * `value: &T` — [`JsonSerialize`](./types/JsonTraits.md) を実装したシリアライズ対象の値
* **戻り値：** JSON 文字列を格納した `Ok(String)`
* **エラー条件：** `NaN` や `Infinity` 等の非有限浮動小数点数が含まれる場合などに `Err(JsonError)`（[`JsonErrorKind::NonFiniteNumber`](./types/JsonError.md)）を返します

### serialize_pretty
[コード例を見る](../../examples/System.Text.Json/JsonSerializer.md#serialize_pretty)

```rust
pub fn serialize_pretty<T: JsonSerialize + ?Sized>(value: &T) -> JsonResult<String>
```

[`JsonOptions::pretty()`](./types/JsonOptions.md)（2 スペースインデント＋改行有効）を使用して、人間が読みやすい整形済み JSON 文字列へシリアライズします。

* **引数：**
  * `value: &T` — [`JsonSerialize`](./types/JsonTraits.md) を実装したシリアライズ対象の値
* **戻り値：** 整形済み JSON 文字列を格納した `Ok(String)`
* **エラー条件：** 非有限浮動小数点数が含まれる場合などに `Err(JsonError)` を返します

### serialize_with_options
[コード例を見る](../../examples/System.Text.Json/JsonSerializer.md#serialize_with_options)

```rust
pub fn serialize_with_options<T: JsonSerialize + ?Sized>(
    value: &T,
    options: &JsonOptions,
) -> JsonResult<String>
```

指定した [`JsonOptions`](./types/JsonOptions.md) に従って値を JSON 文字列へシリアライズします。`write_indented` による整形出力や、`ignore_null_fields` によるオブジェクト内の `null` 値フィールド除外を制御できます。

* **引数：**
  * `value: &T` — シリアライズ対象の値
  * `options: &JsonOptions` — 出力形式や `null` フィールド除外を制御する設定
* **戻り値：** 生成された JSON 文字列の `Ok(String)`
* **エラー条件：** 値のシリアライズ処理がエラーを返した場合に `Err(JsonError)` を返します

### serialize_to_vec
[コード例を見る](../../examples/System.Text.Json/JsonSerializer.md#serialize_to_vec)

```rust
pub fn serialize_to_vec<T: JsonSerialize + ?Sized>(value: &T) -> JsonResult<Vec<u8>>
```

既定の [`JsonOptions::new()`](./types/JsonOptions.md) を使用し、コンパクトな UTF-8 JSON バイト列（`Vec<u8>`）へ直接シリアライズします。HTTP ボディやネットワーク送信バッファ構築に適しています。

* **引数：**
  * `value: &T` — シリアライズ対象の値
* **戻り値：** UTF-8 エンコードされた JSON バイト列の `Ok(Vec<u8>)`
* **エラー条件：** 非有限浮動小数点数が含まれる場合などに `Err(JsonError)` を返します

### serialize_to_writer
[コード例を見る](../../examples/System.Text.Json/JsonSerializer.md#serialize_to_writer)

```rust
pub fn serialize_to_writer<T: JsonSerialize + ?Sized, W: Write>(
    out: &mut W,
    value: &T,
) -> JsonResult<()>
```

既定設定で `value` を UTF-8 JSON バイト列へ変換し、同期ライター `out` へ全量書き込んだあと `flush()` を実行します。

* **引数：**
  * `out: &mut W` — `dotrs::System::IO::Write` を実装した出力先ストリーム
  * `value: &T` — シリアライズ対象の値
* **戻り値：** 書き込み・フラッシュ成功時に `Ok(())`
* **エラー条件：** シリアライズ失敗時またはストリームの `write_all` / `flush` 失敗時（[`JsonErrorKind::Io`](./types/JsonError.md)）に `Err(JsonError)` を返します

### serialize_to_writer_with_options
[コード例を見る](../../examples/System.Text.Json/JsonSerializer.md#serialize_to_writer_with_options)

```rust
pub fn serialize_to_writer_with_options<T: JsonSerialize + ?Sized, W: Write>(
    out: &mut W,
    value: &T,
    options: &JsonOptions,
) -> JsonResult<()>
```

指定した [`JsonOptions`](./types/JsonOptions.md) を適用して `value` を JSON 化し、同期ライター `out` へ全量書き込んで `flush()` を実行します。

* **引数：**
  * `out: &mut W` — 出力先の同期ライター
  * `value: &T` — シリアライズ対象の値
  * `options: &JsonOptions` — シリアライズ設定
* **戻り値：** 成功時に `Ok(())`
* **エラー条件：** シリアライズ失敗時または `Write` I/O エラー時に `Err(JsonError)` を返します

### serialize_to_writer_async
[コード例を見る](../../examples/System.Text.Json/JsonSerializer.md#serialize_to_writer_async)

```rust
pub async fn serialize_to_writer_async<T: JsonSerialize + ?Sized, W: AsyncWrite>(
    out: &mut W,
    value: &T,
) -> JsonResult<()>
```

既定設定で `value` をシリアライズし、非同期ライター `out` へ `write_all_async` と `flush_async` を実行します。内部的には `serialize_to_writer_with_options_async` へ委譲します。

* **引数：**
  * `out: &mut W` — `dotrs::System::IO::AsyncWrite` を実装した非同期出力先
  * `value: &T` — シリアライズ対象の値
* **戻り値：** 成功時に `Ok(())`
* **エラー条件：** シリアライズ失敗時または非同期書き込み・フラッシュ失敗時に `Err(JsonError)` を返します

### serialize_to_writer_with_options_async
[コード例を見る](../../examples/System.Text.Json/JsonSerializer.md#serialize_to_writer_with_options_async)

```rust
pub async fn serialize_to_writer_with_options_async<T: JsonSerialize + ?Sized, W: AsyncWrite>(
    out: &mut W,
    value: &T,
    options: &JsonOptions,
) -> JsonResult<()>
```

指定した [`JsonOptions`](./types/JsonOptions.md) を適用して `value` を JSON バイト列化し、非同期ライター `out` へ `write_all_async` および `flush_async` で書き出します。

* **引数：**
  * `out: &mut W` — 非同期出力先ストリーム
  * `value: &T` — シリアライズ対象の値
  * `options: &JsonOptions` — シリアライズ設定
* **戻り値：** 成功時に `Ok(())`
* **エラー条件：** シリアライズ失敗時または非同期 I/O 失敗時に `Err(JsonError)` を返します

### deserialize
[コード例を見る](../../examples/System.Text.Json/JsonSerializer.md#deserialize)

```rust
pub fn deserialize<T: JsonDeserialize>(json: &str) -> JsonResult<T>
```

RFC 8259 準拠の厳格設定（[`JsonOptions::new()`](./types/JsonOptions.md)）で JSON 文字列 `json` を解析し、型 `T` の値を復元します。

* **引数：**
  * `json: &str` — 解析対象の JSON 文字列
* **戻り値：** 復元された値 `Ok(T)`
* **エラー条件：** 構文エラー（行・列番号付き）、型不一致（`TypeMismatch`）、必須キー欠落（`MissingField`）、値範囲エラー（`InvalidValue`）発生時に `Err(JsonError)` を返します

### deserialize_with_options
[コード例を見る](../../examples/System.Text.Json/JsonSerializer.md#deserialize_with_options)

```rust
pub fn deserialize_with_options<T: JsonDeserialize>(
    json: &str,
    options: &JsonOptions,
) -> JsonResult<T>
```

指定した [`JsonOptions`](./types/JsonOptions.md) を使用して JSON 文字列 `json` を解析し、型 `T` を復元します。コメントや末尾カンマの許可（JSONC）、最大ネスト深さ変更、大文字小文字を区別しないプロパティ・列挙型バリアント検索（`property_name_case_insensitive`）を有効化できます。

* **引数：**
  * `json: &str` — 解析対象の JSON / JSONC 文字列
  * `options: &JsonOptions` — 解析および変換のオプション
* **戻り値：** 復元された値 `Ok(T)`
* **エラー条件：** 構文エラー・ネスト超過・型不一致・必須キー欠落・値検証エラー発生時に `Err(JsonError)` を返します

### deserialize_bytes
[コード例を見る](../../examples/System.Text.Json/JsonSerializer.md#deserialize_bytes)

```rust
pub fn deserialize_bytes<T: JsonDeserialize>(utf8_json: &[u8]) -> JsonResult<T>
```

UTF-8 バイトスライス `utf8_json` を UTF-8 検証した上で [`JsonValue::parse_bytes`](./JsonValue.md#parse_bytes) で解析し、型 `T` を復元します。

* **引数：**
  * `utf8_json: &[u8]` — UTF-8 エンコードされた JSON バイト列
* **戻り値：** 復元された値 `Ok(T)`
* **エラー条件：** 不正な UTF-8 バイト列の場合は [`JsonErrorKind::InvalidUtf8`](./types/JsonError.md)、その他の構文・変換失敗時は対応する `Err(JsonError)` を返します

### deserialize_from_reader
[コード例を見る](../../examples/System.Text.Json/JsonSerializer.md#deserialize_from_reader)

```rust
pub fn deserialize_from_reader<T: JsonDeserialize, R: Read>(reader: &mut R) -> JsonResult<T>
```

同期リーダー `reader` を終端まで文字列として読み取り（`read_to_string`）、既定オプションでデシリアライズします。

* **引数：**
  * `reader: &mut R` — `dotrs::System::IO::Read` を実装した入力ストリーム
* **戻り値：** 復元された値 `Ok(T)`
* **エラー条件：** 読み取り I/O エラー（非 UTF-8 を含む）または JSON 解析・変換エラー時に `Err(JsonError)` を返します
* **境界挙動：** 本メソッドは先頭の UTF-8 BOM を除去しません。BOM を含む可能性があるストリームには [`deserialize_from_reader_with_options`](#deserialize_from_reader_with_options) を使用してください

### deserialize_from_reader_with_options
[コード例を見る](../../examples/System.Text.Json/JsonSerializer.md#deserialize_from_reader_with_options)

```rust
pub fn deserialize_from_reader_with_options<T: JsonDeserialize, R: Read>(
    reader: &mut R,
    options: &JsonOptions,
) -> JsonResult<T>
```

同期リーダー `reader` を終端まで読み取り、先頭の UTF-8 BOM (`\u{FEFF}`) が存在すれば除去した上で、指定した `options` に従って型 `T` を復元します。

* **引数：**
  * `reader: &mut R` — 入力ストリーム
  * `options: &JsonOptions` — 解析および変換のオプション
* **戻り値：** 復元された値 `Ok(T)`
* **エラー条件：** 読み取り I/O エラーまたは JSON 解析・変換エラー時に `Err(JsonError)` を返します

### deserialize_from_reader_async
[コード例を見る](../../examples/System.Text.Json/JsonSerializer.md#deserialize_from_reader_async)

```rust
pub async fn deserialize_from_reader_async<T: JsonDeserialize, R: AsyncRead>(
    reader: &mut R,
) -> JsonResult<T>
```

非同期リーダー `reader` を終端まで読み取り（`read_to_string_async`）、先頭の UTF-8 BOM を除去した上で既定オプションにより型 `T` を復元します。

* **引数：**
  * `reader: &mut R` — `dotrs::System::IO::AsyncRead` を実装した非同期入力ストリーム
* **戻り値：** 復元された値 `Ok(T)`
* **エラー条件：** 非同期 I/O エラーまたは JSON 解析・変換エラー時に `Err(JsonError)` を返します

### deserialize_from_reader_with_options_async
[コード例を見る](../../examples/System.Text.Json/JsonSerializer.md#deserialize_from_reader_with_options_async)

```rust
pub async fn deserialize_from_reader_with_options_async<T: JsonDeserialize, R: AsyncRead>(
    reader: &mut R,
    options: &JsonOptions,
) -> JsonResult<T>
```

非同期リーダー `reader` を終端まで読み取り、先頭の UTF-8 BOM を除去した上で指定した `options` に従って型 `T` を復元します。

* **引数：**
  * `reader: &mut R` — 非同期入力ストリーム
  * `options: &JsonOptions` — 解析および変換のオプション
* **戻り値：** 復元された値 `Ok(T)`
* **エラー条件：** 非同期 I/O エラーまたは JSON 解析・変換エラー時に `Err(JsonError)` を返します

### write_line
[コード例を見る](../../examples/System.Text.Json/JsonSerializer.md#write_line)

```rust
pub fn write_line<T: JsonSerialize + ?Sized, W: Write>(
    out: &mut W,
    value: &T,
) -> JsonResult<()>
```

NDJSON / JSON Lines 形式の 1 レコードとして、`value` を改行なしのコンパクト JSON へ変換して末尾に `\n` を付与し、同期ライター `out` へ書き込み・フラッシュします。書き出したレコードは [`JsonLinesReader`](./JsonLinesReader.md) で逐次読み取りできます。

* **引数：**
  * `out: &mut W` — 出力先の同期ライター
  * `value: &T` — 1 行として書き出す値
* **戻り値：** 成功時に `Ok(())`
* **エラー条件：** シリアライズ失敗時または書き込み・フラッシュ失敗時に `Err(JsonError)` を返します

### write_line_with_options
[コード例を見る](../../examples/System.Text.Json/JsonSerializer.md#write_line_with_options)

```rust
pub fn write_line_with_options<T: JsonSerialize + ?Sized, W: Write>(
    out: &mut W,
    value: &T,
    options: &JsonOptions,
) -> JsonResult<()>
```

指定した `options`（例：`ignore_null_fields`）を適用しつつ、NDJSON 形式の 1 行規約を保つため `write_indented` を強制的に `false` に上書きした上でコンパクト JSON + `\n` を同期ライター `out` へ書き込みます。

* **引数：**
  * `out: &mut W` — 出力先の同期ライター
  * `value: &T` — 1 行として書き出す値
  * `options: &JsonOptions` — シリアライズオプション（`write_indented` は常に無視され `false` として扱われます）
* **戻り値：** 成功時に `Ok(())`
* **エラー条件：** シリアライズ失敗時または書き込み・フラッシュ失敗時に `Err(JsonError)` を返します

### write_line_async
[コード例を見る](../../examples/System.Text.Json/JsonSerializer.md#write_line_async)

```rust
pub async fn write_line_async<T: JsonSerialize + ?Sized, W: AsyncWrite>(
    out: &mut W,
    value: &T,
) -> JsonResult<()>
```

NDJSON / JSON Lines 形式の 1 レコードとして、コンパクト JSON + `\n` を非同期ライター `out` へ書き込み・フラッシュします。

* **引数：**
  * `out: &mut W` — 出力先の非同期ライター
  * `value: &T` — 1 行として書き出す値
* **戻り値：** 成功時に `Ok(())`
* **エラー条件：** シリアライズ失敗時または非同期書き込み・フラッシュ失敗時に `Err(JsonError)` を返します

### write_line_with_options_async
[コード例を見る](../../examples/System.Text.Json/JsonSerializer.md#write_line_with_options_async)

```rust
pub async fn write_line_with_options_async<T: JsonSerialize + ?Sized, W: AsyncWrite>(
    out: &mut W,
    value: &T,
    options: &JsonOptions,
) -> JsonResult<()>
```

`options.write_indented` を強制的に `false` に設定しつつ、その他のオプション（`ignore_null_fields` 等）を反映した 1 行の JSON + `\n` を非同期ライター `out` へ書き込み・フラッシュします。

* **引数：**
  * `out: &mut W` — 出力先の非同期ライター
  * `value: &T` — 1 行として書き出す値
  * `options: &JsonOptions` — シリアライズオプション（`write_indented` は常に `false` 扱い）
* **戻り値：** 成功時に `Ok(())`
* **エラー条件：** シリアライズ失敗時または非同期書き込み・フラッシュ失敗時に `Err(JsonError)` を返します

---

## フィールド抽出ヘルパー関数

`dotrs::System::Text::Json` 名前空間では、手動で [`JsonDeserialize`](./types/JsonTraits.md) を実装する際や [`impl_json_struct!`](./JsonMacros.md#impl_json_struct) マクロの展開先から利用されるオブジェクトフィールド抽出関数も公開しています。

| 関数 | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- |
| `extract_object_field` | `JsonResult<T>` | 既定オプションで [`JsonObject`](./JsonObject.md) から必須フィールドを抽出・変換します | [例](../../examples/System.Text.Json/JsonSerializer.md#extract_object_field) |
| `extract_object_field_with_options` | `JsonResult<T>` | `options` を考慮して [`JsonObject`](./JsonObject.md) からフィールドを抽出・変換します | [例](../../examples/System.Text.Json/JsonSerializer.md#extract_object_field_with_options) |
| `extract_object_field_or_else` | `JsonResult<T>` | キー不在時に `default_fn` の既定値を返してフィールドを抽出・変換します | [例](../../examples/System.Text.Json/JsonSerializer.md#extract_object_field_or_else) |

### extract_object_field
[コード例を見る](../../examples/System.Text.Json/JsonSerializer.md#extract_object_field)

```rust
pub fn extract_object_field<T: JsonDeserialize>(
    obj: &JsonObject,
    field: &'static str,
) -> JsonResult<T>
```

既定の [`JsonOptions::new()`](./types/JsonOptions.md) を用いて `extract_object_field_with_options` を呼び出し、`obj` から指定キー `field` を取り出して型 `T` へデシリアライズします。

* **引数：**
  * `obj: &JsonObject` — 抽出元の JSON オブジェクト
  * `field: &'static str` — 検索するプロパティ名
* **戻り値：** 抽出・変換された値 `Ok(T)`
* **エラー条件：** キーが存在せず `T::missing_field_value()` も `None`（`Option<T>` 以外の必須型）である場合は [`JsonErrorKind::MissingField`](./types/JsonError.md) を返します

### extract_object_field_with_options
[コード例を見る](../../examples/System.Text.Json/JsonSerializer.md#extract_object_field_with_options)

```rust
pub fn extract_object_field_with_options<T: JsonDeserialize>(
    obj: &JsonObject,
    field: &'static str,
    options: &JsonOptions,
) -> JsonResult<T>
```

`options.property_name_case_insensitive` が `true` の場合は完全一致（`obj.get`）を優先し、見つからない場合に ASCII 大文字小文字無視（`obj.get_ignore_case`）で検索して、見つかった値を `T::from_json_value_with_options` で変換します。

* **引数：**
  * `obj: &JsonObject` — 抽出元の JSON オブジェクト
  * `field: &'static str` — 検索するプロパティ名
  * `options: &JsonOptions` — 大文字小文字無視やネストされた変換へ引き継ぐ設定
* **戻り値：** 抽出・変換された値 `Ok(T)`（キー不在かつ `T::missing_field_value()` が `Some(v)` の場合は `Ok(v)`）
* **エラー条件：** キー不在かつ `T::missing_field_value()` が `None` の場合は `MissingField(field)`、値の型不一致時は変換元の `Err(JsonError)` を返します

### extract_object_field_or_else
[コード例を見る](../../examples/System.Text.Json/JsonSerializer.md#extract_object_field_or_else)

```rust
pub fn extract_object_field_or_else<T: JsonDeserialize, F: FnOnce() -> T>(
    obj: &JsonObject,
    field: &'static str,
    options: &JsonOptions,
    default_fn: F,
) -> JsonResult<T>
```

`options` を考慮して `obj` から `field` を検索し、存在すれば `T::from_json_value_with_options` で変換します。キーが存在しない場合は `MissingField` エラーにせず、`default_fn()` を評価して `Ok(default_fn())` を返します。

* **引数：**
  * `obj: &JsonObject` — 抽出元の JSON オブジェクト
  * `field: &'static str` — 検索するプロパティ名
  * `options: &JsonOptions` — 検索および変換時の設定
  * `default_fn: F` — キー不在時に既定値を生成するクロージャ
* **戻り値：** 変換結果または `default_fn()` の値を包んだ `Ok(T)`
* **エラー条件：** キーは存在するが値から型 `T` への変換に失敗した場合に `Err(JsonError)` を返します
