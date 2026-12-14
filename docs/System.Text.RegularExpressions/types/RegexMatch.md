[仕様トップ](../../index.md) > [System.Text.RegularExpressions](../index.md) > RegexMatch ｜ [この型のコード例一覧へ](../../../examples/System.Text.RegularExpressions/types/RegexMatch.md)

# RegexMatch (`RegexMatch<'t>`, `RegexMatches<'r, 't>`)

[`Regex::match_first`](../Regex.md#match_first) や [`Regex::matches`](../Regex.md#matches) が返す 1 回分の一致結果（全体一致および全キャプチャグループ）を保持する構造体 [`RegexMatch<'t>`](#regexmatch) と、入力文字列から重複しない全一致を順次生成するイテレータ [`RegexMatches<'r, 't>`](#regexmatches) です。

* **名前空間：** `dotrs::System::Text::RegularExpressions`（`RegexMatch` は `dotrs::prelude::RegexMatch` でも再公開）
* **対応する .NET 11 型：** `System.Text.RegularExpressions.Match` / `System.Text.RegularExpressions.MatchCollection`
* **必要な Cargo Feature：** `regex`（既定で有効）

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点**
> * **`Option<RegexMatch<'t>>` による失敗表現：** `Regex::match_first` は不一致時に `Match.Empty` を返す代わりに `None` を返します。そのため取得できた `RegexMatch<'t>` は通常 `success() == true` となります。
> * **UTF-8 バイト位置と借用スライス：** `index()`・`length()`・`end()` は入力 `&'t str` の UTF-8 バイト単位で計算されます。`value()` はゼロコピーの部分文字列スライス `&'t str` を返します。
> * **ゼロ長一致時の進行規則（`RegexMatches`）：** `RegexMatches` イテレータはゼロ長一致を検出すると、次回の探索開始位置を直後の UTF-8 文字 1 文字分（末尾到達時は終端として停止）へ進め、無限ループを防止します。
> * **スクラッチ領域の自動返却：** `RegexMatches<'r, 't>` は生成時に [`Regex`](../Regex.md) 内部のスクラッチプールから作業バッファを借用し、`Drop` 時に自動でプールへ返却します。

---

## 型定義一覧

### RegexMatch

```rust
#[derive(Clone, Debug, PartialEq, Eq)]
pub struct RegexMatch<'t> { /* 内部フィールド非公開 */ }
```

* **導出トレイト：** `Clone`, `Debug`, `PartialEq`, `Eq`

### RegexMatches

```rust
pub struct RegexMatches<'r, 't> { /* 内部フィールド非公開 */ }
```

* **実装トレイト：**
  * `Iterator<Item = RegexMatch<'t>>`
  * `FusedIterator`（終端到達後は常に `None` を返却）
  * `core::fmt::Debug`（`search_pos`, `done` を出力）

---

### RegexMatch のメソッド

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `success` | `Match.Success` | `bool` | マッチ全体が成功したかを返します | [例](../../../examples/System.Text.RegularExpressions/types/RegexMatch.md#regexmatch_success) |
| `index` | `Match.Index` | `usize` | マッチ全体の開始 UTF-8 バイト位置を返します | [例](../../../examples/System.Text.RegularExpressions/types/RegexMatch.md#regexmatch_index) |
| `length` | `Match.Length` | `usize` | マッチ全体の UTF-8 バイト長を返します | [例](../../../examples/System.Text.RegularExpressions/types/RegexMatch.md#regexmatch_length) |
| `end` | 独自拡張 | `usize` | マッチ全体の終了 UTF-8 バイト位置（`index + length`）を返します | [例](../../../examples/System.Text.RegularExpressions/types/RegexMatch.md#regexmatch_end) |
| `is_empty` | 独自拡張 | `bool` | マッチ全体が空文字列（`length() == 0`）であるかを返します | [例](../../../examples/System.Text.RegularExpressions/types/RegexMatch.md#regexmatch_is_empty) |
| `value` | `Match.Value` | `&'t str` | マッチ全体の部分文字列を返します | [例](../../../examples/System.Text.RegularExpressions/types/RegexMatch.md#regexmatch_value) |
| `groups` | `Match.Groups` | `&[Group<'t>]` | グループ 0 を含む全グループ一覧のスライスを返します | [例](../../../examples/System.Text.RegularExpressions/types/RegexMatch.md#regexmatch_groups) |
| `group` | `Match.Groups[Int32]` | `Option<&Group<'t>>` | グループ番号からグループ情報を取得します | [例](../../../examples/System.Text.RegularExpressions/types/RegexMatch.md#regexmatch_group) |
| `named_group` | `Match.Groups[String]` | `Option<&Group<'t>>` | グループ名からグループ情報を取得します | [例](../../../examples/System.Text.RegularExpressions/types/RegexMatch.md#regexmatch_named_group) |

### RegexMatches のメソッド

| メソッド | 実装トレイト | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `next` | `Iterator` | `Option<RegexMatch<'t>>` | 次の重複しない一致結果（全キャプチャ付き）を返します | [例](../../../examples/System.Text.RegularExpressions/types/RegexMatch.md#regexmatches_next) |

---

## メソッド詳細

### regexmatch_success
[コード例を見る](../../../examples/System.Text.RegularExpressions/types/RegexMatch.md#regexmatch_success)

```rust
// impl<'t> RegexMatch<'t>
pub fn success(&self) -> bool
```

グループ 0 が存在し一致に成功している場合に `true` を返します。

* **引数：** なし
* **戻り値：** マッチ成功なら `true`

### regexmatch_index
[コード例を見る](../../../examples/System.Text.RegularExpressions/types/RegexMatch.md#regexmatch_index)

```rust
// impl<'t> RegexMatch<'t>
pub fn index(&self) -> usize
```

マッチ全体が開始する、入力文字列先頭からの UTF-8 バイト位置を返します。

* **引数：** なし
* **戻り値：** 開始バイト位置（0 始まり）

### regexmatch_length
[コード例を見る](../../../examples/System.Text.RegularExpressions/types/RegexMatch.md#regexmatch_length)

```rust
// impl<'t> RegexMatch<'t>
pub fn length(&self) -> usize
```

マッチ全体の UTF-8 バイト長を返します。

* **引数：** なし
* **戻り値：** バイト長

### regexmatch_end
[コード例を見る](../../../examples/System.Text.RegularExpressions/types/RegexMatch.md#regexmatch_end)

```rust
// impl<'t> RegexMatch<'t>
pub fn end(&self) -> usize
```

マッチ全体の終了 UTF-8 バイト位置（`self.index().saturating_add(self.length())`）を返します。

* **引数：** なし
* **戻り値：** 終了バイト位置（排他的上限、`input.get(m.index()..m.end())` としてそのままスライス可能）

### regexmatch_is_empty
[コード例を見る](../../../examples/System.Text.RegularExpressions/types/RegexMatch.md#regexmatch_is_empty)

```rust
// impl<'t> RegexMatch<'t>
pub fn is_empty(&self) -> bool
```

ゼロ長一致などによりマッチ全体が空文字列（`length() == 0`）である場合に `true` を返します。

* **引数：** なし
* **戻り値：** 空文字列なら `true`

### regexmatch_value
[コード例を見る](../../../examples/System.Text.RegularExpressions/types/RegexMatch.md#regexmatch_value)

```rust
// impl<'t> RegexMatch<'t>
pub fn value(&self) -> &'t str
```

マッチ全体の部分文字列スライスを返します（グループ 0 が存在しない場合は `""`）。

* **引数：** なし
* **戻り値：** 一致部分文字列 `&'t str`

### regexmatch_groups
[コード例を見る](../../../examples/System.Text.RegularExpressions/types/RegexMatch.md#regexmatch_groups)

```rust
// impl<'t> RegexMatch<'t>
pub fn groups(&self) -> &[Group<'t>]
```

グループ 0（全体一致）を先頭要素とし、以降の全キャプチャグループを番号順に並べた [`Group<'t>`](./Group.md) のスライスを返します。

* **引数：** なし
* **戻り値：** 全グループのスライス

### regexmatch_group
[コード例を見る](../../../examples/System.Text.RegularExpressions/types/RegexMatch.md#regexmatch_group)

```rust
// impl<'t> RegexMatch<'t>
pub fn group(&self, index: usize) -> Option<&Group<'t>>
```

0 始まりのグループ番号（`0` が全体、`1` 以降がキャプチャグループ）から [`Group<'t>`](./Group.md) への参照を取得します。

* **引数：**
  * `index: usize` — グループ番号
* **戻り値：** 範囲内であれば `Some(&Group<'t>)`、範囲外であれば `None`
* **境界挙動：** 選択分岐や `?` 等によりパターン自体は存在してもその回で一致しなかったグループは、`None` ではなく `Some(group)` かつ `group.success() == false`・`group.value() == ""` で返ります。

### regexmatch_named_group
[コード例を見る](../../../examples/System.Text.RegularExpressions/types/RegexMatch.md#regexmatch_named_group)

```rust
// impl<'t> RegexMatch<'t>
pub fn named_group(&self, name: &str) -> Option<&Group<'t>>
```

グループ名（`"0"` や無名グループの番号文字列 `"1"` も指定可能）から [`Group<'t>`](./Group.md) への参照を取得します。

* **引数：**
  * `name: &str` — 検索するグループ名
* **戻り値：** 該当グループが存在すれば `Some(&Group<'t>)`、存在しなければ `None`

### regexmatches_next
[コード例を見る](../../../examples/System.Text.RegularExpressions/types/RegexMatch.md#regexmatches_next)

```rust
// impl<'t> Iterator for RegexMatches<'_, 't>
fn next(&mut self) -> Option<RegexMatch<'t>>
```

前回の終了位置以降から次の重複しない一致を探索し、全キャプチャグループ情報を構築した [`RegexMatch<'t>`](#regexmatch) を返します。一度 `None` を返した後は `FusedIterator` として常に `None` を返します。

* **引数：** なし
* **戻り値：** 次の一致があれば `Some(RegexMatch<'t>)`、終端到達時は `None`
