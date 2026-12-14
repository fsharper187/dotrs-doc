[仕様トップ](../../index.md) > [System.Text](../index.md) > WidthTargets ｜ [この型のコード例一覧へ](../../../examples/System.Text/types/WidthTargets.md)

# WidthTargets

[`to_fullwidth_with`](../WidthAndKanaConvert.md#to_fullwidth_with) および [`to_halfwidth_with`](../WidthAndKanaConvert.md#to_halfwidth_with) において、半角⇔全角変換の対象とする文字種を指定する `u32` ベースのビットフラグ構造体です。ビット演算子（`|`, `|=`, `&`, `&=`, `^`, `^=`, `-`, `-=`）および `const fn` の集合演算メソッドにより、柔軟に文字種を組み合わせたり除外したりできます。

* **名前空間：** `dotrs::System::Text::WidthTargets`（`dotrs::prelude::WidthTargets` でも再公開）
* **対応する .NET 11 型：** なし（`dotrs` 独自拡張）
* **必要な Cargo Feature：** なし（常時有効）

> [!NOTE]
> **.NET 11 からの仕様変更・相違点**
> * **型安全なビットフラグと複合プリセット：** 生の整数ビットマスクではなく型安全なタプル構造体として定義されており、`ALPHA`・`ALPHANUMERIC`・`SYMBOLS`・`ASCII`・`ALL` の合成済みプリセット定数と、集合演算・ビット演算子を提供します。
> * **全メソッド・全定数が `const`：** `contains` / `union` / `intersection` / `without` / `is_empty` / `bits` がすべて `const fn` であるため、コンパイル時定数でターゲット集合を組み立てられます。
> * **通貨記号と対象外文字：** `CURRENCY_SYMBOLS` は `$`, `¢`, `£`, `¬`, `¦`, `¥`, `₩` ⇔ `＄`, `￠`, `￡`, `￢`, `￤`, `￥`, `￦` の 7 種を対象とし、マクロン（`¯` / `￣`）やオーバーライン（`‾`）は対象外です。また `'$'`（`U+0024` ⇔ `U+FF04`）は `ASCII_SYMBOLS` と `CURRENCY_SYMBOLS` の双方で変換対象となります。

---

## 型定義・トレイト実装

```rust
#[derive(Clone, Copy, Debug, Default, PartialEq, Eq, Hash)]
pub struct WidthTargets(u32);
```

* **導出トレイト：** `Clone`, `Copy`, `Debug`, `Default`（`WidthTargets::NONE`）, `PartialEq`, `Eq`, `Hash`
* **演算子トレイト実装：**
  * `BitOr`（`|`）・`BitOrAssign`（`|=`）：和集合（`union`）
  * `BitAnd`（`&`）・`BitAndAssign`（`&=`）：積集合（`intersection`）
  * `BitXor`（`^`）・`BitXorAssign`（`^=`）：対称差（排他的論理和）
  * `Sub`（`-`）・`SubAssign`（`-=`）：差集合（`without`）

---

## 定数一覧

| 定数 | 型 | ビット定義 / 説明 |
| :--- | :--- | :--- |
| `NONE` | `WidthTargets` | `0` — 変換対象なし |
| `UPPER_ALPHA` | `WidthTargets` | `1 << 0` — 英大文字（`A..=Z` ⇔ `Ａ..=Ｚ`） |
| `LOWER_ALPHA` | `WidthTargets` | `1 << 1` — 英小文字（`a..=z` ⇔ `ａ..=ｚ`） |
| `ALPHA` | `WidthTargets` | `UPPER_ALPHA \| LOWER_ALPHA` — 英字全般 |
| `DIGITS` | `WidthTargets` | `1 << 2` — 数字（`0..=9` ⇔ `０..=９`） |
| `ALPHANUMERIC` | `WidthTargets` | `ALPHA \| DIGITS` — 英数字 |
| `ASCII_SYMBOLS` | `WidthTargets` | `1 << 3` — ASCII 記号 32 種（``!"#$%&'()*+,-./:;<=>?@[\]^_`{|}~`` ⇔ `！..～`） |
| `CURRENCY_SYMBOLS` | `WidthTargets` | `1 << 4` — 通貨・互換記号 7 種（`$¢£¬¦¥₩` ⇔ `＄￠￡￢￤￥￦`） |
| `SYMBOLS` | `WidthTargets` | `ASCII_SYMBOLS \| CURRENCY_SYMBOLS` — 記号全般 |
| `SPACE` | `WidthTargets` | `1 << 5` — 空白（`' '` `U+0020` ⇔ `'　'` `U+3000`） |
| `ASCII` | `WidthTargets` | `ALPHANUMERIC \| ASCII_SYMBOLS \| SPACE` — ASCII 全印字範囲（`0x20..=0x7E` 全 95 文字） |
| `KATAKANA` | `WidthTargets` | `1 << 6` — カタカナ（半角カナ・句読点・長音・中黒・濁点/半濁点 ⇔ 全角カタカナ） |
| `ALL` | `WidthTargets` | `ASCII \| SYMBOLS \| KATAKANA` — 全対象 |

---

## メソッド一覧

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `contains` | `Enum.HasFlag` 相当 | `bool` | 指定フラグがすべて含まれるかを判定（`const fn`） | [例](../../../examples/System.Text/types/WidthTargets.md#contains) |
| `union` | ビット OR 相当 | `Self` | 2 つの対象集合の和集合を返却（`const fn`） | [例](../../../examples/System.Text/types/WidthTargets.md#union) |
| `intersection` | ビット AND 相当 | `Self` | 2 つの対象集合の積集合を返却（`const fn`） | [例](../../../examples/System.Text/types/WidthTargets.md#intersection) |
| `without` | ビット減算相当 | `Self` | `self` から `other` のフラグを除去（`const fn`） | [例](../../../examples/System.Text/types/WidthTargets.md#without) |
| `is_empty` | なし | `bool` | フラグが 1 つも立っていない場合に `true`（`const fn`） | [例](../../../examples/System.Text/types/WidthTargets.md#is_empty) |
| `bits` | なし | `u32` | 内部 `u32` ビット値を返却（`const fn`） | [例](../../../examples/System.Text/types/WidthTargets.md#bits) |

---

## メソッド詳細

### contains

[コード例を見る](../../../examples/System.Text/types/WidthTargets.md#contains)

```rust
pub const fn contains(self, other: Self) -> bool
```

`other` に含まれるすべてのフラグビットが `self` に含まれているか（`(self.bits() & other.bits()) == other.bits()`）を返します。

* **引数：**
  * `other: Self` — 包含関係を確認したいフラグ集合
* **戻り値：** すべて含まれていれば `true`

### union

[コード例を見る](../../../examples/System.Text/types/WidthTargets.md#union)

```rust
pub const fn union(self, other: Self) -> Self
```

`self` と `other` の和集合（`self | other`）を返します。`const` 式の中でも使用できます。

* **引数：**
  * `other: Self` — 合成するフラグ集合
* **戻り値：** 両方のフラグを含む新しい `WidthTargets`

### intersection

[コード例を見る](../../../examples/System.Text/types/WidthTargets.md#intersection)

```rust
pub const fn intersection(self, other: Self) -> Self
```

`self` と `other` の積集合（`self & other`）を返します。

* **引数：**
  * `other: Self` — 共通部分を抽出するフラグ集合
* **戻り値：** 双方に共通して含まれるフラグのみを持つ `WidthTargets`

### without

[コード例を見る](../../../examples/System.Text/types/WidthTargets.md#without)

```rust
pub const fn without(self, other: Self) -> Self
```

`self` から `other` に含まれるフラグを取り除いた差集合（`self - other`）を返します。

* **引数：**
  * `other: Self` — 除外したいフラグ集合
* **戻り値：** `other` のビットをクリアした `WidthTargets`

### is_empty

[コード例を見る](../../../examples/System.Text/types/WidthTargets.md#is_empty)

```rust
pub const fn is_empty(self) -> bool
```

対象フラグが 1 つも指定されていない（`self == WidthTargets::NONE`）場合に `true` を返します。

* **引数：** なし
* **戻り値：** 内部ビット値が `0` なら `true`

### bits

[コード例を見る](../../../examples/System.Text/types/WidthTargets.md#bits)

```rust
pub const fn bits(self) -> u32
```

内部に保持している生の `u32` ビットマスク値を返します。

* **引数：** なし
* **戻り値：** 内部ビット値（`u32`）
