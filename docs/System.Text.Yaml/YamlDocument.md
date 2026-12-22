[仕様トップ](../index.md) > [System.Text.Yaml](./index.md) > YamlDocument ｜ [このクラスのコード例一覧へ](../../examples/System.Text.Yaml/YamlDocument.md)

# YamlDocument

コメント・空行・インデント・改行コード（LF / CRLF / 末尾改行なし）・ディレクティブ（`%YAML` / `%TAG`）・ドキュメントマーカー（`---` / `...`）・アンカー（`&name`）・エイリアス（`*name`）・マージキー（`<<`）・ブロックスカラー（`|` / `>`）を 1 バイト無損失で保持したまま、非破壊での部分更新・追記・削除・コメント操作を行える第 2 層 YAML ドキュメント型です。設定ファイルのプログラム編集やコメント付きテンプレートの保守に使用します。

* **名前空間：** `dotrs::System::Text::Yaml::YamlDocument`（`dotrs::prelude` には含まれないため `use dotrs::System::Text::Yaml::YamlDocument;` または `use dotrs::System::Text::Yaml::*;` で明示的にインポートします）
* **対応する .NET 11 型：** なし（`dotrs` 独自拡張。第 1 層 `YamlValue` に対する無損失編集ドキュメント層）
* **必要な Cargo Feature：** `yaml`（`dotrs` クレートで `features = ["yaml"]` を指定すると `fs` および `dotrs-yaml/fs` が自動有効化され、ファイル I/O メソッド 4 件もそのまま利用できます）

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点・設計方針**
> * **2 層分離アーキテクチャ：** アンカー・エイリアス・`<<` マージ展開後の意味値を扱う第 1 層（`YamlValue`）とは別に、第 2 層 `YamlDocument` は元のソース上のトリビア（空白・空行・`#` コメント）、ディレクティブ、開始/終了マーカー、ノードプロパティ（`&anchor`・`!tag`）、Flow / Block 構造、スカラーのリテラル表現、各行の改行種別を無損失具象構文木（CST）として保持します。複数ドキュメントを含む YAML ストリームには [`YamlDocumentStream`](./YamlDocumentStream.md) を使用します。
> * **非破壊編集の範囲とアンカー維持：** 既存キーの値を [`set_path`](#set_path) で更新しても、他箇所のコメント・空行・アンカー定義・エイリアス参照・`<<` マージ・`|` / `>` ブロックスカラー・インラインコメント・改行種別は破壊されません。更新対象キーに付いていた `&anchor` / `!tag` プロパティ・直前コメント・行末コメント・改行種別も維持されます。アンカー定義側を編集してから [`to_value`](#to_value) を呼ぶと、エイリアスおよび `<<` 参照側にも最新値が反映されます。
> * **新規・編集値の自動クォート：** [`set_path`](#set_path) で書き込む新規キーおよび値は既定の `YamlEmitOptions`（`QuotePolicy::Yaml11CompatSafe`）と [`default_line_ending`](#default_line_ending) を用いて安全に整形されます（例：`"NO"` は `"\"NO\""` として出力されます）。
> * **先頭 UTF-8 BOM の扱い：** `BomPolicy::Skip`（既定）でパースした場合、入力先頭の UTF-8 BOM（`U+FEFF`）は除去され、[`had_bom`](#had_bom) が `true` を返します。[`to_yaml_string`](#to_yaml_string) は BOM を除いた本文を出力するため、BOM を維持して再出力する場合は `doc.had_bom()` を確認して先頭に `"\u{FEFF}"` を付与してください。`BomPolicy::Reject` 指定時は `YamlErrorKind::UnexpectedBom`（1 行目 1 列目）を返します。UTF-16 / UTF-32 BOM はストリーム・ファイル読み込み時に常に `UnexpectedBom` として拒否されます。
> * **セキュリティ防御（厳格事前検証・クォータ事前遮断・コメント検証・原子的保存）：** パース時は最初に第 1 層 `parse_all_with_options` を実行し、構文・禁止制御文字・字下げタブ・重複キー・循環/未定義エイリアス・未知タグ方針・`YamlQuota`（`max_input_bytes` / `max_depth` / `max_nodes` / `max_alias_expansions` / `max_documents` / `max_scalar_bytes`）を厳格に検証します。ストリームおよびファイル読み込みは 4096 バイト単位で `max_input_bytes` 超過を即時遮断します（ファイルはオープン直後に `file.len()` も事前検査します）。コメント設定 API は改行混入（インラインコメントのみ）や非印刷文字（YAML 1.2.2 `c-printable` 外）を拒否し、[`save_atomic_file`](#save_atomic_file) により一時ファイル経由の安全な置換保存が可能です。
> * **例外廃止と Panic-Free：** すべての失敗はパニックせず `YamlResult<T>`（`Result<T, YamlError>`）または `Option<YamlValue>` として返却されます。
> * **コメント API の Flow / Raw 制約と `KeyNotFound` 挙動：** [`leading_comment`](#leading_comment)・[`set_leading_comment`](#set_leading_comment)・[`inline_comment`](#inline_comment)・[`set_inline_comment`](#set_inline_comment) はブロックマッピングのエントリ（ルートおよびブロックシーケンス配下のブロックマッピング内を含む）を対象とします。Flow コレクション（`{}` / `[]`）内のキーや明示 `?` 複合キー（無損失 `Raw` 保持ノード）は対象外であり、取得系メソッドは `Ok(None)`、設定系メソッドは `Err(YamlError)`（`KeyNotFound`）を返します。

---

## 定義

```rust
#[derive(Clone, Debug)]
pub struct YamlDocument { /* 内部フィールド非公開 */ }
```

`YamlDocument` の全フィールド（`had_bom`, `default_newline`, `prologue_raw`, `root`, `epilogue_raw`）は非公開です。構築・参照・編集は以下に列挙する全 23 個の公開メソッドを通じて行います。

---

## トレイト実装一覧

| トレイト | 振る舞い・仕様 |
| :--- | :--- |
| `Clone` | ドキュメント全体（全 CST ノード・トリビア・ディレクティブ・BOM 情報・改行設定）をディープコピーします |
| `Debug` | 内部構造をデバッグ形式で出力します |
| `Default` | [`YamlDocument::new`](#new) と等しい空ドキュメントを返します |
| `core::fmt::Display` | [`to_yaml_string`](#to_yaml_string) の結果を無損失でそのまま出力します |

> `YamlDocument` は `Copy`・`PartialEq`・`Eq`・`Hash` を実装していません。アンカーやマージを展開した意味的な等価比較が必要な場合は [`to_value`](#to_value) で `YamlValue` へ変換し `structural_eq` を使用してください。文字列表現の完全一致判定には [`to_yaml_string`](#to_yaml_string) の戻り値を比較します。

---

## メソッド一覧（全 23 件）

### 生成・メタ情報・パース・シリアライズ（6 件）

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `new` | 独自拡張 | `Self` | 空の無損失ドキュメントを生成する | [例](../../examples/System.Text.Yaml/YamlDocument.md#new) |
| `had_bom` | 独自拡張 | `bool` | 入力先頭に UTF-8 BOM が含まれていたかを返す（`const fn`） | [例](../../examples/System.Text.Yaml/YamlDocument.md#had_bom) |
| `default_line_ending` | 独自拡張 | `LineEnding` | ドキュメント既定の改行コード（`Lf` / `Crlf`）を返す（`const fn`） | [例](../../examples/System.Text.Yaml/YamlDocument.md#default_line_ending) |
| `parse` | 独自拡張 | `YamlResult<Self>` | 既定オプション（YAML 1.2.2 Core Schema 厳格準拠）で無損失パースする | [例](../../examples/System.Text.Yaml/YamlDocument.md#parse) |
| `parse_with_options` | 独自拡張 | `YamlResult<Self>` | 指定 `YamlParseOptions` で無損失パースする | [例](../../examples/System.Text.Yaml/YamlDocument.md#parse_with_options) |
| `to_yaml_string` | 独自拡張 | `String` | 未編集領域を元バイト列と 1 バイト一致させて YAML 文字列へ再出力する | [例](../../examples/System.Text.Yaml/YamlDocument.md#to_yaml_string) |

### ストリーム・ファイル I/O（7 件）

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `read_from` | 独自拡張 | `YamlResult<Self>` | `Read` ストリームから無損失ドキュメントを読み込む | [例](../../examples/System.Text.Yaml/YamlDocument.md#read_from) |
| `read_from_with_options` | 独自拡張 | `YamlResult<Self>` | オプション付きで `Read` ストリームから読み込む | [例](../../examples/System.Text.Yaml/YamlDocument.md#read_from_with_options) |
| `write_to` | 独自拡張 | `YamlResult<()>` | 無損失ドキュメントを `Write` ストリームへ書き出す | [例](../../examples/System.Text.Yaml/YamlDocument.md#write_to) |
| `load_file` | 独自拡張 | `YamlResult<Self>` | ファイルから読み込む（クレート内部 `fs`、**`dotrs` の `yaml` で自動有効**） | [例](../../examples/System.Text.Yaml/YamlDocument.md#load_file) |
| `load_file_with_options` | 独自拡張 | `YamlResult<Self>` | オプション付きでファイルから読み込む（`fs`、**`yaml` で自動有効**） | [例](../../examples/System.Text.Yaml/YamlDocument.md#load_file_with_options) |
| `save_file` | 独自拡張 | `YamlResult<()>` | ファイルへ書き出す（`fs`、**`yaml` で自動有効**） | [例](../../examples/System.Text.Yaml/YamlDocument.md#save_file) |
| `save_atomic_file` | 独自拡張 | `YamlResult<()>` | 一時ファイル経由で原子的に保存する（`fs`、**`yaml` で自動有効**） | [例](../../examples/System.Text.Yaml/YamlDocument.md#save_atomic_file) |

### 第 1 層解決・パス参照・非破壊編集（6 件）

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `to_value` | 独自拡張 | `YamlResult<YamlValue>` | アンカー・エイリアス・`<<` 解決済みの第 1 層 `YamlValue` を生成する | [例](../../examples/System.Text.Yaml/YamlDocument.md#to_value) |
| `to_value_with_options` | 独自拡張 | `YamlResult<YamlValue>` | 指定 `YamlParseOptions` で解決済み `YamlValue` を生成する | [例](../../examples/System.Text.Yaml/YamlDocument.md#to_value_with_options) |
| `get_path` | 独自拡張 | `Option<YamlValue>` | ドット・クォート対応パスで解決済みの値コピーを取得する | [例](../../examples/System.Text.Yaml/YamlDocument.md#get_path) |
| `contains_path` | 独自拡張 | `bool` | 指定パスが存在するかを判定する | [例](../../examples/System.Text.Yaml/YamlDocument.md#contains_path) |
| `set_path` | 独自拡張 | `YamlResult<()>` | 他箇所のコメント・アンカー・`|`・改行を壊さずに値を更新・追加する | [例](../../examples/System.Text.Yaml/YamlDocument.md#set_path) |
| `remove_path` | 独自拡張 | `YamlResult<bool>` | 他箇所のコメント・アンカー・改行を壊さずにキーまたは要素を削除する | [例](../../examples/System.Text.Yaml/YamlDocument.md#remove_path) |

### コメント操作（4 件）

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `leading_comment` | 独自拡張 | `YamlResult<Option<String>>` | 指定パスの先行コメントテキストを取得する | [例](../../examples/System.Text.Yaml/YamlDocument.md#leading_comment) |
| `set_leading_comment` | 独自拡張 | `YamlResult<()>` | 指定パスの先行コメントを設定または削除する（先頭空行・インデント・改行を保持） | [例](../../examples/System.Text.Yaml/YamlDocument.md#set_leading_comment) |
| `inline_comment` | 独自拡張 | `YamlResult<Option<String>>` | 指定パスの行末インラインコメントテキストを取得する | [例](../../examples/System.Text.Yaml/YamlDocument.md#inline_comment) |
| `set_inline_comment` | 独自拡張 | `YamlResult<()>` | 指定パスの行末インラインコメントを設定または削除する | [例](../../examples/System.Text.Yaml/YamlDocument.md#set_inline_comment) |

---

## メソッド詳細

### new

[コード例を見る](../../examples/System.Text.Yaml/YamlDocument.md#new)

```rust
pub fn new() -> Self
```

空のルートノードを持つ `YamlDocument` を生成します。

* **引数：** なし
* **戻り値：** `had_bom == false`、`default_line_ending() == LineEnding::Lf`、空のプロローグ・ルート・エピローグを持つ空の `YamlDocument`。
* **エラー条件 / 境界挙動：** 失敗しません。[`to_yaml_string`](#to_yaml_string) は空文字列 `""` を返します。[`set_path`](#set_path) を最初に呼ぶとルートはインデント 0 のブロックマッピングへ自動昇格します。

### had_bom

[コード例を見る](../../examples/System.Text.Yaml/YamlDocument.md#had_bom)

```rust
pub const fn had_bom(&self) -> bool
```

入力文字列の先頭に UTF-8 BOM（`0xEF, 0xBB, 0xBF` / `U+FEFF`）が含まれていたかを返します。

* **引数：** なし
* **戻り値：** `BomPolicy::Skip` 時に先頭 BOM が検出・除去されていれば `true`、それ以外（[`new`](#new) で作成した場合を含む）は `false`。
* **エラー条件 / 境界挙動：** 失敗しません（`const fn`）。[`to_yaml_string`](#to_yaml_string) は BOM を自動で再付与しないため、元ファイルの BOM を維持したい場合は本メソッドの戻り値を確認して先頭に `"\u{FEFF}"` を追加します。

### default_line_ending

[コード例を見る](../../examples/System.Text.Yaml/YamlDocument.md#default_line_ending)

```rust
pub const fn default_line_ending(&self) -> LineEnding
```

ドキュメント既定の改行コード（`LineEnding::Lf` または `LineEnding::Crlf`）を返します。

* **引数：** なし
* **戻り値：** パース時に本文内で最初に出現した改行が `\r\n` であれば `LineEnding::Crlf`、単独 `\r`・`\n`・または改行なしの場合は `LineEnding::Lf`。[`new`](#new) で生成した場合は `LineEnding::Lf`。
* **エラー条件 / 境界挙動：** 失敗しません（`const fn`）。既存行は各行本来の改行種別をそのまま保持し、[`set_path`](#set_path) による新規追記や [`set_leading_comment`](#set_leading_comment) によるコメント行整形に本設定が使用されます。

### parse

[コード例を見る](../../examples/System.Text.Yaml/YamlDocument.md#parse)

```rust
pub fn parse(input: &str) -> YamlResult<Self>
```

既定オプション（`YamlParseOptions::default()`：`YamlSchema::Core`、`BomPolicy::Skip`、`DuplicateKeyPolicy::Reject`、`MergeKeyPolicy::Enabled`、`UnknownTagPolicy::Preserve`、既定 `YamlQuota`）で単一 YAML ドキュメントを 1 バイト無損失保持で解析します。

* **引数：**
  * `input: &str` — 解析対象の YAML 文字列
* **戻り値：** パース成功時は `Ok(YamlDocument)`、失敗時は位置情報・日本語メッセージ付き `Err(YamlError)`。
* **エラー条件 / 境界挙動：** [`parse_with_options`](#parse_with_options) へ委譲します。2 文書以上が含まれる場合は `YamlErrorKind::MultipleDocuments` を返します。

### parse_with_options

[コード例を見る](../../examples/System.Text.Yaml/YamlDocument.md#parse_with_options)

```rust
pub fn parse_with_options(input: &str, options: &YamlParseOptions) -> YamlResult<Self>
```

指定した `YamlParseOptions` を適用し、内部で [`YamlDocumentStream::parse_with_options`](./YamlDocumentStream.md#parse_with_options) を呼び出して単一 YAML ドキュメントを無損失解析します。

* **引数：**
  * `input: &str` — 解析対象の YAML 文字列
  * `options: &YamlParseOptions` — スキーマ・BOM 方針・重複キー方針・マージキー方針・未知タグ方針・安全上限クォータ設定
* **戻り値：** 成功時は `Ok(YamlDocument)`、失敗時は `Err(YamlError)`。
* **エラー条件 / 境界挙動：**
  * 最初に第 1 層 `parse_all_with_options` による厳格検証を実行するため、`SyntaxError`・`UnexpectedEof`・`InvalidControlChar`・`InvalidTabIndentation`・`InvalidIndentation`・`InvalidEscape`・`InvalidDirective`・`InvalidTag`・`UnknownTag`・`InvalidNumber`・`NumberOutOfRange`・`InvalidDateTime`・`DuplicateKey`・`InvalidMergeValue`・`UndefinedAlias`・`CyclicAlias`・`QuotaExceeded` を第 1 層と同一基準で検出します。
  * `input.len() > options.quota.max_input_bytes` は `QuotaExceeded`（1 行目 1 列目）。
  * 先頭 UTF-8 BOM は `BomPolicy::Skip` 時に除去されて `had_bom() == true`、`BomPolicy::Reject` 時に `UnexpectedBom`（1 行目 1 列目）。
  * 0 文書（空入力・コメントのみ・ディレクティブのみ）の場合も成功し、全生テキストを `prologue_raw` に保持した空ルートドキュメントを返します。
  * 1 文書の場合はストリーム末尾のコメント・空行（`trailing_raw`）をドキュメントの `epilogue_raw` へ統合します。
  * 2 文書以上の場合は `YamlErrorKind::MultipleDocuments` を返します（複数文書を扱うには [`YamlDocumentStream::parse_with_options`](./YamlDocumentStream.md#parse_with_options) を使用します）。

### to_yaml_string

[コード例を見る](../../examples/System.Text.Yaml/YamlDocument.md#to_yaml_string)

```rust
pub fn to_yaml_string(&self) -> String
```

未編集領域を元バイト列と 1 バイト完全一致させて YAML 文字列へ再出力します。

* **引数：** なし
* **戻り値：** `prologue_raw`・ルート CST ノード・`epilogue_raw` を連結した `String`。
* **エラー条件 / 境界挙動：** 失敗しません。未編集状態であれば、先頭 UTF-8 BOM を除き入力と 1 バイト完全一致（コメント・空行・インデント・ディレクティブ・`---` / `...`・アンカー/エイリアス・`|` / `>` ブロック・LF / CRLF / 末尾改行なしを含む）します。`Display` トレイトも内部でこのメソッドを呼び出します。

### read_from

[コード例を見る](../../examples/System.Text.Yaml/YamlDocument.md#read_from)

```rust
pub fn read_from<R: Read>(reader: &mut R) -> YamlResult<Self>
```

任意の `dotrs::System::IO::Read` ストリームから既定オプション（`max_input_bytes = 16 MiB`）で無損失 `YamlDocument` を読み込みます。

* **引数：**
  * `reader: &mut R` — 読み取り元ストリーム（`Cursor`、`SliceCursor`、`BufReader<File>` 等）
* **戻り値：** 成功時は `Ok(YamlDocument)`、失敗時は `Err(YamlError)`。
* **エラー条件 / 境界挙動：** [`read_from_with_options`](#read_from_with_options) へ委譲します。

### read_from_with_options

[コード例を見る](../../examples/System.Text.Yaml/YamlDocument.md#read_from_with_options)

```rust
pub fn read_from_with_options<R: Read>(
    reader: &mut R,
    options: &YamlParseOptions,
) -> YamlResult<Self>
```

指定オプション付きで `Read` ストリームから無損失 `YamlDocument` を読み込みます。

* **引数：**
  * `reader: &mut R` — 読み取り元ストリーム
  * `options: &YamlParseOptions` — パース設定および `quota.max_input_bytes` 上限
* **戻り値：** 成功時は `Ok(YamlDocument)`、失敗時は `Err(YamlError)`。
* **エラー条件 / 境界挙動：** 内部で 4096 バイト単位にチャンク読み取りし、合計バイト数が `options.quota.max_input_bytes` を超過（またはサイズ加算がオーバーフロー）した瞬間に打ち切って `QuotaExceeded` を返します。先頭に UTF-16 / UTF-32 BOM を検出した場合は `UnexpectedBom`、不正 UTF-8 バイト列は `InvalidUtf8`、リーダーが要求長を超えるバイト数を返した場合や読み取り失敗は `Io`（または元 `IoErrorKind` に応じた `InvalidUtf8` / `UnexpectedEof`）を返します。読み込み完了後は [`parse_with_options`](#parse_with_options) を呼び出します。

### write_to

[コード例を見る](../../examples/System.Text.Yaml/YamlDocument.md#write_to)

```rust
pub fn write_to<W: Write>(&self, writer: &mut W) -> YamlResult<()>
```

[`to_yaml_string`](#to_yaml_string) の UTF-8 バイト列を任意の `dotrs::System::IO::Write` ストリームへ書き出し、`flush` まで実行します。

* **引数：**
  * `writer: &mut W` — 書き出し先ストリーム（`Cursor<Vec<u8>>`、`BufWriter<File>` 等）
* **戻り値：** 全バイト書き込みと `flush` が成功すれば `Ok(())`、失敗時は `Err(YamlError)`。
* **エラー条件 / 境界挙動：** `write_all` または `flush` が失敗した場合、元の `IoError` を `YamlError`（`io_error_kind()` 付き）へ変換して返します。

### load_file

[コード例を見る](../../examples/System.Text.Yaml/YamlDocument.md#load_file)

```rust
#[cfg(feature = "fs")]
pub fn load_file(path: impl AsPath) -> YamlResult<Self>
```

指定パスのファイルから既定オプションで無損失 `YamlDocument` を読み込みます。`dotrs` クレートで `features = ["yaml"]` を有効化すると内部の `dotrs-yaml/fs` が自動有効化されるため、そのまま利用できます。

* **引数：**
  * `path: impl AsPath` — 読み込み対象ファイルパス（`&str`、`String`、`&Path`、`PathBuf` 等）
* **戻り値：** 成功時は `Ok(YamlDocument)`、失敗時は `Err(YamlError)`。
* **エラー条件 / 境界挙動：** [`load_file_with_options`](#load_file_with_options) へ委譲します。ファイル不存在・権限不足（`Io`）、サイズ上限超過（`QuotaExceeded`）、BOM・UTF-8 不正、YAML パースエラー等を返します。

### load_file_with_options

[コード例を見る](../../examples/System.Text.Yaml/YamlDocument.md#load_file_with_options)

```rust
#[cfg(feature = "fs")]
pub fn load_file_with_options(
    path: impl AsPath,
    options: &YamlParseOptions,
) -> YamlResult<Self>
```

指定オプション付きでファイルから無損失 `YamlDocument` を読み込みます（`dotrs` の `yaml` Feature で自動有効）。

* **引数：**
  * `path: impl AsPath` — 読み込み対象ファイルパス
  * `options: &YamlParseOptions` — パース設定および `quota.max_input_bytes` 上限
* **戻り値：** 成功時は `Ok(YamlDocument)`、失敗時は `Err(YamlError)`。
* **エラー条件 / 境界挙動：** ファイルをオープンした直後に `file.len()` が `options.quota.max_input_bytes` を超過していないか事前検査し、超過時は読み込み前に `QuotaExceeded` を返します。さらに `BufReader` 経由で 4096 バイト単位の上限監視読み取りを行うため、読み込み中のファイル肥大化も安全に遮断します。

### save_file

[コード例を見る](../../examples/System.Text.Yaml/YamlDocument.md#save_file)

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

[コード例を見る](../../examples/System.Text.Yaml/YamlDocument.md#save_atomic_file)

```rust
#[cfg(feature = "fs")]
pub fn save_atomic_file(&self, path: impl AsPath) -> YamlResult<()>
```

[`to_yaml_string`](#to_yaml_string) の内容を `File::write_atomic_text` により一時ファイル経由で原子的に保存します（`dotrs` の `yaml` Feature で自動有効）。

* **引数：**
  * `path: impl AsPath` — 保存先ファイルパス
* **戻り値：** 成功時は `Ok(())`、失敗時は `Err(YamlError)`（`io_error_kind()` 付き）。
* **エラー条件 / 境界挙動：** 書き込み・置換に失敗した場合、既存の元ファイルを破損させずに `Err(YamlError)` を返します。

### to_value

[コード例を見る](../../examples/System.Text.Yaml/YamlDocument.md#to_value)

```rust
pub fn to_value(&self) -> YamlResult<YamlValue>
```

現在の無損失ドキュメントからアンカー・エイリアス・`<<` マージ解決済みの第 1 層 `YamlValue` を生成します。

* **引数：** なし
* **戻り値：** 成功時は `Ok(YamlValue)`、失敗時は `Err(YamlError)`。
* **エラー条件 / 境界挙動：** [`to_value_with_options`](#to_value_with_options) を `YamlParseOptions::default()` で呼び出します。

### to_value_with_options

[コード例を見る](../../examples/System.Text.Yaml/YamlDocument.md#to_value_with_options)

```rust
pub fn to_value_with_options(&self, options: &YamlParseOptions) -> YamlResult<YamlValue>
```

指定した `YamlParseOptions` を用いて、[`to_yaml_string`](#to_yaml_string) を第 1 層パーサ（`parse_with_options`）で再解析し、解決済み `YamlValue` を生成します。

* **引数：**
  * `options: &YamlParseOptions` — スキーマ（例：`CoreWithTimestamp`）・重複キー方針・マージキー方針・クォータ等の解析オプション
* **戻り値：** 成功時は `Ok(YamlValue)`、失敗時は `Err(YamlError)`。
* **エラー条件 / 境界挙動：** [`set_path`](#set_path) でアンカー定義側を更新した後でも、本メソッドによりエイリアス・`<<` 参照側へ最新値が反映された結果を取得できます。再解析時に `options` のポリシー違反（例：未知タグ拒否、クォータ超過）があれば対応する `YamlError` を返します。

### get_path

[コード例を見る](../../examples/System.Text.Yaml/YamlDocument.md#get_path)

```rust
pub fn get_path(&self, path_str: &str) -> Option<YamlValue>
```

探索パス（ドット区切り、配列インデックス、`\` エスケープ、`"` / `'` クォートセグメント対応）で解決済みの値コピーを取得します。

* **引数：**
  * `path_str: &str` — 探索パス文字列（例：`"server.port"`、`"items.0"`、`"api\\.v1.host\\.name"`、`\"api.v1\".'host.name'`）
* **戻り値：** パスが存在すれば `Some(YamlValue)`、存在しない場合やパス構文不正・再解析失敗時は `None`。
* **エラー条件 / 境界挙動：** 内部で [`to_value`](#to_value) の結果を検索するため、エイリアスや `<<` マージで継承された値も取得できます。

### contains_path

[コード例を見る](../../examples/System.Text.Yaml/YamlDocument.md#contains_path)

```rust
pub fn contains_path(&self, path_str: &str) -> bool
```

指定した探索パスに値が存在するかを判定します。

* **引数：**
  * `path_str: &str` — 探索パス文字列
* **戻り値：** 存在すれば `true`、存在しない場合やパス構文不正時は `false`。
* **エラー条件 / 境界挙動：** `self.get_path(path_str).is_some()` と等価です。

### set_path

[コード例を見る](../../examples/System.Text.Yaml/YamlDocument.md#set_path)

```rust
pub fn set_path(&mut self, path_str: &str, value: impl Into<YamlValue>) -> YamlResult<()>
```

他箇所のコメント・アンカー・`|` / `>` ブロックスカラー・改行コードを破壊せずに、指定パスの値を更新または新規追加します。

* **引数：**
  * `path_str: &str` — 探索パス文字列（ドット区切り・エスケープ・クォート・非負整数インデックス対応）
  * `value: impl Into<YamlValue>` — 設定する値
* **戻り値：** 成功時は `Ok(())`、失敗時は `Err(YamlError)`。
* **エラー条件 / 境界挙動：**
  * パスが空、空セグメントを含む、末尾が `.` や単独 `\` で終わる、クォートが未閉の場合は `YamlErrorKind::InvalidPath` を返します。
  * ルートが `Empty`（[`new`](#new) 直後等）の場合、インデント 0 のブロックマッピングへ自動昇格します。
  * ブロックマッピングの既存キー更新時は、元の `&anchor` / `!tag` プロパティ・直前コメント・行末コメント・改行種別を保持します。値が非空マッピング/シーケンスなら次行ブロック形式（`NextLine`）、それ以外なら同一行形式（`Inline`）へ適切に切り替えます。
  * ブロックマッピングへの新規キー追加時は、直前エントリの末尾改行が欠けていれば [`default_line_ending`](#default_line_ending) を補い（ブロックスカラーを除く）、直前エントリのインデントを継承して末尾へ追加します。途中の未定義キーは自動でマッピングとして生成されます。
  * ブロックシーケンスおよび Flow シーケンスではセグメントに非負整数インデックスが必須です（非整数は `InvalidPath`、範囲外は `KeyNotFound`）。
  * Flow マッピングへの新規キー追加時は既存要素があれば `", "` 区切りを付加します。
  * スカラー・エイリアス・`Raw` ノード（明示 `?` 複合キー等）の子要素は編集できず `TypeMismatch` を返します。
  * 書き込む新規キーおよび値は既定 `QuotePolicy::Yaml11CompatSafe` でクォート判断されます。

### remove_path

[コード例を見る](../../examples/System.Text.Yaml/YamlDocument.md#remove_path)

```rust
pub fn remove_path(&mut self, path_str: &str) -> YamlResult<bool>
```

他箇所のコメント・アンカー・改行を壊さずに指定パスのキーまたはシーケンス要素を削除します。

* **引数：**
  * `path_str: &str` — 削除対象の探索パス文字列
* **戻り値：** 削除できた場合は `Ok(true)`、キー・要素が存在しないか未対応ノード種別（スカラー・エイリアス・`Raw` 等）の場合は `Ok(false)`、パス構文不正時は `Err(YamlError)`（`InvalidPath`）。
* **エラー条件 / 境界挙動：**
  * ブロックマッピングのキー削除時は、当該エントリに付属する先行コメント・インラインコメント・改行ごと削除されます。コンパクトマッピング先頭要素（`indent_raw` が空）を削除した場合は、次要素の `indent_raw` をクリアして構造整合を維持します。
  * Flow マッピング・Flow シーケンスの先頭要素を削除した場合は、次の要素先頭の `','` と後続スペースを自動除去します。
  * シーケンス指定時のセグメントが非負整数でない場合、または範囲外の場合は `Ok(false)` を返します。

### leading_comment

[コード例を見る](../../examples/System.Text.Yaml/YamlDocument.md#leading_comment)

```rust
pub fn leading_comment(&self, path_str: &str) -> YamlResult<Option<String>>
```

指定パスの先行 `#` コメント行の本文を取得します。

* **引数：**
  * `path_str: &str` — 対象の探索パス文字列
* **戻り値：** 対象エントリの先行トリビアに `#` コメント行が存在すれば、各行の先行空白・タブと `#` および直後の単一半角スペース 1 文字を取り除き `"\n"` で連結した `Ok(Some(String))`。対象が存在しない・Flow コレクション内である・コメント行がない場合は `Ok(None)`。パス構文不正時は `Err(YamlError)`（`InvalidPath`）。
* **エラー条件 / 境界挙動：** ブロックマッピングのエントリ（ルートおよびブロックシーケンス配下を含む）のみを探索します。Flow コレクション内のキーや `Raw` ノードは対象外で `Ok(None)` を返します。

### set_leading_comment

[コード例を見る](../../examples/System.Text.Yaml/YamlDocument.md#set_leading_comment)

```rust
pub fn set_leading_comment(&mut self, path_str: &str, comment: Option<&str>) -> YamlResult<()>
```

指定パスの先行コメントを設定または削除します。既存トリビアの先頭にある空行のみ（空白・タブのみの行）は保持され、インデントと [`default_line_ending`](#default_line_ending) を維持してコメント行群のみが差し替えられます。

* **引数：**
  * `path_str: &str` — 対象の探索パス文字列
  * `comment: Option<&str>` — `Some(text)` でコメントを設定（複数行は `"\n"` または `"\r\n"` 区切り）、`None` でコメント行のみを削除
* **戻り値：** 成功時は `Ok(())`、失敗時は `Err(YamlError)`。
* **エラー条件 / 境界挙動：**
  * パス構文不正時は `InvalidPath`。
  * 対象エントリが見つからない場合（Flow コレクション内キーや `Raw` ノードを含む）は `key_path()` を付与した `KeyNotFound` を返します。
  * 各行が `#` で始まらなければ `"# "` を自動前置し、エントリの `indent_raw` とドキュメントの `default_line_ending()` を付与します。
  * 各行内に YAML 1.2.2 `c-printable` 外の禁止制御文字・非文字が含まれる場合は `InvalidControlChar` を返します。

### inline_comment

[コード例を見る](../../examples/System.Text.Yaml/YamlDocument.md#inline_comment)

```rust
pub fn inline_comment(&self, path_str: &str) -> YamlResult<Option<String>>
```

指定パスの行末インライン `#` コメント本文を取得します。

* **引数：**
  * `path_str: &str` — 対象の探索パス文字列
* **戻り値：** 行末コメントが存在すれば先頭の `#` および直後の単一半角スペース 1 文字を取り除いた `Ok(Some(String))`。存在しない・対象不在・Flow コレクション内キー指定時は `Ok(None)`。パス構文不正時は `Err(YamlError)`（`InvalidPath`）。
* **エラー条件 / 境界挙動：** 同一行値（`Inline`）では値末尾の `line_suffix`、次行ブロック値（`NextLine`）ではキー行末尾の `header_suffix` から取得します。

### set_inline_comment

[コード例を見る](../../examples/System.Text.Yaml/YamlDocument.md#set_inline_comment)

```rust
pub fn set_inline_comment(&mut self, path_str: &str, comment: Option<&str>) -> YamlResult<()>
```

指定パスの行末インラインコメントを設定または削除します。

* **引数：**
  * `path_str: &str` — 対象の探索パス文字列
  * `comment: Option<&str>` — `Some(text)` でコメントを設定（値との間に空白がなければ半角スペース 1 文字を補い、`#` 非開始時は `"# "` を自動付与）、`None` で行末空白とコメントを完全に削除
* **戻り値：** 成功時は `Ok(())`、失敗時は `Err(YamlError)`。
* **エラー条件 / 境界挙動：**
  * `comment` の検証はキー探索より前に実行され、改行（`\n` / `\r`）または `c-printable` 外の禁止制御文字・非文字を含む場合は `InvalidControlChar` を返します。
  * パス構文不正時は `InvalidPath`。
  * 対象エントリが見つからない場合（Flow コレクション内キーや `Raw` ノードを含む）は `key_path()` を付与した `KeyNotFound` を返します。
  * 次行ブロック値（`NextLine`）を持つキーに対しては、キー行末尾（`header_suffix`）のコメントを更新・削除します。
