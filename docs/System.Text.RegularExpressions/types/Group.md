[仕様トップ](../../index.md) > [System.Text.RegularExpressions](../index.md) > Group ｜ [この型のコード例一覧へ](../../../examples/System.Text.RegularExpressions/types/Group.md)

# Group

[`RegexMatch`](./RegexMatch.md) 内の 1 つのキャプチャグループ（全体一致のグループ 0 または各キャプチャグループ）の一致結果を保持する構造体です。成否フラグ・開始 UTF-8 バイト位置・バイト長・借用部分文字列・グループ名を参照できます。

* **名前空間：** `dotrs::System::Text::RegularExpressions`
* **対応する .NET 11 型：** `System.Text.RegularExpressions.Group`
* **必要な Cargo Feature：** `regex`（既定で有効）
* **導出トレイト：** `Clone`, `Debug`, `PartialEq`, `Eq`

```rust
#[derive(Clone, Debug, PartialEq, Eq)]
pub struct Group<'t> { /* 内部フィールド非公開 */ }
```

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点**
> * **UTF-8 バイト位置・長さ：** `index()`・`length()`・`end()` は UTF-16 文字数ではなく UTF-8 バイトオフセットとバイト長です。
> * **未一致グループの表現：** `(a)?` などの任意グループが一致しなかった場合、`success()` が `false`、`index()` と `length()` が `0`、`value()` が `""` になります。
> * **グループ名の扱い：** 無名グループにも `"0"`（全体）、`"1"`、`"2"`... という文字列表現の名前が割り当てられ、`name()` から取得できます。

## メソッド一覧

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `success` | `Capture` / `Group.Success` | `bool` | このグループが入力に一致したかを返します（`const fn`） | [例](../../../examples/System.Text.RegularExpressions/types/Group.md#success) |
| `index` | `Group.Index` | `usize` | 一致開始 UTF-8 バイト位置を返します（`const fn`） | [例](../../../examples/System.Text.RegularExpressions/types/Group.md#index) |
| `length` | `Group.Length` | `usize` | 一致 UTF-8 バイト長を返します（`const fn`） | [例](../../../examples/System.Text.RegularExpressions/types/Group.md#length) |
| `end` | 独自拡張 | `usize` | 一致終了 UTF-8 バイト位置を返します（`const fn`） | [例](../../../examples/System.Text.RegularExpressions/types/Group.md#end) |
| `is_empty` | 独自拡張 | `bool` | 一致文字列が空であるかを返します（`const fn`） | [例](../../../examples/System.Text.RegularExpressions/types/Group.md#is_empty) |
| `value` | `Group.Value` | `&'t str` | 一致した部分文字列を返します（未一致時は `""`、`const fn`） | [例](../../../examples/System.Text.RegularExpressions/types/Group.md#value) |
| `name` | `Group.Name` | `&str` | グループ名（無名時は `"0"`, `"1"`, ...）を返します | [例](../../../examples/System.Text.RegularExpressions/types/Group.md#name) |

## メソッド詳細

### success
[コード例を見る](../../../examples/System.Text.RegularExpressions/types/Group.md#success)

```rust
pub const fn success(&self) -> bool
```

このキャプチャグループがマッチ過程で入力文字列に一致した場合に `true` を返します。

* **引数：** なし
* **戻り値：** 一致成功なら `true`、未一致なら `false`

### index
[コード例を見る](../../../examples/System.Text.RegularExpressions/types/Group.md#index)

```rust
pub const fn index(&self) -> usize
```

このグループが一致した開始位置（入力文字列先頭からの UTF-8 バイトオフセット）を返します。未一致時は `0` です。

* **引数：** なし
* **戻り値：** 開始バイト位置

### length
[コード例を見る](../../../examples/System.Text.RegularExpressions/types/Group.md#length)

```rust
pub const fn length(&self) -> usize
```

このグループが一致した部分の UTF-8 バイト長を返します。未一致時は `0` です。

* **引数：** なし
* **戻り値：** 一致バイト長

### end
[コード例を見る](../../../examples/System.Text.RegularExpressions/types/Group.md#end)

```rust
pub const fn end(&self) -> usize
```

このグループが一致した終了 UTF-8 バイト位置（`self.index().saturating_add(self.length())`）を返します。

* **引数：** なし
* **戻り値：** 終了バイト位置

### is_empty
[コード例を見る](../../../examples/System.Text.RegularExpressions/types/Group.md#is_empty)

```rust
pub const fn is_empty(&self) -> bool
```

一致部分のバイト長が `0`（未一致または空文字列に一致）である場合に `true` を返します。

* **引数：** なし
* **戻り値：** `self.length() == 0` なら `true`

### value
[コード例を見る](../../../examples/System.Text.RegularExpressions/types/Group.md#value)

```rust
pub const fn value(&self) -> &'t str
```

このグループが一致した部分文字列スライスを返します。`success() == false` の場合は空文字列 `""` を返します。

* **引数：** なし
* **戻り値：** 部分文字列スライス `&'t str`

### name
[コード例を見る](../../../examples/System.Text.RegularExpressions/types/Group.md#name)

```rust
pub fn name(&self) -> &str
```

このグループの名前を返します。名前付きグループ `(?<id>...)` であれば `"id"`、無名グループであれば `"1"` 等、全体一致であれば `"0"` を返します。

* **引数：** なし
* **戻り値：** グループ名文字列スライス
