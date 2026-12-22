[仕様トップ](../index.md) > [System.Text.Yaml](./index.md) > YamlDocumentStream ｜ [このクラスのコード例一覧へ](../../examples/System.Text.Yaml/YamlDocumentStream.md)

# YamlDocumentStream

`---` / `...` マーカーで区切られた複数ドキュメント YAML ストリーム（Kubernetes マニフェスト等）を、ディレクティブ・コメント・空行・インデント・改行コード（LF / CRLF / 末尾改行なし）・アンカー/エイリアス含めて 1 バイト無損失保持するコンテナ型です。各要素は [`YamlDocument`](./YamlDocument.md) として参照・非破壊編集できます。

* **名前空間：** `dotrs::System::Text::Yaml::YamlDocumentStream`（`dotrs::prelude` には含まれないため `use dotrs::System::Text::Yaml::YamlDocumentStream;` または `use dotrs::System::Text::Yaml::*;` で明示的にインポートします）
* **対応する .NET 11 型：** なし（`dotrs` 独自拡張。第 1 層 `parse_all` が返す `Vec<YamlValue>` に対する無損失編集コンテナ）
* **必要な Cargo Feature：** `yaml`（`dotrs` クレートで `features = ["yaml"]` を指定すると `fs` および `dotrs-yaml/fs` が自動有効化され、ファイル I/O メソッド 4 件もそのまま利用できます）

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点・設計方針**
> * **複数ドキュメント境界の無損失保持：** `%YAML` / `%TAG` ディレクティブ行や `...` / `---` 境界は各ドキュメントの `prologue_raw` または `epilogue_raw` にそのまま保持されます。暗黙開始前のコメントは先頭エントリのトリビアに残され、最終ドキュメント以降の空白・コメントはストリーム末尾（`trailing_raw`）に保持されます。
> * **単一文書 [`YamlDocument`](./YamlDocument.md) との使い分け：** 単一文書のみを許容し 2 文書以上を `YamlErrorKind::MultipleDocuments` で拒否したい場合は [`YamlDocument`](./YamlDocument.md)、0〜複数文書を安全に往復・個別編集したい場合は `YamlDocumentStream` を使用します。
> * **個別ドキュメントの非破壊編集：** [`documents_mut`](#documents_mut) で取得した可変スライスから各 [`YamlDocument`](./YamlDocument.md) の `set_path` / `remove_path` / `set_leading_comment` / `set_inline_comment` を呼び出した後に [`to_yaml_string`](#to_yaml_string) を実行すると、未編集の他ドキュメント・ディレクティブ・境界マーカー・末尾コメントは 1 バイトも変化しません。
> * **先頭 UTF-8 BOM の扱い：** `BomPolicy::Skip`（既定）時は入力先頭の UTF-8 BOM が除去され、[`had_bom`](#had_bom) および格納された各 `YamlDocument` の `had_bom()` が `true` を返します。[`to_yaml_string`](#to_yaml_string) は BOM を再出力しないため、BOM を維持する場合は `stream.had_bom()` を確認して先頭に `"\u{FEFF}"` を付与してください。`BomPolicy::Reject` 指定時は `UnexpectedBom` を返します。
> * **セキュリティ防御（第 1 層厳格事前検証・クォータ事前遮断・原子的保存）：** パース時は最初に第 1 層 `parse_all_with_options` を実行し、構文・禁止制御文字・字下げタブ・重複キー・循環/未定義エイリアス・未知タグ方針・`YamlQuota`（`max_documents`・`max_input_bytes`・`max_depth`・`max_nodes`・`max_alias_expansions`・`max_scalar_bytes`）を厳格検証します。ストリームおよびファイル読み込みは 4096 バイト単位で `max_input_bytes` 超過を即時遮断し（ファイルはオープン直後に `file.len()` も事前検査）、[`save_atomic_file`](#save_atomic_file) による原子的置換保存に対応します。
> * **例外廃止と Panic-Free：** すべての失敗はパニックせず `YamlResult<T>`（`Result<T, YamlError>`）として返却されます。

---

## 定義

```rust
#[derive(Clone, Debug)]
pub struct YamlDocumentStream { /* 内部フィールド非公開 */ }
```

`YamlDocumentStream` の全フィールド（`had_bom`, `default_newline`, `documents`, `trailing_raw`）は非公開です。構築・参照・変換は以下に列挙する全 18 個の公開メソッドを通じて行います。

---

## トレイト実装一覧

| トレイト | 振る舞い・仕様 |
| :--- | :--- |
| `Clone` | ストリーム全体（全 [`YamlDocument`](./YamlDocument.md)・末尾トリビア・BOM 情報・改行設定）をディープコピーします |
| `Debug` | 内部構造をデバッグ形式で出力します |
| `Default` | [`YamlDocumentStream::new`](#new) と等しい空ストリームを返します |
| `core::fmt::Display` | [`to_yaml_string`](#to_yaml_string) の結果を無損失でそのまま出力します |

> `YamlDocumentStream` は `Copy`・`PartialEq`・`Eq`・`Hash` を実装していません。意味的な比較を行う場合は [`to_values`](#to_values) で `Vec<YamlValue>` へ変換し、各要素に対して `structural_eq` を使用してください。

---

## メソッド一覧（全 18 件）

### 生成・参照・パース・シリアライズ（9 件）

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `new` | 独自拡張 | `Self` | 空のドキュメントストリームを生成する | [例](../../examples/System.Text.Yaml/YamlDocumentStream.md#new) |
| `had_bom` | 独自拡張 | `bool` | 入力先頭に UTF-8 BOM が含まれていたかを返す（`const fn`） | [例](../../examples/System.Text.Yaml/YamlDocumentStream.md#had_bom) |
| `len` | 独自拡張 | `usize` | 保持しているドキュメント数を返す | [例](../../examples/System.Text.Yaml/YamlDocumentStream.md#len) |
| `is_empty` | 独自拡張 | `bool` | 保持しているドキュメント数が 0 かを返す | [例](../../examples/System.Text.Yaml/YamlDocumentStream.md#is_empty) |
| `documents` | 独自拡張 | `&[YamlDocument]` | 格納されたドキュメント列の参照スライスを返す | [例](../../examples/System.Text.Yaml/YamlDocumentStream.md#documents) |
| `documents_mut` | 独自拡張 | `&mut [YamlDocument]` | 格納されたドキュメント列の可変参照スライスを返す | [例](../../examples/System.Text.Yaml/YamlDocumentStream.md#documents_mut) |
| `parse` | 独自拡張 | `YamlResult<Self>` | 既定オプションでマルチドキュメントストリームを無損失解析する | [例](../../examples/System.Text.Yaml/YamlDocumentStream.md#parse) |
| `parse_with_options` | 独自拡張 | `YamlResult<Self>` | 指定 `YamlParseOptions` で無損失解析する | [例](../../examples/System.Text.Yaml/YamlDocumentStream.md#parse_with_options) |
| `to_yaml_string` | 独自拡張 | `String` | 未編集領域を元バイト列と 1 バイト一致させて再出力する | [例](../../examples/System.Text.Yaml/YamlDocumentStream.md#to_yaml_string) |

### 第 1 層解決変換（2 件）

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `to_values` | 独自拡張 | `YamlResult<Vec<YamlValue>>` | 全ドキュメントを解決済み `Vec<YamlValue>` として取得する | [例](../../examples/System.Text.Yaml/YamlDocumentStream.md#to_values) |
| `to_values_with_options` | 独自拡張 | `YamlResult<Vec<YamlValue>>` | 指定オプションで全ドキュメントを解決済み `Vec<YamlValue>` として取得する | [例](../../examples/System.Text.Yaml/YamlDocumentStream.md#to_values_with_options) |

### ストリーム・ファイル I/O（7 件）

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `read_from` | 独自拡張 | `YamlResult<Self>` | `Read` ストリームから無損失ストリームを読み込む | [例](../../examples/System.Text.Yaml/YamlDocumentStream.md#read_from) |
| `read_from_with_options` | 独自拡張 | `YamlResult<Self>` | オプション付きで `Read` ストリームから読み込む | [例](../../examples/System.Text.Yaml/YamlDocumentStream.md#read_from_with_options) |
| `write_to` | 独自拡張 | `YamlResult<()>` | 無損失ストリームを `Write` ストリームへ書き出す | [例](../../examples/System.Text.Yaml/YamlDocumentStream.md#write_to) |
| `load_file` | 独自拡張 | `YamlResult<Self>` | ファイルから読み込む（クレート内部 `fs`、**`dotrs` の `yaml` で自動有効**） | [例](../../examples/System.Text.Yaml/YamlDocumentStream.md#load_file) |
| `load_file_with_options` | 独自拡張 | `YamlResult<Self>` | オプション付きでファイルから読み込む（`fs`、**`yaml` で自動有効**） | [例](../../examples/System.Text.Yaml/YamlDocumentStream.md#load_file_with_options) |
| `save_file` | 独自拡張 | `YamlResult<()>` | ファイルへ書き出す（`fs`、**`yaml` で自動有効**） | [例](../../examples/System.Text.Yaml/YamlDocumentStream.md#save_file) |
| `save_atomic_file` | 独自拡張 | `YamlResult<()>` | 一時ファイル経由で原子的に保存する（`fs`、**`yaml` で自動有効**） | [例](../../examples/System.Text.Yaml/YamlDocumentStream.md#save_atomic_file) |

---

## メソッド詳細

### new

[コード例を見る](../../examples/System.Text.Yaml/YamlDocumentStream.md#new)

```rust
pub fn new() -> Self
```

ドキュメントを 0 件保持する空の `YamlDocumentStream` を生成します。

* **引数：** なし
* **戻り値：** `had_bom == false`、`len() == 0`、`is_empty() == true`、既定改行 `LineEnding::Lf`、空の `trailing_raw` を持つ空ストリーム。
* **エラー条件 / 境界挙動：** 失敗しません。[`to_yaml_string`](#to_yaml_string) は空文字列 `""` を返します。

### had_bom

[コード例を見る](../../examples/System.Text.Yaml/YamlDocumentStream.md#had_bom)

```rust
pub const fn had_bom(&self) -> bool
```

入力文字列の先頭に UTF-8 BOM（`U+FEFF`）が含まれていたかを返します。

* **引数：** なし
* **戻り値：** `BomPolicy::Skip` 時に先頭 BOM が検出・除去されていれば `true`、それ以外（[`new`](#new) で作成した場合を含む）は `false`。
* **エラー条件 / 境界挙動：** 失敗しません（`const fn`）。[`to_yaml_string`](#to_yaml_string) は BOM を自動で再付与しないため、元ファイルの BOM を維持する場合は本メソッドで判定します。

### len

[コード例を見る](../../examples/System.Text.Yaml/YamlDocumentStream.md#len)

```rust
pub fn len(&self) -> usize
```

ストリーム内に保持している [`YamlDocument`](./YamlDocument.md) の件数を返します。

* **引数：** なし
* **戻り値：** ドキュメント数（空入力・コメントのみ・ディレクティブのみの場合は `0`）。
* **エラー条件 / 境界挙動：** 失敗しません。

### is_empty

[コード例を見る](../../examples/System.Text.Yaml/YamlDocumentStream.md#is_empty)

```rust
pub fn is_empty(&self) -> bool
```

ストリーム内のドキュメント件数が 0 かを返します。

* **引数：** なし
* **戻り値：** `self.len() == 0` であれば `true`、1 件以上であれば `false`。
* **エラー条件 / 境界挙動：** 失敗しません。コメントのみを含む入力では `is_empty() == true` でも [`to_yaml_string`](#to_yaml_string) は元のコメントを保持して返します。

### documents

[コード例を見る](../../examples/System.Text.Yaml/YamlDocumentStream.md#documents)

```rust
pub fn documents(&self) -> &[YamlDocument]
```

格納された [`YamlDocument`](./YamlDocument.md) 列の不変スライスを返します。

* **引数：** なし
* **戻り値：** 出現順のドキュメント参照スライス。
* **エラー条件 / 境界挙動：** 失敗しません。要素アクセスには `.first()`・`.get(index)`・イテレータを使用します。

### documents_mut

[コード例を見る](../../examples/System.Text.Yaml/YamlDocumentStream.md#documents_mut)

```rust
pub fn documents_mut(&mut self) -> &mut [YamlDocument]
```

格納された [`YamlDocument`](./YamlDocument.md) 列の可変スライスを返します。

* **引数：** なし
* **戻り値：** 出現順のドキュメント可変参照スライス。
* **エラー条件 / 境界挙動：** 失敗しません。個別のドキュメントに対して `set_path` / `remove_path` / `set_leading_comment` / `set_inline_comment` を呼び出した後、ストリームの [`to_yaml_string`](#to_yaml_string) で全体を再出力すると未編集ドキュメントや境界マーカーは 1 バイト無損失のまま保たれます。

### parse

[コード例を見る](../../examples/System.Text.Yaml/YamlDocumentStream.md#parse)

```rust
pub fn parse(input: &str) -> YamlResult<Self>
```

既定オプション（`YamlParseOptions::default()`）でマルチドキュメント YAML ストリームを 1 バイト無損失保持で解析します。

* **引数：**
  * `input: &str` — 解析対象の YAML ストリーム文字列
* **戻り値：** パース成功時は `Ok(YamlDocumentStream)`、失敗時は位置情報・日本語メッセージ付き `Err(YamlError)`。
* **エラー条件 / 境界挙動：** [`parse_with_options`](#parse_with_options) へ委譲します。

### parse_with_options

[コード例を見る](../../examples/System.Text.Yaml/YamlDocumentStream.md#parse_with_options)

```rust
pub fn parse_with_options(input: &str, options: &YamlParseOptions) -> YamlResult<Self>
```

指定した `YamlParseOptions` を適用してマルチドキュメント YAML ストリームを無損失解析します。

* **引数：**
  * `input: &str` — 解析対象の YAML ストリーム文字列
  * `options: &YamlParseOptions` — スキーマ・BOM 方針・重複キー方針・マージキー方針・未知タグ方針・クォータ設定
* **戻り値：** 成功時は `Ok(YamlDocumentStream)`、失敗時は `Err(YamlError)`。
* **エラー条件 / 境界挙動：**
  * 最初に第 1 層 `parse_all_with_options` を実行するため、構文・禁止制御文字・字下げタブ・重複キー・循環/未定義エイリアス・未知タグ方針・全クォータ（`max_documents` を含む）が第 1 層と同一基準で厳格検証されます。
  * 先頭 UTF-8 BOM は `BomPolicy::Skip` 時に除去されて `had_bom() == true`、`BomPolicy::Reject` 時に `UnexpectedBom`（1 行目 1 列目）。
  * `%YAML` / `%TAG` ディレクティブ行・`...` 境界・`---` 開始行（行末コメントと改行を含む）は各ドキュメントの `prologue_raw` に保持されます。`---` 直後に同一行インライン値がある場合にも対応します。
  * ドキュメント末尾の `...` ラインおよび改行は `epilogue_raw` に、ストリーム終端の残り空白・コメントは `trailing_raw` に保持されます。
  * 空入力やコメント・空白のみの入力は `len() == 0` のストリームを返し、元テキストは `trailing_raw` として完全保持されます。

### to_yaml_string

[コード例を見る](../../examples/System.Text.Yaml/YamlDocumentStream.md#to_yaml_string)

```rust
pub fn to_yaml_string(&self) -> String
```

未編集領域を元バイト列と 1 バイト完全一致させてマルチ文書 YAML 文字列へ再出力します。

* **引数：** なし
* **戻り値：** 各ドキュメントの [`YamlDocument::to_yaml_string`](./YamlDocument.md#to_yaml_string) 結果とストリーム末尾の `trailing_raw` を連結した `String`。
* **エラー条件 / 境界挙動：** 失敗しません。未編集状態であれば、先頭 UTF-8 BOM を除き入力と 1 バイト完全一致します。`Display` トレイトも内部でこのメソッドを呼び出します。

### to_values

[コード例を見る](../../examples/System.Text.Yaml/YamlDocumentStream.md#to_values)

```rust
pub fn to_values(&self) -> YamlResult<Vec<YamlValue>>
```

ストリーム内の全ドキュメントをアンカー・エイリアス・`<<` 解決済みの第 1 層 `Vec<YamlValue>` として取得します。

* **引数：** なし
* **戻り値：** 成功時は `Ok(Vec<YamlValue>)`、失敗時は `Err(YamlError)`。
* **エラー条件 / 境界挙動：** [`to_values_with_options`](#to_values_with_options) を `YamlParseOptions::default()` で呼び出します。

### to_values_with_options

[コード例を見る](../../examples/System.Text.Yaml/YamlDocumentStream.md#to_values_with_options)

```rust
pub fn to_values_with_options(&self, options: &YamlParseOptions) -> YamlResult<Vec<YamlValue>>
```

指定した `YamlParseOptions` を適用し、[`to_yaml_string`](#to_yaml_string) を第 1 層 `parse_all_with_options` で再解析して全ドキュメントを解決済み `Vec<YamlValue>` として取得します。

* **引数：**
  * `options: &YamlParseOptions` — スキーマ・重複キー方針・マージキー方針・未知タグ方針・クォータ等の解析オプション
* **戻り値：** 成功時は `Ok(Vec<YamlValue>)`、失敗時は `Err(YamlError)`。
* **エラー条件 / 境界挙動：** 個別ドキュメントを [`documents_mut`](#documents_mut) で編集した後でも、アンカー・`<<` マージ解決後の最新値を全ドキュメントまとめて取得できます。

### read_from

[コード例を見る](../../examples/System.Text.Yaml/YamlDocumentStream.md#read_from)

```rust
pub fn read_from<R: Read>(reader: &mut R) -> YamlResult<Self>
```

任意の `dotrs::System::IO::Read` ストリームから既定オプション（`max_input_bytes = 16 MiB`）で無損失 `YamlDocumentStream` を読み込みます。

* **引数：**
  * `reader: &mut R` — 読み取り元ストリーム（`Cursor`、`SliceCursor`、`BufReader<File>` 等）
* **戻り値：** 成功時は `Ok(YamlDocumentStream)`、失敗時は `Err(YamlError)`。
* **エラー条件 / 境界挙動：** [`read_from_with_options`](#read_from_with_options) へ委譲します。

### read_from_with_options

[コード例を見る](../../examples/System.Text.Yaml/YamlDocumentStream.md#read_from_with_options)

```rust
pub fn read_from_with_options<R: Read>(
    reader: &mut R,
    options: &YamlParseOptions,
) -> YamlResult<Self>
```

指定オプション付きで `Read` ストリームから無損失 `YamlDocumentStream` を読み込みます。

* **引数：**
  * `reader: &mut R` — 読み取り元ストリーム
  * `options: &YamlParseOptions` — パース設定および `quota.max_input_bytes` 上限
* **戻り値：** 成功時は `Ok(YamlDocumentStream)`、失敗時は `Err(YamlError)`。
* **エラー条件 / 境界挙動：** 4096 バイト単位でチャンク読み取りし、`options.quota.max_input_bytes` 超過や加算オーバーフローを検出した瞬間に `QuotaExceeded` を返します。先頭の UTF-16 / UTF-32 BOM は `UnexpectedBom`、不正 UTF-8 は `InvalidUtf8`、リーダー異常・I/O 失敗は `Io`（または元 `IoErrorKind` に応じた `InvalidUtf8` / `UnexpectedEof`）を返します。

### write_to

[コード例を見る](../../examples/System.Text.Yaml/YamlDocumentStream.md#write_to)

```rust
pub fn write_to<W: Write>(&self, writer: &mut W) -> YamlResult<()>
```

[`to_yaml_string`](#to_yaml_string) の UTF-8 バイト列を任意の `dotrs::System::IO::Write` ストリームへ書き出し、`flush` まで実行します。

* **引数：**
  * `writer: &mut W` — 書き出し先ストリーム（`Cursor<Vec<u8>>`、`BufWriter<File>` 等）
* **戻り値：** 全バイト書き込みと `flush` が成功すれば `Ok(())`、失敗時は `Err(YamlError)`。
* **エラー条件 / 境界挙動：** 書き込みまたは `flush` の失敗時は元の `IoError` を `YamlError`（`io_error_kind()` 付き）へ変換して返します。

### load_file

[コード例を見る](../../examples/System.Text.Yaml/YamlDocumentStream.md#load_file)

```rust
#[cfg(feature = "fs")]
pub fn load_file(path: impl AsPath) -> YamlResult<Self>
```

指定パスのファイルから既定オプションで無損失 `YamlDocumentStream` を読み込みます。`dotrs` クレートで `features = ["yaml"]` を有効化すると内部の `dotrs-yaml/fs` が自動有効化されるため、そのまま利用できます。

* **引数：**
  * `path: impl AsPath` — 読み込み対象ファイルパス
* **戻り値：** 成功時は `Ok(YamlDocumentStream)`、失敗時は `Err(YamlError)`。
* **エラー条件 / 境界挙動：** [`load_file_with_options`](#load_file_with_options) へ委譲します。

### load_file_with_options

[コード例を見る](../../examples/System.Text.Yaml/YamlDocumentStream.md#load_file_with_options)

```rust
#[cfg(feature = "fs")]
pub fn load_file_with_options(
    path: impl AsPath,
    options: &YamlParseOptions,
) -> YamlResult<Self>
```

指定オプション付きでファイルから無損失 `YamlDocumentStream` を読み込みます（`dotrs` の `yaml` Feature で自動有効）。

* **引数：**
  * `path: impl AsPath` — 読み込み対象ファイルパス
  * `options: &YamlParseOptions` — パース設定および `quota.max_input_bytes` 上限
* **戻り値：** 成功時は `Ok(YamlDocumentStream)`、失敗時は `Err(YamlError)`。
* **エラー条件 / 境界挙動：** ファイルオープン直後に `file.len()` で `max_input_bytes` を事前検査（超過時は `QuotaExceeded`）し、さらに `BufReader` 経由で 4096 バイト単位の上限監視読み取りを実施してから [`parse_with_options`](#parse_with_options) を呼び出します。

### save_file

[コード例を見る](../../examples/System.Text.Yaml/YamlDocumentStream.md#save_file)

```rust
#[cfg(feature = "fs")]
pub fn save_file(&self, path: impl AsPath) -> YamlResult<()>
```

[`to_yaml_string`](#to_yaml_string) の内容を `File::write_all_text` で指定パスへ直接書き出します（`dotrs` の `yaml` Feature で自動有効）。

* **引数：**
  * `path: impl AsPath` — 保存先ファイルパス
* **戻り値：** 成功時は `Ok(())`、I/O 失敗時は `Err(YamlError)`（`io_error_kind()` 付き）。
* **エラー条件 / 境界挙動：** 書き込み途中の異常終了から既存ファイルを保護したい場合は [`save_atomic_file`](#save_atomic_file) を使用してください。

### save_atomic_file

[コード例を見る](../../examples/System.Text.Yaml/YamlDocumentStream.md#save_atomic_file)

```rust
#[cfg(feature = "fs")]
pub fn save_atomic_file(&self, path: impl AsPath) -> YamlResult<()>
```

[`to_yaml_string`](#to_yaml_string) の内容を `File::write_atomic_text` により一時ファイル経由で原子的に保存します（`dotrs` の `yaml` Feature で自動有効）。

* **引数：**
  * `path: impl AsPath` — 保存先ファイルパス
* **戻り値：** 成功時は `Ok(())`、失敗時は `Err(YamlError)`（`io_error_kind()` 付き）。
* **エラー条件 / 境界挙動：** 書き込み・置換に失敗した場合、既存の元ファイルを破損させずに `Err(YamlError)` を返します。
