[仕様トップ](../../index.md) > [System](../index.md) > MidpointRounding ｜ [この型のコード例一覧へ](../../../examples/System/types/MidpointRounding.md)

# MidpointRounding

数値丸め処理において、2 つの表現可能な値の中間点（`0.5` など）や切り捨て・切り上げ方向をどのように決定するかを指定する列挙型です。`Decimal` および `Math` / `MathF` の丸め・除算 API で使用されます。

* **名前空間：** `dotrs::System::MidpointRounding`（`dotrs::prelude::MidpointRounding` でも再公開）
* **対応する .NET 11 型：** `System.MidpointRounding`
* **必要な Cargo Feature：** なし（常時有効）

> [!NOTE]
> **.NET 11 からの仕様変更・相違点**
> * バリアント構成（`ToEven` / `AwayFromZero` / `ToZero` / `ToNegativeInfinity` / `ToPositiveInfinity`）は .NET 11 の `System.MidpointRounding` と同一です。
> * .NET では整数基底部（`0`〜`4`）を持つ列挙型として定義されますが、`dotrs` では Rust の列挙型として `Clone` / `Copy` / `Debug` / `Default`（既定値 `ToEven`）/ `PartialEq` / `Eq` / `Hash` を実装しています。未定義の整数値を直接キャストして渡すことはできません。

## 定義

```rust
#[derive(Clone, Copy, Debug, Default, PartialEq, Eq, Hash)]
pub enum MidpointRounding {
    #[default]
    ToEven,
    AwayFromZero,
    ToZero,
    ToNegativeInfinity,
    ToPositiveInfinity,
}
```

## バリアント一覧

| バリアント | 対応する .NET 11 メンバー | 既定値 | 説明 |
| :--- | :--- | :--- | :--- |
| `ToEven` | `MidpointRounding.ToEven` | ○ (`#[default]`) | 最近接偶数丸め（銀行丸め）。最も近い値へ丸め、ちょうど中間の場合は最下位桁が偶数になる方向を選択します（例：`2.5 -> 2`, `3.5 -> 4`, `-2.5 -> -2`）。 |
| `AwayFromZero` | `MidpointRounding.AwayFromZero` | - | 絶対値が大きい側への丸め（四捨五入）。ちょうど中間の場合は `0` から遠ざかる方向を選択します（例：`2.5 -> 3`, `-2.5 -> -3`）。 |
| `ToZero` | `MidpointRounding.ToZero` | - | `0` 方向への切り捨て（`trunc` 相当）。余剰な小数部を常に破棄します（例：`2.9 -> 2`, `-2.9 -> -2`）。 |
| `ToNegativeInfinity` | `MidpointRounding.ToNegativeInfinity` | - | 負の無限大方向への切り下げ（`floor` 相当）。元の値以下の最大整数・小数を選択します（例：`2.9 -> 2`, `-2.1 -> -3`）。 |
| `ToPositiveInfinity` | `MidpointRounding.ToPositiveInfinity` | - | 正の無限大方向への切り上げ（`ceil` 相当）。元の値以上の最小整数・小数を選択します（例：`2.1 -> 3`, `-2.9 -> -2`）。 |

## トレイト実装

* `Clone`, `Copy`, `Debug`, `PartialEq`, `Eq`, `Hash`
* `Default`：`MidpointRounding::ToEven` を返します。

## 関連 API

* [`Decimal::round_with_mode`](../Decimal.md#round_with_mode)
* [`Decimal::checked_div_with_rounding`](../Decimal.md#checked_div_with_rounding)
* [`Math::round_with_mode`](../Math.md#math_round_with_mode)
* [`MathF::round_with_mode`](../Math.md#mathf_round_with_mode)
