[仕様トップ](../index.md) > [System.Text.Yaml](./index.md) > YamlFunctions ｜ [このクラスのコード例一覧へ](../../examples/System.Text.Yaml/YamlFunctions.md)

# YamlFunctions

`dotrs::System::Text::Yaml` 名前空間直下に再公開されている全 29 個の公開関数（文字列解析 4 件・正規シリアライズ 4 件・型変換 4 件・ストリーム入出力 8 件・ファイル入出力 9 件）の仕様リファレンスです。

* **名前空間：** `dotrs::System::Text::Yaml`（`dotrs::prelude` には非収録のため明示 `use` が必要）
* **対応する .NET 11 型：** なし（`dotrs` 独自機能。`.NET 11` 標準ライブラリには YAML パーサ／シリアライザは含まれません）
* **必要な Cargo Feature：** `yaml`（`dotrs` の `yaml` Feature により `fs` および `dotrs-yaml/fs` が自動で有効化されます。`dotrs-yaml` クレート単体利用時は `default = ["fs"]` で、ファイル入出力 9 関数に `#[cfg(feature = "fs")]` 条件が付きます）

> [!NOTE]
> **設計方針・`.NET 11` との相違点・セキュリティ設計**
> * **2 層モデルと非再帰解析：** 第 1 層（`YamlValue` / `YamlMapping`）のブロック構造解析は明示スタック（`BlockFrame`）を用いた非再帰ループで実行され、深いネスト入力によるスタックオーバーフローを構造的に防止します。コメント・空行・改行種別・元リテラル表記を保持したい場合は第 2 層（`YamlDocument` / `YamlDocumentStream`）を使用します。
> * **Panic-Free エラーモデル：** 例外を投げず、構文違反・UTF-8 不正・BOM 拒否・エイリアス循環・型不一致・範囲外・クォータ超過・I/O 失敗のすべてを `YamlResult<T>`（`Result<T, YamlError>`）で返します。
> * **安全な既定スキーマとタグ処理：** 既定の `YamlSchema::Core` は YAML 1.2.2 Core Schema に厳格準拠し、`yes`/`no`/`on`/`off` や先頭ゼロ数値（`0123`）を誤って真偽値や 8 進数へ変換しません。未知のカスタムタグ（`!Ref` や `!env` 等）でも任意コード実行は一切行わず、`UnknownTagPolicy::Preserve`（既定）で `YamlValue::Tagged` として保持するか、`Reject` で拒否します。
> * **事前クォータ遮断（Billion Laughs / DoS 防御）：** `YamlParseOptions::quota`（`YamlQuota`、既定は `max_input_bytes` = 16 MiB、`max_depth` = 128、`max_nodes` = 200,000、`max_alias_expansions` = 50,000、`max_documents` = 1,024、`max_scalar_bytes` = 8 MiB）を全解析経路で強制します。エイリアス展開・マージキー `<<` 展開時はメモリ複製前にノード数・高さ・展開累計を検証して超過時は即座に `QuotaExceeded` で遮断します。ストリーム読み込みは `4096` バイトチャンクごとに `max_input_bytes` を検査して打ち切り、ファイル読み込みは開いた直後に `file.len()` で事前遮断したうえでチャンク検査も併用します（TOCTOU 対策）。
> * **YAML 1.1 互換安全クォート：** 正規シリアライザの既定方針は `QuotePolicy::Yaml11CompatSafe` です。YAML 1.2.2 Core Schema 上で曖昧な文字列に加え、古い YAML 1.1 パーサで誤変換されやすい文字列（`y`/`n`/`yes`/`no`/`on`/`off`/`<<`/`=`、先頭ゼロ数字列、2 進数風 `0b...`、アンダースコア付き数値風 `1_000`、60 進数風 `10:30` 等）も自動的に二重引用符で囲んで出力します。
> * **BOM・制御文字の厳格検証：** UTF-16 / UTF-32 BOM はストリーム・ファイル入力経路で常に `UnexpectedBom` として拒否します。先頭 UTF-8 BOM（`U+FEFF`）は `BomPolicy::Skip`（既定）で除去し、`BomPolicy::Reject` で拒否します。生入力全体に対して YAML 1.2.2 `c-printable` 検査を行い、NUL 等の禁止制御文字・サロゲート・非文字（`U+FFFE`, `U+FFFF`）を `InvalidControlChar` で遮断します。
> * **原子的保存：** `save_atomic_file` は `File::write_atomic_text` により一時ファイル経由で原子的に置き換え保存を行います（既定の `YamlEmitOptions` を使用）。
> * **正規インポートパス：** 必ず `dotrs::System::Text::Yaml::*` から参照してください（`dotrs::prelude` には含まれません）。

## 関数一覧

### 文字列解析（4 件）

