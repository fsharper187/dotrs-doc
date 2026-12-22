[仕様トップ](../../index.md) > [System.Text.Yaml](../index.md) > YamlEmitOptions ｜ [この型のコード例一覧へ](../../../examples/System.Text.Yaml/types/YamlEmitOptions.md)

# YamlEmitOptions / QuotePolicy / LineEnding

`YamlEmitOptions` は、第 1 層正規シリアライザ（`to_string_with_options`、`to_string_all_with_options`、`write_to_with_options` 等）の文字列クォート方針・インデント幅・改行コード・ブロックスカラー出力・Flow スタイル・`---` 開始マーカー・最大出力深度を設定する値型です。本ページでは関連する列挙型 `QuotePolicy` および `LineEnding` もあわせて定義します。

* **名前空間：** `dotrs::System::Text::Yaml`
* **対応する .NET 11 型：** なし（`dotrs` 独自型）
* **必要な Cargo Feature：** `yaml`（`dotrs::prelude` 非収録のため明示 `use` が必要）

> [!NOTE]
> `.NET 11` に YAML シリアライザオプションの標準型はありません。`YamlEmitOptions`・`QuotePolicy`・`LineEnding` はすべて `Copy` + `Eq` な軽量値型で、全メソッドが `const fn` として実装されています。
>
> **安全クォート設計とインデント境界：**
>
> * 既定の **`QuotePolicy::Yaml11CompatSafe`** は、YAML 1.2.2 Core Schema で曖昧になる文字列に加えて、古い YAML 1.1 パーサで真偽値・数値・マージキー等へ誤変換されやすい文字列（`y` / `n` / `yes` / `no` / `NO` / `on` / `off` / `<<` / `=`、先頭ゼロ数字列 `0123`、2 進数風 `0b1010`、アンダースコア付き数値風 `1_000`、60 進数風 `10:30` / `80:80`）を自動的に二重引用符でクォートします。
> * `indent` は通常ブロック出力時に **`1..=16`** にクランプされます。なお `literal_block_strings: true` で先頭が空白の文字列を出力する際の明示インデントヘッダ数字（`|2-` 等）は YAML 仕様に合わせて **`1..=9`** にクランプされます。
> * `literal_block_strings: true` は、`\n` を含みかつ `\r` を含まず全文字が YAML 印字可能文字である文字列に対して `|` ブロックスカラーを使用します（末尾に応じて `|+` / `|` / `|-` を自動選択）。

## 収録型一覧

| 型名 | 種別 | 概要 |
| :--- | :--- | :--- |
| `YamlEmitOptions` | 構造体 | 正規シリアライザ出力オプション（7 フィールド・8 `const fn`） |
| `QuotePolicy` | 列挙型 | シリアライザの文字列クォート方針（3 バリアント） |
| `LineEnding` | 列挙型 | 改行コード種別（2 バリアント・1 `const fn`） |

---

## YamlEmitOptions

### 構造体フィールド一覧

| フィールド | 型 | 既定値 | 説明 |
| :--- | :--- | :--- | :--- |
| `quote_policy` | `QuotePolicy` | `QuotePolicy::Yaml11CompatSafe` | 文字列クォート方針 |
| `indent` | `usize` | `2` | インデント幅（出力時に `1..=16` にクランプ。ブロックスカラー明示ヘッダ数字は `1..=9` にクランプ） |
| `line_ending` | `LineEnding` | `LineEnding::Lf` | 出力改行コード |
| `literal_block_strings` | `bool` | `false` | 改行を含む文字列を `|` ブロックスカラーで出力するか |
| `flow_style` | `bool` | `false` | Flow スタイル（`{}` / `[]`）で出力するか |
| `explicit_start` | `bool` | `false` | 先頭に `---` 開始マーカーを明示出力するか |
| `max_depth` | `usize` | `YamlQuota::DEFAULT_MAX_DEPTH`（`128`） | 許可する最大ネスト深度 |

### 実装トレイト一覧（`YamlEmitOptions`）

* `Clone`, `Copy`, `Debug`, `PartialEq`, `Eq`（`#[derive]`）
* `Default`（`Self::new()` を返却）

