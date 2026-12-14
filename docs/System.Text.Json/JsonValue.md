[仕様トップ](../index.md) > [System.Text.Json](./index.md) > JsonValue ｜ [このクラスのコード例一覧へ](../../examples/System.Text.Json/JsonValue.md)

# JsonValue

動的な JSON ドキュメントおよび値を表現する値型判別共用体（`enum`）です。6 種類の JSON 型を直接保持し、RFC 8259 構文解析、安全な型抽出・添字アクセス、RFC 6901 JSON Pointer、RFC 7396 JSON Merge Patch を単一の型で提供します。

* **名前空間：** `dotrs::System::Text::Json`（`dotrs::prelude::JsonValue` でも再公開）
* **対応する .NET 11 型：** `System.Text.Json.JsonElement` / `System.Text.Json.Nodes.JsonNode` / `System.Text.Json.JsonDocument` を単一値型へ統合
* **必要な Cargo Feature：** `json`（デフォルト有効）
* **導出トレイト：** `Clone`, `Debug`, `Default`, `PartialEq`

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点**
> * **読み取り（`JsonElement`）と可変ノード（`JsonNode`）の統合：** .NET では不変の `JsonDocument` / `JsonElement` と可変の `JsonNode` が別階層ですが、`dotrs` では Rust の所有権とミュータビリティ（`&self` / `&mut self`）を活かし、`JsonValue` 1 つで解析・参照・書き換えを完結できます（`Dispose` 不要）。
> * **例外的に維持される安全な `Index` 実装：** `dotrs` では `Dictionary` 等の `Index` 実装を廃止していますが、`JsonValue` の `val["key"]`（`Index<&str>`）および `val[idx]`（`Index<usize>`）は、キー不在・範囲外・型不一致（`Null` やスカラー値に対する添字）であってもパニックせず静的参照 **`&JsonValue::Null`** を返すため、安全性を保った例外として維持しています（例：`val["missing"]["deep"][99].is_null()` が常に安全に `true` になります）。
> * **64 ビット整数の精度維持と `-0` の扱い：** 数値バリアントは [`JsonNumber`](./types/JsonNumber.md) を保持するため、`i64::MIN`〜`u64::MAX` の整数精度を失いません。RFC 8259 解析時、小数点・指数部を持たない `-0` は `JsonNumber::from_u64(0)` として解釈されます。
> * **RFC 6901 / RFC 7396 標準内蔵：** `pointer` / `pointer_mut`（JSON Pointer）と `merge_patch`（JSON Merge Patch）を標準メソッドとして搭載しています。
> * **`From<f32>` / `From<f64>` の非有限値フォールバック：** `JsonValue::from(f64::NAN)` 等はパニックせず `JsonValue::Null` へ変換されます（一方、[`JsonSerializer::serialize`](./JsonSerializer.md#serialize) や [`JsonWriter::write_f64`](./JsonWriter.md#write_f64) は [`JsonErrorKind::NonFiniteNumber`](./types/JsonError.md) エラーを返します）。

## 定義とバリアント一覧

```rust
#[derive(Clone, Debug, Default, PartialEq)]
pub enum JsonValue {
    #[default]
    Null,
    Bool(bool),
    Number(JsonNumber),
    String(String),
    Array(Vec<JsonValue>),
    Object(JsonObject),
}
```

| バリアント | ペイロード型 | 対応する [`JsonValueKind`](./types/JsonValueKind.md) | 説明 |
| :--- | :--- | :--- | :--- |
| `Null` | なし | `JsonValueKind::Null` | JSON `null` 値（`Default::default()` の既定値） |
| `Bool` | `bool` | `JsonValueKind::Bool` | JSON 真偽値（`true` / `false`） |
| `Number` | [`JsonNumber`](./types/JsonNumber.md) | `JsonValueKind::Number` | 64 ビット整数精度と有限 `f64` を区別して保持する JSON 数値 |
| `String` | `String` | `JsonValueKind::String` | UTF-8 文字列 |
| `Array` | `Vec<JsonValue>` | `JsonValueKind::Array` | 順序付き JSON 配列 |
| `Object` | [`JsonObject`](./JsonObject.md) | `JsonValueKind::Object` | 挿入順序を保持する JSON オブジェクト |

## メソッド・演算子一覧

| メソッド / 演算子 | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `parse` | `JsonDocument.Parse(string)` / `JsonNode.Parse` | `JsonResult<Self>` | RFC 8259 厳格仕様で JSON 文字列を解析します | [例](../../examples/System.Text.Json/JsonValue.md#parse) |
| `parse_with_options` | `JsonDocument.Parse(string, JsonDocumentOptions)` | `JsonResult<Self>` | 指定した [`JsonOptions`](./types/JsonOptions.md) で JSON / JSONC を解析します | [例](../../examples/System.Text.Json/JsonValue.md#parse_with_options) |
| `parse_bytes` | `JsonDocument.Parse(ReadOnlyMemory<byte>)` | `JsonResult<Self>` | UTF-8 バイト列を検証して RFC 8259 解析を行います | [例](../../examples/System.Text.Json/JsonValue.md#parse_bytes) |
| `kind` | `JsonElement.ValueKind` | `JsonValueKind` | 値の種別（[`JsonValueKind`](./types/JsonValueKind.md)）を返します（`const fn`） | [例](../../examples/System.Text.Json/JsonValue.md#kind) |
| `is_null` | `ValueKind == Null` | `bool` | `JsonValue::Null` かどうかを判定します（`const fn`） | [例](../../examples/System.Text.Json/JsonValue.md#is_null) |
| `is_bool` | `ValueKind == True \|\| False` | `bool` | `JsonValue::Bool` かどうかを判定します（`const fn`） | [例](../../examples/System.Text.Json/JsonValue.md#is_bool) |
| `is_number` | `ValueKind == Number` | `bool` | `JsonValue::Number` かどうかを判定します（`const fn`） | [例](../../examples/System.Text.Json/JsonValue.md#is_number) |
| `is_string` | `ValueKind == String` | `bool` | `JsonValue::String` かどうかを判定します（`const fn`） | [例](../../examples/System.Text.Json/JsonValue.md#is_string) |
| `is_array` | `ValueKind == Array` | `bool` | `JsonValue::Array` かどうかを判定します（`const fn`） | [例](../../examples/System.Text.Json/JsonValue.md#is_array) |
| `is_object` | `ValueKind == Object` | `bool` | `JsonValue::Object` かどうかを判定します（`const fn`） | [例](../../examples/System.Text.Json/JsonValue.md#is_object) |
| `as_bool` | `JsonElement.GetBoolean` / `TryGet*` | `Option<bool>` | 真偽値を取り出します（`const fn`） | [例](../../examples/System.Text.Json/JsonValue.md#as_bool) |
| `as_number` | `JsonValue` 独自拡張 | `Option<&JsonNumber>` | [`JsonNumber`](./types/JsonNumber.md) への参照を取り出します（`const fn`） | [例](../../examples/System.Text.Json/JsonValue.md#as_number) |
| `as_i64` | `JsonElement.TryGetInt64` | `Option<i64>` | 64 ビット符号付き整数として取り出します（`const fn`） | [例](../../examples/System.Text.Json/JsonValue.md#as_i64) |
| `as_u64` | `JsonElement.TryGetUInt64` | `Option<u64>` | 64 ビット符号なし整数として取り出します（`const fn`） | [例](../../examples/System.Text.Json/JsonValue.md#as_u64) |
| `as_f64` | `JsonElement.TryGetDouble` | `Option<f64>` | 倍精度浮動小数点数として取り出します（`const fn`） | [例](../../examples/System.Text.Json/JsonValue.md#as_f64) |
| `as_str` | `JsonElement.GetString` | `Option<&str>` | 文字列スライスを取り出します | [例](../../examples/System.Text.Json/JsonValue.md#as_str) |
| `as_array` | `JsonElement.EnumerateArray` | `Option<&[JsonValue]>` | 配列スライスへの不変参照を取り出します | [例](../../examples/System.Text.Json/JsonValue.md#as_array) |
| `as_array_mut` | `JsonNode.AsArray()` | `Option<&mut Vec<JsonValue>>` | 配列の可変ベクタ参照を取り出します | [例](../../examples/System.Text.Json/JsonValue.md#as_array_mut) |
| `as_object` | `JsonElement.EnumerateObject` | `Option<&JsonObject>` | [`JsonObject`](./JsonObject.md) への不変参照を取り出します（`const fn`） | [例](../../examples/System.Text.Json/JsonValue.md#as_object) |
| `as_object_mut` | `JsonNode.AsObject()` | `Option<&mut JsonObject>` | [`JsonObject`](./JsonObject.md) への可変参照を取り出します | [例](../../examples/System.Text.Json/JsonValue.md#as_object_mut) |
| `get` | `JsonElement.TryGetProperty` | `Option<&JsonValue>` | オブジェクトから指定キーのプロパティを取得します | [例](../../examples/System.Text.Json/JsonValue.md#get) |
| `get_index` | `JsonElement[int]` | `Option<&JsonValue>` | 配列から指定インデックスの要素を安全に取得します | [例](../../examples/System.Text.Json/JsonValue.md#get_index) |
| `to_json_string` | `JsonNode.ToJsonString()` | `String` | 改行・余分な空白なしのコンパクト JSON 文字列を返します | [例](../../examples/System.Text.Json/JsonValue.md#to_json_string) |
| `to_string_pretty` | `JsonNode.ToJsonString(WriteIndented)` | `String` | 2 スペースインデント付きの整形済み JSON 文字列を返します | [例](../../examples/System.Text.Json/JsonValue.md#to_string_pretty) |
| `pointer` | 独自拡張（RFC 6901） | `Option<&JsonValue>` | JSON Pointer 式でネストした値への不変参照を取得します | [例](../../examples/System.Text.Json/JsonValue.md#pointer) |
| `pointer_mut` | 独自拡張（RFC 6901） | `Option<&mut JsonValue>` | JSON Pointer 式でネストした値への可変参照を取得します | [例](../../examples/System.Text.Json/JsonValue.md#pointer_mut) |
| `merge_patch` | 独自拡張（RFC 7396） | `()` | JSON Merge Patch をインプレースで適用します | [例](../../examples/System.Text.Json/JsonValue.md#merge_patch) |
| `Index<&str>` (`val["k"]`) | `JsonNode[string]` | `&JsonValue` | キー不在・非オブジェクト時は `&JsonValue::Null` を返します | [例](../../examples/System.Text.Json/JsonValue.md#index_str) |
| `Index<usize>` (`val[i]`) | `JsonNode[int]` | `&JsonValue` | 範囲外・非配列時は `&JsonValue::Null` を返します | [例](../../examples/System.Text.Json/JsonValue.md#index_usize) |

## メソッド詳細

### parse
[コード例を見る](../../examples/System.Text.Json/JsonValue.md#parse)

```rust
pub fn parse(json: &str) -> JsonResult<Self>
```

既定の [`JsonOptions::new()`](./types/JsonOptions.md)（RFC 8259 厳格準拠・最大ネスト深さ `64`・コメント不可・末尾カンマ不可）で JSON 文字列 `json` を解析します。

* **引数：**
  * `json: &str` — 解析対象の JSON 文字列
* **戻り値：** 解析されたルート値 `Ok(JsonValue)`
* **エラー条件：** 構文エラー・未エスケープ制御文字（`< 0x20`）・不正 UTF-16 サロゲートペア・先頭ゼロ数値（`01` 等）・末尾カンマ・ルート要素後の余分な文字・ネスト深さ超過・非有限数値リテラル等の場合に、バイト位置・行・列番号を含む `Err(JsonError)` を返します

### parse_with_options
[コード例を見る](../../examples/System.Text.Json/JsonValue.md#parse_with_options)

```rust
pub fn parse_with_options(json: &str, options: &JsonOptions) -> JsonResult<Self>
```

指定した [`JsonOptions`](./types/JsonOptions.md) に従って JSON 文字列 `json` を解析します。`allow_comments` による `//` 行コメントおよび `/* ... */` ブロックコメント、`allow_trailing_commas` による配列・オブジェクト末尾カンマ、`max_depth` によるネスト上限を指定できます。

* **引数：**
  * `json: &str` — 解析対象の JSON / JSONC 文字列
  * `options: &JsonOptions` — パーサー設定
* **戻り値：** 解析されたルート値 `Ok(JsonValue)`
* **エラー条件：** 構文エラー、閉じられていないブロックコメント（`UnexpectedEof`）、`depth >= options.max_depth` 到達時（`MaxDepthExceeded`）等に `Err(JsonError)` を返します
* **境界挙動：** ルートを深さ `0` として、配列またはオブジェクトに入る際に `depth >= options.max_depth` を検査します（既定値 `64` の場合、64 階層目までは許容され 65 階層目の開き括弧で `MaxDepthExceeded` となります）

### parse_bytes
[コード例を見る](../../examples/System.Text.Json/JsonValue.md#parse_bytes)

```rust
pub fn parse_bytes(utf8_json: &[u8]) -> JsonResult<Self>
```

バイトスライス `utf8_json` が有効な UTF-8 であることを検証したあと、[`parse`](#parse) で RFC 8259 構文解析を行います。

* **引数：**
  * `utf8_json: &[u8]` — UTF-8 エンコードされた JSON バイト列
* **戻り値：** 解析されたルート値 `Ok(JsonValue)`
* **エラー条件：** 不正な UTF-8 バイト列の場合は [`JsonErrorKind::InvalidUtf8`](./types/JsonError.md)、JSON 構文不正の場合は対応する `Err(JsonError)` を返します

### kind
[コード例を見る](../../examples/System.Text.Json/JsonValue.md#kind)

```rust
pub const fn kind(&self) -> JsonValueKind
```

現在の `JsonValue` バリアントに対応する [`JsonValueKind`](./types/JsonValueKind.md) を返します。

* **引数：** なし
* **戻り値：** `Null`, `Bool`, `Number`, `String`, `Array`, `Object` のいずれかの `JsonValueKind`

### is_null
[コード例を見る](../../examples/System.Text.Json/JsonValue.md#is_null)

```rust
pub const fn is_null(&self) -> bool
```

値が `JsonValue::Null` であるかを判定します。

* **引数：** なし
* **戻り値：** `Null` であれば `true`、それ以外は `false`

### is_bool
[コード例を見る](../../examples/System.Text.Json/JsonValue.md#is_bool)

```rust
pub const fn is_bool(&self) -> bool
```

値が `JsonValue::Bool(_)` であるかを判定します。

* **引数：** なし
* **戻り値：** `Bool` であれば `true`、それ以外は `false`

### is_number
[コード例を見る](../../examples/System.Text.Json/JsonValue.md#is_number)

```rust
pub const fn is_number(&self) -> bool
```

値が `JsonValue::Number(_)` であるかを判定します。

* **引数：** なし
* **戻り値：** `Number` であれば `true`、それ以外は `false`

### is_string
[コード例を見る](../../examples/System.Text.Json/JsonValue.md#is_string)

```rust
pub const fn is_string(&self) -> bool
```

値が `JsonValue::String(_)` であるかを判定します。

* **引数：** なし
* **戻り値：** `String` であれば `true`、それ以外は `false`

### is_array
[コード例を見る](../../examples/System.Text.Json/JsonValue.md#is_array)

```rust
pub const fn is_array(&self) -> bool
```

値が `JsonValue::Array(_)` であるかを判定します。

* **引数：** なし
* **戻り値：** `Array` であれば `true`、それ以外は `false`

### is_object
[コード例を見る](../../examples/System.Text.Json/JsonValue.md#is_object)

```rust
pub const fn is_object(&self) -> bool
```

値が `JsonValue::Object(_)` であるかを判定します。

* **引数：** なし
* **戻り値：** `Object` であれば `true`、それ以外は `false`

### as_bool
[コード例を見る](../../examples/System.Text.Json/JsonValue.md#as_bool)

```rust
pub const fn as_bool(&self) -> Option<bool>
```

`JsonValue::Bool(b)` から真偽値を取り出します。

* **引数：** なし
* **戻り値：** `Bool` バリアントの場合は `Some(b)`、他のバリアントの場合は `None`

### as_number
[コード例を見る](../../examples/System.Text.Json/JsonValue.md#as_number)

```rust
pub const fn as_number(&self) -> Option<&JsonNumber>
```

`JsonValue::Number(n)` から内部の [`JsonNumber`](./types/JsonNumber.md) への不変参照を取り出します。

* **引数：** なし
* **戻り値：** `Number` バリアントの場合は `Some(&JsonNumber)`、それ以外は `None`

### as_i64
[コード例を見る](../../examples/System.Text.Json/JsonValue.md#as_i64)

```rust
pub const fn as_i64(&self) -> Option<i64>
```

`JsonValue::Number(n)` から `n.as_i64()` を介して 64 ビット符号付き整数を取り出します。

* **引数：** なし
* **戻り値：** `i64::MIN..=i64::MAX` に収まる整数値であれば `Some(i64)`、非数値・浮動小数点表現・`i64::MAX` を超える `u64` 値の場合は `None`

### as_u64
[コード例を見る](../../examples/System.Text.Json/JsonValue.md#as_u64)

```rust
pub const fn as_u64(&self) -> Option<u64>
```

`JsonValue::Number(n)` から `n.as_u64()` を介して 64 ビット符号なし整数を取り出します。

* **引数：** なし
* **戻り値：** `0..=u64::MAX` の非負整数値であれば `Some(u64)`、非数値・負数・浮動小数点表現の場合は `None`

### as_f64
[コード例を見る](../../examples/System.Text.Json/JsonValue.md#as_f64)

```rust
pub const fn as_f64(&self) -> Option<f64>
```

`JsonValue::Number(n)` から `n.as_f64()` を介して倍精度浮動小数点数を取り出します。整数表現の値も `f64` へ変換して返します。

* **引数：** なし
* **戻り値：** `Number` バリアントであれば `Some(f64)`、非数値であれば `None`

### as_str
[コード例を見る](../../examples/System.Text.Json/JsonValue.md#as_str)

```rust
pub fn as_str(&self) -> Option<&str>
```

`JsonValue::String(s)` から文字列スライス `&str` を取り出します。

* **引数：** なし
* **戻り値：** `String` バリアントであれば `Some(&str)`、それ以外は `None`

### as_array
[コード例を見る](../../examples/System.Text.Json/JsonValue.md#as_array)

```rust
pub fn as_array(&self) -> Option<&[JsonValue]>
```

`JsonValue::Array(arr)` から不変スライス `&[JsonValue]` を取り出します。

* **引数：** なし
* **戻り値：** `Array` バリアントであれば `Some(&[JsonValue])`、それ以外は `None`

### as_array_mut
[コード例を見る](../../examples/System.Text.Json/JsonValue.md#as_array_mut)

```rust
pub fn as_array_mut(&mut self) -> Option<&mut Vec<JsonValue>>
```

`JsonValue::Array(arr)` から要素の追加・削除・並べ替えが可能な `&mut Vec<JsonValue>` を取り出します。

* **引数：** なし
* **戻り値：** `Array` バリアントであれば `Some(&mut Vec<JsonValue>)`、それ以外は `None`

### as_object
[コード例を見る](../../examples/System.Text.Json/JsonValue.md#as_object)

```rust
pub const fn as_object(&self) -> Option<&JsonObject>
```

`JsonValue::Object(obj)` から [`JsonObject`](./JsonObject.md) への不変参照を取り出します。

* **引数：** なし
* **戻り値：** `Object` バリアントであれば `Some(&JsonObject)`、それ以外は `None`

### as_object_mut
[コード例を見る](../../examples/System.Text.Json/JsonValue.md#as_object_mut)

```rust
pub fn as_object_mut(&mut self) -> Option<&mut JsonObject>
```

`JsonValue::Object(obj)` からプロパティの追加・更新・削除が可能な `&mut JsonObject` を取り出します。

* **引数：** なし
* **戻り値：** `Object` バリアントであれば `Some(&mut JsonObject)`、それ以外は `None`

### get
[コード例を見る](../../examples/System.Text.Json/JsonValue.md#get)

```rust
pub fn get(&self, key: &str) -> Option<&JsonValue>
```

自身が `JsonValue::Object` である場合に、指定キー `key` に対応する値への参照を返します。

* **引数：**
  * `key: &str` — 検索するプロパティ名（大文字小文字区別あり）
* **戻り値：** オブジェクトかつキーが存在すれば `Some(&JsonValue)`、キー不在またはオブジェクト以外のバリアントであれば `None`

### get_index
[コード例を見る](../../examples/System.Text.Json/JsonValue.md#get_index)

```rust
pub fn get_index(&self, index: usize) -> Option<&JsonValue>
```

自身が `JsonValue::Array` である場合に、0 始まりの位置 `index` にある要素への参照を境界検査付きで返します。

* **引数：**
  * `index: usize` — 取得する配列要素のインデックス
* **戻り値：** 配列かつ `index < arr.len()` であれば `Some(&JsonValue)`、範囲外または配列以外のバリアントであれば `None`

### to_json_string
[コード例を見る](../../examples/System.Text.Json/JsonValue.md#to_json_string)

```rust
pub fn to_json_string(&self) -> String
```

改行や余分な空白を含めない最小サイズの JSON 文字列へ変換します。`Display` トレイトの実装もこのメソッドと同一の出力を生成します。

* **引数：** なし
* **戻り値：** コンパクト JSON 文字列 `String`

### to_string_pretty
[コード例を見る](../../examples/System.Text.Json/JsonValue.md#to_string_pretty)

```rust
pub fn to_string_pretty(&self) -> String
```

2 スペースインデントと改行を付与した整形済み JSON 文字列へ変換します。空の配列 `[]` および空のオブジェクト `{}` は 1 行のまま出力されます。

* **引数：** なし
* **戻り値：** 整形済み JSON 文字列 `String`

### pointer
[コード例を見る](../../examples/System.Text.Json/JsonValue.md#pointer)

```rust
pub fn pointer(&self, pointer: &str) -> Option<&JsonValue>
```

RFC 6901 JSON Pointer 仕様に従って、ネストしたオブジェクトおよび配列をたどり、対象ノードへの不変参照を返します。

* **引数：**
  * `pointer: &str` — JSON Pointer 文字列（例：`""` はルート、`"/items/0/name"`、`"/"` は空文字キー `""`）
* **戻り値：** 一致する値が存在すれば `Some(&JsonValue)`。ポインタ構文不正または対象不在の場合は `None`
* **境界挙動：**
  * `~0` は `~`、`~1` は `/` へデコードされます（`~01` は `"~1"`、`"~0~1"` は `"~/"` になります）。`~2` や末尾単独の `~` など不正なエスケープは `None` を返します
  * 非空文字列でありながら `'/'` で始まらない場合（例：`"a/0/b"`）は `None` を返します
  * 配列インデックスは `"0"` または `'1'..='9'` で始まる非負 10 進数のみ許可され、`"01"` のような先行ゼロや数値以外のトークンは `None` を返します

### pointer_mut
[コード例を見る](../../examples/System.Text.Json/JsonValue.md#pointer_mut)

```rust
pub fn pointer_mut(&mut self, pointer: &str) -> Option<&mut JsonValue>
```

RFC 6901 JSON Pointer 仕様に従って対象ノードへの可変参照 `&mut JsonValue` を取得します。既存の値をインプレースで書き換える用途に使用します。

* **引数：**
  * `pointer: &str` — JSON Pointer 文字列
* **戻り値：** 一致する値が存在すれば `Some(&mut JsonValue)`、構文不正または対象不在の場合は `None`
* **境界挙動：** 構文規則・エスケープ規則・配列インデックス規則は [`pointer`](#pointer) と同一です

### merge_patch
[コード例を見る](../../examples/System.Text.Json/JsonValue.md#merge_patch)

```rust
pub fn merge_patch(&mut self, patch: &JsonValue)
```

RFC 7396 JSON Merge Patch 仕様に従って、`patch` を自身へインプレース適用します。

* **引数：**
  * `patch: &JsonValue` — 適用するパッチドキュメント
* **戻り値：** なし（`self` を直接変更）
* **境界挙動：**
  * `patch` が `Object` でない場合（スカラー・`Null`・配列等）、`*self` を `patch.clone()` で完全に置き換えます
  * `patch` が `Object` の場合、`self` が `Object` でなければ空の `JsonObject` に初期化した上で、値が `Null` のキーを削除し、非 `Null` のキーを再帰的にマージまたは新規挿入します
  * 再帰深さが既定上限（`64`）に達した場合はそれ以上深く再帰せず安全に停止します

### index_str
[コード例を見る](../../examples/System.Text.Json/JsonValue.md#index_str)

```rust
impl Index<&str> for JsonValue {
    type Output = JsonValue;
    fn index(&self, key: &str) -> &Self::Output
}
```

`value["key"]` 構文でオブジェクトのプロパティを参照します。`self` が `Object` でない場合や `key` が存在しない場合でもパニックせず、静的参照 `&JsonValue::Null` を返します。

* **引数：**
  * `key: &str` — 参照するプロパティ名
* **戻り値：** 存在する場合はその値への参照、存在しない場合や非オブジェクトの場合は `&JsonValue::Null`

### index_usize
[コード例を見る](../../examples/System.Text.Json/JsonValue.md#index_usize)

```rust
impl Index<usize> for JsonValue {
    type Output = JsonValue;
    fn index(&self, index: usize) -> &Self::Output
}
```

`value[index]` 構文で配列要素を参照します。`self` が `Array` でない場合や `index` が範囲外の場合でもパニックせず、静的参照 `&JsonValue::Null` を返します。

* **引数：**
  * `index: usize` — 参照する配列インデックス
* **戻り値：** 存在する場合はその要素への参照、範囲外や非配列の場合は `&JsonValue::Null`

## トレイト実装

* **`Clone`, `Debug`, `Default` (`JsonValue::Null`), `PartialEq`**
* **`core::fmt::Display`：** `self.to_json_string()` を出力します。
* **`core::ops::Index<&str>` / `core::ops::Index<usize>`：** 常に Panic-Free で `&JsonValue::Null` へフォールバックします。
* **[`JsonSerialize`](./types/JsonTraits.md) / [`JsonDeserialize`](./types/JsonTraits.md)：** 任意の JSON 値として直列化・復元でき、`is_json_null()` は `self.is_null()` を返します。
* **`From<T>` 変換実装：**
  * 真偽・符号付き/符号なし整数：`bool`, `i8`, `i16`, `i32`, `i64`, `isize`, `u8`, `u16`, `u32`, `u64`, `usize`
  * 浮動小数点数：`f32`, `f64`（有限値は `Number`、非有限値 `NaN` / `Infinity` は `JsonValue::Null`）
  * JSON・文字列型：[`JsonNumber`](./types/JsonNumber.md), `String`, `&str`, [`JsonObject`](./JsonObject.md)
  * `dotrs` 拡張型：`Guid`, `UtcDateTime`, `DateOnly`, `TimeOnly`, `JstDateTime`, `OffsetDateTime`, `TimeSpan`, `Version`, `SemVer`, `Path<'_>`, `PathBuf`
  * コレクション・ジェネリック：`Vec<T>`, `Option<T>`（`None` は `Null`）, `OrderedDictionary<String, V>`, タプル `(A, B)`, `(A, B, C)`, `(A, B, C, D)`（各要素が `Into<JsonValue>` を満たす場合）
