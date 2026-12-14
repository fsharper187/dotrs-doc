[仕様トップ](../../index.md) > [System.Text.Json](../index.md) > JsonOptions ｜ [この型のコード例一覧へ](../../../examples/System.Text.Json/types/JsonOptions.md)

# JsonOptions

JSON の構文解析・シリアライズ・デシリアライズおよびストリーミング読み書きの振る舞いを制御する設定構造体です。[`JsonSerializer`](../JsonSerializer.md)・[`JsonValue`](../JsonValue.md)・[`JsonWriter`](../JsonWriter.md)・[`JsonLinesReader`](../JsonLinesReader.md) のオプション付き API に渡して使用します。

* **名前空間：** `dotrs::System::Text::Json`（`dotrs::prelude::JsonOptions` でも再公開）
* **対応する .NET 11 型：** `System.Text.Json.JsonSerializerOptions`（`JsonDocumentOptions` / `JsonWriterOptions` の主要設定を統合）
* **必要な Cargo Feature：** `json`
* **導出・実装トレイト：** `Clone`, `Copy`, `Debug`, `Default`

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点**
> * **ヒープ確保なしの `Copy` 値型＆全メソッド `const fn`：** .NET の `JsonSerializerOptions` は参照型クラスで、一度利用すると変更不可（frozen）になる可変インスタンスですが、`dotrs` の `JsonOptions` は `Copy` を実装した軽量な値型構造体です。すべてのコンストラクタおよび `with_*` ビルダーメソッドが `const fn` のため、`const` 定数としてコンパイル時に設定を構築できます。
> * **単一構造体への設定統合：** .NET では `JsonSerializerOptions`・`JsonDocumentOptions`・`JsonWriterOptions` に分離していた設定項目（インデント、JSONC コメント、末尾カンマ、ネスト深さ上限、大文字・小文字無視、`null` フィールド除外）を `JsonOptions` 1 つに統合しています。
> * **`max_depth` の `0` 指定の扱い：** .NET では `MaxDepth = 0` が「既定値 64 を意味する」特殊値ですが、`dotrs` では `max_depth` に設定された数値そのものが最大ネスト深さとして使用されます（既定は `64`、`0` を設定すると任意の配列・オブジェクト開始時点で即座に [`JsonErrorKind::MaxDepthExceeded`](./JsonError.md) になります）。
> * **公開フィールドとビルダーの両立：** すべてのフィールドが `pub` として公開されているため、構造体リテラル構文や直接代入による書き換えと、`with_*` ビルダーチェーンの双方を使い分けられます。

## フィールド一覧

| フィールド | 型 | 既定値 | 対応する .NET 11 プロパティ | 説明 |
| :--- | :--- | :--- | :--- | :--- |
| `write_indented` | `bool` | `false` | `WriteIndented` | `true` の場合、改行と半角スペース 2 つ単位のインデント付きで整形出力します |
| `allow_trailing_commas` | `bool` | `false` | `AllowTrailingCommas` | `true` の場合、配列・オブジェクト末尾の余分なカンマ（JSONC 形式）を許容します |
| `allow_comments` | `bool` | `false` | `ReadCommentHandling = Skip` | `true` の場合、`//` 単一行コメントおよび `/* ... */` ブロックコメントを読み飛ばします |
| `max_depth` | `usize` | `64` | `MaxDepth` | 構文解析時に許容する最大ネスト深さ（配列・オブジェクトの階層数）です |
| `property_name_case_insensitive` | `bool` | `false` | `PropertyNameCaseInsensitive` | `true` の場合、構造体プロパティ名と `impl_json_enum!` 文字列を ASCII 大文字・小文字無視で照合します |
| `ignore_null_fields` | `bool` | `false` | `DefaultIgnoreCondition = WhenWritingNull` | `true` の場合、シリアライズ時に `is_json_null()` が `true` のオブジェクトフィールドを出力から除外します |

