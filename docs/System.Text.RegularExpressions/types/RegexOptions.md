[仕様トップ](../../index.md) > [System.Text.RegularExpressions](../index.md) > RegexOptions ｜ [この型のコード例一覧へ](../../../examples/System.Text.RegularExpressions/types/RegexOptions.md)

# RegexOptions

[`Regex::create_with_options`](../Regex.md#create_with_options) で正規表現のコンパイル動作を指定するためのビットフラグ型です。`|`・`|=`・`&`・`&=` 演算子および `const fn` メソッド（`union`・`without`・`contains`・`is_empty`）によるフラグ操作をサポートします。

* **名前空間：** `dotrs::System::Text::RegularExpressions`（`dotrs::prelude::RegexOptions` でも再公開）
* **対応する .NET 11 型：** `System.Text.RegularExpressions.RegexOptions`
* **必要な Cargo Feature：** `regex`（既定で有効）
* **導出トレイト：** `Clone`, `Copy`, `Debug`, `Default`, `PartialEq`, `Eq`, `Hash`

```rust
#[derive(Clone, Copy, Debug, Default, PartialEq, Eq, Hash)]
pub struct RegexOptions(u32);
```

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点**
> * **構造体ビットフラグと `const fn` 操作：** Rust の列挙型ではなく `u32` をラップした型安全なビットフラグ構造体として実装されており、定数文脈でも `union` や `without` で組み合わせられます。
> * **対応フラグの厳選：** `dotrs` の線形時間 PikeVM モデルに適合する 5 フラグ（`IGNORE_CASE`, `MULTILINE`, `SINGLELINE`, `IGNORE_PATTERN_WHITESPACE`, `EXPLICIT_CAPTURE`）および `NONE` を提供しています。.NET の `RightToLeft`・`ECMAScript`・`Compiled`・`NonBacktracking`・`CultureInvariant` は提供されません（PikeVM は常に非バックトラッキング・文化非依存で動作します）。
> * **ASCII 限定の `IGNORE_CASE`：** `IGNORE_CASE`（`(?i)`）は ASCII 英字（`A-Z` / `a-z`）のみを大文字・小文字同一視します。

## 実装トレイト一覧

| トレイト | 対応演算子 | 説明 |
| :--- | :--- | :--- |
| `BitOr` / `BitOrAssign` | `\|`, `\|=` | 2 つのフラグ集合の和集合を求めます |
| `BitAnd` / `BitAndAssign` | `&`, `&=` | 2 つのフラグ集合の積集合を求めます |

## 定数一覧

| 定数 | 型 | 値 / 説明 |
| :--- | :--- | :--- |
| `NONE` | `Self` | `0` — オプション指定なし（既定値、`Default::default()` と同一） |
| `IGNORE_CASE` | `Self` | `1 << 0` — ASCII 大文字・小文字を区別せずに照合します（インライン `(?i)` 相当） |
| `MULTILINE` | `Self` | `1 << 1` — `^` と `$` を各行の先頭・末尾（`\r\n` および `\n` 境界）に一致させます（`(?m)` 相当） |
| `SINGLELINE` | `Self` | `1 << 2` — `.` を改行文字 `\n` にも一致させます（`(?s)` 相当） |
| `IGNORE_PATTERN_WHITESPACE` | `Self` | `1 << 3` — 文字クラス `[...]` 外のエスケープされていない空白と `#` から行末までのコメントを無視します（`(?x)` 相当） |
| `EXPLICIT_CAPTURE` | `Self` | `1 << 4` — 明示的な名前付きグループ `(?<name>...)` のみをキャプチャ対象とし、無名 `(...)` を非キャプチャ扱いにします（`(?n)` 相当） |

## メソッド一覧

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `contains` | `Enum.HasFlag` | `bool` | 指定したフラグがすべて含まれているかを返します（`const fn`） | [例](../../../examples/System.Text.RegularExpressions/types/RegexOptions.md#contains) |
| `union` | ビット OR `\|` | `Self` | 2 つのオプションの和集合を返します（`const fn`） | [例](../../../examples/System.Text.RegularExpressions/types/RegexOptions.md#union) |
| `without` | 独自拡張 | `Self` | `self` から `other` のフラグを取り除いたオプションを返します（`const fn`） | [例](../../../examples/System.Text.RegularExpressions/types/RegexOptions.md#without) |
| `is_empty` | 独自拡張 | `bool` | いずれのオプションも設定されていない場合（`NONE`）に `true` を返します（`const fn`） | [例](../../../examples/System.Text.RegularExpressions/types/RegexOptions.md#is_empty) |

## メソッド詳細

### contains
[コード例を見る](../../../examples/System.Text.RegularExpressions/types/RegexOptions.md#contains)

```rust
pub const fn contains(self, other: Self) -> bool
```

`other` に含まれるすべてのフラグビットが `self` にも設定されている場合に `true` を返します（`(self.0 & other.0) == other.0`）。

* **引数：**
  * `other: Self` — 包含判定するフラグ集合
* **戻り値：** すべてのフラグが含まれていれば `true`

### union
[コード例を見る](../../../examples/System.Text.RegularExpressions/types/RegexOptions.md#union)

```rust
pub const fn union(self, other: Self) -> Self
```

`self` と `other` のビット和集合を返します。`BitOr` 演算子（`|`）と異なり `const fn` として定数式内で使用できます。

* **引数：**
  * `other: Self` — 合成するフラグ集合
* **戻り値：** 合成後の `RegexOptions`

### without
[コード例を見る](../../../examples/System.Text.RegularExpressions/types/RegexOptions.md#without)

```rust
pub const fn without(self, other: Self) -> Self
```

`self` から `other` で指定されたフラグビットを解除した新しい `RegexOptions` を返します。

* **引数：**
  * `other: Self` — 取り除くフラグ集合
* **戻り値：** 該当フラグが解除された `RegexOptions`

### is_empty
[コード例を見る](../../../examples/System.Text.RegularExpressions/types/RegexOptions.md#is_empty)

```rust
pub const fn is_empty(self) -> bool
```

設定されているフラグが 1 つもない（`RegexOptions::NONE` と等しい）場合に `true` を返します。

* **引数：** なし
* **戻り値：** フラグ未設定なら `true`
