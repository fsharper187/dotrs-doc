[仕様トップ](../index.md) > [System.Text.Toml](./index.md) > TomlFunctions ｜ [このクラスのコード例一覧へ](../../examples/System.Text.Toml/TomlFunctions.md)

# TomlFunctions

`dotrs::System::Text::Toml` 名前空間直下に再公開されている全 29 個の公開関数（文字列解析 2 件・正規シリアライズ 2 件・型変換 3 件・ストリーム入出力 10 件・ファイル入出力 12 件）の仕様リファレンスです。

* **名前空間：** `dotrs::System::Text::Toml`（`dotrs::prelude` には非収録のため明示 `use` が必要）
* **対応する .NET 11 型：** なし（`dotrs` 独自機能。`.NET 11` 標準ライブラリには TOML パーサ／シリアライザは含まれません）
* **必要な Cargo Feature：** `toml`（`dotrs` の `toml` Feature により `fs` および `dotrs-toml/fs` が自動で有効化されます。`dotrs-toml` クレート単体利用時はファイル入出力 12 関数に `feature = "fs"` 条件が付きます）

> [!NOTE]
> **設計方針・`.NET 11` との相違点・セキュリティ設計**
> * **2 層モデルと非再帰解析：** 第 1 層（`TomlTable` / `TomlValue`）の解析は明示スタック（`ValueFrame`）を用いた非再帰ループで配列・インラインテーブルを処理し、悪意ある深いネスト入力によるスタックオーバーフローを構造的に防止します。コメント・空行・改行種別・元リテラル表記を保持したい場合は第 2 層（`TomlDocument`）の入出力関数を使用します。
> * **Panic-Free エラーモデル：** 例外を投げず、すべての失敗（構文違反・UTF-8 不正・型不一致・範囲外・クォータ超過・I/O 失敗）を `TomlResult<T>`（`Result<T, TomlError>`）で返します。
> * **事前クォータ遮断（DoS 防御）：** `ParseOptions::quota`（`TomlQuota`、既定は最大入力 `16 MiB`・最大深度 `128`・最大キー数 `65,536`・最大配列長 `65,536`）を全解析経路で強制します。ストリーム読み込みは `4096` バイトチャンクごとに `max_bytes` を検査して超過瞬間に打ち切り、ファイル読み込みは開いた直後に `File::len()` で事前遮断したうえでチャンク検査も併用します（TOCTOU によるファイル膨張対策）。
> * **正規シリアライザの吸い込み防止：** `to_string` / `to_string_with` は常に TOML v1.0.0 準拠形式を出力し、各テーブル階層で「スカラーおよび非テーブル配列（Pass 1）」を先に出力してから「サブテーブル `[sub]` およびテーブル配列 `[[items]]`（Pass 2）」を出力するため、親テーブルのキーが直前のサブテーブル見出し配下へ吸い込まれません。
> * **原子的保存：** `write_table_atomic_to_file` / `write_document_atomic_to_file` は `File::write_atomic_text` により一時ファイル経由で原子的に置き換え保存を行います。なお、`TomlDocument` にはこれらの関数へ委譲する固有メソッド（`read_from_reader` 等）も用意されています。
> * **正規インポートパス：** 必ず `dotrs::System::Text::Toml::*` から参照してください（`dotrs::prelude` には含まれません）。

## 関数一覧

### 文字列解析（2 件）

