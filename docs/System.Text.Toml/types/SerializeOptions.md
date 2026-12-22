[仕様トップ](../../index.md) > [System.Text.Toml](../index.md) > SerializeOptions ｜ [この型のコード例一覧へ](../../../examples/System.Text.Toml/types/SerializeOptions.md)

# SerializeOptions / LineEnding

`SerializeOptions` は第 1 層正規シリアライザ（`to_string_with` 等）の整形方針と最大ネスト深度を設定する値型です。本ページでは改行コードを表す列挙型 `LineEnding` もあわせて定義します。

* **名前空間：** `dotrs::System::Text::Toml`
* **対応する .NET 11 型：** なし（`dotrs` 独自型）
* **必要な Cargo Feature：** `toml`（`dotrs::prelude` 非収録のため明示 `use` が必要）

> [!NOTE]
> `.NET 11` に TOML シリアライザオプションの標準型はありません。
>
> * 第 1 層正規シリアライザは入力バージョンにかかわらず**常に TOML v1.0.0 準拠形式**で出力します。
> * 各テーブル階層で「スカラーおよび非テーブル配列」を先に出力し、「サブテーブル `[sub]` およびテーブル配列 `[[items]]`」を後に出力するため、親キーがサブテーブルへ吸い込まれる事故を構造的に防止します。
> * `omit_empty_parent_tables` が `true`（既定）の場合でも、子要素をまったく持たない空リーフテーブル `[empty]` や空のテーブル配列要素 `[[items]]` の見出しは省略せず維持されます。
> * 全メソッドが `const fn` のため、`const` 定数として事前定義できます。

## 収録型一覧

| 型名 | 種別 | 概要 |
| :--- | :--- | :--- |
| `SerializeOptions` | 構造体 | 第 1 層正規シリアライザ出力オプション（3 フィールド・4 `const fn`） |
| `LineEnding` | 列挙型 | 正規シリアライザおよび新規追記時の改行コード（2 バリアント・1 `const fn`） |

---

## SerializeOptions

### 構造体フィールド一覧

| フィールド | 型 | 既定値 | 説明 |
| :--- | :--- | :--- | :--- |
| `omit_empty_parent_tables` | `bool` | `true` | スカラーキーを持たずサブテーブルまたはテーブル配列のみを持つ中間親テーブルの見出しを省略するか |
| `line_ending` | `LineEnding` | `LineEnding::Lf` | 出力時に使用する改行コード |
| `max_depth` | `usize` | `TomlQuota::DEFAULT_MAX_DEPTH`（`128`） | 許可する最大出力ネスト深度 |

### 実装トレイト一覧（`SerializeOptions`）

* `Clone`, `Copy`, `Debug`, `PartialEq`, `Eq`（`#[derive]`）
* `Default`（`Self::new()` を返却）