## メソッド一覧

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `new` | `new JsonSerializerOptions()` | `Self` | 既定設定（RFC 8259 厳格準拠）の `JsonOptions` を生成します | [例](../../../examples/System.Text.Json/types/JsonOptions.md#new) |
| `pretty` | `new JsonSerializerOptions { WriteIndented = true }` | `Self` | `write_indented = true` を有効にした設定を生成します | [例](../../../examples/System.Text.Json/types/JsonOptions.md#pretty) |
| `with_write_indented` | `WriteIndented` 設定 | `Self` | 整形出力の有無を設定した新しい値を返します | [例](../../../examples/System.Text.Json/types/JsonOptions.md#with_write_indented) |
| `with_allow_trailing_commas` | `AllowTrailingCommas` 設定 | `Self` | 末尾カンマ許容の有無を設定した新しい値を返します | [例](../../../examples/System.Text.Json/types/JsonOptions.md#with_allow_trailing_commas) |
| `with_allow_comments` | `ReadCommentHandling` 設定 | `Self` | JSONC コメント許容の有無を設定した新しい値を返します | [例](../../../examples/System.Text.Json/types/JsonOptions.md#with_allow_comments) |
| `with_max_depth` | `MaxDepth` 設定 | `Self` | ネスト最大深さ上限を設定した新しい値を返します | [例](../../../examples/System.Text.Json/types/JsonOptions.md#with_max_depth) |
| `with_property_name_case_insensitive` | `PropertyNameCaseInsensitive` 設定 | `Self` | キー名・列挙文字列の ASCII 大文字・小文字無視を設定した新しい値を返します | [例](../../../examples/System.Text.Json/types/JsonOptions.md#with_property_name_case_insensitive) |
| `with_ignore_null_fields` | `DefaultIgnoreCondition` 設定 | `Self` | `null` オブジェクトフィールドの出力除外を設定した新しい値を返します | [例](../../../examples/System.Text.Json/types/JsonOptions.md#with_ignore_null_fields) |

## メソッド詳細

### new
[コード例を見る](../../../examples/System.Text.Json/types/JsonOptions.md#new)

```rust
pub const fn new() -> Self
```

すべてのフラグを `false`、`max_depth` を `64` に初期化した RFC 8259 厳格準拠の `JsonOptions` を返します。`Default::default()` も同じ値を返します。

* **引数：** なし
* **戻り値：** 既定設定の `JsonOptions`

### pretty
[コード例を見る](../../../examples/System.Text.Json/types/JsonOptions.md#pretty)

```rust
pub const fn pretty() -> Self
```

`Self::new().with_write_indented(true)` と等価で、インデント整形出力のみを有効にした `JsonOptions` を返します。

* **引数：** なし
* **戻り値：** `write_indented` が `true` の `JsonOptions`

### with_write_indented
[コード例を見る](../../../examples/System.Text.Json/types/JsonOptions.md#with_write_indented)

```rust
pub const fn with_write_indented(mut self, indented: bool) -> Self
```

`write_indented` フィールドを更新した `JsonOptions` を値で返します。なお、[`JsonSerializer::write_line_with_options`](../JsonSerializer.md) のような NDJSON 行出力 API では、改行構造を保つためこのフラグは無視され常にコンパクト出力になります。

* **引数：**
  * `indented: bool` — 改行と 2 スペースインデントを出力する場合は `true`
* **戻り値：** 更新された `JsonOptions`

### with_allow_trailing_commas
[コード例を見る](../../../examples/System.Text.Json/types/JsonOptions.md#with_allow_trailing_commas)

```rust
pub const fn with_allow_trailing_commas(mut self, allow: bool) -> Self
```

配列 `[1, 2,]` やオブジェクト `{"a": 1,}` の末尾カンマを構文解析時に許可するかどうかを設定します。`false` のまま末尾カンマが出現すると [`JsonErrorKind::TrailingComma`](./JsonError.md) になります。

* **引数：**
  * `allow: bool` — 末尾カンマを許容する場合は `true`
* **戻り値：** 更新された `JsonOptions`

### with_allow_comments
[コード例を見る](../../../examples/System.Text.Json/types/JsonOptions.md#with_allow_comments)

```rust
pub const fn with_allow_comments(mut self, allow: bool) -> Self
```

構文解析時に `//` から改行までの単一行コメントおよび `/* ... */` のブロックコメントを読み飛ばすかどうかを設定します。

* **引数：**
  * `allow: bool` — コメントを許容する場合は `true`
* **戻り値：** 更新された `JsonOptions`
* **境界挙動：**
  * `allow` が `true` であっても、`/*` で始まり閉じ記号 `*/` が存在しないまま入力終端へ達した場合は `JsonErrorKind::UnexpectedEof` エラーになります。

### with_max_depth
[コード例を見る](../../../examples/System.Text.Json/types/JsonOptions.md#with_max_depth)

```rust
pub const fn with_max_depth(mut self, max_depth: usize) -> Self
```

配列およびオブジェクトの最大ネスト深度を設定します。ルート値の解析は深度 `0` から開始され、各要素の解析ごとに深度が `+1` され、`depth >= max_depth` の状態で新たな `[` または `{` が出現すると [`JsonErrorKind::MaxDepthExceeded`](./JsonError.md) エラーを返します。

* **引数：**
  * `max_depth: usize` — 許容する最大ネスト深度（既定は `64`）
* **戻り値：** 更新された `JsonOptions`

### with_property_name_case_insensitive
[コード例を見る](../../../examples/System.Text.Json/types/JsonOptions.md#with_property_name_case_insensitive)

```rust
pub const fn with_property_name_case_insensitive(mut self, allow: bool) -> Self
```

デシリアライズ時にオブジェクトのキー検索（[`extract_object_field_with_options`](./JsonTraits.md#extract_object_field_with_options)・[`extract_object_field_or_else`](./JsonTraits.md#extract_object_field_or_else)・[`impl_json_struct!`](../JsonMacros.md#impl_json_struct)）および [`impl_json_enum!`](../JsonMacros.md#impl_json_enum) の列挙型文字列照合で、ASCII 大文字・小文字の違いを無視するかどうかを設定します。完全一致するキーが存在する場合はそちらが優先され、見つからない場合に大文字・小文字無視検索にフォールバックします。

* **引数：**
  * `allow: bool` — ASCII 大文字・小文字を区別せず照合する場合は `true`
* **戻り値：** 更新された `JsonOptions`

### with_ignore_null_fields
[コード例を見る](../../../examples/System.Text.Json/types/JsonOptions.md#with_ignore_null_fields)

```rust
pub const fn with_ignore_null_fields(mut self, ignore: bool) -> Self
```

シリアライズ時に [`JsonWriter::write_object_field`](../JsonWriter.md#write_object_field) を通じて出力されるオブジェクトフィールドのうち、値の [`JsonSerialize::is_json_null`](./JsonTraits.md#jsonserialize_is_json_null) が `true`（`Option::None` や `JsonValue::Null` など）であるものを出力対象から除外するかどうかを設定します。

* **引数：**
  * `ignore: bool` — `null` 値のオブジェクトフィールドを書き出さない場合は `true`
* **戻り値：** 更新された `JsonOptions`
* **境界挙動：**
  * 配列内の要素（`Vec<Option<T>>` 等）における `null` は位置情報保持のため除外されず、`null` として出力されます。