| 関数 | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `parse` | 独自拡張 | `TomlResult<TomlTable>` | 既定オプション（TOML v1.0.0 厳格準拠）で TOML 文字列を `TomlTable` へ解析します | [例](../../examples/System.Text.Toml/TomlFunctions.md#parse) |
| `parse_with` | 独自拡張 | `TomlResult<TomlTable>` | 指定した `ParseOptions` で TOML 文字列を `TomlTable` へ解析します | [例](../../examples/System.Text.Toml/TomlFunctions.md#parse_with) |

### 正規シリアライズ（2 件）

| 関数 | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `to_string` | 独自拡張 | `TomlResult<String>` | 既定の `SerializeOptions` で `TomlTable` を TOML v1.0.0 正規文字列へ変換します | [例](../../examples/System.Text.Toml/TomlFunctions.md#to_string) |
| `to_string_with` | 独自拡張 | `TomlResult<String>` | 指定した `SerializeOptions` で `TomlTable` を TOML v1.0.0 正規文字列へ変換します | [例](../../examples/System.Text.Toml/TomlFunctions.md#to_string_with) |

### 型変換（3 件）

| 関数 | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `from_str` | 独自拡張 | `TomlResult<T>` | 既定オプションで TOML 文字列を指定型 `T: FromToml` へデコードします | [例](../../examples/System.Text.Toml/TomlFunctions.md#from_str) |
| `from_str_with` | 独自拡張 | `TomlResult<T>` | 指定した `ParseOptions` で TOML 文字列を指定型 `T: FromToml` へデコードします | [例](../../examples/System.Text.Toml/TomlFunctions.md#from_str_with) |
| `to_toml_string` | 独自拡張 | `TomlResult<String>` | 指定型 `T: ToToml` を TOML v1.0.0 正規文字列へ変換します（ルートはテーブル必須） | [例](../../examples/System.Text.Toml/TomlFunctions.md#to_toml_string) |

### ストリーム入出力（10 件）

| 関数 | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `read_table_from_reader` | 独自拡張 | `TomlResult<TomlTable>` | 既定オプションで `Read` ストリームから `TomlTable` を読み込みます | [例](../../examples/System.Text.Toml/TomlFunctions.md#read_table_from_reader) |
| `read_table_from_reader_with` | 独自拡張 | `TomlResult<TomlTable>` | 指定した `ParseOptions`（`max_bytes` 事前遮断付き）で `Read` から `TomlTable` を読み込みます | [例](../../examples/System.Text.Toml/TomlFunctions.md#read_table_from_reader_with) |
| `write_table_to_writer` | 独自拡張 | `TomlResult<()>` | 既定オプションで `TomlTable` を `Write` ストリームへ書き出します | [例](../../examples/System.Text.Toml/TomlFunctions.md#write_table_to_writer) |
| `write_table_to_writer_with` | 独自拡張 | `TomlResult<()>` | 指定した `SerializeOptions` で `TomlTable` を `Write` ストリームへ書き出します | [例](../../examples/System.Text.Toml/TomlFunctions.md#write_table_to_writer_with) |
| `read_document_from_reader` | 独自拡張 | `TomlResult<TomlDocument>` | 既定オプションで `Read` ストリームから無損失 `TomlDocument` を読み込みます | [例](../../examples/System.Text.Toml/TomlFunctions.md#read_document_from_reader) |
| `read_document_from_reader_with` | 独自拡張 | `TomlResult<TomlDocument>` | 指定した `ParseOptions` で `Read` ストリームから無損失 `TomlDocument` を読み込みます | [例](../../examples/System.Text.Toml/TomlFunctions.md#read_document_from_reader_with) |
| `write_document_to_writer` | 独自拡張 | `TomlResult<()>` | 無損失 `TomlDocument` を元表記のまま `Write` ストリームへ書き出します | [例](../../examples/System.Text.Toml/TomlFunctions.md#write_document_to_writer) |
| `read_from_reader` | 独自拡張 | `TomlResult<T>` | 既定オプションで `Read` ストリームから型 `T: FromToml` をデコードします | [例](../../examples/System.Text.Toml/TomlFunctions.md#read_from_reader) |
| `read_from_reader_with` | 独自拡張 | `TomlResult<T>` | 指定した `ParseOptions` で `Read` ストリームから型 `T: FromToml` をデコードします | [例](../../examples/System.Text.Toml/TomlFunctions.md#read_from_reader_with) |
| `write_to_writer` | 独自拡張 | `TomlResult<()>` | 型 `T: ToToml` を `Write` ストリームへ書き出します（ルートはテーブル必須） | [例](../../examples/System.Text.Toml/TomlFunctions.md#write_to_writer) |

### ファイル入出力（12 件）

| 関数 | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `read_table_from_file` | 独自拡張 | `TomlResult<TomlTable>` | 既定オプションでファイルから `TomlTable` を読み込みます | [例](../../examples/System.Text.Toml/TomlFunctions.md#read_table_from_file) |
| `read_table_from_file_with` | 独自拡張 | `TomlResult<TomlTable>` | 指定した `ParseOptions`（事前サイズ遮断付き）でファイルから `TomlTable` を読み込みます | [例](../../examples/System.Text.Toml/TomlFunctions.md#read_table_from_file_with) |
| `write_table_to_file` | 独自拡張 | `TomlResult<()>` | 既定オプションで `TomlTable` をファイルへ書き出します | [例](../../examples/System.Text.Toml/TomlFunctions.md#write_table_to_file) |
| `write_table_to_file_with` | 独自拡張 | `TomlResult<()>` | 指定した `SerializeOptions` で `TomlTable` をファイルへ書き出します | [例](../../examples/System.Text.Toml/TomlFunctions.md#write_table_to_file_with) |
| `write_table_atomic_to_file` | 独自拡張 | `TomlResult<()>` | `TomlTable` を一時ファイル経由で原子的に保存します | [例](../../examples/System.Text.Toml/TomlFunctions.md#write_table_atomic_to_file) |
| `read_document_from_file` | 独自拡張 | `TomlResult<TomlDocument>` | 既定オプションでファイルから無損失 `TomlDocument` を読み込みます | [例](../../examples/System.Text.Toml/TomlFunctions.md#read_document_from_file) |
| `read_document_from_file_with` | 独自拡張 | `TomlResult<TomlDocument>` | 指定した `ParseOptions` でファイルから無損失 `TomlDocument` を読み込みます | [例](../../examples/System.Text.Toml/TomlFunctions.md#read_document_from_file_with) |
| `write_document_to_file` | 独自拡張 | `TomlResult<()>` | 無損失 `TomlDocument` を元表記のままファイルへ書き出します | [例](../../examples/System.Text.Toml/TomlFunctions.md#write_document_to_file) |
| `write_document_atomic_to_file` | 独自拡張 | `TomlResult<()>` | 無損失 `TomlDocument` を一時ファイル経由で原子的に保存します | [例](../../examples/System.Text.Toml/TomlFunctions.md#write_document_atomic_to_file) |
| `read_from_file` | 独自拡張 | `TomlResult<T>` | 既定オプションでファイルから型 `T: FromToml` をデコードします | [例](../../examples/System.Text.Toml/TomlFunctions.md#read_from_file) |
| `read_from_file_with` | 独自拡張 | `TomlResult<T>` | 指定した `ParseOptions` でファイルから型 `T: FromToml` をデコードします | [例](../../examples/System.Text.Toml/TomlFunctions.md#read_from_file_with) |
| `write_to_file` | 独自拡張 | `TomlResult<()>` | 型 `T: ToToml` をファイルへ書き出します（ルートはテーブル必須） | [例](../../examples/System.Text.Toml/TomlFunctions.md#write_to_file) |

## メソッド詳細

### parse
[コード例を見る](../../examples/System.Text.Toml/TomlFunctions.md#parse)

```rust
pub fn parse(input: &str) -> TomlResult<TomlTable>
```

既定の `ParseOptions::default()`（TOML v1.0.0 厳格準拠・先頭 BOM スキップ・閏秒 `60` 保持・既定 `TomlQuota`）を用いて `input` を解析し、キー定義順を保持する第 1 層 `TomlTable` を返します。内部では `parse_with(input, &ParseOptions::default())` を呼び出します。

* **引数：**
  * `input: &str` — 解析対象の TOML テキスト
* **戻り値：** 解析結果のルートテーブル `Ok(TomlTable)`
* **エラー・境界挙動：**
  * 入力長が既定 `max_bytes`（16 MiB）を超える場合、先頭 BOM 除去の前に `TomlErrorKind::QuotaExceeded` を返します。
  * キー階層・配列・インラインテーブルのネストが `max_depth`（128）を超える場合、総キー数が `max_keys`（65,536）を超える場合、配列またはテーブル配列要素数が `max_array_len`（65,536）を超える場合に `QuotaExceeded` を返します。
  * 構文違反・行末の余剰トークンは `SyntaxError`、未閉じ配列／インラインテーブルは `UnexpectedEof`、禁止制御文字は `InvalidControlChar`、不正エスケープは `InvalidEscape`、数値書式違反は `InvalidNumber`、`i64` 超過は `NumberOverflow`、暦日・時刻違反は `InvalidDateTime` を返します。
  * 4 状態スコープ検査により、キー重複は `DuplicateKey`、テーブル再定義は `TableRedefinition`、インラインテーブルへの追記／見出し再定義は `InlineTableFrozen`、スカラー／静的配列／テーブル配列との種別衝突は `KeyConflict` を返します。

### parse_with
[コード例を見る](../../examples/System.Text.Toml/TomlFunctions.md#parse_with)

```rust
pub fn parse_with(input: &str, options: &ParseOptions) -> TomlResult<TomlTable>
```

指定した `ParseOptions` に従って `input` を解析し、第 1 層 `TomlTable` を返します。配列・インラインテーブルのネストは明示スタックによる非再帰処理で展開されます。

* **引数：**
  * `input: &str` — 解析対象の TOML テキスト
  * `options: &ParseOptions` — 準拠バージョン（`V1_0` / `V1_1`）・BOM 方針・閏秒方針・クォータ上限
* **戻り値：** 解析結果のルートテーブル `Ok(TomlTable)`
* **エラー・境界挙動：**
  * `options.bom_policy` が `BomPolicy::Reject` かつ先頭が `\u{FEFF}` の場合、行 `1`・列 `1`・バイト位置 `0` の `UnexpectedBom` を返します。`BomPolicy::Skip` の場合は先頭 BOM を取り除いて解析を継続します。
  * `options.version` が `TomlVersion::V1_0` の場合、インラインテーブル内の改行・コメント・末尾カンマを `SyntaxError` で拒否します。`TomlVersion::V1_1` ではこれらと `\e`・`\xHH`・秒省略時刻を受理します。
  * `options.leap_second_policy` に従い、秒 `60` を保持（`Allow`）・秒 `59` へ丸め（`ClampTo59`）・`InvalidDateTime` で拒否（`Reject`）します。
  * クォータ超過およびスコープ違反の条件は `parse` と同一規則（ただし上限値は `options.quota`）で検査されます。

### to_string
[コード例を見る](../../examples/System.Text.Toml/TomlFunctions.md#to_string)

```rust
pub fn to_string(table: &TomlTable) -> TomlResult<String>
```

既定の `SerializeOptions::default()`（空の中間親テーブル見出しを省略・改行 LF・`max_depth` = `128`）で `TomlTable` を TOML v1.0.0 準拠の正規文字列へシリアライズします。内部では `to_string_with(table, &SerializeOptions::default())` を呼び出します。

* **引数：**
  * `table: &TomlTable` — シリアライズ対象のルートテーブル
* **戻り値：** TOML v1.0.0 準拠の正規文字列 `Ok(String)`
* **エラー・境界挙動：**
  * ネスト深度が既定 `max_depth`（128）を超える場合に `TomlErrorKind::QuotaExceeded` を返します。
  * 空のサブテーブルは `[empty]` として見出しを維持し、空テーブルを含むテーブル配列は `[[items]]` として見出しを維持します。

### to_string_with
[コード例を見る](../../examples/System.Text.Toml/TomlFunctions.md#to_string_with)

```rust
pub fn to_string_with(table: &TomlTable, options: &SerializeOptions) -> TomlResult<String>
```

指定した `SerializeOptions` で `TomlTable` を TOML v1.0.0 準拠の正規文字列へシリアライズします。各テーブル階層において 2 パス出力を行います。

1. パス 1：スカラー値および通常配列（空配列・全要素がテーブルではない異種混合配列を含む）を `key = value` 形式で先に書き出します。
2. パス 2：サブテーブル（`[sub]`）および全要素が `TomlValue::Table` である非空配列（`[[items]]`）を後から書き出します。これにより、サブテーブル挿入後に親テーブルへ追加されたスカラーキーがサブテーブルに吸い込まれる事故を防ぎます。

* **引数：**
  * `table: &TomlTable` — シリアライズ対象のルートテーブル
  * `options: &SerializeOptions` — 空の中間親テーブル見出し省略の有無・改行コード（`Lf` / `Crlf`）・最大出力深度
* **戻り値：** TOML v1.0.0 準拠の正規文字列 `Ok(String)`
* **エラー・境界挙動：**
  * テーブル階層またはインライン値（配列／インラインテーブル）の深度が `options.max_depth` を超える場合、`QuotaExceeded` を返します。
  * 浮動小数点の `NaN` は `nan`、`+inf` は `inf`、`-inf` は `-inf` として出力し、小数点も指数表記も持たない整数値 float（例：`1.0`）には必ず `.0` を補って型を維持します。
  * `options.omit_empty_parent_tables` が `true` のとき、パス 1 要素を持たずパス 2 要素のみを持つ非ルート非配列要素テーブルの見出しは省略します。パス 1 もパス 2 も持たない空テーブルは常に見出しを出力します。

### from_str
[コード例を見る](../../examples/System.Text.Toml/TomlFunctions.md#from_str)

```rust
pub fn from_str<T: FromToml>(input: &str) -> TomlResult<T>
```

既定の `ParseOptions::default()` で `input` を解析し、ルート `TomlValue::Table` を [`FromToml`](./types/TomlTraits.md#fromtoml_from_toml) 経由で型 `T` へデコードします。内部では `from_str_with(input, &ParseOptions::default())` を呼び出します。

* **引数：**
  * `input: &str` — 解析対象の TOML テキスト
* **戻り値：** デコードされた値 `Ok(T)`
* **エラー・境界挙動：**
  * `parse` の全エラー（構文違反・スコープ違反・クォータ超過等）に加え、`T::from_toml` が返す `TypeMismatch` / `KeyNotFound` / `UnknownKey` / `ValueOutOfRange` / `InvalidDateTime` を返します。
  * [`TomlTableDecoder`](./types/TomlTraits.md#tomltabledecodera) を利用した構造体では、エラー発生フィールドまでのドットパス（例：`pool.max_connections`）が `TomlError::key_path()` に格納されます。

### from_str_with
[コード例を見る](../../examples/System.Text.Toml/TomlFunctions.md#from_str_with)

```rust
pub fn from_str_with<T: FromToml>(input: &str, options: &ParseOptions) -> TomlResult<T>
```

指定した `ParseOptions` で `input` を `parse_with` により解析したうえで、`T::from_toml(&TomlValue::Table(table))` を呼び出して型 `T` を復元します。

* **引数：**
  * `input: &str` — 解析対象の TOML テキスト
  * `options: &ParseOptions` — 解析バージョン・BOM 方針・閏秒方針・クォータ上限
* **戻り値：** デコードされた値 `Ok(T)`
* **エラー・境界挙動：**
  * `parse_with` が返すエラー、または `T::from_toml` が返すデコードエラーをそのまま伝播します。
  * ルート型は必ずテーブルとして `T::from_toml` へ渡されるため、スカラー型や `Vec<T>` を直接指定した場合は `TypeMismatch` になります。

### to_toml_string
[コード例を見る](../../examples/System.Text.Toml/TomlFunctions.md#to_toml_string)

```rust
pub fn to_toml_string<T: ToToml>(value: &T) -> TomlResult<String>
```

[`ToToml::to_toml`](./types/TomlTraits.md#totoml_to_toml) で `value` を `TomlValue` へ変換し、ルートが `TomlValue::Table` であることを確認したうえで `to_string` により TOML v1.0.0 正規文字列へシリアライズします。

* **引数：**
  * `value: &T` — シリアライズ対象の値（`to_toml()` が `TomlValue::Table` を返す型）
* **戻り値：** TOML v1.0.0 準拠の正規文字列 `Ok(String)`
* **エラー・境界挙動：**
  * `value.to_toml()` が `TomlValue::Table` 以外（文字列・整数・浮動小数点・真偽値・日時・配列）を返した場合、ルート制約違反として `TomlErrorKind::TypeMismatch` を返します。
  * テーブルのシリアライズ時にネスト深度が既定 `max_depth`（128）を超える場合、`QuotaExceeded` を返します。

### read_table_from_reader
[コード例を見る](../../examples/System.Text.Toml/TomlFunctions.md#read_table_from_reader)

```rust
pub fn read_table_from_reader<R: Read>(reader: &mut R) -> TomlResult<TomlTable>
```

任意の `dotrs::System::IO::Read` ストリームから既定の `ParseOptions::default()`（`max_bytes` = 16 MiB 事前遮断付き）で読み込み、第 1 層 `TomlTable` を返します。内部では `read_table_from_reader_with(reader, &ParseOptions::default())` を呼び出します。

* **引数：**
  * `reader: &mut R` — 読み取り元ストリーム（`R: Read`）
* **戻り値：** 解析結果のルートテーブル `Ok(TomlTable)`
* **エラー・境界挙動：**
  * 読み込みバイト数の累計が 16 MiB を超えた時点で読み取りを即座に打ち切り、`QuotaExceeded` を返します。
  * バイト列が有効な UTF-8 でない場合は `InvalidUtf8`、`Read` が失敗した場合は `TomlError::from(IoError)`（`Io` / `InvalidUtf8` / `UnexpectedEof` 等）を返します。
  * UTF-8 化後の構文・スコープ・クォータ違反は `parse_with` の規則で返ります。

### read_table_from_reader_with
[コード例を見る](../../examples/System.Text.Toml/TomlFunctions.md#read_table_from_reader_with)

```rust
pub fn read_table_from_reader_with<R: Read>(
    reader: &mut R,
    options: &ParseOptions,
) -> TomlResult<TomlTable>
```

指定した `ParseOptions` を適用して `Read` ストリームから上限付き UTF-8 読み込み（`4096` バイトチャンク）を行い、`parse_with` で `TomlTable` を構築します。無限ストリームなどに対して全量をメモリへ溜め込む前に `options.quota.max_bytes` で遮断します。

* **引数：**
  * `reader: &mut R` — 読み取り元ストリーム（`R: Read`）
  * `options: &ParseOptions` — 解析オプションおよび上限クォータ
* **戻り値：** 解析結果のルートテーブル `Ok(TomlTable)`
* **エラー・境界挙動：**
  * リーダーが要求チャンク長（4096 バイト）を超える値 `n` を返した場合、`TomlErrorKind::Io` を返します。
  * 累計長加算のオーバーフローまたは `next_len > options.quota.max_bytes` となった瞬間に `QuotaExceeded` を返します。
  * 不正 UTF-8 は `InvalidUtf8`、I/O エラーは `TomlError::from(IoError)`、解析失敗は `parse_with` のエラーを返します。

### write_table_to_writer
[コード例を見る](../../examples/System.Text.Toml/TomlFunctions.md#write_table_to_writer)

```rust
pub fn write_table_to_writer<W: Write>(writer: &mut W, table: &TomlTable) -> TomlResult<()>
```

既定の `SerializeOptions::default()` で `TomlTable` を TOML v1.0.0 正規文字列へ変換し、`writer.write_all` と `writer.flush` を実行します。内部では `write_table_to_writer_with(writer, table, &SerializeOptions::default())` を呼び出します。

* **引数：**
  * `writer: &mut W` — 出力先ストリーム（`W: Write`）
  * `table: &TomlTable` — 書き出すルートテーブル
* **戻り値：** 成功時は `Ok(())`
* **エラー・境界挙動：**
  * ネスト深度超過時は `QuotaExceeded` を返し、`writer` へは一切書き込みません。
  * `write_all` または `flush` の失敗時は `TomlError::from(IoError)` を返します。

### write_table_to_writer_with
[コード例を見る](../../examples/System.Text.Toml/TomlFunctions.md#write_table_to_writer_with)

```rust
pub fn write_table_to_writer_with<W: Write>(
    writer: &mut W,
    table: &TomlTable,
    options: &SerializeOptions,
) -> TomlResult<()>
```

指定した `SerializeOptions` で `table` を `to_string_with` により直列化し、UTF-8 バイト列として `writer` へ全量書き込みおよびフラッシュを行います。

* **引数：**
  * `writer: &mut W` — 出力先ストリーム（`W: Write`）
  * `table: &TomlTable` — 書き出すルートテーブル
  * `options: &SerializeOptions` — 空親テーブル見出し省略・改行コード・最大深度
* **戻り値：** 成功時は `Ok(())`
* **エラー・境界挙動：**
  * `to_string_with` が深度超過で `QuotaExceeded` を返した場合、書き込みを行わずにエラーを返します。
  * `write_all` または `flush` の失敗時は `TomlError::from(IoError)` を返します。

### read_document_from_reader
[コード例を見る](../../examples/System.Text.Toml/TomlFunctions.md#read_document_from_reader)

```rust
pub fn read_document_from_reader<R: Read>(reader: &mut R) -> TomlResult<TomlDocument>
```

既定の `ParseOptions::default()` で `Read` ストリームからコメント・空行・改行種別・元リテラル表記を保持する第 2 層 `TomlDocument` を読み込みます。内部では `read_document_from_reader_with(reader, &ParseOptions::default())` を呼び出します。

* **引数：**
  * `reader: &mut R` — 読み取り元ストリーム（`R: Read`）
* **戻り値：** 無損失ドキュメント `Ok(TomlDocument)`
* **エラー・境界挙動：**
  * `max_bytes`（既定 16 MiB）超過で即座に `QuotaExceeded` を返します。
  * 不正 UTF-8 は `InvalidUtf8`、I/O 失敗は `TomlError::from(IoError)`、構文・スコープ・クォータ違反は `TomlDocument::parse_with` と同じエラーを返します。

### read_document_from_reader_with
[コード例を見る](../../examples/System.Text.Toml/TomlFunctions.md#read_document_from_reader_with)

```rust
pub fn read_document_from_reader_with<R: Read>(
    reader: &mut R,
    options: &ParseOptions,
) -> TomlResult<TomlDocument>
```

指定した `ParseOptions` で `Read` ストリームから `options.quota.max_bytes` 上限付き UTF-8 読み込み（`4096` バイトチャンク）を行い、`TomlDocument::parse_with` で無損失ドキュメントを構築します。

* **引数：**
  * `reader: &mut R` — 読み取り元ストリーム（`R: Read`）
  * `options: &ParseOptions` — 準拠バージョン・BOM 方針・閏秒方針・クォータ上限
* **戻り値：** 無損失ドキュメント `Ok(TomlDocument)`
* **エラー・境界挙動：**
  * リーダーが要求長を超えるバイト数を返した場合は `Io`、累計長が `options.quota.max_bytes` を超えた場合は `QuotaExceeded`、不正 UTF-8 は `InvalidUtf8` を返します。
  * 解析時には `BomPolicy::Reject` による `UnexpectedBom` や、4 状態スコープ検査・ネスト深度・キー数・配列長検査が適用されます。

### write_document_to_writer
[コード例を見る](../../examples/System.Text.Toml/TomlFunctions.md#write_document_to_writer)

```rust
pub fn write_document_to_writer<W: Write>(writer: &mut W, doc: &TomlDocument) -> TomlResult<()>
```

`doc.to_toml_string()` で得た無損失 TOML テキストを `writer.write_all` と `writer.flush` で書き出します。元のコメント・空行・改行種別・元リテラル表記を保持するため、`SerializeOptions` は受け取りません。

* **引数：**
  * `writer: &mut W` — 出力先ストリーム（`W: Write`）
  * `doc: &TomlDocument` — 書き出す無損失ドキュメント
* **戻り値：** 成功時は `Ok(())`
* **エラー・境界挙動：**
  * `write_all` または `flush` が失敗した場合、`TomlError::from(IoError)` を返します。

### read_from_reader
[コード例を見る](../../examples/System.Text.Toml/TomlFunctions.md#read_from_reader)

```rust
pub fn read_from_reader<T: FromToml, R: Read>(reader: &mut R) -> TomlResult<T>
```

既定の `ParseOptions::default()` で `Read` ストリームから `TomlTable` を読み込み、[`FromToml`](./types/TomlTraits.md#fromtoml_from_toml) 経由で型 `T` へデコードします。内部では `read_from_reader_with(reader, &ParseOptions::default())` を呼び出します。

* **引数：**
  * `reader: &mut R` — 読み取り元ストリーム（`R: Read`）
* **戻り値：** デコードされた値 `Ok(T)`
* **エラー・境界挙動：**
  * ストリーム読み込みの `QuotaExceeded` / `InvalidUtf8` / `Io` エラー、構文・スコープ違反、および `T::from_toml` の変換エラーを返します。

### read_from_reader_with
[コード例を見る](../../examples/System.Text.Toml/TomlFunctions.md#read_from_reader_with)

```rust
pub fn read_from_reader_with<T: FromToml, R: Read>(
    reader: &mut R,
    options: &ParseOptions,
) -> TomlResult<T>
```

指定した `ParseOptions` を用いて `read_table_from_reader_with` で `TomlTable` を構築し、`T::from_toml(&TomlValue::Table(table))` により型 `T` を復元します。

* **引数：**
  * `reader: &mut R` — 読み取り元ストリーム（`R: Read`）
  * `options: &ParseOptions` — 準拠バージョン・BOM 方針・閏秒方針・クォータ上限
* **戻り値：** デコードされた値 `Ok(T)`
* **エラー・境界挙動：**
  * 読み込み・解析時のクォータ超過・不正 UTF-8・構文／スコープ違反、および `T::from_toml` の `TypeMismatch` / `KeyNotFound` / `UnknownKey` / `ValueOutOfRange` / `InvalidDateTime` を返します。

### write_to_writer
[コード例を見る](../../examples/System.Text.Toml/TomlFunctions.md#write_to_writer)

```rust
pub fn write_to_writer<T: ToToml, W: Write>(writer: &mut W, value: &T) -> TomlResult<()>
```

`to_toml_string(value)` で型 `T` を TOML v1.0.0 正規文字列へ変換し、`writer.write_all` と `writer.flush` で書き出します。

* **引数：**
  * `writer: &mut W` — 出力先ストリーム（`W: Write`）
  * `value: &T` — 書き出す値（`to_toml()` が `TomlValue::Table` を返す型）
* **戻り値：** 成功時は `Ok(())`
* **エラー・境界挙動：**
  * `value.to_toml()` がテーブル以外を返した場合は `TypeMismatch` を返し、`writer` への書き込みを行いません。
  * ネスト深度超過時は `QuotaExceeded`、ストリーム書き込み／フラッシュ失敗時は `TomlError::from(IoError)` を返します。

### read_table_from_file
[コード例を見る](../../examples/System.Text.Toml/TomlFunctions.md#read_table_from_file)

```rust
#[cfg(feature = "fs")]
pub fn read_table_from_file(path: impl AsPath) -> TomlResult<TomlTable>
```

既定の `ParseOptions::default()` で指定パスのファイルから `TomlTable` を読み込みます。`dotrs` クレートの `toml` Feature 有効時は自動的に利用可能です。内部では `read_table_from_file_with(path, &ParseOptions::default())` を呼び出します。

* **引数：**
  * `path: impl AsPath` — 読み込み対象ファイルパス
* **戻り値：** 解析結果のルートテーブル `Ok(TomlTable)`
* **エラー・境界挙動：**
  * ファイルオープン失敗やメタデータ取得失敗時は `TomlError::from(IoError)` を返します。
  * `file.len()` が既定 `max_bytes`（16 MiB）を超える場合は 1 バイトも読み込まずに `QuotaExceeded` を返します。
  * 読み込み中にファイルが膨張して `max_bytes` を超えた場合も `QuotaExceeded` を返します。

### read_table_from_file_with
[コード例を見る](../../examples/System.Text.Toml/TomlFunctions.md#read_table_from_file_with)

```rust
#[cfg(feature = "fs")]
pub fn read_table_from_file_with(
    path: impl AsPath,
    options: &ParseOptions,
) -> TomlResult<TomlTable>
```

指定した `ParseOptions` でファイルを上限付き読み込み（`File::open` → `file.len()` 事前遮断 → `BufReader` 経由の 4096 バイトチャンク上限検査）し、`parse_with` で `TomlTable` を構築します。

* **引数：**
  * `path: impl AsPath` — 読み込み対象ファイルパス
  * `options: &ParseOptions` — 準拠バージョン・BOM 方針・閏秒方針・クォータ上限
* **戻り値：** 解析結果のルートテーブル `Ok(TomlTable)`
* **エラー・境界挙動：**
  * ファイルサイズまたは読み込み累計長が `options.quota.max_bytes` を超える場合に `QuotaExceeded` を返します。
  * 不正 UTF-8 は `InvalidUtf8`、I/O 失敗は `TomlError::from(IoError)`、解析失敗は `parse_with` のエラーを返します。

### write_table_to_file
[コード例を見る](../../examples/System.Text.Toml/TomlFunctions.md#write_table_to_file)

```rust
#[cfg(feature = "fs")]
pub fn write_table_to_file(path: impl AsPath, table: &TomlTable) -> TomlResult<()>
```

既定の `SerializeOptions::default()` で `table` を TOML v1.0.0 正規文字列へ変換し、`File::write_all_text` で指定パスへ保存します。内部では `write_table_to_file_with(path, table, &SerializeOptions::default())` を呼び出します。

* **引数：**
  * `path: impl AsPath` — 保存先ファイルパス
  * `table: &TomlTable` — 保存対象のルートテーブル
* **戻り値：** 成功時は `Ok(())`
* **エラー・境界挙動：**
  * 深度超過時は `QuotaExceeded` を返し、ファイル書き込みを行いません。
  * ファイル作成・書き込み失敗時は `TomlError::from(IoError)` を返します。

### write_table_to_file_with
[コード例を見る](../../examples/System.Text.Toml/TomlFunctions.md#write_table_to_file_with)

```rust
#[cfg(feature = "fs")]
pub fn write_table_to_file_with(
    path: impl AsPath,
    table: &TomlTable,
    options: &SerializeOptions,
) -> TomlResult<()>
```

指定した `SerializeOptions` で `table` を `to_string_with` により直列化し、`File::write_all_text` でファイルへ保存します。

* **引数：**
  * `path: impl AsPath` — 保存先ファイルパス
  * `table: &TomlTable` — 保存対象のルートテーブル
  * `options: &SerializeOptions` — 空親テーブル見出し省略・改行コード・最大出力深度
* **戻り値：** 成功時は `Ok(())`
* **エラー・境界挙動：**
  * ネスト深度が `options.max_depth` を超える場合は `QuotaExceeded` を返し、ファイルを変更しません。
  * I/O 失敗時は `TomlError::from(IoError)` を返します。

### write_table_atomic_to_file
[コード例を見る](../../examples/System.Text.Toml/TomlFunctions.md#write_table_atomic_to_file)

```rust
#[cfg(feature = "fs")]
pub fn write_table_atomic_to_file(path: impl AsPath, table: &TomlTable) -> TomlResult<()>
```

既定の `SerializeOptions::default()`（`to_string`）で `table` を正規文字列へ変換し、`File::write_atomic_text` により一時ファイル経由で原子的に保存します。書き込み途中の障害によるファイル破損を防ぎたい設定ファイル更新に適しています。

* **引数：**
  * `path: impl AsPath` — 保存先ファイルパス
  * `table: &TomlTable` — 保存対象のルートテーブル
* **戻り値：** 成功時は `Ok(())`
* **エラー・境界挙動：**
  * 深度超過時は `QuotaExceeded` を返し、元ファイルを保持します。
  * 一時ファイル作成・フラッシュ・置換失敗時は `TomlError::from(IoError)` を返します。

### read_document_from_file
[コード例を見る](../../examples/System.Text.Toml/TomlFunctions.md#read_document_from_file)

```rust
#[cfg(feature = "fs")]
pub fn read_document_from_file(path: impl AsPath) -> TomlResult<TomlDocument>
```

既定の `ParseOptions::default()` でファイルからコメント・空行・改行種別・元リテラル表記を保持する無損失 `TomlDocument` を読み込みます。内部では `read_document_from_file_with(path, &ParseOptions::default())` を呼び出します。

* **引数：**
  * `path: impl AsPath` — 読み込み対象ファイルパス
* **戻り値：** 無損失ドキュメント `Ok(TomlDocument)`
* **エラー・境界挙動：**
  * `file.len()` および読み込み累計長が既定 `max_bytes`（16 MiB）を超える場合は `QuotaExceeded` を返します。
  * 不正 UTF-8 は `InvalidUtf8`、I/O 失敗は `TomlError::from(IoError)`、解析失敗は `TomlDocument::parse_with` のエラーを返します。

### read_document_from_file_with
[コード例を見る](../../examples/System.Text.Toml/TomlFunctions.md#read_document_from_file_with)

```rust
#[cfg(feature = "fs")]
pub fn read_document_from_file_with(
    path: impl AsPath,
    options: &ParseOptions,
) -> TomlResult<TomlDocument>
```

指定した `ParseOptions` でファイルを上限付き読み込み（`file.len()` 事前遮断＋`BufReader` チャンク上限検査）し、`TomlDocument::parse_with` で無損失ドキュメントを構築します。

* **引数：**
  * `path: impl AsPath` — 読み込み対象ファイルパス
  * `options: &ParseOptions` — 準拠バージョン・BOM 方針・閏秒方針・クォータ上限
* **戻り値：** 無損失ドキュメント `Ok(TomlDocument)`
* **エラー・境界挙動：**
  * サイズ超過時は `QuotaExceeded`、不正 UTF-8 は `InvalidUtf8`、I/O 失敗は `TomlError::from(IoError)`、構文／スコープ／BOM 拒否等は `TomlDocument::parse_with` のエラーを返します。

### write_document_to_file
[コード例を見る](../../examples/System.Text.Toml/TomlFunctions.md#write_document_to_file)

```rust
#[cfg(feature = "fs")]
pub fn write_document_to_file(path: impl AsPath, doc: &TomlDocument) -> TomlResult<()>
```

`doc.to_toml_string()` の無損失文字列を `File::write_all_text` で指定パスへそのまま保存します。未編集箇所のコメント・空行・改行種別・リテラル表記を維持します。

* **引数：**
  * `path: impl AsPath` — 保存先ファイルパス
  * `doc: &TomlDocument` — 保存対象の無損失ドキュメント
* **戻り値：** 成功時は `Ok(())`
* **エラー・境界挙動：**
  * ファイル作成・書き込み失敗時に `TomlError::from(IoError)` を返します。

### write_document_atomic_to_file
[コード例を見る](../../examples/System.Text.Toml/TomlFunctions.md#write_document_atomic_to_file)

```rust
#[cfg(feature = "fs")]
pub fn write_document_atomic_to_file(path: impl AsPath, doc: &TomlDocument) -> TomlResult<()>
```

`doc.to_toml_string()` の無損失文字列を `File::write_atomic_text` により一時ファイル経由で原子的に保存します。コメント付き設定ファイルの安全なインプレース更新に適しています。

* **引数：**
  * `path: impl AsPath` — 保存先ファイルパス
  * `doc: &TomlDocument` — 保存対象の無損失ドキュメント
* **戻り値：** 成功時は `Ok(())`
* **エラー・境界挙動：**
  * 一時ファイル作成・フラッシュ・置換失敗時に `TomlError::from(IoError)` を返します。

### read_from_file
[コード例を見る](../../examples/System.Text.Toml/TomlFunctions.md#read_from_file)

```rust
#[cfg(feature = "fs")]
pub fn read_from_file<T: FromToml>(path: impl AsPath) -> TomlResult<T>
```

既定の `ParseOptions::default()` でファイルから `TomlTable` を読み込み、[`FromToml`](./types/TomlTraits.md#fromtoml_from_toml) 経由で型 `T` を復元します。内部では `read_from_file_with(path, &ParseOptions::default())` を呼び出します。

* **引数：**
  * `path: impl AsPath` — 読み込み対象ファイルパス
* **戻り値：** デコードされた値 `Ok(T)`
* **エラー・境界挙動：**
  * ファイル I/O・事前サイズ超過・不正 UTF-8・構文／スコープ違反、および `T::from_toml` の変換エラーを返します。

### read_from_file_with
[コード例を見る](../../examples/System.Text.Toml/TomlFunctions.md#read_from_file_with)

```rust
#[cfg(feature = "fs")]
pub fn read_from_file_with<T: FromToml>(
    path: impl AsPath,
    options: &ParseOptions,
) -> TomlResult<T>
```

指定した `ParseOptions` で `read_table_from_file_with` を呼び出し、得られた `TomlTable` を `TomlValue::Table` として `T::from_toml` へ渡してデコードします。

* **引数：**
  * `path: impl AsPath` — 読み込み対象ファイルパス
  * `options: &ParseOptions` — 準拠バージョン・BOM 方針・閏秒方針・クォータ上限
* **戻り値：** デコードされた値 `Ok(T)`
* **エラー・境界挙動：**
  * ファイルサイズ超過・不正 UTF-8・I/O 失敗・解析失敗、および `T::from_toml` の変換エラー（`TypeMismatch` / `KeyNotFound` / `UnknownKey` / `ValueOutOfRange` / `InvalidDateTime`）を返します。

### write_to_file
[コード例を見る](../../examples/System.Text.Toml/TomlFunctions.md#write_to_file)

```rust
#[cfg(feature = "fs")]
pub fn write_to_file<T: ToToml>(path: impl AsPath, value: &T) -> TomlResult<()>
```

`to_toml_string(value)` で型 `T` を TOML v1.0.0 正規文字列へ変換し、`File::write_all_text` で指定パスへ保存します。

* **引数：**
  * `path: impl AsPath` — 保存先ファイルパス
  * `value: &T` — 保存する値（`to_toml()` が `TomlValue::Table` を返す型）
* **戻り値：** 成功時は `Ok(())`
* **エラー・境界挙動：**
  * `value.to_toml()` が `TomlValue::Table` 以外を返した場合は `TypeMismatch` を返し、ファイル書き込みを行いません。
  * 深度超過時は `QuotaExceeded`、ファイル作成・書き込み失敗時は `TomlError::from(IoError)` を返します。