### メソッド一覧（`YamlEmitOptions`）

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `new()` | なし（独自） | `Self` | 既定出力オプションを生成（`const fn`） | [例](../../../examples/System.Text.Yaml/types/YamlEmitOptions.md#yamlemitoptions_new) |
| `with_quote_policy(self, quote_policy)` | なし（独自） | `Self` | クォート方針を設定（`const fn`） | [例](../../../examples/System.Text.Yaml/types/YamlEmitOptions.md#yamlemitoptions_with_quote_policy) |
| `with_indent(self, indent)` | なし（独自） | `Self` | インデント幅を設定（`const fn`） | [例](../../../examples/System.Text.Yaml/types/YamlEmitOptions.md#yamlemitoptions_with_indent) |
| `with_line_ending(self, line_ending)` | なし（独自） | `Self` | 出力改行コードを設定（`const fn`） | [例](../../../examples/System.Text.Yaml/types/YamlEmitOptions.md#yamlemitoptions_with_line_ending) |
| `with_literal_block_strings(self, enabled)` | なし（独自） | `Self` | 複数行文字列の `|` ブロック出力を切り替え（`const fn`） | [例](../../../examples/System.Text.Yaml/types/YamlEmitOptions.md#yamlemitoptions_with_literal_block_strings) |
| `with_flow_style(self, enabled)` | なし（独自） | `Self` | Flow スタイル出力を切り替え（`const fn`） | [例](../../../examples/System.Text.Yaml/types/YamlEmitOptions.md#yamlemitoptions_with_flow_style) |
| `with_explicit_start(self, enabled)` | なし（独自） | `Self` | 先頭 `---` マーカー出力を切り替え（`const fn`） | [例](../../../examples/System.Text.Yaml/types/YamlEmitOptions.md#yamlemitoptions_with_explicit_start) |
| `with_max_depth(self, max_depth)` | なし（独自） | `Self` | 最大出力深度を設定（`const fn`） | [例](../../../examples/System.Text.Yaml/types/YamlEmitOptions.md#yamlemitoptions_with_max_depth) |

---

## QuotePolicy

シリアライザの文字列クォート方針を表す列挙型です。

* **実装トレイト：** `Clone`, `Copy`, `Debug`, `Default`, `PartialEq`, `Eq`, `Hash`
* **コード例：** [コード例を見る](../../../examples/System.Text.Yaml/types/YamlEmitOptions.md#quotepolicy_usage)

### バリアント一覧（`QuotePolicy`）

| バリアント | 既定 | 説明 |
| :--- | :--- | :--- |
| `Yaml11CompatSafe` | 既定（`#[default]`） | YAML 1.2.2 安全性に加え、古い YAML 1.1 パーサ誤変換文字列（`y`/`n`/`yes`/`no`/`NO`/`on`/`off`/`<<`/`=`、先頭ゼロ数字列 `0123`、2 進数風 `0b1010`、アンダースコア付き数値風 `1_000`、60 進数風 `10:30` 等）も自動クォート |
| `MinimalYaml12` | — | YAML 1.2.2 Core Schema 上で曖昧になる文字列、先頭/末尾空白、YAML インジケータ・非印字文字・`\n`/`\r`/`\t`・Flow インジケータ（`{}` `[]` `,`）・` #`・`: `・末尾 `:` 等を含む文字列のみ最小限クォート |
| `AlwaysDouble` | — | すべての文字列を常に二重引用符で出力 |

---

## LineEnding

改行コード種別を表す列挙型です。

* **実装トレイト：** `Clone`, `Copy`, `Debug`, `Default`, `PartialEq`, `Eq`, `Hash`

### バリアント一覧（`LineEnding`）

| バリアント | 既定 | `as_str()` の戻り値 | 説明 |
| :--- | :--- | :--- | :--- |
| `Lf` | 既定（`#[default]`） | `"\n"` | Unix 形式の LF 改行 |
| `Crlf` | — | `"\r\n"` | Windows 形式の CRLF 改行 |

### メソッド一覧（`LineEnding`）

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `as_str(self)` | なし（独自） | `&'static str` | 改行文字列スライスを返す（`const fn`） | [例](../../../examples/System.Text.Yaml/types/YamlEmitOptions.md#lineending_as_str) |

---

## メソッド詳細

### yamlemitoptions_new

```rust
pub const fn new() -> Self
```

* **引数：** なし
* **戻り値：** 既定設定（`quote_policy: QuotePolicy::Yaml11CompatSafe`、`indent: 2`、`line_ending: LineEnding::Lf`、`literal_block_strings: false`、`flow_style: false`、`explicit_start: false`、`max_depth: YamlQuota::DEFAULT_MAX_DEPTH`）を持つ `YamlEmitOptions`
* **エラー / 境界挙動：** 失敗しません。`const fn` のため定数式で生成でき、`YamlEmitOptions::default()` と同一です。
* **コード例：** [コード例を見る](../../../examples/System.Text.Yaml/types/YamlEmitOptions.md#yamlemitoptions_new)

### yamlemitoptions_with_quote_policy

```rust
pub const fn with_quote_policy(mut self, quote_policy: QuotePolicy) -> Self
```

* **引数：** `quote_policy: QuotePolicy` — 適用する文字列クォート方針
* **戻り値：** `quote_policy` フィールドを更新した新しい `YamlEmitOptions`
* **エラー / 境界挙動：** 失敗しません。
* **コード例：** [コード例を見る](../../../examples/System.Text.Yaml/types/YamlEmitOptions.md#yamlemitoptions_with_quote_policy)

### yamlemitoptions_with_indent

```rust
pub const fn with_indent(mut self, indent: usize) -> Self
```

* **引数：** `indent: usize` — インデント幅（空白文字数）
* **戻り値：** `indent` フィールドを更新した新しい `YamlEmitOptions`
* **エラー / 境界挙動：** 失敗しません。本メソッドでは値をそのまま格納し、実際の出力時にブロックインデント幅は `1..=16` にクランプされます（ブロックスカラーの明示インデントヘッダ数字は `1..=9` にクランプ）。
* **コード例：** [コード例を見る](../../../examples/System.Text.Yaml/types/YamlEmitOptions.md#yamlemitoptions_with_indent)

### yamlemitoptions_with_line_ending

```rust
pub const fn with_line_ending(mut self, line_ending: LineEnding) -> Self
```

* **引数：** `line_ending: LineEnding` — 出力時に使用する改行コード（`Lf` または `Crlf`）
* **戻り値：** `line_ending` フィールドを更新した新しい `YamlEmitOptions`
* **エラー / 境界挙動：** 失敗しません。出力全体の行末に指定した改行コードが適用されます。
* **コード例：** [コード例を見る](../../../examples/System.Text.Yaml/types/YamlEmitOptions.md#yamlemitoptions_with_line_ending)

### yamlemitoptions_with_literal_block_strings

```rust
pub const fn with_literal_block_strings(mut self, enabled: bool) -> Self
```

* **引数：** `enabled: bool` — 改行を含む文字列を `|` ブロックスカラーで出力するかどうか
* **戻り値：** `literal_block_strings` フィールドを更新した新しい `YamlEmitOptions`
* **エラー / 境界挙動：** 失敗しません。`true` の場合でも、`\r` や YAML 非印字文字を含む複数行文字列および改行を含まない文字列は通常のスカラー出力へフォールバックします。
* **コード例：** [コード例を見る](../../../examples/System.Text.Yaml/types/YamlEmitOptions.md#yamlemitoptions_with_literal_block_strings)

### yamlemitoptions_with_flow_style

```rust
pub const fn with_flow_style(mut self, enabled: bool) -> Self
```

* **引数：** `enabled: bool` — マッピングとシーケンスを Flow スタイル（`{}` / `[]`）で出力するかどうか
* **戻り値：** `flow_style` フィールドを更新した新しい `YamlEmitOptions`
* **エラー / 境界挙動：** 失敗しません。`true` の場合、ブロックインデントおよび `literal_block_strings` は使われずコンパクトな Flow 形式で出力されます。
* **コード例：** [コード例を見る](../../../examples/System.Text.Yaml/types/YamlEmitOptions.md#yamlemitoptions_with_flow_style)

### yamlemitoptions_with_explicit_start

```rust
pub const fn with_explicit_start(mut self, enabled: bool) -> Self
```

* **引数：** `enabled: bool` — 先頭に `---` 開始マーカーを明示出力するかどうか
* **戻り値：** `explicit_start` フィールドを更新した新しい `YamlEmitOptions`
* **エラー / 境界挙動：** 失敗しません。単一文書出力（`to_string_with_options`）では `true` のときに先頭へ `---` を付与します。複数文書出力（`to_string_all_with_options`）では 2 文書以上ある場合、`true` 指定でなくても各文書先頭に `---` が付与されます。
* **コード例：** [コード例を見る](../../../examples/System.Text.Yaml/types/YamlEmitOptions.md#yamlemitoptions_with_explicit_start)

### yamlemitoptions_with_max_depth

```rust
pub const fn with_max_depth(mut self, max_depth: usize) -> Self
```

* **引数：** `max_depth: usize` — 許可する最大出力ネスト深度
* **戻り値：** `max_depth` フィールドを更新した新しい `YamlEmitOptions`
* **エラー / 境界挙動：** 失敗しません。シリアライズ時の階層深度が `max_depth` を超えた場合は `YamlErrorKind::QuotaExceeded` が返されます。
* **コード例：** [コード例を見る](../../../examples/System.Text.Yaml/types/YamlEmitOptions.md#yamlemitoptions_with_max_depth)

### lineending_as_str

```rust
pub const fn as_str(self) -> &'static str
```

* **引数：** `self: LineEnding` — 対象の改行コード種別
* **戻り値：** `LineEnding::Lf` のとき `"\n"`、`LineEnding::Crlf` のとき `"\r\n"`
* **エラー / 境界挙動：** 失敗しません。`const fn` のため定数式で利用できます。
* **コード例：** [コード例を見る](../../../examples/System.Text.Yaml/types/YamlEmitOptions.md#lineending_as_str)
