[仕様トップ](../index.md) > [System.Text.Json](./index.md) > JsonWriter ｜ [このクラスのコード例一覧へ](../../examples/System.Text.Json/JsonWriter.md)

# JsonWriter

中間 DOM（[`JsonValue`](./JsonValue.md)）を構築せずに、UTF-8 エンコードされた JSON テキストをメモリバッファへ直接逐次書き出しする低オーバーヘッドのライターです。カスタム型に対する [`JsonSerialize`](./types/JsonTraits.md) 実装や、構造化された JSON 出力のストリーミング生成に使用します。

* **名前空間：** `dotrs::System::Text::Json`（`dotrs::prelude::JsonWriter` でも再公開）
* **対応する .NET 11 型：** `System.Text.Json.Utf8JsonWriter`
* **必要な Cargo Feature：** `json`
* **導出トレイト：** なし

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点**
> * **内部 `String` バッファへの直接蓄積：** .NET の `Utf8JsonWriter` は外部の `IBufferWriter<byte>` や `Stream` へ書き込みますが、`dotrs` の `JsonWriter` は内部の `String` バッファ（初期容量 128 バイト）へ直接追記し、完了後に `as_str()` / `into_string()` / `into_bytes()` で結果を取り出します。`Stream` / `Write` / `AsyncWrite` への書き出しは [`JsonSerializer`](./JsonSerializer.md) を利用します。
> * **非有限浮動小数点数の厳格拒否（`JsonResult<()>` 返却）：** `write_f64` は `NaN` や `Infinity` / `-Infinity` を受け取った場合にパニックや非標準リテラル出力を行わず、[`JsonErrorKind::NonFiniteNumber`](./types/JsonError.md) を返します。また、整数値と同じ値の有限 `f64`（例: `3.0`）は `3.0` として出力されます。
> * **整形出力（`pretty` / `write_indented`）と空コンテナの 1 行維持：** `pretty` が有効な場合、ネスト 1 段につき半角スペース 2 つでインデントし、キーと値の間を `": "` とします。要素が 1 つもない空配列 `[]` および空オブジェクト `{}` は改行せず 1 行で出力されます。
> * **`ignore_null_fields` の組み込み統合：** [`JsonOptions`](./types/JsonOptions.md) の `ignore_null_fields` が `true` の場合、`write_object_field` は値の `is_json_null()` が `true`（`None` や `JsonValue::Null`）であるフィールドのキー・値・区切りカンマを一切書き込まずに出力対象から除外します。
> * **RFC 8259 文字列エスケープ：** `write_str` は `"`・`\`・`\b` (`0x08`)・`\f` (`0x0C`)・`\n`・`\r`・`\t` およびその他の ASCII 制御文字（`0x00..=0x1F`）を `\u00xx`（小文字 16 進数）へ自動エスケープします（`/` はエスケープせずそのまま出力します）。
> * **Panic-Free なスコープ終了：** `end_array` / `end_object` は内部スコープスタックが空の状態で呼ばれてもパニックせず、閉じ括弧 `]` / `}` を出力して処理を継続します。

## メソッド一覧

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `new` | `Utf8JsonWriter(..., JsonWriterOptions)` | `Self` | 整形有無を指定して新しいライターを生成します | [例](../../examples/System.Text.Json/JsonWriter.md#new) |
| `with_options` | `Utf8JsonWriter(..., JsonWriterOptions)` | `Self` | `JsonOptions` の設定を反映した新しいライターを生成します | [例](../../examples/System.Text.Json/JsonWriter.md#with_options) |
| `as_str` | 独自拡張 | `&str` | 現在までに書き込まれた JSON 文字列スライスを参照します | [例](../../examples/System.Text.Json/JsonWriter.md#as_str) |
| `into_string` | 独自拡張 | `String` | ライターを消費し、構築済み JSON 文字列を取り出します | [例](../../examples/System.Text.Json/JsonWriter.md#into_string) |
| `into_bytes` | 独自拡張 | `Vec<u8>` | ライターを消費し、UTF-8 バイト列として取り出します | [例](../../examples/System.Text.Json/JsonWriter.md#into_bytes) |
| `write_null` | `WriteNullValue` | `()` | JSON の `null` リテラルを書き込みます | [例](../../examples/System.Text.Json/JsonWriter.md#write_null) |
| `write_bool` | `WriteBooleanValue` | `()` | `true` または `false` リテラルを書き込みます | [例](../../examples/System.Text.Json/JsonWriter.md#write_bool) |
| `write_u64` | `WriteNumberValue(ulong)` | `()` | 64 ビット符号なし整数値を書き込みます | [例](../../examples/System.Text.Json/JsonWriter.md#write_u64) |
| `write_i64` | `WriteNumberValue(long)` | `()` | 64 ビット符号付き整数値を書き込みます | [例](../../examples/System.Text.Json/JsonWriter.md#write_i64) |
| `write_f64` | `WriteNumberValue(double)` | `JsonResult<()>` | 有限の 64 ビット浮動小数点数を書き込みます | [例](../../examples/System.Text.Json/JsonWriter.md#write_f64) |
| `write_number` | 独自拡張 | `()` | `JsonNumber` 値を精度を保ったまま書き込みます | [例](../../examples/System.Text.Json/JsonWriter.md#write_number) |
| `write_str` | `WriteStringValue` | `()` | 文字列を RFC 8259 準拠でエスケープし二重引用符付きで書き込みます | [例](../../examples/System.Text.Json/JsonWriter.md#write_str) |
| `begin_array` | `WriteStartArray` | `()` | JSON 配列の開始括弧 `[` を書き込み、配列スコープを開始します | [例](../../examples/System.Text.Json/JsonWriter.md#begin_array) |
| `write_array_element` | 独自拡張（シリアライズ統合） | `JsonResult<()>` | 配列要素の区切りカンマ・インデントを整えて値をシリアライズします | [例](../../examples/System.Text.Json/JsonWriter.md#write_array_element) |
| `end_array` | `WriteEndArray` | `()` | 配列スコープを終了し、閉じ括弧 `]` を書き込みます | [例](../../examples/System.Text.Json/JsonWriter.md#end_array) |
| `begin_object` | `WriteStartObject` | `()` | JSON オブジェクトの開始括弧 `{` を書き込み、スコープを開始します | [例](../../examples/System.Text.Json/JsonWriter.md#begin_object) |
| `write_object_field` | `WritePropertyName` + 値出力統合 | `JsonResult<()>` | オブジェクトのキーと値を区切り・インデント付きで書き込みます | [例](../../examples/System.Text.Json/JsonWriter.md#write_object_field) |
| `end_object` | `WriteEndObject` | `()` | オブジェクトスコープを終了し、閉じ括弧 `}` を書き込みます | [例](../../examples/System.Text.Json/JsonWriter.md#end_object) |

## メソッド詳細

### new
[コード例を見る](../../examples/System.Text.Json/JsonWriter.md#new)

```rust
pub fn new(pretty: bool) -> Self
```

整形出力の有無を指定して空の `JsonWriter` を生成します。`ignore_null_fields` は既定値 `false` で初期化され、内部バッファには初期容量 128 バイトが確保されます。

* **引数：**
  * `pretty: bool` — `true` の場合は改行と 2 スペースインデント付きの整形 JSON を出力、`false` の場合はコンパクト JSON を出力
* **戻り値：** 新しい `JsonWriter` インスタンス

### with_options
[コード例を見る](../../examples/System.Text.Json/JsonWriter.md#with_options)

```rust
pub fn with_options(options: &JsonOptions) -> Self
```

[`JsonOptions`](./types/JsonOptions.md) を参照して `JsonWriter` を生成します。`options.write_indented` と `options.ignore_null_fields` の双方の設定がライターへ反映されます。

* **引数：**
  * `options: &JsonOptions` — シリアライズ時の整形・`null` フィールド除外設定
* **戻り値：** 指定オプションを適用した `JsonWriter` インスタンス

### as_str
[コード例を見る](../../examples/System.Text.Json/JsonWriter.md#as_str)

```rust
pub fn as_str(&self) -> &str
```

現時点までに内部バッファへ書き込まれた UTF-8 JSON テキストへの文字列スライス参照を返します。所有権を移動させずに中間状態や完成結果を確認したい場合に使用します。

* **引数：** なし
* **戻り値：** 内部バッファ内容の `&str` 参照

### into_string
[コード例を見る](../../examples/System.Text.Json/JsonWriter.md#into_string)

```rust
pub fn into_string(self) -> String
```

`JsonWriter` を消費し、書き込まれた JSON テキストを格納した `String` を追加コピーなしで返します。

* **引数：** なし
* **戻り値：** 構築された JSON 文字列 `String`

### into_bytes
[コード例を見る](../../examples/System.Text.Json/JsonWriter.md#into_bytes)

```rust
pub fn into_bytes(self) -> Vec<u8>
```

`JsonWriter` を消費し、書き込まれた JSON テキストの UTF-8 バイト列 `Vec<u8>` を追加コピーなしで返します。ネットワーク送信やファイル書き込み向けのバイト列生成に有用です。

* **引数：** なし
* **戻り値：** 構築された JSON テキストの UTF-8 `Vec<u8>`

### write_null
[コード例を見る](../../examples/System.Text.Json/JsonWriter.md#write_null)

```rust
pub fn write_null(&mut self)
```

バッファ末尾へ JSON リテラル `null` をそのまま書き込みます。

* **引数：** なし
* **戻り値：** なし（`()`）

### write_bool
[コード例を見る](../../examples/System.Text.Json/JsonWriter.md#write_bool)

```rust
pub fn write_bool(&mut self, value: bool)
```

`value` に応じて JSON リテラル `true` または `false` を書き込みます。

* **引数：**
  * `value: bool` — 書き込む真偽値
* **戻り値：** なし（`()`）

### write_u64
[コード例を見る](../../examples/System.Text.Json/JsonWriter.md#write_u64)

```rust
pub fn write_u64(&mut self, value: u64)
```

64 ビット符号なし整数 `value` を 10 進数リテラルとして書き込みます。`u64::MAX`（`18446744073709551615`）まで精度損失なく出力されます。

* **引数：**
  * `value: u64` — 書き込む符号なし整数値
* **戻り値：** なし（`()`）

### write_i64
[コード例を見る](../../examples/System.Text.Json/JsonWriter.md#write_i64)

```rust
pub fn write_i64(&mut self, value: i64)
```

64 ビット符号付き整数 `value` を 10 進数リテラルとして書き込みます。`i64::MIN`（`-9223372036854775808`）から `i64::MAX` まで精度損失なく出力されます。

* **引数：**
  * `value: i64` — 書き込む符号付き整数値
* **戻り値：** なし（`()`）

### write_f64
[コード例を見る](../../examples/System.Text.Json/JsonWriter.md#write_f64)

```rust
pub fn write_f64(&mut self, value: f64) -> JsonResult<()>
```

64 ビット浮動小数点数 `value` を検証し、有限数であれば JSON 数値として書き込みます。整数と同値の有限数（例: `3.0`）は小数部 `.0` を維持した形式で出力されます。

* **引数：**
  * `value: f64` — 書き込む浮動小数点数
* **戻り値：** 書き込み成功時は `Ok(())`
* **エラー条件：**
  * `value` が `NaN`、`f64::INFINITY`、または `f64::NEG_INFINITY` の場合、`Err(JsonError)`（[`JsonErrorKind::NonFiniteNumber`](./types/JsonError.md)）を返します。

### write_number
[コード例を見る](../../examples/System.Text.Json/JsonWriter.md#write_number)

```rust
pub fn write_number(&mut self, value: &JsonNumber)
```

`JsonNumber` が保持する数値表現（`u64` / `i64` / 有限 `f64`）をそのまま JSON 数値リテラルとして書き込みます。`JsonNumber` は構築時に非有限数を排除しているため失敗しません。

* **引数：**
  * `value: &JsonNumber` — 書き込む JSON 数値
* **戻り値：** なし（`()`）

### write_str
[コード例を見る](../../examples/System.Text.Json/JsonWriter.md#write_str)

```rust
pub fn write_str(&mut self, value: &str)
```

文字列 `value` の前後に二重引用符 `"` を付与し、RFC 8259 に従って必要な文字をエスケープしながら書き込みます。

