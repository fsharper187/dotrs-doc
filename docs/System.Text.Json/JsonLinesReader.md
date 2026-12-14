[仕様トップ](../index.md) > [System.Text.Json](./index.md) > JsonLinesReader ｜ [このクラスのコード例一覧へ](../../examples/System.Text.Json/JsonLinesReader.md)

# JsonLinesReader

NDJSON / JSON Lines（1 行 1 JSON 形式）のストリームを、ファイル全体を一括でメモリに読み込むことなく 1 行ずつ逐次解析・デシリアライズするストリーミングリーダーです。同期（`Read`）と非同期（`AsyncRead`）の両方をサポートし、NDJSON 書き出し用の [`JsonSerializer::write_line`](./JsonSerializer.md) 系メソッドと対になります。

* **名前空間：** `dotrs::System::Text::Json`（`dotrs::prelude::JsonLinesReader` でも再公開）
* **対応する .NET 11 型：** なし（`dotrs` 独自拡張：NDJSON / JSON Lines ストリーミングリーダー）
* **必要な Cargo Feature：** `json`
* **導出トレイト：** なし

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点**
> * **NDJSON 専用の逐次行リーダー：** .NET 11 の `JsonSerializer.DeserializeAsyncEnumerable` は主に単一の JSON 配列ストリームを対象としますが、`JsonLinesReader<R>` は改行区切りの複数独立 JSON 値（NDJSON / JSON Lines）を内部 4096 バイトバッファで逐次処理します。
> * **UTF-8 BOM 自動除去・CRLF/LF 両対応・空行スキップ：** ストリーム先頭の UTF-8 BOM（`\u{FEFF}`）は最初の行で自動的に取り除かれ、行末の `\r\n` と `\n` の双方を正しく処理します。また、空白文字のみで構成された行は自動的に読み飛ばされます。
> * **1 始まりの物理行番号追跡とエラー位置付与：** `line_number()` は現在までに処理した物理行番号（空行スキップ分も含む 1 始まりのカウント、未読み取り時は `0`）を返します。I/O エラー・UTF-8 検証エラー・JSON 構文エラー・型変換エラーのいずれが発生した場合も、戻り値の [`JsonError`](./types/JsonError.md) へ発生行番号（`line()`）が自動付与されます。
> * **`JsonOptions` による行単位オプション制御：** コメントや末尾カンマ許容、最大ネスト深さ、プロパティ名の大文字・小文字無視設定を行ごとの解析・型変換へ適用できます。

