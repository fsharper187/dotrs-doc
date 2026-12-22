[仕様トップ](../index.md) > [System.Text.Toml](./index.md) > TomlDocument ｜ [このクラスのコード例一覧へ](../../examples/System.Text.Toml/TomlDocument.md)

# TomlDocument

コメント・空行・インデント・改行コード（LF / CRLF / EOF 改行なし）・キー表記・元リテラル表記を保持したまま、非破壊での部分更新・追記・削除・コメント操作を行える第 2 層無損失 TOML ドキュメント型です。設定ファイルのプログラム編集やコメント付きテンプレートの保守に使用します。

* **名前空間：** `dotrs::System::Text::Toml::TomlDocument`（`dotrs::prelude` には含まれないため `use dotrs::System::Text::Toml::TomlDocument;` または `use dotrs::System::Text::Toml::*;` で明示的にインポートします）
* **対応する .NET 11 型：** なし（`dotrs` 独自拡張。第 1 層 `TomlTable` に対する無損失編集ドキュメント層）
* **必要な Cargo Feature：** `toml`（`dotrs` クレートで `features = ["toml"]` を指定すると `fs` および `dotrs-toml/fs` が自動有効化され、ファイル I/O メソッド 4 件もそのまま利用できます）

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点・設計方針**
> * **2 層分離アーキテクチャ：** 意味値のみを扱う第 1 層（`TomlTable` / `TomlValue`）とは別に、第 2 層 `TomlDocument` は元のソース上のトリビア（空白・空行・`#` コメント）・キー表記（`key_raw` / `eq_raw`）・改行種別・スカラー/配列のリテラル表記（`0xFF_00`・`1_000_000`・`'raw'`・`"""..."""` 等）・インラインテーブル構造をセクション単位で保持します。
> * **非破壊編集の範囲とコメント帰属規則：** セクション見出し（`[section]` / `[[array]]`）直前のコメントおよび空行は次セクションの `leading_decor` へ帰属します。既存キーの値を [`set_path`](#set_path) で更新しても、直前コメント・キー書式・`=` 前後の空白・行末インラインコメント・改行種別、および他キーの元リテラル表記は破壊されません。インラインテーブルの 1 階層フィールドの更新・先頭削除・追記も他フィールドの元表記を保持します（深いネストの追加・削除時はテーブル全体を再整形します）。
> * **先頭 UTF-8 BOM の扱い：** `BomPolicy::Skip`（既定）でパースした場合、入力先頭の UTF-8 BOM（`U+FEFF`）は字句解析時に除去され、[`had_bom`](#had_bom) が `true` を返します。[`to_toml_string`](#to_toml_string) は BOM を除いた本文を出力するため、BOM を維持して再出力する場合は `doc.had_bom()` を確認して先頭に `"\u{FEFF}"` を付与してください。`BomPolicy::Reject` 指定時は `TomlErrorKind::UnexpectedBom`（1 行目 1 列目）を返します。
> * **テーブル配列（`[[array]]`）に対する編集制限：** [`get_path`](#get_path)・[`try_get_path`](#try_get_path)・[`contains_path`](#contains_path) は内部で [`to_table`](#to_table) を経由するためテーブル配列を含むドキュメント全体を参照できますが、[`set_path`](#set_path)・[`remove_path`](#remove_path)・[`add_section`](#add_section)・コメント/トリビア系メソッドはルートおよび通常の `[table]` セクションのみを対象とし、`[[array]]` セクションは走査対象外です。
> * **セキュリティ防御（クォータ事前遮断・トリビア検証・原子的保存）：** パース時は第 1 層と同一の字句解析・4 状態テーブルスコープ検査・`TomlQuota`（`max_bytes` / `max_depth` / `max_keys` / `max_array_len`）検査を実施します。ストリームおよびファイル読み込みは 4096 バイト単位で `max_bytes` 超過を即時遮断します（ファイルはオープン直後にファイル長も事前検査します）。コメント・トリビア設定 API は禁止制御文字や非コメント構文の混入を検証して拒否し、[`write_atomic_to_file`](#write_atomic_to_file) により一時ファイル経由の安全な置換保存が可能です。
> * **例外廃止と Panic-Free：** すべての失敗はパニックせず `TomlResult<T>`（`Result<T, TomlError>`）または `Option<TomlValue>` として返却されます。

---

## 定義

```rust
#[derive(Clone, Debug)]
pub struct TomlDocument { /* 内部フィールド非公開 */ }
```

`TomlDocument` の全フィールド（`had_bom`, `default_newline`, `max_depth`, `sections`, `trailing_decor`）は非公開です。構築・参照・編集は以下に列挙する全 29 個の公開メソッドを通じて行います。

---

## トレイト実装一覧

| トレイト | 振る舞い・仕様 |
| :--- | :--- |
| `Clone` | ドキュメント全体（全セクション・トリビア・設定値）をディープコピーします |
| `Debug` | 内部構造をデバッグ形式で出力します |
| `Default` | [`TomlDocument::new`](#new) と同等の空ドキュメントを返します |
| `core::fmt::Display` | [`to_toml_string`](#to_toml_string) の結果を無損失でそのまま出力します |

> `TomlDocument` は `Copy`・`PartialEq`・`Eq`・`Hash` を実装していません。意味的な等価比較が必要な場合は [`to_table`](#to_table) で `TomlTable` へ変換し `structural_eq` を使用してください。文字列表現の一致判定には [`to_toml_string`](#to_toml_string) の戻り値を比較します。

---

## メソッド一覧（全 29 件）

### 生成・パース・シリアライズ（5 件）

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `new` | 独自拡張 | `Self` | 空の無損失ドキュメントを生成する | [例](../../examples/System.Text.Toml/TomlDocument.md#new) |
| `parse` | 独自拡張 | `TomlResult<Self>` | 既定オプション（TOML v1.0.0 厳格準拠）で無損失パースする | [例](../../examples/System.Text.Toml/TomlDocument.md#parse) |
| `parse_with` | 独自拡張 | `TomlResult<Self>` | 指定 `ParseOptions` で無損失パースする | [例](../../examples/System.Text.Toml/TomlDocument.md#parse_with) |
| `had_bom` | 独自拡張 | `bool` | 入力先頭に UTF-8 BOM が含まれていたかを返す（`const fn`） | [例](../../examples/System.Text.Toml/TomlDocument.md#had_bom) |
| `to_toml_string` | 独自拡張 | `String` | ドキュメントを無損失で TOML 文字列へ戻す | [例](../../examples/System.Text.Toml/TomlDocument.md#to_toml_string) |

### ストリーム・ファイル I/O（7 件）

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `read_from_reader` | 独自拡張 | `TomlResult<Self>` | `Read` ストリームから無損失ドキュメントを読み込む | [例](../../examples/System.Text.Toml/TomlDocument.md#read_from_reader) |
| `read_from_reader_with` | 独自拡張 | `TomlResult<Self>` | オプション付きで `Read` ストリームから読み込む | [例](../../examples/System.Text.Toml/TomlDocument.md#read_from_reader_with) |
| `write_to_writer` | 独自拡張 | `TomlResult<()>` | 無損失ドキュメントを `Write` ストリームへ書き出す | [例](../../examples/System.Text.Toml/TomlDocument.md#write_to_writer) |
| `read_from_file` | 独自拡張 | `TomlResult<Self>` | ファイルから読み込む（クレート内部 `fs`、**`dotrs` の `toml` で自動有効**） | [例](../../examples/System.Text.Toml/TomlDocument.md#read_from_file) |
| `read_from_file_with` | 独自拡張 | `TomlResult<Self>` | オプション付きでファイルから読み込む（`fs`、**`toml` で自動有効**） | [例](../../examples/System.Text.Toml/TomlDocument.md#read_from_file_with) |
| `write_to_file` | 独自拡張 | `TomlResult<()>` | ファイルへ書き出す（`fs`、**`toml` で自動有効**） | [例](../../examples/System.Text.Toml/TomlDocument.md#write_to_file) |
| `write_atomic_to_file` | 独自拡張 | `TomlResult<()>` | 一時ファイル経由で原子的に保存する（`fs`、**`toml` で自動有効**） | [例](../../examples/System.Text.Toml/TomlDocument.md#write_atomic_to_file) |

### パス参照・非破壊編集（6 件）

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `get_path` | 独自拡張 | `Option<TomlValue>` | ドットパスから値の複製を取得する | [例](../../examples/System.Text.Toml/TomlDocument.md#get_path) |
| `try_get_path` | 独自拡張 | `TomlResult<TomlValue>` | ドットパスから値を取得する（不在時は `KeyNotFound`） | [例](../../examples/System.Text.Toml/TomlDocument.md#try_get_path) |
| `contains_path` | 独自拡張 | `bool` | 指定ドットパスが存在するかを判定する | [例](../../examples/System.Text.Toml/TomlDocument.md#contains_path) |
| `set_path` | 独自拡張 | `TomlResult<()>` | コメントや他キー表記を壊さずに値を設定・追記する | [例](../../examples/System.Text.Toml/TomlDocument.md#set_path) |
| `remove_path` | 独自拡張 | `TomlResult<Option<TomlValue>>` | 指定ドットパスのキーやインライン項目を削除し元値を返す | [例](../../examples/System.Text.Toml/TomlDocument.md#remove_path) |
| `add_section` | 独自拡張 | `TomlResult<bool>` | 新しい `[section]` 見出しを末尾へ追加する | [例](../../examples/System.Text.Toml/TomlDocument.md#add_section) |

### コメント・トリビア操作（8 件）

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `leading_comment` | 独自拡張 | `TomlResult<Option<String>>` | キーまたは `[section]` の直前コメント本文を取得する | [例](../../examples/System.Text.Toml/TomlDocument.md#leading_comment) |
| `set_leading_comment` | 独自拡張 | `TomlResult<()>` | 直前コメントを設定・削除する（先頭空行は保持） | [例](../../examples/System.Text.Toml/TomlDocument.md#set_leading_comment) |
| `inline_comment` | 独自拡張 | `TomlResult<Option<String>>` | キーまたは `[section]` の行末インラインコメントを取得する | [例](../../examples/System.Text.Toml/TomlDocument.md#inline_comment) |
| `set_inline_comment` | 独自拡張 | `TomlResult<()>` | 行末インラインコメントを設定・削除する | [例](../../examples/System.Text.Toml/TomlDocument.md#set_inline_comment) |
| `leading_decor` | 独自拡張 | `TomlResult<Option<&str>>` | キーまたは `[section]` の生 `leading_decor` を取得する | [例](../../examples/System.Text.Toml/TomlDocument.md#leading_decor) |
| `set_leading_decor` | 独自拡張 | `TomlResult<()>` | 生 `leading_decor` を検証付きで設定する | [例](../../examples/System.Text.Toml/TomlDocument.md#set_leading_decor) |
| `trailing_decor` | 独自拡張 | `&str` | ファイル末尾のトリビア（コメント・空行）を取得する | [例](../../examples/System.Text.Toml/TomlDocument.md#trailing_decor) |
| `set_trailing_decor` | 独自拡張 | `TomlResult<()>` | ファイル末尾のトリビアを検証付きで設定する | [例](../../examples/System.Text.Toml/TomlDocument.md#set_trailing_decor) |

### 第 1 層 `TomlTable` 相互変換（3 件）

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `to_table` | 独自拡張 | `TomlTable` | 第 1 層 `TomlTable` へ変換する | [例](../../examples/System.Text.Toml/TomlDocument.md#to_table) |
| `from_table` | 独自拡張 | `TomlResult<Self>` | 既定の正規シリアライズ形式で `TomlTable` から構築する | [例](../../examples/System.Text.Toml/TomlDocument.md#from_table) |
| `from_table_with` | 独自拡張 | `TomlResult<Self>` | 指定 `SerializeOptions` で `TomlTable` から構築する | [例](../../examples/System.Text.Toml/TomlDocument.md#from_table_with) |

---

## メソッド詳細

### new

[コード例を見る](../../examples/System.Text.Toml/TomlDocument.md#new)

```rust
pub fn new() -> Self
```

空のルートセクションのみを持つ `TomlDocument` を生成します。

* **引数：** なし
* **戻り値：** `had_bom == false`、既定改行 `LineEnding::Lf`、最大深度 `TomlQuota::DEFAULT_MAX_DEPTH`（`128`）、空の `trailing_decor` を持つ空の `TomlDocument`。
* **エラー条件 / 境界挙動：** 失敗しません。`to_toml_string()` は空文字列 `""` を返します。

### parse

[コード例を見る](../../examples/System.Text.Toml/TomlDocument.md#parse)

```rust
pub fn parse(input: &str) -> TomlResult<Self>
```

既定オプション（`ParseOptions::default()`：TOML v1.0.0 厳格準拠、`BomPolicy::Skip`、`LeapSecondPolicy::Allow`、既定 `TomlQuota`）で TOML 文字列を無損失パースします。

* **引数：**
  * `input: &str` — 解析対象の TOML 文字列
* **戻り値：** パース成功時は `Ok(TomlDocument)`、失敗時は位置情報・日本語メッセージ付き `Err(TomlError)`。
* **エラー条件 / 境界挙動：** [`parse_with`](#parse_with) へ委譲します。構文違反（`SyntaxError`）・EOF 到達（`UnexpectedEof`）・禁止制御文字（`InvalidControlChar`）・不正エスケープ（`InvalidEscape`）・数値不正/桁あふれ（`InvalidNumber` / `NumberOverflow`）・不正日時（`InvalidDateTime`）・重複キー（`DuplicateKey`）・テーブル再定義（`TableRedefinition`）・インラインテーブル凍結違反（`InlineTableFrozen`）・キー種別衝突（`KeyConflict`）・上限超過（`QuotaExceeded`）を検出します。

### parse_with

[コード例を見る](../../examples/System.Text.Toml/TomlDocument.md#parse_with)

```rust
pub fn parse_with(input: &str, options: &ParseOptions) -> TomlResult<Self>
```

指定した `ParseOptions` を適用し、第 1 層と同一の字句解析・4 状態テーブルスコープ検査・`TomlQuota` 検査を実施しつつ、コメント・空行・改行種別・元リテラル表記をギャップなく保持してパースします。

* **引数：**
  * `input: &str` — 解析対象の TOML 文字列
  * `options: &ParseOptions` — バージョン（`V1_0` / `V1_1`）・BOM 方針・閏秒方針・クォータ設定
* **戻り値：** 成功時は `Ok(TomlDocument)`、失敗時は `Err(TomlError)`。
* **エラー条件 / 境界挙動：**
  * `input.len() > options.quota.max_bytes` の場合は即座に `QuotaExceeded` を返します。
  * 先頭 `U+FEFF` は `BomPolicy::Skip` 時に除去されて `had_bom == true`、`BomPolicy::Reject` 時に `UnexpectedBom`（1 行目 1 列目、バイト位置 `0`）となります。
  * BOM 除去後の本文に `"\r\n"` が 1 箇所でも含まれれば追記時の既定改行を `LineEnding::Crlf`、含まれなければ `LineEnding::Lf` に設定します（既存行は各行の元の改行種別をそのまま保持します）。
  * `TomlVersion::V1_0` ではインラインテーブルの末尾カンマや改行を `SyntaxError` として拒否し、`TomlVersion::V1_1` では受理して元セパレータ文字列をそのまま保持します。
  * 配列・インラインテーブル・ドットキー・ヘッダ階層の深度超過や配列要素数超過は `QuotaExceeded` を返します。

### had_bom

[コード例を見る](../../examples/System.Text.Toml/TomlDocument.md#had_bom)

```rust
pub const fn had_bom(&self) -> bool
```

入力文字列の先頭に UTF-8 BOM（`0xEF, 0xBB, 0xBF` / `U+FEFF`）が含まれていたかを返します。

* **引数：** なし
* **戻り値：** `BomPolicy::Skip` 時に先頭 BOM が検出・除去されていれば `true`、それ以外（`new()` / `from_table()` で作成した場合を含む）は `false`。
* **エラー条件 / 境界挙動：** 失敗しません（`const fn`）。[`to_toml_string`](#to_toml_string) は BOM を自動で再出力しないため、元ファイルに BOM を戻す場合は本メソッドの戻り値で判定します。

### to_toml_string

[コード例を見る](../../examples/System.Text.Toml/TomlDocument.md#to_toml_string)

```rust
pub fn to_toml_string(&self) -> String
```

現在のドキュメントを無損失で TOML 文字列へ戻します。

* **引数：** なし
* **戻り値：** 全セクション（各 `leading_decor`・見出し・各エントリ・元リテラルまたは整形済み値・行末空白とコメント・元改行種別）と `trailing_decor` を連結した `String`。
* **エラー条件 / 境界挙動：** 失敗しません。未編集状態であれば、BOM を除き入力と 1 バイト完全一致（LF / CRLF / EOF 改行なしを含む）します。`Display` トレイトも内部でこのメソッドを呼び出します。

### read_from_reader

[コード例を見る](../../examples/System.Text.Toml/TomlDocument.md#read_from_reader)

```rust
pub fn read_from_reader<R: Read>(reader: &mut R) -> TomlResult<Self>
```

任意の `dotrs::System::IO::Read` ストリームから既定オプション（`max_bytes = 16 MiB`）で無損失 `TomlDocument` を読み込みます。

* **引数：**
  * `reader: &mut R` — 読み取り元ストリーム（`Cursor`、`SliceCursor`、`BufReader<File>` 等）
* **戻り値：** 成功時は `Ok(TomlDocument)`、失敗時は `Err(TomlError)`。
* **エラー条件 / 境界挙動：** [`read_from_reader_with`](#read_from_reader_with) へ委譲します。読み取り中の `max_bytes` 超過・UTF-8 不正・I/O エラー・TOML パースエラーを `TomlError` として返します。

### read_from_reader_with

[コード例を見る](../../examples/System.Text.Toml/TomlDocument.md#read_from_reader_with)

```rust
pub fn read_from_reader_with<R: Read>(
    reader: &mut R,
    options: &ParseOptions,
) -> TomlResult<Self>
```

指定した `ParseOptions` を適用して `Read` ストリームから無損失 `TomlDocument` を読み込みます。

* **引数：**
  * `reader: &mut R` — 読み取り元ストリーム
  * `options: &ParseOptions` — パース設定および `quota.max_bytes` 上限
* **戻り値：** 成功時は `Ok(TomlDocument)`、失敗時は `Err(TomlError)`。
* **エラー条件 / 境界挙動：** 内部で 4096 バイト単位にチャンク読み取りし、合計バイト数が `options.quota.max_bytes` を超過した瞬間に読み取りを打ち切って `QuotaExceeded` を返します。不正な UTF-8 バイト列は `InvalidUtf8`、ストリームの読み取り失敗は `Io`（または元 `IoErrorKind` に応じた `InvalidUtf8` / `UnexpectedEof`）となります。リーダーが要求長を超えるバイト数を返した場合は `Io` を返します。

### write_to_writer

[コード例を見る](../../examples/System.Text.Toml/TomlDocument.md#write_to_writer)

```rust
pub fn write_to_writer<W: Write>(&self, writer: &mut W) -> TomlResult<()>
```

[`to_toml_string`](#to_toml_string) の UTF-8 バイト列を任意の `dotrs::System::IO::Write` ストリームへ書き出し、`flush` まで実行します。

* **引数：**
  * `writer: &mut W` — 書き出し先ストリーム（`Cursor<Vec<u8>>`、`BufWriter<File>` 等）
* **戻り値：** 全バイト書き込みと `flush` が成功すれば `Ok(())`、失敗時は `Err(TomlError)`。
* **エラー条件 / 境界挙動：** `write_all` または `flush` の失敗時に元の `IoError` を `TomlError`（`io_error_kind()` 付き）へ変換して返します。

### read_from_file

[コード例を見る](../../examples/System.Text.Toml/TomlDocument.md#read_from_file)

```rust
#[cfg(feature = "fs")]
pub fn read_from_file(path: impl AsPath) -> TomlResult<Self>
```

指定パスのファイルから既定オプションで無損失 `TomlDocument` を読み込みます。`dotrs` クレートで `features = ["toml"]` を有効化すると内部の `dotrs-toml/fs` が自動有効化されるため、そのまま利用できます。

* **引数：**
  * `path: impl AsPath` — 読み込み対象ファイルパス（`&str`、`String`、`&Path`、`PathBuf` 等）
* **戻り値：** 成功時は `Ok(TomlDocument)`、失敗時は `Err(TomlError)`。
* **エラー条件 / 境界挙動：** [`read_from_file_with`](#read_from_file_with) へ委譲します。ファイル不存在・権限不足（`Io`）、サイズ超過（`QuotaExceeded`）、UTF-8 不正（`InvalidUtf8`）、TOML 構文違反等を返します。

### read_from_file_with

[コード例を見る](../../examples/System.Text.Toml/TomlDocument.md#read_from_file_with)

```rust
#[cfg(feature = "fs")]
pub fn read_from_file_with(path: impl AsPath, options: &ParseOptions) -> TomlResult<Self>
```

指定オプション付きでファイルから無損失 `TomlDocument` を読み込みます（`dotrs` の `toml` Feature で自動有効）。

* **引数：**
  * `path: impl AsPath` — 読み込み対象ファイルパス
  * `options: &ParseOptions` — パース設定および `quota.max_bytes` 上限
* **戻り値：** 成功時は `Ok(TomlDocument)`、失敗時は `Err(TomlError)`。
* **エラー条件 / 境界挙動：** ファイルをオープンして `file.len()` を確認し、`options.quota.max_bytes` を超えていれば読み込み前に `QuotaExceeded` を返します。さらに `BufReader` 経由で 4096 バイト単位の上限監視読み取りを行うため、読み込み中にファイルが肥大化した場合も安全に遮断します。

### write_to_file

[コード例を見る](../../examples/System.Text.Toml/TomlDocument.md#write_to_file)

```rust
#[cfg(feature = "fs")]
pub fn write_to_file(&self, path: impl AsPath) -> TomlResult<()>
```

[`to_toml_string`](#to_toml_string) の内容を `File::write_all_text` で指定パスへ直接書き出します（`dotrs` の `toml` Feature で自動有効）。

* **引数：**
  * `path: impl AsPath` — 保存先ファイルパス
* **戻り値：** 成功時は `Ok(())`、I/O 失敗時は `Err(TomlError)`。
* **エラー条件 / 境界挙動：** 書き込み途中の異常終了から既存ファイルを保護したい場合は [`write_atomic_to_file`](#write_atomic_to_file) を使用してください。

### write_atomic_to_file

[コード例を見る](../../examples/System.Text.Toml/TomlDocument.md#write_atomic_to_file)

```rust
#[cfg(feature = "fs")]
pub fn write_atomic_to_file(&self, path: impl AsPath) -> TomlResult<()>
```

[`to_toml_string`](#to_toml_string) の内容を `File::write_atomic_text` により一時ファイル経由で原子的に保存します（`dotrs` の `toml` Feature で自動有効）。

* **引数：**
  * `path: impl AsPath` — 保存先ファイルパス
* **戻り値：** 成功時は `Ok(())`、失敗時は `Err(TomlError)`。
* **エラー条件 / 境界挙動：** 書き込み・置換に失敗した場合、既存の元ファイルを破損させずに `Err(TomlError)`（`io_error_kind()` 付き）を返します。

### get_path

[コード例を見る](../../examples/System.Text.Toml/TomlDocument.md#get_path)

```rust
pub fn get_path(&self, dotted_path: &str) -> Option<TomlValue>
```

クォート対応ドットパス（例：`"server.port"`、`"http.\"api.v1\".'host name'"`）を指定して値の複製を取得します。

* **引数：**
  * `dotted_path: &str` — ドット区切りのキーパス
* **戻り値：** パスが存在すれば `Some(TomlValue)`、存在しない場合やドットパス構文が不正な場合は `None`。
* **エラー条件 / 境界挙動：** 内部で [`to_table`](#to_table) を構築して検索するため、通常の `[table]`・インラインテーブル・ルートキーだけでなく、テーブル配列を含む構造も参照できます。構文エラーを区別したい場合は [`try_get_path`](#try_get_path) を使用してください。

### try_get_path

[コード例を見る](../../examples/System.Text.Toml/TomlDocument.md#try_get_path)

```rust
pub fn try_get_path(&self, dotted_path: &str) -> TomlResult<TomlValue>
```

クォート対応ドットパスを検証付きで解析し、対応する値の複製を取得します。

* **引数：**
  * `dotted_path: &str` — ドット区切りのキーパス
* **戻り値：** 存在すれば `Ok(TomlValue)`、不正パスまたは不在時は `Err(TomlError)`。
* **エラー条件 / 境界挙動：** 空パスや閉じクォート欠落などの構文違反は `InvalidPath`（またはエスケープ不正 `InvalidEscape`、制御文字 `InvalidControlChar`）、キー不在は `key_path()` を付与した `KeyNotFound` を返します。

### contains_path

[コード例を見る](../../examples/System.Text.Toml/TomlDocument.md#contains_path)

```rust
pub fn contains_path(&self, dotted_path: &str) -> bool
```

指定されたドットパスに値（テーブル・配列・スカラー）が存在するかを判定します。

* **引数：**
  * `dotted_path: &str` — ドット区切りのキーパス
* **戻り値：** 存在すれば `true`、存在しない場合やパス構文が不正な場合は `false`。
* **エラー条件 / 境界挙動：** `self.get_path(dotted_path).is_some()` と等価です。

### set_path

[コード例を見る](../../examples/System.Text.Toml/TomlDocument.md#set_path)

```rust
pub fn set_path(&mut self, dotted_path: &str, value: impl Into<TomlValue>) -> TomlResult<()>
```

既存コメント・空白・改行種別・他キーの元リテラル表記を破壊せず、ドットパスへ値を設定（既存キーは上書き、未定義キーは末尾へ追記）します。

* **引数：**
  * `dotted_path: &str` — クォート対応ドットパス
  * `value: impl Into<TomlValue>` — 設定する値（`bool`, `i8`〜`i64`, `u8`〜`u32`, `f32`, `f64`, `&str`, `String`, [`TomlDateTime`](./TomlDateTime.md), `OffsetDateTime`, `UtcDateTime`, `JstDateTime`, `DateOnly`, `TimeOnly`, `TomlTable`, `Vec<TomlValue>`, `TomlValue`）
* **戻り値：** 成功時は `Ok(())`、失敗時は `Err(TomlError)`。
* **エラー条件 / 境界挙動：**
  * 既存キー（`DirectEntry`）を更新する場合、元の `leading_decor`・`key_raw`・`eq_raw`・行末コメント・改行種別を維持したまま値のみを正規フォーマット済み `DocValue` へ差し替えます。
  * インラインテーブル内の 1 階層フィールドの更新・追記は他フィールドの元表記および末尾カンマ様式を保持します（深いネストの追記では `inline_table` / `raw` をクリアして再整形し、ネスト深度が `max_depth` を超えると `QuotaExceeded` を返します）。
  * 新規 1 階層キーはルートセクション末尾へ、新規複数階層キーは一致する最後の `[parent]` セクション末尾へ追記します（存在しない場合はドキュメント末尾、`trailing_decor` の直前に空行＋`[parent]` セクションを自動追加し、直前が改行なし EOF なら改行を補います）。
  * 途中または親キーがスカラー・配列など非テーブル値と衝突する場合は `KeyConflict`（`key_path()` 付き）、パス構文不正は `InvalidPath` を返します。テーブル配列（`[[...]]`）セクション内のキーは直接編集対象外です。

### remove_path

[コード例を見る](../../examples/System.Text.Toml/TomlDocument.md#remove_path)

```rust
pub fn remove_path(&mut self, dotted_path: &str) -> TomlResult<Option<TomlValue>>
```

指定されたドットパスのキー（またはインラインテーブル内フィールド）を削除し、元の値を返します。

* **引数：**
  * `dotted_path: &str` — 削除対象のクォート対応ドットパス
* **戻り値：** 削除できた場合は `Ok(Some(元の値))`、キーが存在しない場合は `Ok(None)`、パス構文が不正な場合は `Err(TomlError)`。
* **エラー条件 / 境界挙動：** インラインテーブル内の先頭フィールド（1 階層）を削除した場合は次フィールド先頭の `,` を自動で除去し、残るフィールドの元表記を保持します。ネストしたテーブル値内の削除では `raw` / `inline_table` を解除して再整形します。通常のエントリ削除では当該エントリに紐付いていた `leading_decor`・行末コメント・改行も共に削除されます。`[[...]]` セクション内のエントリは走査対象外のため `Ok(None)` となります。

### add_section

[コード例を見る](../../examples/System.Text.Toml/TomlDocument.md#add_section)

```rust
pub fn add_section(&mut self, section_path: &str) -> TomlResult<bool>
```

新しい `[section]` テーブル見出しをドキュメント末尾（`trailing_decor` の直前）へ追加します。

* **引数：**
  * `section_path: &str` — 追加するセクションのクォート対応ドットパス（例：`"database"`、`"server.tls"`）
* **戻り値：** 新規に追加された場合は `Ok(true)`、同名の `[section]` が既に存在する場合は変更せず `Ok(false)`、エラー時は `Err(TomlError)`。
* **エラー条件 / 境界挙動：** 同名のスカラーキー・インラインテーブル・暗黙テーブル・テーブル配列が既に存在する場合は `KeyConflict`（`key_path()` 付き）を返します。直前要素が改行なし EOF なら改行を補い、空ドキュメント以外では見出しの前に空行を 1 行挿入します。

### leading_comment

[コード例を見る](../../examples/System.Text.Toml/TomlDocument.md#leading_comment)

```rust
pub fn leading_comment(&self, dotted_path: &str) -> TomlResult<Option<String>>
```

指定パス（ルート/テーブルの直接キー、または `[section]` 見出し）の直前にある `#` コメント行を抽出して返します。

* **引数：**
  * `dotted_path: &str` — 対象のクォート対応ドットパス
* **戻り値：** コメント行が存在すれば先頭の `#` および直後の単一半角スペース 1 文字を取り除き `"\n"` で連結した `Ok(Some(String))`、コメント行がなければ `Ok(None)`、対象不在・不正パス時は `Err(TomlError)`。
* **エラー条件 / 境界挙動：** 内部で [`leading_decor`](#leading_decor) を呼び出すため、対象が存在しない場合や `[[array]]` 見出しを指定した場合は `KeyNotFound` を返します。

### set_leading_comment

[コード例を見る](../../examples/System.Text.Toml/TomlDocument.md#set_leading_comment)

```rust
pub fn set_leading_comment(
    &mut self,
    dotted_path: &str,
    comment: Option<&str>,
) -> TomlResult<()>
```

指定パス（直接キーまたは `[section]` 見出し）の直前コメントを設定または削除します。既存トリビアの先頭にある空行のみ（空白・タブ＋改行）は保持されます。

* **引数：**
  * `dotted_path: &str` — 対象のクォート対応ドットパス
  * `comment: Option<&str>` — `Some(text)` でコメントを設定（複数行は `"\n"` または `"\r\n"` 区切り）、`None` でコメント行のみを削除
* **戻り値：** 成功時は `Ok(())`、失敗時は `Err(TomlError)`。
* **エラー条件 / 境界挙動：** 各行が `#` で始まらなければ自動で `"# "` を前置し、ドキュメントの既定改行コードを末尾に付与します。禁止制御文字（`0x00..=0x08`, `0x0A..=0x1F`, `0x7F`、ただし行分割の `\n` と末尾 `\r` を除く）を含む場合は `InvalidControlChar` を返します。対象が存在しない場合やインラインテーブル子フィールド・`[[array]]` を指定した場合は `KeyNotFound` を返します。

### inline_comment

[コード例を見る](../../examples/System.Text.Toml/TomlDocument.md#inline_comment)

```rust
pub fn inline_comment(&self, dotted_path: &str) -> TomlResult<Option<String>>
```

指定パス（直接キーまたは `[section]` 見出し）の行末インラインコメント本文を取得します。

* **引数：**
  * `dotted_path: &str` — 対象のクォート対応ドットパス
* **戻り値：** 行末コメントが存在すれば先頭の `#` および直後の単一半角スペース 1 文字を取り除いた `Ok(Some(String))`、なければ `Ok(None)`、対象不在・不正パス時は `Err(TomlError)`。
* **エラー条件 / 境界挙動：** 対象が見つからない場合（`[[array]]` 見出しやインラインテーブル子フィールドを含む）は `KeyNotFound` を返します。

### set_inline_comment

[コード例を見る](../../examples/System.Text.Toml/TomlDocument.md#set_inline_comment)

```rust
pub fn set_inline_comment(
    &mut self,
    dotted_path: &str,
    comment: Option<&str>,
) -> TomlResult<()>
```

指定パス（直接キーまたは `[section]` 見出し）の行末インラインコメントを設定または削除します。

* **引数：**
  * `dotted_path: &str` — 対象のクォート対応ドットパス
  * `comment: Option<&str>` — `Some(text)` でコメントを設定（`#` 非開始時は `"# "` を自動付与し、値との間に半角スペース 1 文字を挿入）、`None` で行末空白とコメントを完全に削除
* **戻り値：** 成功時は `Ok(())`、失敗時は `Err(TomlError)`。
* **エラー条件 / 境界挙動：** `comment` に改行（`\n` / `\r`）または禁止制御文字（`0x00..=0x08`, `0x0A..=0x1F`, `0x7F`）が含まれる場合は `InvalidControlChar` を返します。対象が存在しない場合は `KeyNotFound` を返します。

### leading_decor

[コード例を見る](../../examples/System.Text.Toml/TomlDocument.md#leading_decor)

```rust
pub fn leading_decor(&self, dotted_path: &str) -> TomlResult<Option<&str>>
```

指定パス（直接キーまたは `[section]` 見出し）の直前に保持されている生トリビア文字列（空行・インデント・`#` コメント・元改行をすべて含む）を参照で取得します。

* **引数：**
  * `dotted_path: &str` — 対象のクォート対応ドットパス
* **戻り値：** 現在の実装では対象が見つかれば常に `Ok(Some(&str))`（トリビアが空でも `Ok(Some(""))`）、見つからない場合は `Err(TomlError)`（`KeyNotFound`）を返します。
* **エラー条件 / 境界挙動：** パス構文不正時は `InvalidPath`、対象不在・インラインテーブル子フィールド・`[[array]]` 見出し指定時は `KeyNotFound` を返します。

### set_leading_decor

[コード例を見る](../../examples/System.Text.Toml/TomlDocument.md#set_leading_decor)

```rust
pub fn set_leading_decor(&mut self, dotted_path: &str, decor: &str) -> TomlResult<()>
```

指定パス（直接キーまたは `[section]` 見出し）の生 `leading_decor` を検証付きで丸ごと置き換えます。

* **引数：**
  * `dotted_path: &str` — 対象のクォート対応ドットパス
  * `decor: &str` — 設定する生トリビア（空白・タブ・改行 `\n` / `\r\n`・`#` コメント行のみ許可）
* **戻り値：** 成功時は `Ok(())`、失敗時は `Err(TomlError)`。
* **エラー条件 / 境界挙動：** `decor` の各行で先頭の空白・タブを除いた部分が空でも `#` 開始でもない場合（例：`"x = 2\n"`）は `SyntaxError`、末尾の単独 `\r` や禁止制御文字を含む場合は `InvalidControlChar` を返します。対象が存在しない場合は `KeyNotFound` を返します。

### trailing_decor

[コード例を見る](../../examples/System.Text.Toml/TomlDocument.md#trailing_decor)

```rust
pub fn trailing_decor(&self) -> &str
```

ドキュメント末尾（最後のセクションの最終エントリより後ろ）に保持されているトリビア（コメント・空行・インデント）を参照で返します。

* **引数：** なし
* **戻り値：** ファイル末尾の生トリビア文字列スライス。存在しない場合は `""`。
* **エラー条件 / 境界挙動：** 失敗しません。

### set_trailing_decor

[コード例を見る](../../examples/System.Text.Toml/TomlDocument.md#set_trailing_decor)

```rust
pub fn set_trailing_decor(&mut self, decor: &str) -> TomlResult<()>
```

ドキュメント末尾のトリビアを検証付きで設定します。

* **引数：**
  * `decor: &str` — 設定する末尾トリビア（空白・タブ・改行 `\n` / `\r\n`・`#` コメント行のみ許可）
* **戻り値：** 成功時は `Ok(())`、検証違反時は `Err(TomlError)`。
* **エラー条件 / 境界挙動：** 非コメントトークンの混入時は `SyntaxError`、末尾単独 `\r` または禁止制御文字混入時は `InvalidControlChar` を返します。

### to_table

[コード例を見る](../../examples/System.Text.Toml/TomlDocument.md#to_table)

```rust
pub fn to_table(&self) -> TomlTable
```

ドキュメントの内容を第 1 層 `TomlTable`（キー定義順保持）へ変換します。コメント・空白・元リテラル表記は取り除かれます。

* **引数：** なし
* **戻り値：** 全セクション（ルート・`[table]`・`[[array]]`）を反映した新しい `TomlTable`。
* **エラー条件 / 境界挙動：** 失敗しません。`FromToml` デコードや `TomlTable::structural_eq` による意味的比較を行う際に使用します。

### from_table

[コード例を見る](../../examples/System.Text.Toml/TomlDocument.md#from_table)

```rust
pub fn from_table(table: &TomlTable) -> TomlResult<Self>
```

第 1 層 `TomlTable` を既定の正規シリアライズ形式（`SerializeOptions::default()`：`omit_empty_parent_tables = true`、`LineEnding::Lf`、既定深度 `128`）で文字列化し、`TomlDocument` を構築します。

* **引数：**
  * `table: &TomlTable` — 変換元のテーブル
* **戻り値：** 成功時は `Ok(TomlDocument)`、失敗時は `Err(TomlError)`。
* **エラー条件 / 境界挙動：** [`from_table_with`](#from_table_with) へ委譲します。シリアライズ時の深度超過や再パース時の `ParseOptions::default()` クォータ（`max_bytes = 16 MiB` 等）超過時は `QuotaExceeded` を返します。

### from_table_with

[コード例を見る](../../examples/System.Text.Toml/TomlDocument.md#from_table_with)

```rust
pub fn from_table_with(table: &TomlTable, options: &SerializeOptions) -> TomlResult<Self>
```

指定した `SerializeOptions` で第 1 層 `TomlTable` を正規シリアライズした後、`ParseOptions::default()` で無損失ドキュメントとして再構築します。

* **引数：**
  * `table: &TomlTable` — 変換元のテーブル
  * `options: &SerializeOptions` — 中間空親テーブル見出しの省略有無・改行コード（`Lf` / `Crlf`）・最大出力深度の設定
* **戻り値：** 成功時は `Ok(TomlDocument)`、失敗時は `Err(TomlError)`。
* **エラー条件 / 境界挙動：** シリアライズ結果が `ParseOptions::default().quota`（例：`max_bytes = 16 MiB`、`max_depth = 128`）を超える場合は `QuotaExceeded` を返します。