* **引数：**
  * `value: &str` — 書き込む UTF-8 文字列
* **戻り値：** なし（`()`）
* **境界挙動：**
  * `"` → `\"`、`\` → `\\`、`0x08` → `\b`、`0x0C` → `\f`、`\n` → `\n`、`\r` → `\r`、`\t` → `\t` に変換されます。
  * その他の制御文字（`0x00..=0x1F`）は `\u00xx`（小文字 16 進数 2 桁）へ変換されます。
  * スラッシュ `/` および非 ASCII UTF-8 文字（日本語や絵文字）はエスケープせず UTF-8 のまま出力されます。

### begin_array
[コード例を見る](../../examples/System.Text.Json/JsonWriter.md#begin_array)

```rust
pub fn begin_array(&mut self)
```

JSON 配列の開始記号 `[` を書き込み、新しい配列スコープを内部スタックへ積みます。続けて [`write_array_element`](#write_array_element) で各要素を出力し、最後に [`end_array`](#end_array) で閉じます。

* **引数：** なし
* **戻り値：** なし（`()`）

### write_array_element
[コード例を見る](../../examples/System.Text.Json/JsonWriter.md#write_array_element)

```rust
pub fn write_array_element<T: JsonSerialize + ?Sized>(&mut self, value: &T) -> JsonResult<()>
```

現在開いている配列スコープに対して 1 要素を書き込みます。2 番目以降の要素であれば先頭に `,` を挿入し、`pretty` が有効な場合は改行と現在深度に応じたインデント（`2 * depth` 個の空白）を出力したうえで、`value.serialize_json(self)` を呼び出します。

* **引数：**
  * `value: &T` — [`JsonSerialize`](./types/JsonTraits.md) を実装する任意の型（`?Sized` 対応）への参照
* **戻り値：** 要素のシリアライズ成功時は `Ok(())`
* **エラー条件：**
  * 要素または子要素の `serialize_json` がエラー（例: `NonFiniteNumber`）を返した場合、その `JsonError` をそのまま返します。
* **境界挙動：**
  * `ignore_null_fields` が `true` の場合でも、配列要素の `null` 値は JSON 配列のインデックス位置を保つため除外されず `null` として出力されます。

### end_array
[コード例を見る](../../examples/System.Text.Json/JsonWriter.md#end_array)

```rust
pub fn end_array(&mut self)
```

現在の配列スコープを終了し、閉じ括弧 `]` を書き込みます。`pretty` が有効かつ 1 つ以上の要素が書き込まれていた場合のみ、閉じ括弧の直前に改行と外側スコープのインデントを出力します。

* **引数：** なし
* **戻り値：** なし（`()`）
* **境界挙動：**
  * 要素が 0 個の配列では改行を挟まず `[]` となります。
  * スコープスタックが空の状態で呼び出されてもパニックせず `]` を書き込みます。

### begin_object
[コード例を見る](../../examples/System.Text.Json/JsonWriter.md#begin_object)

```rust
pub fn begin_object(&mut self)
```

JSON オブジェクトの開始記号 `{` を書き込み、新しいオブジェクトスコープを内部スタックへ積みます。続けて [`write_object_field`](#write_object_field) で各プロパティを出力し、最後に [`end_object`](#end_object) で閉じます。

* **引数：** なし
* **戻り値：** なし（`()`）

### write_object_field
[コード例を見る](../../examples/System.Text.Json/JsonWriter.md#write_object_field)

```rust
pub fn write_object_field<T: JsonSerialize + ?Sized>(
    &mut self,
    key: &str,
    value: &T,
) -> JsonResult<()>
```

現在開いているオブジェクトスコープに対して `key: value` フィールドを書き込みます。ライターの `ignore_null_fields` が `true` かつ `value.is_json_null()` が `true` の場合は何も書き込まず即座に `Ok(())` を返します。書き込む場合は 2 番目以降のフィールドであれば `,` を挿入し、`pretty` に応じた改行・インデントののち `key` をエスケープ出力し、`":"`（整形時は `": "`）に続けて `value.serialize_json(self)` を実行します。

* **引数：**
  * `key: &str` — オブジェクトのプロパティ名（自動で RFC 8259 エスケープされます）
  * `value: &T` — [`JsonSerialize`](./types/JsonTraits.md) を実装する値への参照
* **戻り値：** フィールドの書き込み成功または `ignore_null_fields` による除外時は `Ok(())`
* **エラー条件：**
  * `value.serialize_json` がエラーを返した場合、その `JsonError` を返します。

### end_object
[コード例を見る](../../examples/System.Text.Json/JsonWriter.md#end_object)

```rust
pub fn end_object(&mut self)
```

現在のオブジェクトスコープを終了し、閉じ括弧 `}` を書き込みます。`pretty` が有効かつ 1 つ以上のフィールドが書き込まれていた場合のみ、閉じ括弧の直前に改行と外側スコープのインデントを出力します。

* **引数：** なし
* **戻り値：** なし（`()`）
* **境界挙動：**
  * フィールドが 0 個のオブジェクトでは改行を挟まず `{}` となります。
  * スコープスタックが空の状態で呼び出されてもパニックせず `}` を書き込みます。