### メソッド一覧（`SerializeOptions`）

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `new()` | なし（独自） | `Self` | 既定オプションを生成（`const fn`） | [例](../../../examples/System.Text.Toml/types/SerializeOptions.md#serializeoptions_new) |
| `with_omit_empty_parent_tables(self, omit)` | なし（独自） | `Self` | 中間空親テーブルの見出し省略有無を設定（`const fn`） | [例](../../../examples/System.Text.Toml/types/SerializeOptions.md#serializeoptions_with_omit_empty_parent_tables) |
| `with_line_ending(self, line_ending)` | なし（独自） | `Self` | 出力改行コードを設定（`const fn`） | [例](../../../examples/System.Text.Toml/types/SerializeOptions.md#serializeoptions_with_line_ending) |
| `with_max_depth(self, max_depth)` | なし（独自） | `Self` | 最大出力ネスト深度を設定（`const fn`） | [例](../../../examples/System.Text.Toml/types/SerializeOptions.md#serializeoptions_with_max_depth) |

---

## LineEnding

正規シリアライザおよび新規追記時に使用する改行コードを表す列挙型です。

* **実装トレイト：** `Clone`, `Copy`, `Debug`, `Default`, `PartialEq`, `Eq`, `Hash`

### バリアント一覧（`LineEnding`）

| バリアント | 既定 | `as_str()` の戻り値 | 説明 |
| :--- | :--- | :--- | :--- |
| `Lf` | 既定（`#[default]`） | `"\n"` | Unix 形式の LF 改行 |
| `Crlf` | — | `"\r\n"` | Windows 形式の CRLF 改行 |

### メソッド一覧（`LineEnding`）

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `as_str(self)` | なし（独自） | `&'static str` | 改行コード文字列スライスを返す（`const fn`） | [例](../../../examples/System.Text.Toml/types/SerializeOptions.md#lineending_as_str) |

---

## メソッド詳細

### serializeoptions_new

```rust
pub const fn new() -> Self
```

* **引数：** なし
* **戻り値：** `omit_empty_parent_tables: true`、`line_ending: LineEnding::Lf`、`max_depth: TomlQuota::DEFAULT_MAX_DEPTH`（`128`）を持つ `SerializeOptions`
* **エラー / 境界挙動：** 失敗しません。`SerializeOptions::default()` と同一で、`const` 文脈でも呼び出せます。
* **コード例：** [コード例を見る](../../../examples/System.Text.Toml/types/SerializeOptions.md#serializeoptions_new)

### serializeoptions_with_omit_empty_parent_tables

```rust
pub const fn with_omit_empty_parent_tables(mut self, omit: bool) -> Self
```

* **引数：** `omit: bool` — スカラー・非テーブル配列を持たずサブテーブルまたはテーブル配列のみを含む中間親テーブルの見出しを省略するかどうか
* **戻り値：** `omit_empty_parent_tables` フィールドを更新した新しい `SerializeOptions`
* **エラー / 境界挙動：** 失敗しません。`true` でも子要素を持たない完全な空テーブル `[empty]` や空のテーブル配列要素 `[[items]]` の見出しは常に出力されます。`false` にすると中間親テーブルの `[parent]` 見出しも出力されます。
* **コード例：** [コード例を見る](../../../examples/System.Text.Toml/types/SerializeOptions.md#serializeoptions_with_omit_empty_parent_tables)

### serializeoptions_with_line_ending

```rust
pub const fn with_line_ending(mut self, line_ending: LineEnding) -> Self
```

* **引数：** `line_ending: LineEnding` — 出力に使用する改行コード（`Lf` または `Crlf`）
* **戻り値：** `line_ending` フィールドを更新した新しい `SerializeOptions`
* **エラー / 境界挙動：** 失敗しません。指定した改行コードが正規シリアライズ出力全体の行末に適用されます。
* **コード例：** [コード例を見る](../../../examples/System.Text.Toml/types/SerializeOptions.md#serializeoptions_with_line_ending)

### serializeoptions_with_max_depth

```rust
pub const fn with_max_depth(mut self, max_depth: usize) -> Self
```

* **引数：** `max_depth: usize` — 許可する最大出力ネスト深度
* **戻り値：** `max_depth` フィールドを更新した新しい `SerializeOptions`
* **エラー / 境界挙動：** 失敗しません。シリアライズ時の階層深度が `max_depth` を超えた場合は `TomlErrorKind::QuotaExceeded` が返されます。
* **コード例：** [コード例を見る](../../../examples/System.Text.Toml/types/SerializeOptions.md#serializeoptions_with_max_depth)

### lineending_as_str

```rust
pub const fn as_str(self) -> &'static str
```

* **引数：** `self: LineEnding` — 対象の改行コード種別
* **戻り値：** `LineEnding::Lf` のとき `"\n"`、`LineEnding::Crlf` のとき `"\r\n"`
* **エラー / 境界挙動：** 失敗しません。`const fn` のため定数式で利用できます。
* **コード例：** [コード例を見る](../../../examples/System.Text.Toml/types/SerializeOptions.md#lineending_as_str)
