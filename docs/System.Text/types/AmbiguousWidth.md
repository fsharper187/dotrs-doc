[仕様トップ](../../index.md) > [System.Text](../index.md) > AmbiguousWidth ｜ [この型のコード例一覧へ](../../../examples/System.Text/types/AmbiguousWidth.md)

# AmbiguousWidth

Unicode East Asian Width（UAX #11）における Ambiguous（曖昧幅、`East_Asian_Width=A`）文字を 1 カラムまたは 2 カラムのどちらとして計算するかを指定する列挙型です。[`char_width_with`](../DisplayWidth.md#char_width_with)・[`display_width_with`](../DisplayWidth.md#display_width_with)・[`truncate_by_width`](../DisplayWidth.md#truncate_by_width) で使用します。

* **名前空間：** `dotrs::System::Text::AmbiguousWidth`（`dotrs::prelude::AmbiguousWidth` でも再公開）
* **対応する .NET 11 型：** なし（`dotrs` 独自拡張）
* **必要な Cargo Feature：** なし（常時有効）

> [!NOTE]
> **.NET 11 からの仕様変更・相違点**
> * .NET 標準ライブラリには端末表示幅や Ambiguous 文字幅を切り替える組み込み型は存在しません。`dotrs` では欧文/モダン UTF-8 端末向けの `Narrow`（既定）と、日本語レガシー端末・固定長帳票向けの `Wide` を型安全に選択できます。

---

## 定義

```rust
#[derive(Clone, Copy, Debug, Default, PartialEq, Eq, Hash)]
pub enum AmbiguousWidth {
    #[default]
    Narrow,
    Wide,
}
```

* **導出トレイト：** `Clone`, `Copy`, `Debug`, `Default`, `PartialEq`, `Eq`, `Hash`

---

## バリアント一覧

| バリアント | 既定値 | 対象文字の表示幅 | 主な用途 |
| :--- | :---: | :--- | :--- |
| `Narrow` | ○ (`#[default]`) | 1 カラム | 欧文端末・一般的なモダン UTF-8 ターミナル（`○`, `☆`, `Ω`, ギリシャ・キリル文字等を幅 1 で計算） |
| `Wide` | - | 2 カラム | 日本語レガシー端末・CJK コンソール・固定長帳票・東アジア組版（曖昧幅文字を幅 2 で計算） |

---

## 関連 API

* [`char_width_with`](../DisplayWidth.md#char_width_with)
* [`display_width_with`](../DisplayWidth.md#display_width_with)
* [`truncate_by_width`](../DisplayWidth.md#truncate_by_width)
