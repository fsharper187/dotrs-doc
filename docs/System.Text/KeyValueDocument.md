[仕様トップ](../index.md) > [System.Text](./index.md) > KeyValueDocument ｜ [このクラスのコード例一覧へ](../../examples/System.Text/KeyValueDocument.md)

# KeyValueDocument / KeyValueText

Windows INI・`.env`・Java `.properties` の 3 形式に対応したキー・値設定テキストの解析・非破壊編集・辞書変換機能です。[`KeyValueDocument`](#keyvaluedocument) はコメント行・空行・インラインコメント・セクション順序・改行コード（LF / CRLF）・引用符スタイルを構文ノードとして保持したまま値のみを更新でき、[`KeyValueText`](#keyvaluetext) は各形式向けの簡易静的解析ヘルパーを提供します。

* **名前空間：** `dotrs::System::Text::{KeyValueDocument, KeyValueText}`
* **対応する .NET 11 型：** なし（`dotrs` 独自拡張。`Microsoft.Extensions.Configuration.Ini` 等に相当する軽量設定パーサーと非破壊エディタを提供）
* **必要な Cargo Feature：** なし（常時有効）

> [!NOTE]
> **.NET 11 からの仕様変更・相違点**
> * **3 形式の統一モデルと非破壊ラウンドトリップ：** .NET 標準ライブラリには組み込みの INI / `.env` / `.properties` パーサーがありませんが、`dotrs` では [`KeyValueFormat`](./types/KeyValueFormat.md) により 3 形式を統一モデルで扱い、未変更行の生テキスト・コメント・空行・BOM 除去後の改行規約を維持したまま `to_text()` で再出力できます。
> * **後勝ち参照と非パニックエラー：** 重複キーが存在する場合、`get` / `get_in_section` / `to_dictionary` は最後に出現した値を採用します。不在時の参照には `Option<&str>` を返す `get*` 系と、[`IoErrorKind::NotFound`](../System.IO/types/IoError.md) の `IoResult<&str>` を返す `try_get*` 系を用意しています。
> * **無所属（グローバル）セクションの正規化：** セクション名として空文字列 `""` を渡した場合（`get_in_section("", k)` や `entries(Some(""))` 等）は `None`（無所属セクション）と同一視されます。
> * **`.properties` の拡張エスケープ・継続行対応：** 行末の奇数個のバックスラッシュ `\` による論理行継続、次行先頭空白スキップ、`\n` / `\r` / `\t` / `\f` / `\uXXXX`（サロゲートペア含む）のデコード・再エスケープに対応しています。

---

## 関連型一覧

| 型 | 種類 | 概要 |
| :--- | :--- | :--- |
| [`KeyValueFormat`](./types/KeyValueFormat.md) | 列挙型 | 解析・出力形式の種別（`Ini` / `DotEnv` / `Properties`） |
| [`KeyValueError`](./types/KeyValueError.md) | 構造体 | 行番号と静的エラーメッセージを保持する解析エラー |

---

## 型定義・トレイト実装

### `KeyValueDocument`

```rust
#[derive(Clone, Debug)]
pub struct KeyValueDocument { /* 内部フィールド非公開 */ }
```

* **導出トレイト：** `Clone`, `Debug`
* **トレイト実装：**
  * `Default`：`KeyValueDocument::new(KeyValueFormat::Ini)` を返します。
  * `core::fmt::Display`：`self.to_text()` の結果を出力します。

### `KeyValueText`

```rust
pub struct KeyValueText;
```

各形式の解析や `Dictionary<String, String>` への一括変換を行う静的ヘルパー型です。

---

## メソッド一覧

### `KeyValueDocument` メソッド一覧

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `KeyValueDocument::new` | なし | `Self` | 指定形式で空のドキュメントを生成（`const fn`） | [例](../../examples/System.Text/KeyValueDocument.md#keyvaluedocument_new) |
| `KeyValueDocument::parse` | なし | `Result<Self, KeyValueError>` | 既定形式（INI）でテキストを解析 | [例](../../examples/System.Text/KeyValueDocument.md#keyvaluedocument_parse) |
| `KeyValueDocument::parse_with_format` | なし | `Result<Self, KeyValueError>` | 指定形式でテキストを解析 | [例](../../examples/System.Text/KeyValueDocument.md#keyvaluedocument_parse_with_format) |
| `KeyValueDocument::format` | なし | `KeyValueFormat` | ドキュメントの形式を取得（`const fn`） | [例](../../examples/System.Text/KeyValueDocument.md#keyvaluedocument_format) |
| `KeyValueDocument::get` | なし | `Option<&str>` | 無所属セクションからキーの値を取得 | [例](../../examples/System.Text/KeyValueDocument.md#keyvaluedocument_get) |
| `KeyValueDocument::get_in_section` | なし | `Option<&str>` | 指定セクションからキーの値を取得 | [例](../../examples/System.Text/KeyValueDocument.md#keyvaluedocument_get_in_section) |
| `KeyValueDocument::try_get` | なし | `IoResult<&str>` | 無所属セクションからキーの値を取得（不在時は `NotFound`） | [例](../../examples/System.Text/KeyValueDocument.md#keyvaluedocument_try_get) |
| `KeyValueDocument::try_get_in_section` | なし | `IoResult<&str>` | 指定セクションからキーの値を取得（不在時は `NotFound`） | [例](../../examples/System.Text/KeyValueDocument.md#keyvaluedocument_try_get_in_section) |
| `KeyValueDocument::set` | なし | `()` | 無所属セクションへキーと値を設定 | [例](../../examples/System.Text/KeyValueDocument.md#keyvaluedocument_set) |
| `KeyValueDocument::set_in_section` | なし | `()` | 指定セクションへキーと値を設定 | [例](../../examples/System.Text/KeyValueDocument.md#keyvaluedocument_set_in_section) |
| `KeyValueDocument::remove` | なし | `Option<String>` | 無所属セクションからキーを削除して最後の値を返却 | [例](../../examples/System.Text/KeyValueDocument.md#keyvaluedocument_remove) |
| `KeyValueDocument::remove_in_section` | なし | `Option<String>` | 指定セクションからキーを削除して最後の値を返却 | [例](../../examples/System.Text/KeyValueDocument.md#keyvaluedocument_remove_in_section) |
| `KeyValueDocument::sections` | なし | `Vec<&str>` | 出現順・重複排除済みのセクション名一覧を返却 | [例](../../examples/System.Text/KeyValueDocument.md#keyvaluedocument_sections) |
| `KeyValueDocument::entries` | なし | `Vec<(&str, &str)>` | 指定セクション内の全エントリを文書順で返却 | [例](../../examples/System.Text/KeyValueDocument.md#keyvaluedocument_entries) |
| `KeyValueDocument::to_dictionary` | なし | `Dictionary<String, String>` | 指定セクションのエントリを `Dictionary` へ変換 | [例](../../examples/System.Text/KeyValueDocument.md#keyvaluedocument_to_dictionary) |
| `KeyValueDocument::to_ordered_dictionary` | なし | `OrderedDictionary<String, String>` | 指定セクションのエントリを `OrderedDictionary` へ変換 | [例](../../examples/System.Text/KeyValueDocument.md#keyvaluedocument_to_ordered_dictionary) |
| `KeyValueDocument::to_text` | なし | `String` | コメント・空行・配置を維持したテキストへ直列化 | [例](../../examples/System.Text/KeyValueDocument.md#keyvaluedocument_to_text) |

### `KeyValueText` メソッド一覧

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `KeyValueText::parse_ini` | なし | `Result<KeyValueDocument, KeyValueError>` | INI 形式テキストを解析 | [例](../../examples/System.Text/KeyValueDocument.md#keyvaluetext_parse_ini) |
| `KeyValueText::parse_dotenv` | なし | `Result<KeyValueDocument, KeyValueError>` | `.env` 形式テキストを解析 | [例](../../examples/System.Text/KeyValueDocument.md#keyvaluetext_parse_dotenv) |
| `KeyValueText::parse_properties` | なし | `Result<KeyValueDocument, KeyValueError>` | Java `.properties` 形式テキストを解析 | [例](../../examples/System.Text/KeyValueDocument.md#keyvaluetext_parse_properties) |
| `KeyValueText::parse_to_dictionary` | なし | `Result<Dictionary<String, String>, KeyValueError>` | 指定形式で解析し単一の `Dictionary` へフラット展開 | [例](../../examples/System.Text/KeyValueDocument.md#keyvaluetext_parse_to_dictionary) |

---

## メソッド詳細

### keyvaluedocument_new

[コード例を見る](../../examples/System.Text/KeyValueDocument.md#keyvaluedocument_new)

```rust
pub const fn new(format: KeyValueFormat) -> Self
```

指定した [`KeyValueFormat`](./types/KeyValueFormat.md) で空の `KeyValueDocument` を生成します。既定の改行コードは LF（`"\n"`）、末尾改行ありに設定されます。

* **引数：**
  * `format: KeyValueFormat` — 出力時に使用する形式（`Ini` / `DotEnv` / `Properties`）
* **戻り値：** 空の `KeyValueDocument`

### keyvaluedocument_parse

[コード例を見る](../../examples/System.Text/KeyValueDocument.md#keyvaluedocument_parse)

```rust
pub fn parse(text: &str) -> Result<Self, KeyValueError>
```

既定形式（`KeyValueFormat::Ini`）としてテキストを解析します（`Self::parse_with_format(text, KeyValueFormat::Ini)` と同等）。

* **引数：**
  * `text: &str` — 解析対象の INI テキスト
* **戻り値：** 解析済み `KeyValueDocument`
* **エラー条件：** セクションヘッダ不正や `'='` 欠落等の構文エラーがある場合は [`KeyValueError`](./types/KeyValueError.md) を返します。

### keyvaluedocument_parse_with_format

[コード例を見る](../../examples/System.Text/KeyValueDocument.md#keyvaluedocument_parse_with_format)

```rust
pub fn parse_with_format(text: &str, format: KeyValueFormat) -> Result<Self, KeyValueError>
```

指定した [`KeyValueFormat`](./types/KeyValueFormat.md)（INI / `.env` / `.properties`）に従ってテキストを解析します。先頭に UTF-8 BOM（`\u{FEFF}`）がある場合は自動除去し、本文内の `"\r\n"` の有無および末尾改行の有無を記録します。

* **引数：**
  * `text: &str` — 解析対象のテキスト
  * `format: KeyValueFormat` — 適用するテキスト形式
* **戻り値：** 解析済み `KeyValueDocument`
* **エラー条件：** 構文エラーを検出した場合、1 始まりの行番号と静的メッセージを持つ `Err(KeyValueError)` を返します。
* **境界挙動：** 空文字列 `""` または BOM のみの入力はノード数 0 の有効な空ドキュメントとして `Ok` を返します。

### keyvaluedocument_format

[コード例を見る](../../examples/System.Text/KeyValueDocument.md#keyvaluedocument_format)

```rust
pub const fn format(&self) -> KeyValueFormat
```

このドキュメントに設定されている [`KeyValueFormat`](./types/KeyValueFormat.md) を返します。

* **引数：** なし
* **戻り値：** ドキュメントの形式

### keyvaluedocument_get

[コード例を見る](../../examples/System.Text/KeyValueDocument.md#keyvaluedocument_get)

```rust
pub fn get(&self, key: &str) -> Option<&str>
```

無所属（グローバル）セクションから `key` に対応する値を取得します。重複キーが存在する場合は文書内で最後に出現したエントリの値（後勝ち）を返します。

* **引数：**
  * `key: &str` — 検索するキー名
* **戻り値：** 見つかった場合は `Some(値)`、存在しない場合は `None`

### keyvaluedocument_get_in_section

[コード例を見る](../../examples/System.Text/KeyValueDocument.md#keyvaluedocument_get_in_section)

```rust
pub fn get_in_section(&self, section: &str, key: &str) -> Option<&str>
```

指定したセクションから `key` に対応する値を取得します（後勝ち）。

* **引数：**
  * `section: &str` — 対象セクション名（空文字列 `""` は無所属セクション扱い）
  * `key: &str` — 検索するキー名
* **戻り値：** 見つかった場合は `Some(値)`、存在しない場合は `None`

### keyvaluedocument_try_get

[コード例を見る](../../examples/System.Text/KeyValueDocument.md#keyvaluedocument_try_get)

```rust
pub fn try_get(&self, key: &str) -> IoResult<&str>
```

無所属セクションから `key` の値を取得し、不在時は [`IoError`](../System.IO/types/IoError.md) を返します。`?` 演算子で I/O エラー処理へ統合したい場合に適しています。

* **引数：**
  * `key: &str` — 検索するキー名
* **戻り値：** 見つかった場合は `Ok(値)`
* **エラー条件：** キーが存在しない場合は `IoErrorKind::NotFound` の `IoError` を返します。

### keyvaluedocument_try_get_in_section

[コード例を見る](../../examples/System.Text/KeyValueDocument.md#keyvaluedocument_try_get_in_section)

```rust
pub fn try_get_in_section(&self, section: &str, key: &str) -> IoResult<&str>
```

指定したセクションから `key` の値を取得し、不在時は `IoErrorKind::NotFound` を返します。

* **引数：**
  * `section: &str` — 対象セクション名（空文字列 `""` は無所属セクション扱い）
  * `key: &str` — 検索するキー名
* **戻り値：** 見つかった場合は `Ok(値)`
* **エラー条件：** セクションまたはキーが存在しない場合は `IoErrorKind::NotFound` の `IoError` を返します。

### keyvaluedocument_set

[コード例を見る](../../examples/System.Text/KeyValueDocument.md#keyvaluedocument_set)

```rust
pub fn set(&mut self, key: &str, value: &str)
```

無所属セクションへ `key` と `value` を設定します。同名のキーが既に存在する場合は最も後ろに出現するエントリの値のみを書き換え、元のインデント・区切り記号・引用符スタイル・インラインコメントを保持します。新規キーの場合は無所属セクションの末尾（最初の `[section]` ヘッダがあればその直前）へ追加します。

* **引数：**
  * `key: &str` — 設定するキー名
  * `value: &str` — 設定する値
* **戻り値：** なし

### keyvaluedocument_set_in_section

[コード例を見る](../../examples/System.Text/KeyValueDocument.md#keyvaluedocument_set_in_section)

```rust
pub fn set_in_section(&mut self, section: &str, key: &str, value: &str)
```

指定したセクションへ `key` と `value` を設定します。既存キーがあれば元の位置・付随情報を維持して値を更新し、新規キーはそのセクションの既存エントリ末尾（セクションが空ならヘッダ直後）へ挿入します。対象セクション自体が存在しない場合はドキュメント末尾に `[section]` ヘッダとエントリを新規追加します。

* **引数：**
  * `section: &str` — 対象セクション名（空文字列 `""` は無所属セクション扱い）
  * `key: &str` — 設定するキー名
  * `value: &str` — 設定する値
* **戻り値：** なし

### keyvaluedocument_remove

[コード例を見る](../../examples/System.Text/KeyValueDocument.md#keyvaluedocument_remove)

```rust
pub fn remove(&mut self, key: &str) -> Option<String>
```

無所属セクションから `key` に一致するエントリをすべて削除し、最後に削除されたエントリの値を返します。周囲のコメント行・空行は削除されず維持されます。

* **引数：**
  * `key: &str` — 削除するキー名
* **戻り値：** 削除された値（該当キーが存在しない場合は `None`）

### keyvaluedocument_remove_in_section

[コード例を見る](../../examples/System.Text/KeyValueDocument.md#keyvaluedocument_remove_in_section)

```rust
pub fn remove_in_section(&mut self, section: &str, key: &str) -> Option<String>
```

指定したセクションから `key` に一致するエントリをすべて削除し、最後に削除された値を返します。

* **引数：**
  * `section: &str` — 対象セクション名（空文字列 `""` は無所属セクション扱い）
  * `key: &str` — 削除するキー名
* **戻り値：** 削除された値（該当キーが存在しない場合は `None`）

### keyvaluedocument_sections

[コード例を見る](../../examples/System.Text/KeyValueDocument.md#keyvaluedocument_sections)

```rust
pub fn sections(&self) -> Vec<&str>
```

ドキュメント内に出現する名前付きセクション（`[section]`）の一覧を、初出順かつ重複を排除して返します。無所属セクションは含まれません。

* **引数：** なし
* **戻り値：** セクション名スライスの `Vec<&str>`

### keyvaluedocument_entries

[コード例を見る](../../examples/System.Text/KeyValueDocument.md#keyvaluedocument_entries)

```rust
pub fn entries(&self, section: Option<&str>) -> Vec<(&str, &str)>
```

指定セクション内の全エントリをドキュメント記載順のまま `(キー, 値)` のタプル一覧として返します。重複キーも記載順にすべて含まれます。

* **引数：**
  * `section: Option<&str>` — `None` または `Some("")` は無所属セクション、`Some(name)` は指定セクション
* **戻り値：** `(キー, 値)` の `Vec<(&str, &str)>`

### keyvaluedocument_to_dictionary

[コード例を見る](../../examples/System.Text/KeyValueDocument.md#keyvaluedocument_to_dictionary)

```rust
pub fn to_dictionary(&self, section: Option<&str>) -> Dictionary<String, String>
```

指定セクションのエントリを [`Dictionary<String, String>`](../System.Collections/Dictionary.md) へ変換します。重複キーがある場合は後勝ちとなります。

* **引数：**
  * `section: Option<&str>` — `None` または `Some("")` は無所属セクション、`Some(name)` は指定セクション
* **戻り値：** 変換された `Dictionary<String, String>`

### keyvaluedocument_to_ordered_dictionary

[コード例を見る](../../examples/System.Text/KeyValueDocument.md#keyvaluedocument_to_ordered_dictionary)

```rust
pub fn to_ordered_dictionary(
    &self,
    section: Option<&str>,
) -> OrderedDictionary<String, String>
```

指定セクションのエントリを挿入順序保持型の [`OrderedDictionary<String, String>`](../System.Collections/OrderedDictionary.md) へ変換します。

* **引数：**
  * `section: Option<&str>` — `None` または `Some("")` は無所属セクション、`Some(name)` は指定セクション
* **戻り値：** 変換された `OrderedDictionary<String, String>`

### keyvaluedocument_to_text

[コード例を見る](../../examples/System.Text/KeyValueDocument.md#keyvaluedocument_to_text)

```rust
pub fn to_text(&self) -> String
```

ドキュメント内のコメント・空行・セクション配置・改行スタイル（CRLF / LF）・末尾改行の有無を維持したままテキストへ直列化します。編集されていないエントリは解析時の生文字列をそのまま出力し、値が更新されたエントリおよび新規追加されたエントリのみ現在の形式（`.properties` エスケープや `.env` の必要に応じた二重引用符化など）で整形出力します。

* **引数：** なし
* **戻り値：** 直列化された `String`（ノードが空の場合は空文字列 `""`）

---

### keyvaluetext_parse_ini

[コード例を見る](../../examples/System.Text/KeyValueDocument.md#keyvaluetext_parse_ini)

```rust
pub fn parse_ini(text: &str) -> Result<KeyValueDocument, KeyValueError>
```

INI 形式テキストを解析して `KeyValueDocument` を返します。

* **引数：**
  * `text: &str` — INI 形式のテキスト
* **戻り値：** 解析済み `KeyValueDocument`
* **エラー条件：** 構文不正時に `Err(KeyValueError)` を返します。

### keyvaluetext_parse_dotenv

[コード例を見る](../../examples/System.Text/KeyValueDocument.md#keyvaluetext_parse_dotenv)

```rust
pub fn parse_dotenv(text: &str) -> Result<KeyValueDocument, KeyValueError>
```

`.env` 形式テキストを解析して `KeyValueDocument` を返します。`export ` 接頭辞、単一引用符内のリテラル文字列、二重引用符内の `\n` / `\r` / `\t` / `\"` / `\\` / `\$` エスケープ、非引用符値末尾の空白＋`#` インラインコメントに対応します。

* **引数：**
  * `text: &str` — `.env` 形式のテキスト
* **戻り値：** 解析済み `KeyValueDocument`
* **エラー条件：** キー名に空白が含まれる場合、引用符が閉じられていない場合、引用符末尾にコメント以外の不正文字がある場合等に `Err(KeyValueError)` を返します。

### keyvaluetext_parse_properties

[コード例を見る](../../examples/System.Text/KeyValueDocument.md#keyvaluetext_parse_properties)

```rust
pub fn parse_properties(text: &str) -> Result<KeyValueDocument, KeyValueError>
```

Java `.properties` 形式テキストを解析して `KeyValueDocument` を返します。`#` / `!` コメント、`=` / `:` / 空白区切り、行末の奇数個 `\` による複数行継続、`\n` / `\r` / `\t` / `\f` / `\uXXXX`（サロゲートペアを含む）に対応します。

* **引数：**
  * `text: &str` — `.properties` 形式のテキスト
* **戻り値：** 解析済み `KeyValueDocument`
* **エラー条件：** キー名が空の場合、`\uXXXX` の 16 進桁数不足・不正文字・不正なサロゲートペアを検出した場合等に `Err(KeyValueError)` を返します。

### keyvaluetext_parse_to_dictionary

[コード例を見る](../../examples/System.Text/KeyValueDocument.md#keyvaluetext_parse_to_dictionary)

```rust
pub fn parse_to_dictionary(
    text: &str,
    format: KeyValueFormat,
) -> Result<Dictionary<String, String>, KeyValueError>
```

指定した形式でテキストを解析し、全エントリを単一の [`Dictionary<String, String>`](../System.Collections/Dictionary.md) へ展開します。INI 形式の名前付きセクション内のエントリは `"{section}.{key}"` 形式のフラットなキー名に変換されます（無所属セクションや `.env` / `.properties` は `"{key}"` のまま格納）。

* **引数：**
  * `text: &str` — 解析対象のテキスト
  * `format: KeyValueFormat` — テキストの形式
* **戻り値：** すべてのキーと値を格納した `Dictionary<String, String>`
* **エラー条件：** テキスト解析に失敗した場合は `Err(KeyValueError)` を返します。
