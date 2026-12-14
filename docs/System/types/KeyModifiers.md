[仕様トップ](../../index.md) > [System](../index.md) > KeyModifiers ｜ [この型のコード例一覧へ](../../../examples/System/types/KeyModifiers.md)

# KeyModifiers

キー押下イベント（[`KeyEvent`](./KeyEvent.md)）に付随する修飾キー（`Shift` / `Control` / `Alt`）の組み合わせを表すビットフラグ構造体です。ビット演算子（`|`, `|=`, `&`, `&=`）で直感的に合成・マスクできます。

* **名前空間：** `dotrs::System::KeyModifiers`
* **対応する .NET 11 型：** `System.ConsoleModifiers`
* **必要な Cargo Feature：** なし（常時有効）

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点**
> * **型安全なビットフラグ構造体：** `.NET` では `[Flags] enum ConsoleModifiers` ですが、`dotrs` では内部表現 `u8` を非公開フィールドとする `struct KeyModifiers(u8)` として実装し、定義済み定数（`NONE`, `SHIFT`, `CONTROL`, `ALT`）とビット演算トレイト、`contains` / `is_empty` / `bits` メソッドを提供します。
> * **定数ビット値：** `SHIFT = 1`（`1 << 0`）、`CONTROL = 2`（`1 << 1`）、`ALT = 4`（`1 << 2`）であり、`.NET` の `Alt = 1`, `Shift = 2`, `Control = 4` とは数値割り当てが異なるため、数値比較ではなく定数名・メソッド（`contains`）を使用してください。

---

## 定数一覧

| 定数 | 型 | 生ビット値 (`bits()`) | 説明 |
| :--- | :--- | :--- | :--- |
| `NONE` | `KeyModifiers` | `0` (`0b000`) | 修飾キーなし |
| `SHIFT` | `KeyModifiers` | `1` (`1 << 0`) | Shift キー |
| `CONTROL` | `KeyModifiers` | `2` (`1 << 1`) | Control キー |
| `ALT` | `KeyModifiers` | `4` (`1 << 2`) | Alt / Meta キー |

---

## トレイト実装

| トレイト | 振る舞い |
| :--- | :--- |
| `Clone`, `Copy` | 軽量な 1 バイト値コピーとして複製 |
| `Default` | `KeyModifiers::NONE` を返す |
| `PartialEq`, `Eq`, `Hash` | ビット集合の一致で比較・ハッシュ化 |
| `core::fmt::Debug` | 内部ビット値を含むデバッグ表現を出力 |
| `core::ops::BitOr` (`|`) | 2 つの修飾キー集合の和集合を返す |
| `core::ops::BitOrAssign` (`|=`) | 指定された修飾キーフラグを追加する |
| `core::ops::BitAnd` (`&`) | 2 つの修飾キー集合の積集合を返す |
| `core::ops::BitAndAssign` (`&=`) | 指定された修飾キーフラグのみを残してマスクする |

---

## メソッド一覧

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `contains(self, other)` | `HasFlag` 相当 | `bool` | 指定された全修飾キーが含まれるか判定 | [例](../../../examples/System/types/KeyModifiers.md#contains) |
| `is_empty(self)` | `modifiers == 0` 相当 | `bool` | 修飾キーが 1 つも含まれないか判定 | [例](../../../examples/System/types/KeyModifiers.md#is_empty) |
| `bits(self)` | `(int)modifiers` 相当 | `u8` | 生のビット表現（`u8`）を取得 | [例](../../../examples/System/types/KeyModifiers.md#bits) |

---

## メソッド詳細

### contains

[コード例を見る](../../../examples/System/types/KeyModifiers.md#contains)

```rust
pub const fn contains(self, other: Self) -> bool
```

`self` が `other` に含まれるすべての修飾キービットを保持している場合（`(self.bits() & other.bits()) == other.bits()`）に `true` を返します。単一フラグだけでなく、`KeyModifiers::CONTROL | KeyModifiers::SHIFT` のような複合フラグの同時判定にも利用できます。

* **引数：**
  * `self` — 検査対象の修飾キー集合
  * `other: KeyModifiers` — 含まれているか確認する修飾キー集合
* **戻り値：** `other` の全フラグが含まれていれば `true`、そうでなければ `false`
* **境界挙動：** `other` に `KeyModifiers::NONE` を渡した場合は常に `true` を返します。

### is_empty

[コード例を見る](../../../examples/System/types/KeyModifiers.md#is_empty)

```rust
pub const fn is_empty(self) -> bool
```

修飾キーが 1 つも押下されていない（`self == KeyModifiers::NONE`）場合に `true` を返します。

* **引数：** `self`
* **戻り値：** 修飾キーなしなら `true`、1 つ以上有効なら `false`
* **境界挙動：** `const` 文脈でも評価可能です。

### bits

[コード例を見る](../../../examples/System/types/KeyModifiers.md#bits)

```rust
pub const fn bits(self) -> u8
```

内部に保持している生のビットマスク（`u8`）を返します。

* **引数：** `self`
* **戻り値：** 現在の修飾キーフラグを表す `u8` 値（`0`〜`7`）
* **境界挙動：** `const` 文脈でも評価可能です。