## メソッド一覧

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `new` | 独自拡張 | `Self` | 既定の `JsonOptions` を用いてリーダーを構築します | [例](../../examples/System.Text.Json/JsonLinesReader.md#new) |
| `with_options` | 独自拡張 | `Self` | 指定した `JsonOptions` を用いてリーダーを構築します | [例](../../examples/System.Text.Json/JsonLinesReader.md#with_options) |
| `line_number` | 独自拡張 | `usize` | 直近に処理した物理行番号（1 始まり）を返します | [例](../../examples/System.Text.Json/JsonLinesReader.md#line_number) |
| `into_inner` | 独自拡張 | `R` | リーダーを消費し、内部の入力ストリーム `R` を返します | [例](../../examples/System.Text.Json/JsonLinesReader.md#into_inner) |
| `next_value` | 独自拡張 | `JsonResult<Option<JsonValue>>` | 次の非空行を同期読み取りし、`JsonValue` として返します | [例](../../examples/System.Text.Json/JsonLinesReader.md#next_value) |
| `next_item` | 独自拡張 | `JsonResult<Option<T>>` | 次の非空行を同期読み取りし、型 `T` へデシリアライズします | [例](../../examples/System.Text.Json/JsonLinesReader.md#next_item) |
| `next_value_async` | 独自拡張 | `JsonResult<Option<JsonValue>>` | 次の非空行を非同期読み取りし、`JsonValue` として返します | [例](../../examples/System.Text.Json/JsonLinesReader.md#next_value_async) |
| `next_item_async` | 独自拡張 | `JsonResult<Option<T>>` | 次の非空行を非同期読み取りし、型 `T` へデシリアライズします | [例](../../examples/System.Text.Json/JsonLinesReader.md#next_item_async) |

## メソッド詳細

### new
[コード例を見る](../../examples/System.Text.Json/JsonLinesReader.md#new)

```rust
pub fn new(reader: R) -> Self
```

`JsonOptions::new()` を既定設定として `JsonLinesReader<R>` を生成します。内部に 4096 バイトの読み取りバッファを確保します。

* **引数：**
  * `reader: R` — 読み取り元となるストリーム（同期利用時は `Read`、非同期利用時は `AsyncRead` 実装型）
* **戻り値：** 新しい `JsonLinesReader<R>` インスタンス

### with_options
[コード例を見る](../../examples/System.Text.Json/JsonLinesReader.md#with_options)

```rust
pub fn with_options(reader: R, options: JsonOptions) -> Self
```

[`JsonOptions`](./types/JsonOptions.md) を明示指定して `JsonLinesReader<R>` を生成します。各行の [`JsonValue`](./JsonValue.md) 構文解析および [`JsonDeserialize`](./types/JsonTraits.md) 型変換の双方に `options` が適用されます。

* **引数：**
  * `reader: R` — 読み取り元となるストリーム
  * `options: JsonOptions` — 各行の解析・デシリアライズに適用するオプション
* **戻り値：** 指定オプションを保持した `JsonLinesReader<R>` インスタンス

### line_number
[コード例を見る](../../examples/System.Text.Json/JsonLinesReader.md#line_number)

```rust
pub fn line_number(&self) -> usize
```

これまでに読み取って処理した最新の物理行番号（1 始まり）を返します。まだ 1 行も読み取られていない初期状態では `0` を返します。読み飛ばされた空行や空白のみの行も物理行数として加算されます。

* **引数：** なし
* **戻り値：** 最新の 1 始まり物理行番号（未読み取り時は `0`）

### into_inner
[コード例を見る](../../examples/System.Text.Json/JsonLinesReader.md#into_inner)

```rust
pub fn into_inner(self) -> R
```

`JsonLinesReader<R>` を消費し、所有していた内部ストリーム `R` を返却します。すでに内部 4096 バイトバッファへ先読みされた未消費バイト列は破棄される点に注意してください。

* **引数：** なし
* **戻り値：** 保持していた入力ストリーム `R`

### next_value
[コード例を見る](../../examples/System.Text.Json/JsonLinesReader.md#next_value)

```rust
impl<R: Read> JsonLinesReader<R> {
    pub fn next_value(&mut self) -> JsonResult<Option<JsonValue>>
}
```

`Read` トレイト実装ストリームから次の非空行を 1 行読み取り、`JsonValue` として解析して返します。先頭行の UTF-8 BOM と行末の `\r` は自動除去され、空白のみの行はスキップされます。

* **引数：** なし
* **戻り値：**
  * 次の有効な JSON 行を読み取った場合：`Ok(Some(JsonValue))`
  * ストリーム終端（EOF）に到達した場合：`Ok(None)`
* **エラー条件：**
  * ストリーム読み取りが [`IoError`](../System.IO/types/IoError.md) を返した場合、または読み取りバイト数が内部バッファ長（4096 バイト）を超過する不正な `Read` 実装の場合、`Err(JsonError)`（[`JsonErrorKind::Io`](./types/JsonError.md)、行番号付き）を返します。
  * 行データが有効な UTF-8 でない場合、`Err(JsonError)`（`JsonErrorKind::InvalidUtf8`、行番号付き）を返します。
  * 行の JSON 構文が不正な場合、該当の `JsonError`（行番号付き）を返します。

### next_item
[コード例を見る](../../examples/System.Text.Json/JsonLinesReader.md#next_item)

```rust
impl<R: Read> JsonLinesReader<R> {
    pub fn next_item<T: JsonDeserialize>(&mut self) -> JsonResult<Option<T>>
}
```

内部で `next_value()` を呼び出して次の非空行を `JsonValue` として取得し、さらに `T::from_json_value_with_options` を用いて対象型 `T` へデシリアライズして返します。

* **引数：** なし（型パラメータ `T: JsonDeserialize` を指定）
* **戻り値：**
  * 変換に成功した場合：`Ok(Some(T))`
  * ストリーム終端（EOF）に到達した場合：`Ok(None)`
* **エラー条件：**
  * `next_value()` と同様の I/O・UTF-8・構文エラーに加え、`T` への型変換が失敗した場合も現在の行番号を付与した `Err(JsonError)` を返します。

### next_value_async
[コード例を見る](../../examples/System.Text.Json/JsonLinesReader.md#next_value_async)

```rust
impl<R: AsyncRead> JsonLinesReader<R> {
    pub async fn next_value_async(&mut self) -> JsonResult<Option<JsonValue>>
}
```

`AsyncRead` トレイト実装ストリームから次の非空行を非同期で 1 行読み取り、`JsonValue` として解析して返します。UTF-8 BOM 除去・`\r\n` 対応・空行スキップ・行番号付与の挙動は同期版 [`next_value`](#next_value) と同一です。

* **引数：** なし
* **戻り値：**
  * 次の有効な JSON 行を読み取った場合：`Ok(Some(JsonValue))`
  * ストリーム終端（EOF）に到達した場合：`Ok(None)`
* **エラー条件：**
  * `next_value()` と同様に I/O エラー、不正 UTF-8、または構文エラー時に行番号付き `Err(JsonError)` を返します。

### next_item_async
[コード例を見る](../../examples/System.Text.Json/JsonLinesReader.md#next_item_async)

```rust
impl<R: AsyncRead> JsonLinesReader<R> {
    pub async fn next_item_async<T: JsonDeserialize>(&mut self) -> JsonResult<Option<T>>
}
```

内部で `next_value_async().await` を呼び出して次の非空行を解析し、保持している `JsonOptions` を渡して型 `T` へデシリアライズします。

* **引数：** なし（型パラメータ `T: JsonDeserialize` を指定）
* **戻り値：**
  * 変換に成功した場合：`Ok(Some(T))`
  * ストリーム終端（EOF）に到達した場合：`Ok(None)`
* **エラー条件：**
  * `next_value_async()` と同様のエラーおよび `T` への型変換エラー時に、現在の行番号を付与した `Err(JsonError)` を返します。
