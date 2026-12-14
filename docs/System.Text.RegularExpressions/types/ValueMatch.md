[仕様トップ](../../index.md) > [System.Text.RegularExpressions](../index.md) > ValueMatch ｜ [この型のコード例一覧へ](../../../examples/System.Text.RegularExpressions/types/ValueMatch.md)

# ValueMatch (`ValueMatch<'t>`, `ValueMatches<'r, 't>`)

[`Regex::enumerate_matches`](../Regex.md#enumerate_matches) が返す、キャプチャグループ追跡を伴わない軽量な一致結果 [`ValueMatch<'t>`](#valuematch) と、そのイテレータ [`ValueMatches<'r, 't>`](#valuematches) です。`Vec<Group>` の確保や各キャプチャスロットの保存を行わず、全体一致の開始バイト位置・長さ・部分文字列スライスのみを高速に返します。

* **名前空間：** `dotrs::System::Text::RegularExpressions`
* **対応する .NET 11 型：** `System.Text.RegularExpressions.ValueMatch` / `Regex.ValueMatchEnumerator`
* **必要な Cargo Feature：** `regex`（既定で有効）

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点**
> * **部分文字列スライス `text` の直接保持：** .NET の `ValueMatch` は `Index` と `Length` のみを保持する `ref struct` ですが、`dotrs` の `ValueMatch<'t>` は入力文字列からの借用スライス `text: &'t str` も同時に保持する `Copy` 構造体です。
> * **UTF-8 バイト基準：** `index`・`length`・`start()`・`end()`・`len()` はすべて UTF-8 バイト単位で表現されます。
> * **ゼロ長一致時の進行規則（`ValueMatches`）：** `RegexMatches` と同様に、ゼロ長一致時は直後の UTF-8 文字 1 文字分だけ検索位置を進めて無限ループを防止し、末尾到達で `FusedIterator` として終了します。

---

## 型定義一覧

### ValueMatch

```rust
#[derive(Clone, Copy, Debug, PartialEq, Eq)]
pub struct ValueMatch<'t> {
    pub index: usize,
    pub length: usize,
    pub text: &'t str,
}
```

* **導出トレイト：** `Clone`, `Copy`, `Debug`, `PartialEq`, `Eq`

#### 公開フィールド一覧 (`ValueMatch<'t>`)

| フィールド | 型 | 説明 |
| :--- | :--- | :--- |
| `index` | `usize` | 一致開始位置（入力文字列先頭からの UTF-8 バイトオフセット） |
| `length` | `usize` | 一致した部分の UTF-8 バイト長 |
| `text` | `&'t str` | 一致した部分文字列の借用スライス |

### ValueMatches

```rust
pub struct ValueMatches<'r, 't> { /* 内部フィールド非公開 */ }
```

* **実装トレイト：**
  * `Iterator<Item = ValueMatch<'t>>`
  * `FusedIterator`
  * `core::fmt::Debug`（`search_pos`, `done` を出力）

---

### ValueMatch のメソッド

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `as_str` | 独自拡張 | `&'t str` | 一致した部分文字列スライスを返します（`const fn`） | [例](../../../examples/System.Text.RegularExpressions/types/ValueMatch.md#valuematch_as_str) |
| `start` | `ValueMatch.Index` | `usize` | 一致開始バイト位置を返します（`const fn`） | [例](../../../examples/System.Text.RegularExpressions/types/ValueMatch.md#valuematch_start) |
| `end` | 独自拡張 | `usize` | 一致終了バイト位置を返します（`const fn`） | [例](../../../examples/System.Text.RegularExpressions/types/ValueMatch.md#valuematch_end) |
| `len` | `ValueMatch.Length` | `usize` | 一致したバイト長を返します（`const fn`） | [例](../../../examples/System.Text.RegularExpressions/types/ValueMatch.md#valuematch_len) |
| `is_empty` | 独自拡張 | `bool` | 一致文字列が空であるかを返します（`const fn`） | [例](../../../examples/System.Text.RegularExpressions/types/ValueMatch.md#valuematch_is_empty) |

### ValueMatches のメソッド

| メソッド | 実装トレイト | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `next` | `Iterator` | `Option<ValueMatch<'t>>` | 次の重複しない軽量一致結果を返します | [例](../../../examples/System.Text.RegularExpressions/types/ValueMatch.md#valuematches_next) |

---

## メソッド詳細

### valuematch_as_str
[コード例を見る](../../../examples/System.Text.RegularExpressions/types/ValueMatch.md#valuematch_as_str)

```rust
// impl<'t> ValueMatch<'t>
pub const fn as_str(&self) -> &'t str
```

一致した部分文字列スライス `self.text` を返します。

* **引数：** なし
* **戻り値：** 一致部分文字列 `&'t str`

### valuematch_start
[コード例を見る](../../../examples/System.Text.RegularExpressions/types/ValueMatch.md#valuematch_start)

```rust
// impl<'t> ValueMatch<'t>
pub const fn start(&self) -> usize
```

一致開始位置（入力文字列先頭からの UTF-8 バイトオフセット `self.index`）を返します。

* **引数：** なし
* **戻り値：** 開始バイト位置

### valuematch_end
[コード例を見る](../../../examples/System.Text.RegularExpressions/types/ValueMatch.md#valuematch_end)

```rust
// impl<'t> ValueMatch<'t>
pub const fn end(&self) -> usize
```

一致終了バイト位置（`self.index.saturating_add(self.length)`）を返します。

* **引数：** なし
* **戻り値：** 終了バイト位置（排他的上限）

### valuematch_len
[コード例を見る](../../../examples/System.Text.RegularExpressions/types/ValueMatch.md#valuematch_len)

```rust
// impl<'t> ValueMatch<'t>
pub const fn len(&self) -> usize
```

一致した部分の UTF-8 バイト長 `self.length` を返します。

* **引数：** なし
* **戻り値：** 一致バイト長

### valuematch_is_empty
[コード例を見る](../../../examples/System.Text.RegularExpressions/types/ValueMatch.md#valuematch_is_empty)

```rust
// impl<'t> ValueMatch<'t>
pub const fn is_empty(&self) -> bool
```

一致文字列のバイト長が `0`（ゼロ長一致）である場合に `true` を返します。

* **引数：** なし
* **戻り値：** `self.length == 0` なら `true`

### valuematches_next
[コード例を見る](../../../examples/System.Text.RegularExpressions/types/ValueMatch.md#valuematches_next)

```rust
// impl<'t> Iterator for ValueMatches<'_, 't>
fn next(&mut self) -> Option<ValueMatch<'t>>
```

キャプチャグループを収集せずに次の重複しない一致を探索し、`ValueMatch<'t>` として返します。終端到達後は `FusedIterator` として常に `None` を返します。

* **引数：** なし
* **戻り値：** 次の一致があれば `Some(ValueMatch<'t>)`、終了時は `None`