| 関数 | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `parse` | 独自拡張 | `YamlResult<YamlValue>` | 既定オプションで単一 YAML ドキュメントを解析します（空入力は `Null`、2 文書以上は `MultipleDocuments`） | [例](../../examples/System.Text.Yaml/YamlFunctions.md#parse) |
| `parse_with_options` | 独自拡張 | `YamlResult<YamlValue>` | 指定した `YamlParseOptions` で単一 YAML ドキュメントを解析します | [例](../../examples/System.Text.Yaml/YamlFunctions.md#parse_with_options) |
| `parse_all` | 独自拡張 | `YamlResult<Vec<YamlValue>>` | 既定オプションでマルチドキュメント YAML ストリームを解析します | [例](../../examples/System.Text.Yaml/YamlFunctions.md#parse_all) |
| `parse_all_with_options` | 独自拡張 | `YamlResult<Vec<YamlValue>>` | 指定した `YamlParseOptions` でマルチドキュメント YAML ストリームを解析します | [例](../../examples/System.Text.Yaml/YamlFunctions.md#parse_all_with_options) |

### 正規シリアライズ（4 件）

| 関数 | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `to_string` | 独自拡張 | `YamlResult<String>` | 既定オプション（`Yaml11CompatSafe`）で単一 `YamlValue` を YAML 文字列へ変換します | [例](../../examples/System.Text.Yaml/YamlFunctions.md#to_string) |
| `to_string_with_options` | 独自拡張 | `YamlResult<String>` | 指定した `YamlEmitOptions` で単一 `YamlValue` を YAML 文字列へ変換します | [例](../../examples/System.Text.Yaml/YamlFunctions.md#to_string_with_options) |
| `to_string_all` | 独自拡張 | `YamlResult<String>` | 既定オプションで複数ドキュメントを `---` 区切り YAML ストリーム文字列へ変換します | [例](../../examples/System.Text.Yaml/YamlFunctions.md#to_string_all) |
| `to_string_all_with_options` | 独自拡張 | `YamlResult<String>` | 指定した `YamlEmitOptions` で複数ドキュメントを YAML ストリーム文字列へ変換します | [例](../../examples/System.Text.Yaml/YamlFunctions.md#to_string_all_with_options) |

### 型変換（4 件）

| 関数 | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `from_str` | 独自拡張 | `YamlResult<T>` | 既定オプションで YAML 文字列を指定型 `T: FromYaml` へデコードします | [例](../../examples/System.Text.Yaml/YamlFunctions.md#from_str) |
| `from_str_with_options` | 独自拡張 | `YamlResult<T>` | 指定した `YamlParseOptions` で YAML 文字列を指定型 `T: FromYaml` へデコードします | [例](../../examples/System.Text.Yaml/YamlFunctions.md#from_str_with_options) |
| `to_yaml_string` | 独自拡張 | `YamlResult<String>` | 既定オプションで指定型 `T: ToYaml` を YAML 文字列へシリアライズします | [例](../../examples/System.Text.Yaml/YamlFunctions.md#to_yaml_string) |
| `to_yaml_string_with_options` | 独自拡張 | `YamlResult<String>` | 指定した `YamlEmitOptions` で指定型 `T: ToYaml` を YAML 文字列へシリアライズします | [例](../../examples/System.Text.Yaml/YamlFunctions.md#to_yaml_string_with_options) |

### ストリーム入出力（8 件）

| 関数 | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `read_from` | 独自拡張 | `YamlResult<YamlValue>` | 既定オプションで `Read` ストリームから単一 `YamlValue` を読み込みます | [例](../../examples/System.Text.Yaml/YamlFunctions.md#read_from) |
| `read_from_with_options` | 独自拡張 | `YamlResult<YamlValue>` | 指定した `YamlParseOptions` で `Read` ストリームから単一 `YamlValue` を読み込みます | [例](../../examples/System.Text.Yaml/YamlFunctions.md#read_from_with_options) |
| `read_all_from` | 独自拡張 | `YamlResult<Vec<YamlValue>>` | 既定オプションで `Read` ストリームからマルチドキュメントを読み込みます | [例](../../examples/System.Text.Yaml/YamlFunctions.md#read_all_from) |
| `read_all_from_with_options` | 独自拡張 | `YamlResult<Vec<YamlValue>>` | 指定した `YamlParseOptions` で `Read` ストリームからマルチドキュメントを読み込みます | [例](../../examples/System.Text.Yaml/YamlFunctions.md#read_all_from_with_options) |
| `write_to` | 独自拡張 | `YamlResult<()>` | 既定オプションで単一 `YamlValue` を `Write` ストリームへ書き出します | [例](../../examples/System.Text.Yaml/YamlFunctions.md#write_to) |
| `write_to_with_options` | 独自拡張 | `YamlResult<()>` | 指定した `YamlEmitOptions` で単一 `YamlValue` を `Write` ストリームへ書き出します | [例](../../examples/System.Text.Yaml/YamlFunctions.md#write_to_with_options) |
| `write_all_to` | 独自拡張 | `YamlResult<()>` | 既定オプションでマルチドキュメントを `Write` ストリームへ書き出します | [例](../../examples/System.Text.Yaml/YamlFunctions.md#write_all_to) |
| `write_all_to_with_options` | 独自拡張 | `YamlResult<()>` | 指定した `YamlEmitOptions` でマルチドキュメントを `Write` ストリームへ書き出します | [例](../../examples/System.Text.Yaml/YamlFunctions.md#write_all_to_with_options) |

### ファイル入出力（9 件、`feature = "fs"`）

| 関数 | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `load_file` | 独自拡張 | `YamlResult<YamlValue>` | 既定オプションでファイルから単一 `YamlValue` を読み込みます | [例](../../examples/System.Text.Yaml/YamlFunctions.md#load_file) |
| `load_file_with_options` | 独自拡張 | `YamlResult<YamlValue>` | 指定した `YamlParseOptions` でファイルから単一 `YamlValue` を読み込みます | [例](../../examples/System.Text.Yaml/YamlFunctions.md#load_file_with_options) |
| `load_all_file` | 独自拡張 | `YamlResult<Vec<YamlValue>>` | 既定オプションでファイルからマルチドキュメントを読み込みます | [例](../../examples/System.Text.Yaml/YamlFunctions.md#load_all_file) |
| `load_all_file_with_options` | 独自拡張 | `YamlResult<Vec<YamlValue>>` | 指定した `YamlParseOptions` でファイルからマルチドキュメントを読み込みます | [例](../../examples/System.Text.Yaml/YamlFunctions.md#load_all_file_with_options) |
| `save_file` | 独自拡張 | `YamlResult<()>` | 既定オプションで単一 `YamlValue` をファイルへ書き出します | [例](../../examples/System.Text.Yaml/YamlFunctions.md#save_file) |
| `save_file_with_options` | 独自拡張 | `YamlResult<()>` | 指定した `YamlEmitOptions` で単一 `YamlValue` をファイルへ書き出します | [例](../../examples/System.Text.Yaml/YamlFunctions.md#save_file_with_options) |
| `save_all_file` | 独自拡張 | `YamlResult<()>` | 既定オプションでマルチドキュメントをファイルへ書き出します | [例](../../examples/System.Text.Yaml/YamlFunctions.md#save_all_file) |
| `save_all_file_with_options` | 独自拡張 | `YamlResult<()>` | 指定した `YamlEmitOptions` でマルチドキュメントをファイルへ書き出します | [例](../../examples/System.Text.Yaml/YamlFunctions.md#save_all_file_with_options) |
| `save_atomic_file` | 独自拡張 | `YamlResult<()>` | 既定オプションで単一 `YamlValue` を一時ファイル経由で原子的に保存します | [例](../../examples/System.Text.Yaml/YamlFunctions.md#save_atomic_file) |

## メソッド詳細

### parse
[コード例を見る](../../examples/System.Text.Yaml/YamlFunctions.md#parse)

```rust
pub fn parse(input: &str) -> YamlResult<YamlValue>
```

既定の `YamlParseOptions::default()`（`YamlSchema::Core`・`BomPolicy::Skip`・`DuplicateKeyPolicy::Reject`・`MergeKeyPolicy::Enabled`・`UnknownTagPolicy::Preserve`・既定 `YamlQuota`）で単一 YAML ドキュメントを解析します。内部では `parse_with_options(input, &YamlParseOptions::default())` を呼び出します。

* **引数：**
  * `input: &str` — 解析対象の YAML テキスト
* **戻り値：** 解析結果の `Ok(YamlValue)`（空入力・空白行・コメントのみ・`...` のみの場合は `Ok(YamlValue::Null)`）
* **エラー・境界挙動：**
  * 入力バイト数が既定 `max_input_bytes`（16 MiB）を超える場合、先頭 BOM 除去の前に行 `1`・列 `1`・バイト位置 `0` の `YamlErrorKind::QuotaExceeded` を返します。
  * ドキュメントが 2 件以上含まれている場合、`YamlErrorKind::MultipleDocuments` を返します（複数文書は [`parse_all`](#parse_all) を使用します）。
  * 禁止制御文字・サロゲート・非文字は `InvalidControlChar`、ブロック字下げ領域のタブ文字は `InvalidTabIndentation`、不正インデントは `InvalidIndentation`、不正エスケープは `InvalidEscape`、構文違反は `SyntaxError`、未閉じ構造は `UnexpectedEof` を返します。
  * `%YAML` / `%TAG` 違反は `InvalidDirective`、タグ表記違反は `InvalidTag`、標準タグ（`!!null` / `!!int` / `!!float`）の値違反は `InvalidNumber`、`!!bool` の値違反やタグとノード種別の不一致は `TypeMismatch`、`!!timestamp` の暦日・時刻違反は `InvalidDateTime`、整数範囲超過は `NumberOutOfRange` を返します。
  * 同一マッピング内の明示キー重複は `DuplicateKey`、マージキー `<<` の値がマッピングまたはマッピング列でない場合は `InvalidMergeValue`、未定義エイリアスは `UndefinedAlias`、循環エイリアスは `CyclicAlias` を返します。
  * ネスト深度超過（`128`）、総ノード数超過（`200,000`）、エイリアス・マージ展開累計ノード数超過（`50,000`）、文書数超過（`1,024`）、単一スカラーバイト長超過（`8 MiB`）は `QuotaExceeded` を返します。

### parse_with_options
[コード例を見る](../../examples/System.Text.Yaml/YamlFunctions.md#parse_with_options)

```rust
pub fn parse_with_options(input: &str, options: &YamlParseOptions) -> YamlResult<YamlValue>
```

指定した `YamlParseOptions` で `parse_all_with_options(input, options)?` を呼び出し、得られたドキュメント件数が `0` 件なら `Ok(YamlValue::Null)`、`1` 件ならその値、`2` 件以上なら `YamlErrorKind::MultipleDocuments` を返します。

* **引数：**
  * `input: &str` — 解析対象の YAML テキスト
  * `options: &YamlParseOptions` — スキーマ・BOM 方針・重複キー方針・マージキー方針・未知タグ方針・クォータ上限
* **戻り値：** 解析結果の `Ok(YamlValue)`（0 文書時は `Ok(YamlValue::Null)`）
* **エラー・境界挙動：**
  * `options.bom_policy` が `BomPolicy::Reject` で先頭に `\u{FEFF}` が存在する場合、行 `1`・列 `1`・バイト位置 `0` の `UnexpectedBom` を返します。
  * `options.schema` が `YamlSchema::CoreWithTimestamp` の場合、未クォートの日時形状スカラーを自動解決し、不正な暦日・時刻（例：`2026-02-29`）は `InvalidDateTime` で拒否します。
  * `options.schema` が `YamlSchema::Json` の場合、未クォートの任意文字列や JSON 非互換の数値表記を `SyntaxError` で拒否します。`YamlSchema::Failsafe` ではタグ未指定の全スカラーを文字列として保持します。
  * `options.duplicate_key_policy` に従い重複キーを `Reject`（`DuplicateKey`）・`Overwrite`・`KeepFirst` で処理します。
  * `options.merge_key_policy` が `MergeKeyPolicy::Disabled` の場合、未クォート `<<` を通常キーとして扱います。
  * `options.unknown_tag_policy` が `UnknownTagPolicy::Reject` の場合、標準タグおよび非特定タグ `!` 以外のカスタムタグを `UnknownTag` で拒否します。
  * 上記以外の構文・タグ・ディレクティブ・エイリアス・クォータ条件は `parse_all_with_options` の規則に従います（上限値は `options.quota`）。

### parse_all
[コード例を見る](../../examples/System.Text.Yaml/YamlFunctions.md#parse_all)

```rust
pub fn parse_all(input: &str) -> YamlResult<Vec<YamlValue>>
```

既定の `YamlParseOptions::default()` で、`---` や `...` で区切られたマルチドキュメント YAML ストリームを解析します。内部では `parse_all_with_options(input, &YamlParseOptions::default())` を呼び出します。

* **引数：**
  * `input: &str` — 解析対象の YAML ストリームテキスト
* **戻り値：** 出現順のドキュメント配列 `Ok(Vec<YamlValue>)`（空入力・コメントのみ・`...` のみの場合は空の `Vec`）
* **エラー・境界挙動：**
  * 2 文書目以降も含めて、総ノード数・エイリアス／マージ展開累計ノード数はストリーム全体で合算して `YamlQuota` と比較します。
  * `...` 境界で `%YAML` / `%TAG` ディレクティブとアンカー定義スコープがリセットされ、各ドキュメント開始（`---` を含む）でもアンカー定義スコープがリセットされます。
  * 文書数が既定 `max_documents`（`1,024`）に達した状態で次のドキュメントが現れた場合、`QuotaExceeded` を返します。
  * 各ドキュメントの構文・型解決・重複キー・マージキー・エイリアス・制御文字のエラー条件は `parse` と同一規則で検査されます。

### parse_all_with_options
[コード例を見る](../../examples/System.Text.Yaml/YamlFunctions.md#parse_all_with_options)

```rust
pub fn parse_all_with_options(
    input: &str,
    options: &YamlParseOptions,
) -> YamlResult<Vec<YamlValue>>
```

指定した `YamlParseOptions` を適用してマルチドキュメント YAML ストリームを解析します。処理の先頭で入力サイズ・先頭 BOM・YAML 1.2.2 `c-printable` 文字集合を検証した後、各ドキュメントを順に解析します。

* **引数：**
  * `input: &str` — 解析対象の YAML ストリームテキスト
  * `options: &YamlParseOptions` — スキーマ・BOM 方針・重複キー方針・マージキー方針・未知タグ方針・クォータ上限
* **戻り値：** 出現順のドキュメント配列 `Ok(Vec<YamlValue>)`
* **エラー・境界挙動：**
  * 入力長が `options.quota.max_input_bytes` を超過した場合、BOM 処理の前に `QuotaExceeded`（行 `1`・列 `1`・バイト位置 `0`）を返します。
  * `options.bom_policy` が `BomPolicy::Reject` かつ先頭 `\u{FEFF}` が存在する場合、`UnexpectedBom` を返します。
  * 禁止制御文字・サロゲート・非文字が含まれる場合、該当行・列・バイトオフセット付きの `InvalidControlChar` を返します。
  * 行頭 `%` のディレクティブはドキュメント境界 `---` の前（または先頭／`...` 直後）でのみ許可され、それ以外の位置や不正書式・重複・非 `1.x` メジャーバージョンは `InvalidDirective` を返します（未知の `%...` ディレクティブは YAML 1.2.2 §6.8 に従い無視します）。
  * ドキュメント数が `options.quota.max_documents` 以上でさらに文書が始まる場合、`QuotaExceeded` を返します。
  * 単一スカラーまたは Flow コレクションがルートである文書の後ろに、`---` / `...` / コメント以外の余剰内容がある場合は `SyntaxError` を返します。
  * 各ドキュメント内のスキーマ・タグ・重複キー・マージキー・エイリアス・クォータの各検査は `options` に従って実行されます。

### to_string
[コード例を見る](../../examples/System.Text.Yaml/YamlFunctions.md#to_string)

```rust
pub fn to_string(value: &YamlValue) -> YamlResult<String>
```

既定の `YamlEmitOptions::default()`（`QuotePolicy::Yaml11CompatSafe`・インデント `2`・`LineEnding::Lf`・`literal_block_strings: false`・`flow_style: false`・`explicit_start: false`・`max_depth: 128`）で単一 `YamlValue` を YAML 文字列へ変換します。内部では `to_string_with_options(value, &YamlEmitOptions::default())` を呼び出します。

* **引数：**
  * `value: &YamlValue` — シリアライズ対象の値
* **戻り値：** 末尾に `\n` を付与した YAML 文字列 `Ok(String)`
* **エラー・境界挙動：**
  * ネスト深度が既定 `max_depth`（`128`）を超える場合、`YamlErrorKind::QuotaExceeded` を返します。
  * 浮動小数点の `NaN` は `.nan`、正の無限大は `.inf`、負の無限大は `-.inf`、`-0.0` は `-0.0` として出力し、小数点も指数表記も持たない値（例：`1.0`）には `.0` を補います。
  * 日時値は `!!timestamp <RFC3339>` 形式で出力します。
  * 空のシーケンスは `[]`、空のマッピングは `{}` として出力します。複合キー（シーケンス・マッピング・タグ付き値・改行を含む文字列）は明示キー表記 `? <flow>`＋改行＋`:` で出力します。

### to_string_with_options
[コード例を見る](../../examples/System.Text.Yaml/YamlFunctions.md#to_string_with_options)

```rust
pub fn to_string_with_options(value: &YamlValue, options: &YamlEmitOptions) -> YamlResult<String>
```

指定した `YamlEmitOptions` で単一 `YamlValue` を YAML 文字列へシリアライズします。

* **引数：**
  * `value: &YamlValue` — シリアライズ対象の値
  * `options: &YamlEmitOptions` — クォート方針・インデント幅・改行コード・リテラルブロック出力・Flow スタイル・`---` 明示出力・最大深度
* **戻り値：** 末尾に `options.line_ending` を付与した YAML 文字列 `Ok(String)`
* **エラー・境界挙動：**
  * 出力時のネスト深度が `options.max_depth` を超過した場合、`QuotaExceeded` を返します。
  * `options.indent` はブロックインデント時に `1..=16`、先頭が半角スペースのリテラルブロックスカラー明示インデント指示子では `1..=9` にクランプされます。
  * `options.explicit_start` が `true` の場合、先頭に `---` と改行コードを追加します。
  * `options.quote_policy` に応じて、YAML 1.1 誤変換防止付き最小クォート（`Yaml11CompatSafe`）、YAML 1.2.2 Core 最小クォート（`MinimalYaml12`）、全二重引用符（`AlwaysDouble`）を切り替えます。
  * `options.literal_block_strings` が `true` かつ `flow_style` が `false` のとき、`\n` を含み `\r` を含まず、他文字がすべて `is_yaml_printable` を満たす文字列は `|` / `|-` / `|+` リテラルブロックスカラーで出力します。
  * タグ付き値（`YamlValue::Tagged`）は、`tag:yaml.org,2002:` 接頭辞を `!!` へ短縮し、空白・Flow 区切りを含まない `!` 始まりタグはそのまま出力し、それ以外は `!<tag>` 逐語形式で出力します。

### to_string_all
[コード例を見る](../../examples/System.Text.Yaml/YamlFunctions.md#to_string_all)

```rust
pub fn to_string_all(docs: &[YamlValue]) -> YamlResult<String>
```

既定の `YamlEmitOptions::default()` で複数ドキュメントを YAML ストリーム文字列へ変換します。内部では `to_string_all_with_options(docs, &YamlEmitOptions::default())` を呼び出します。

* **引数：**
  * `docs: &[YamlValue]` — シリアライズ対象のドキュメントスライス
* **戻り値：** YAML ストリーム文字列 `Ok(String)`（`docs` が空なら空文字列）
* **エラー・境界挙動：**
  * `docs` が 2 件以上ある場合、先頭ドキュメントを含むすべてのドキュメント前に `---\n` が付与されます。1 件のみの場合は先頭 `---` を省略します。
  * いずれかのドキュメントでネスト深度が既定 `max_depth`（`128`）を超えた場合、`QuotaExceeded` を返します。

### to_string_all_with_options
[コード例を見る](../../examples/System.Text.Yaml/YamlFunctions.md#to_string_all_with_options)

```rust
pub fn to_string_all_with_options(
    docs: &[YamlValue],
    options: &YamlEmitOptions,
) -> YamlResult<String>
```

指定した `YamlEmitOptions` でドキュメント配列を YAML ストリーム文字列へ変換します。

* **引数：**
  * `docs: &[YamlValue]` — シリアライズ対象のドキュメントスライス
  * `options: &YamlEmitOptions` — クォート方針・インデント幅・改行コード・リテラルブロック出力・Flow スタイル・`---` 明示出力・最大深度
* **戻り値：** YAML ストリーム文字列 `Ok(String)`（`docs` が空なら空文字列）
* **エラー・境界挙動：**
  * 各ドキュメントの先頭には、`idx > 0 || options.explicit_start || docs.len() > 1` が真のとき `---` と `options.line_ending` を出力します。各ドキュメント末尾にも `options.line_ending` を出力します。
  * いずれかのドキュメントでネスト深度が `options.max_depth` を超えた場合、`QuotaExceeded` を返します。

### from_str
[コード例を見る](../../examples/System.Text.Yaml/YamlFunctions.md#from_str)

```rust
pub fn from_str<T: FromYaml>(input: &str) -> YamlResult<T>
```

既定の `YamlParseOptions::default()` で `input` を解析し、得られた `YamlValue` を [`FromYaml::from_yaml`](./types/YamlTraits.md#fromyaml_from_yaml) で型 `T` へデコードします。内部では `from_str_with_options(input, &YamlParseOptions::default())` を呼び出します。

* **引数：**
  * `input: &str` — 解析対象の YAML テキスト
* **戻り値：** デコードされた値 `Ok(T)`
* **エラー・境界挙動：**
  * ルート値はマッピングに限定されず、スカラー・シーケンス・`Null` 等でも `T` が対応していれば直接デコードできます。
  * [`parse`](#parse) の全エラーに加え、`T::from_yaml` が返す `TypeMismatch` / `KeyNotFound` / `UnknownKey` / `ValueOutOfRange` / `InvalidDateTime` を伝播します。
  * [`YamlMappingDecoder`](./types/YamlTraits.md#yamlmappingdecodera) や `Vec<T>`・各種マップ型を通じたデコード失敗では、ルートからのフルキーパス（例：`services.web.ports.0`）が `YamlError::key_path()` に格納されます。

### from_str_with_options
[コード例を見る](../../examples/System.Text.Yaml/YamlFunctions.md#from_str_with_options)

```rust
pub fn from_str_with_options<T: FromYaml>(
    input: &str,
    options: &YamlParseOptions,
) -> YamlResult<T>
```

指定した `YamlParseOptions` で `parse_with_options(input, options)?` を実行し、得られた `YamlValue` を `T::from_yaml(&val)` へ渡して型 `T` を復元します。

* **引数：**
  * `input: &str` — 解析対象の YAML テキスト
  * `options: &YamlParseOptions` — スキーマ・BOM 方針・重複キー方針・マージキー方針・未知タグ方針・クォータ上限
* **戻り値：** デコードされた値 `Ok(T)`
* **エラー・境界挙動：**
  * `parse_with_options` が返したエラー、または `T::from_yaml` が返したデコードエラーをそのまま伝播します。

### to_yaml_string
[コード例を見る](../../examples/System.Text.Yaml/YamlFunctions.md#to_yaml_string)

```rust
pub fn to_yaml_string<T: ToYaml>(value: &T) -> YamlResult<String>
```

既定の `YamlEmitOptions::default()` で `value` を [`ToYaml::to_yaml`](./types/YamlTraits.md#toyaml_to_yaml) 経由で `YamlValue` へ変換し、`to_string_with_options` で YAML 文字列へ変換します。内部では `to_yaml_string_with_options(value, &YamlEmitOptions::default())` を呼び出します。

* **引数：**
  * `value: &T` — シリアライズ対象の値
* **戻り値：** 末尾に `\n` を付与した YAML 文字列 `Ok(String)`
* **エラー・境界挙動：**
  * ルートはマッピングに限定されず、スカラー・シーケンス・`Option<T>` 等の任意の `ToYaml` 実装型をシリアライズできます。
  * 変換後の値のネスト深度が既定 `max_depth`（`128`）を超える場合、`QuotaExceeded` を返します。

### to_yaml_string_with_options
[コード例を見る](../../examples/System.Text.Yaml/YamlFunctions.md#to_yaml_string_with_options)

```rust
pub fn to_yaml_string_with_options<T: ToYaml>(
    value: &T,
    options: &YamlEmitOptions,
) -> YamlResult<String>
```

`value.to_yaml()` で `YamlValue` を構築し、指定した `YamlEmitOptions` で `to_string_with_options` を呼び出して YAML 文字列へ変換します。

* **引数：**
  * `value: &T` — シリアライズ対象の値
  * `options: &YamlEmitOptions` — クォート方針・インデント幅・改行コード・リテラルブロック出力・Flow スタイル・`---` 明示出力・最大深度
* **戻り値：** 末尾に `options.line_ending` を付与した YAML 文字列 `Ok(String)`
* **エラー・境界挙動：**
  * 変換後の値のネスト深度が `options.max_depth` を超える場合、`QuotaExceeded` を返します。

### read_from
[コード例を見る](../../examples/System.Text.Yaml/YamlFunctions.md#read_from)

```rust
pub fn read_from<R: Read>(reader: &mut R) -> YamlResult<YamlValue>
```

任意の `dotrs::System::IO::Read` ストリームから既定の `YamlParseOptions::default()`（`max_input_bytes` = 16 MiB 上限付き）で単一 `YamlValue` を読み込みます。内部では `read_from_with_options(reader, &YamlParseOptions::default())` を呼び出します。

* **引数：**
  * `reader: &mut R` — 読み取り元ストリーム（`R: Read`）
* **戻り値：** 解析結果の `Ok(YamlValue)`（空ストリーム・コメントのみは `Ok(YamlValue::Null)`）
* **エラー・境界挙動：**
  * 読み込み累計が既定 `max_input_bytes`（16 MiB）を超えた瞬間に打ち切って `QuotaExceeded` を返します。
  * 先頭に UTF-16 / UTF-32 BOM がある場合は `UnexpectedBom`（行 `1`・列 `1`・バイト位置 `0`）、不正な UTF-8 バイト列は `InvalidUtf8`、`Read` 失敗は `YamlError::from(IoError)`（`InvalidUtf8` / `UnexpectedEof` / `Io`）を返します。
  * 文字列化後の解析エラー条件は [`parse`](#parse) の規則に従います。

### read_from_with_options
[コード例を見る](../../examples/System.Text.Yaml/YamlFunctions.md#read_from_with_options)

```rust
pub fn read_from_with_options<R: Read>(
    reader: &mut R,
    options: &YamlParseOptions,
) -> YamlResult<YamlValue>
```

指定した `YamlParseOptions` を適用して `Read` ストリームから `4096` バイトチャンク単位で上限付き読み込みを行い、`parse_with_options` で単一 `YamlValue` を返します。

* **引数：**
  * `reader: &mut R` — 読み取り元ストリーム（`R: Read`）
  * `options: &YamlParseOptions` — 解析オプションおよび上限クォータ
* **戻り値：** 解析結果の `Ok(YamlValue)`
* **エラー・境界挙動：**
  * リーダーが要求チャンク長（`4096` バイト）を超えるバイト数 `n` を返した場合、`YamlErrorKind::Io` を返します。
  * 累計長加算のオーバーフローまたは `next_len > options.quota.max_input_bytes` となった瞬間に読み込みを打ち切り、`QuotaExceeded` を返します。
  * 蓄積バイト数が `2..=4` の時点および EOF 後に UTF-16 / UTF-32 BOM を検査し、検出時は `UnexpectedBom` を返します。
  * 不正 UTF-8 は `InvalidUtf8`、I/O 失敗は `YamlError::from(IoError)`、解析失敗は `parse_with_options` のエラーを返します。

### read_all_from
[コード例を見る](../../examples/System.Text.Yaml/YamlFunctions.md#read_all_from)

```rust
pub fn read_all_from<R: Read>(reader: &mut R) -> YamlResult<Vec<YamlValue>>
```

任意の `Read` ストリームから既定の `YamlParseOptions::default()` でマルチドキュメントを読み込みます。内部では `read_all_from_with_options(reader, &YamlParseOptions::default())` を呼び出します。

* **引数：**
  * `reader: &mut R` — 読み取り元ストリーム（`R: Read`）
* **戻り値：** 出現順のドキュメント配列 `Ok(Vec<YamlValue>)`
* **エラー・境界挙動：**
  * 読み込み上限（16 MiB）・BOM・UTF-8・I/O 検証は [`read_from`](#read_from) と同一規則で実行され、解析エラーは [`parse_all`](#parse_all) の規則で返ります。

### read_all_from_with_options
[コード例を見る](../../examples/System.Text.Yaml/YamlFunctions.md#read_all_from_with_options)

```rust
pub fn read_all_from_with_options<R: Read>(
    reader: &mut R,
    options: &YamlParseOptions,
) -> YamlResult<Vec<YamlValue>>
```

指定した `YamlParseOptions` で `Read` ストリームから `4096` バイトチャンク単位の上限付き読み込みを行い、`parse_all_with_options` でマルチドキュメントを解析します。

* **引数：**
  * `reader: &mut R` — 読み取り元ストリーム（`R: Read`）
  * `options: &YamlParseOptions` — 解析オプションおよび上限クォータ
* **戻り値：** 出現順のドキュメント配列 `Ok(Vec<YamlValue>)`
* **エラー・境界挙動：**
  * 要求長超過返却は `Io`、`options.quota.max_input_bytes` 超過・オーバーフローは `QuotaExceeded`、UTF-16 / UTF-32 BOM は `UnexpectedBom`、不正 UTF-8 は `InvalidUtf8`、解析失敗は `parse_all_with_options` のエラーを返します。

### write_to
[コード例を見る](../../examples/System.Text.Yaml/YamlFunctions.md#write_to)

```rust
pub fn write_to<W: Write>(writer: &mut W, value: &YamlValue) -> YamlResult<()>
```

既定の `YamlEmitOptions::default()` で単一 `YamlValue` を YAML 文字列へ変換し、`writer.write_all` および `writer.flush` を実行します。内部では `write_to_with_options(writer, value, &YamlEmitOptions::default())` を呼び出します。

* **引数：**
  * `writer: &mut W` — 出力先ストリーム（`W: Write`）
  * `value: &YamlValue` — 書き出す値
* **戻り値：** 成功時は `Ok(())`
* **エラー・境界挙動：**
  * シリアライズ時の深度超過（`128`）は `QuotaExceeded` を返し、`writer` へは一切書き込みません。
  * `write_all` または `flush` が失敗した場合、`YamlError::from(IoError)` を返します。

### write_to_with_options
[コード例を見る](../../examples/System.Text.Yaml/YamlFunctions.md#write_to_with_options)

```rust
pub fn write_to_with_options<W: Write>(
    writer: &mut W,
    value: &YamlValue,
    options: &YamlEmitOptions,
) -> YamlResult<()>
```

指定した `YamlEmitOptions` で `to_string_with_options(value, options)?` を実行した後、UTF-8 バイト列として `writer.write_all` および `writer.flush` を行います。

* **引数：**
  * `writer: &mut W` — 出力先ストリーム（`W: Write`）
  * `value: &YamlValue` — 書き出す値
  * `options: &YamlEmitOptions` — シリアライズ出力オプション
* **戻り値：** 成功時は `Ok(())`
* **エラー・境界挙動：**
  * `options.max_depth` 超過時は `writer` へ書き込まずに `QuotaExceeded` を返します。
  * `write_all` または `flush` 失敗時は `YamlError::from(IoError)` を返します。

### write_all_to
[コード例を見る](../../examples/System.Text.Yaml/YamlFunctions.md#write_all_to)

```rust
pub fn write_all_to<W: Write>(writer: &mut W, docs: &[YamlValue]) -> YamlResult<()>
```

既定の `YamlEmitOptions::default()` で複数ドキュメントを YAML ストリーム文字列へ変換し、`writer.write_all` および `writer.flush` で書き出します。内部では `write_all_to_with_options(writer, docs, &YamlEmitOptions::default())` を呼び出します。

* **引数：**
  * `writer: &mut W` — 出力先ストリーム（`W: Write`）
  * `docs: &[YamlValue]` — 書き出すドキュメントスライス
* **戻り値：** 成功時は `Ok(())`
* **エラー・境界挙動：**
  * 深度超過時は `writer` へ書き込まずに `QuotaExceeded` を返します。
  * `docs` が空の場合は空バイト列の書き込みと `flush` を実行します。
  * `write_all` または `flush` 失敗時は `YamlError::from(IoError)` を返します。

### write_all_to_with_options
[コード例を見る](../../examples/System.Text.Yaml/YamlFunctions.md#write_all_to_with_options)

```rust
pub fn write_all_to_with_options<W: Write>(
    writer: &mut W,
    docs: &[YamlValue],
    options: &YamlEmitOptions,
) -> YamlResult<()>
```

指定した `YamlEmitOptions` で `to_string_all_with_options(docs, options)?` を実行し、得られた YAML ストリームを `writer.write_all` および `writer.flush` で書き出します。

* **引数：**
  * `writer: &mut W` — 出力先ストリーム（`W: Write`）
  * `docs: &[YamlValue]` — 書き出すドキュメントスライス
  * `options: &YamlEmitOptions` — シリアライズ出力オプション
* **戻り値：** 成功時は `Ok(())`
* **エラー・境界挙動：**
  * いずれかのドキュメントが `options.max_depth` を超過した場合、`writer` へ書き込まずに `QuotaExceeded` を返します。
  * `write_all` または `flush` 失敗時は `YamlError::from(IoError)` を返します。

### load_file
[コード例を見る](../../examples/System.Text.Yaml/YamlFunctions.md#load_file)

```rust
#[cfg(feature = "fs")]
pub fn load_file(path: impl AsPath) -> YamlResult<YamlValue>
```

既定の `YamlParseOptions::default()` で指定パスのファイルから単一 `YamlValue` を読み込みます。`dotrs` クレートで `yaml` Feature を有効にすると自動で有効化されます。内部では `load_file_with_options(path, &YamlParseOptions::default())` を呼び出します。

* **引数：**
  * `path: impl AsPath` — 読み込み対象ファイルパス
* **戻り値：** 解析結果の `Ok(YamlValue)`
* **エラー・境界挙動：**
  * ファイルオープン・サイズ取得失敗時は `YamlError::from(IoError)` を返します。
  * `file.len()` が既定 `max_input_bytes`（16 MiB）を超える場合は 1 バイトも読み込まずに `QuotaExceeded` を返します。
  * 読み込み中のファイル膨張による上限超過も `QuotaExceeded` で遮断し、UTF-16 / UTF-32 BOM は `UnexpectedBom`、不正 UTF-8 は `InvalidUtf8`、解析違反は [`parse`](#parse) のエラーを返します。

### load_file_with_options
[コード例を見る](../../examples/System.Text.Yaml/YamlFunctions.md#load_file_with_options)

```rust
#[cfg(feature = "fs")]
pub fn load_file_with_options(
    path: impl AsPath,
    options: &YamlParseOptions,
) -> YamlResult<YamlValue>
```

指定した `YamlParseOptions` を適用し、`File::open` → `file.len()` 事前遮断 → `BufReader` 経由の `4096` バイトチャンク上限検査で読み込んだうえで、`parse_with_options` を実行します。

* **引数：**
  * `path: impl AsPath` — 読み込み対象ファイルパス
  * `options: &YamlParseOptions` — 解析オプションおよび上限クォータ
* **戻り値：** 解析結果の `Ok(YamlValue)`
* **エラー・境界挙動：**
  * ファイルサイズまたは読み込み累計長が `options.quota.max_input_bytes` を超過した場合、`QuotaExceeded` を返します。
  * UTF-16 / UTF-32 BOM は `UnexpectedBom`、不正 UTF-8 は `InvalidUtf8`、I/O 失敗は `YamlError::from(IoError)`、解析失敗は `parse_with_options` のエラーを返します。

### load_all_file
[コード例を見る](../../examples/System.Text.Yaml/YamlFunctions.md#load_all_file)

```rust
#[cfg(feature = "fs")]
pub fn load_all_file(path: impl AsPath) -> YamlResult<Vec<YamlValue>>
```

既定の `YamlParseOptions::default()` で指定ファイルからマルチドキュメントを読み込みます。内部では `load_all_file_with_options(path, &YamlParseOptions::default())` を呼び出します。

* **引数：**
  * `path: impl AsPath` — 読み込み対象ファイルパス
* **戻り値：** 出現順のドキュメント配列 `Ok(Vec<YamlValue>)`
* **エラー・境界挙動：**
  * 事前サイズ遮断（16 MiB）・チャンク上限検査・BOM・UTF-8・I/O 検証は [`load_file`](#load_file) と同一規則で実行され、解析エラーは [`parse_all`](#parse_all) の規則で返ります。

### load_all_file_with_options
[コード例を見る](../../examples/System.Text.Yaml/YamlFunctions.md#load_all_file_with_options)

```rust
#[cfg(feature = "fs")]
pub fn load_all_file_with_options(
    path: impl AsPath,
    options: &YamlParseOptions,
) -> YamlResult<Vec<YamlValue>>
```

指定した `YamlParseOptions` でファイルを上限付き読み込み（`file.len()` 事前遮断＋`BufReader` チャンク上限検査）し、`parse_all_with_options` でマルチドキュメントを解析します。

* **引数：**
  * `path: impl AsPath` — 読み込み対象ファイルパス
  * `options: &YamlParseOptions` — 解析オプションおよび上限クォータ
* **戻り値：** 出現順のドキュメント配列 `Ok(Vec<YamlValue>)`
* **エラー・境界挙動：**
  * ファイルサイズまたは読み込み累計長が `options.quota.max_input_bytes` を超過した場合は `QuotaExceeded`、UTF-16 / UTF-32 BOM は `UnexpectedBom`、不正 UTF-8 は `InvalidUtf8`、I/O 失敗は `YamlError::from(IoError)`、解析失敗は `parse_all_with_options` のエラーを返します。

### save_file
[コード例を見る](../../examples/System.Text.Yaml/YamlFunctions.md#save_file)

```rust
#[cfg(feature = "fs")]
pub fn save_file(path: impl AsPath, value: &YamlValue) -> YamlResult<()>
```

既定の `YamlEmitOptions::default()` で単一 `YamlValue` を YAML 文字列へ変換し、`File::write_all_text` で指定パスへ保存します。内部では `save_file_with_options(path, value, &YamlEmitOptions::default())` を呼び出します。

* **引数：**
  * `path: impl AsPath` — 保存先ファイルパス
  * `value: &YamlValue` — 保存対象の値
* **戻り値：** 成功時は `Ok(())`
* **エラー・境界挙動：**
  * ネスト深度が既定 `max_depth`（`128`）を超える場合はファイル書き込みを行わずに `QuotaExceeded` を返します。
  * ファイル作成・書き込み失敗時は `YamlError::from(IoError)` を返します。

### save_file_with_options
[コード例を見る](../../examples/System.Text.Yaml/YamlFunctions.md#save_file_with_options)

```rust
#[cfg(feature = "fs")]
pub fn save_file_with_options(
    path: impl AsPath,
    value: &YamlValue,
    options: &YamlEmitOptions,
) -> YamlResult<()>
```

指定した `YamlEmitOptions` で `to_string_with_options(value, options)?` を実行し、`File::write_all_text` でファイルへ保存します。

* **引数：**
  * `path: impl AsPath` — 保存先ファイルパス
  * `value: &YamlValue` — 保存対象の値
  * `options: &YamlEmitOptions` — シリアライズ出力オプション
* **戻り値：** 成功時は `Ok(())`
* **エラー・境界挙動：**
  * ネスト深度が `options.max_depth` を超過した場合はファイルへ書き込まずに `QuotaExceeded` を返します。
  * I/O 失敗時は `YamlError::from(IoError)` を返します。

### save_all_file
[コード例を見る](../../examples/System.Text.Yaml/YamlFunctions.md#save_all_file)

```rust
#[cfg(feature = "fs")]
pub fn save_all_file(path: impl AsPath, docs: &[YamlValue]) -> YamlResult<()>
```

既定の `YamlEmitOptions::default()` でマルチドキュメントを YAML ストリーム文字列へ変換し、`File::write_all_text` で指定パスへ保存します。内部では `save_all_file_with_options(path, docs, &YamlEmitOptions::default())` を呼び出します。

* **引数：**
  * `path: impl AsPath` — 保存先ファイルパス
  * `docs: &[YamlValue]` — 保存対象のドキュメントスライス
* **戻り値：** 成功時は `Ok(())`
* **エラー・境界挙動：**
  * いずれかのドキュメントで深度が既定 `max_depth`（`128`）を超える場合はファイルへ書き込まずに `QuotaExceeded` を返します。
  * ファイル作成・書き込み失敗時は `YamlError::from(IoError)` を返します。

### save_all_file_with_options
[コード例を見る](../../examples/System.Text.Yaml/YamlFunctions.md#save_all_file_with_options)

```rust
#[cfg(feature = "fs")]
pub fn save_all_file_with_options(
    path: impl AsPath,
    docs: &[YamlValue],
    options: &YamlEmitOptions,
) -> YamlResult<()>
```

指定した `YamlEmitOptions` で `to_string_all_with_options(docs, options)?` を実行し、`File::write_all_text` でファイルへ保存します。

* **引数：**
  * `path: impl AsPath` — 保存先ファイルパス
  * `docs: &[YamlValue]` — 保存対象のドキュメントスライス
  * `options: &YamlEmitOptions` — シリアライズ出力オプション
* **戻り値：** 成功時は `Ok(())`
* **エラー・境界挙動：**
  * いずれかのドキュメントで深度が `options.max_depth` を超える場合はファイルを変更せずに `QuotaExceeded` を返します。
  * I/O 失敗時は `YamlError::from(IoError)` を返します。

### save_atomic_file
[コード例を見る](../../examples/System.Text.Yaml/YamlFunctions.md#save_atomic_file)

```rust
#[cfg(feature = "fs")]
pub fn save_atomic_file(path: impl AsPath, value: &YamlValue) -> YamlResult<()>
```

既定の `YamlEmitOptions::default()`（`to_string(value)?`）で YAML 文字列へ変換し、`File::write_atomic_text` により一時ファイル経由で原子的に保存します。書き込み途中の障害による設定ファイル破損を防げます（オプション指定版の関数は用意されていないため、カスタムオプションで原子的保存を行う場合は `to_string_with_options` の結果を `File::write_atomic_text` へ渡します）。

* **引数：**
  * `path: impl AsPath` — 保存先ファイルパス
  * `value: &YamlValue` — 保存対象の値
* **戻り値：** 成功時は `Ok(())`
* **エラー・境界挙動：**
  * ネスト深度が既定 `max_depth`（`128`）を超える場合は元ファイルを保持して `QuotaExceeded` を返します。
  * 一時ファイル作成・フラッシュ・置換失敗時は `YamlError::from(IoError)` を返します。
