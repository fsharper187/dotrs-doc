[仕様トップ](../index.md) > [System.Text](./index.md) > WidthAndKanaConvert ｜ [このクラスのコード例一覧へ](../../examples/System.Text/WidthAndKanaConvert.md)

# WidthAndKanaConvert

ASCII 英数字・記号・空白・通貨記号・カタカナの半角⇔全角変換、およびひらがな⇔全角カタカナ相互変換を行う Pure Safe Rust テキスト正規化関数群です。[`WidthTargets`](./types/WidthTargets.md) ビットフラグにより変換対象文字種をきめ細かく制御でき、半角カタカナの濁点・半濁点（`ｶﾞ`, `ﾊﾟ`, `ｳﾞ`, `ﾜﾞ`, `ｦﾞ` や結合文字 `\u{3099}` / `\u{309A}`）の合成・分解も正確に行います。

* **名前空間：** `dotrs::System::Text::{to_fullwidth, to_fullwidth_with, to_halfwidth, to_halfwidth_with, halfwidth_katakana_to_fullwidth, fullwidth_katakana_to_halfwidth, hiragana_to_katakana, katakana_to_hiragana}`
* **対応する .NET 11 型：** なし（`dotrs` 独自拡張。Windows の `Microsoft.VisualBasic.Strings.StrConv` 相当の日本語文字種正規化を OS 非依存で提供）
* **必要な Cargo Feature：** なし（常時有効）

> [!NOTE]
> **.NET 11 からの仕様変更・相違点**
> * **OS / ロケール非依存の Pure Safe Rust 変換：** .NET では `LCMapStringEx` / `VisualBasic.Strings.StrConv`（Windows 依存）や外部ライブラリが必要でしたが、`dotrs` では Windows・Linux 共通で決定論的に動作する Pure Safe Rust 変換を提供します。
> * **対象文字種のビットフラグ制御：** [`WidthTargets`](./types/WidthTargets.md) によって「英数字と空白のみ半角化し、カタカナのみ全角化する」といった業務正規化を 2 ステップで簡潔に記述できます。
> * **濁点・半濁点の厳密な合成と分解：** `to_fullwidth` / `halfwidth_katakana_to_fullwidth` は半角濁点（`\u{FF9E}`）・半角半濁点（`\u{FF9F}`）に加えて Unicode 結合濁点/半濁点（`\u{3099}` / `\u{309A}`）も 1 文字の濁音・半濁音へ合成します。`to_halfwidth` / `fullwidth_katakana_to_halfwidth` は結合文字付き全角カタカナ（`カ\u{3099}` 等）も正規化したうえで半角 2 文字へ分解します。
> * **互換外文字の安全保持：** マクロン（`¯` `U+00AF`）・オーバーライン（`‾` `U+203E`）・全角マクロン（`￣` `U+FFE3`）、および対応する半角カナやひらがなが存在しない文字（`ヷ`..`ヺ` のひらがな変換、`ヰ`・`ヱ`・`ヵ`・`ヶ`・`ヮ` の半角変換など）は変換せずそのまま保持します。

---

## 関連型

* [`WidthTargets`](./types/WidthTargets.md) — 半角⇔全角変換の対象文字種を指定するビットフラグ型

---

## メソッド一覧

| 関数 | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `to_fullwidth` | なし | `String` | 全対象（`WidthTargets::ALL`）を全角へ変換 | [例](../../examples/System.Text/WidthAndKanaConvert.md#to_fullwidth) |
| `to_fullwidth_with` | なし | `String` | 指定した `WidthTargets` の文字種のみを全角へ変換 | [例](../../examples/System.Text/WidthAndKanaConvert.md#to_fullwidth_with) |
| `to_halfwidth` | なし | `String` | 全対象（`WidthTargets::ALL`）を半角へ変換 | [例](../../examples/System.Text/WidthAndKanaConvert.md#to_halfwidth) |
| `to_halfwidth_with` | なし | `String` | 指定した `WidthTargets` の文字種のみを半角へ変換 | [例](../../examples/System.Text/WidthAndKanaConvert.md#to_halfwidth_with) |
| `halfwidth_katakana_to_fullwidth` | なし | `String` | 半角カタカナ・半角記号のみを全角カタカナへ変換 | [例](../../examples/System.Text/WidthAndKanaConvert.md#halfwidth_katakana_to_fullwidth) |
| `fullwidth_katakana_to_halfwidth` | なし | `String` | 全角カタカナ・対応記号のみを半角カタカナへ変換 | [例](../../examples/System.Text/WidthAndKanaConvert.md#fullwidth_katakana_to_halfwidth) |
| `hiragana_to_katakana` | なし | `String` | ひらがなを対応する全角カタカナへ変換 | [例](../../examples/System.Text/WidthAndKanaConvert.md#hiragana_to_katakana) |
| `katakana_to_hiragana` | なし | `String` | 全角カタカナを対応するひらがなへ変換 | [例](../../examples/System.Text/WidthAndKanaConvert.md#katakana_to_hiragana) |

---

## メソッド詳細

### to_fullwidth

[コード例を見る](../../examples/System.Text/WidthAndKanaConvert.md#to_fullwidth)

```rust
pub fn to_fullwidth(text: &str) -> String
```

変換対象の全文字種（`WidthTargets::ALL`）を全角へ変換します（`to_fullwidth_with(text, WidthTargets::ALL)` と同等）。ASCII 英数字・ASCII 記号 32 種・通貨/互換記号 7 種・半角スペース・半角カタカナ 63 種（濁点・半濁点の合成を含む）をすべて全角化し、その他の文字は保持します。

* **引数：**
  * `text: &str` — 変換元の UTF-8 文字列
* **戻り値：** 変換後の `String`

### to_fullwidth_with

[コード例を見る](../../examples/System.Text/WidthAndKanaConvert.md#to_fullwidth_with)

```rust
pub fn to_fullwidth_with(text: &str, targets: WidthTargets) -> String
```

指定した [`WidthTargets`](./types/WidthTargets.md) に該当する文字種のみを全角へ変換し、対象外の文字はそのまま出力します。

* **引数：**
  * `text: &str` — 変換元の UTF-8 文字列
  * `targets: WidthTargets` — 全角変換の対象とする文字種ビットフラグ
* **戻り値：** 変換後の `String`
* **境界挙動：**
  * `text.is_empty()` または `targets.is_empty()` の場合は変換ループを行わず `String::from(text)` を返します。
  * `WidthTargets::KATAKANA` が含まれる場合、半角カナ（`U+FF61..=U+FF9F`）の直後に続く `\u{FF9E}`（`ﾞ`）・`\u{FF9F}`（`ﾟ`）・`\u{3099}`・`\u{309A}`、および全角カナ直後の `\u{3099}`・`\u{309A}` を 1 文字へ合成します（例：`ｶﾞ` -> `ガ`, `ﾊﾟ` -> `パ`, `ｳﾞ` -> `ヴ`, `ﾜﾞ` -> `ヷ`, `ｦﾞ` -> `ヺ`）。合成できない組み合わせ（例：`ｱﾞ`）はベース文字と濁点（`ア゛`）として出力します。
  * `'$'` (`U+0024`) は `ASCII_SYMBOLS` と `CURRENCY_SYMBOLS` のどちらを指定した場合でも `'＄'` (`U+FF04`) へ変換されます。

### to_halfwidth

[コード例を見る](../../examples/System.Text/WidthAndKanaConvert.md#to_halfwidth)

```rust
pub fn to_halfwidth(text: &str) -> String
```

変換対象の全文字種（`WidthTargets::ALL`）を半角へ変換します（`to_halfwidth_with(text, WidthTargets::ALL)` と同等）。

* **引数：**
  * `text: &str` — 変換元の UTF-8 文字列
* **戻り値：** 変換後の `String`

### to_halfwidth_with

[コード例を見る](../../examples/System.Text/WidthAndKanaConvert.md#to_halfwidth_with)

```rust
pub fn to_halfwidth_with(text: &str, targets: WidthTargets) -> String
```

指定した [`WidthTargets`](./types/WidthTargets.md) に該当する文字種のみを半角へ変換し、対象外の文字はそのまま出力します。

* **引数：**
  * `text: &str` — 変換元の UTF-8 文字列
  * `targets: WidthTargets` — 半角変換の対象とする文字種ビットフラグ
* **戻り値：** 変換後の `String`
* **境界挙動：**
  * `text.is_empty()` または `targets.is_empty()` の場合は `String::from(text)` を返します。
  * `WidthTargets::KATAKANA` が含まれる場合、`ガ`・`パ`・`ヴ`・`ヷ`・`ヺ` 等の濁音・半濁音、および結合濁点/半濁点付き全角カタカナ（`カ\u{3099}`・`ハ\u{309A}`）を基底半角カナ＋`ﾞ`/`ﾟ` の 2 文字へ分解します。ひらがな＋結合文字（`か\u{3099}`）や、対応する半角カナのない文字（`ヵ`, `ヶ`, `ヮ`, `ヰ`, `ヱ`, `ヸ`, `ヹ`）はそのまま保持されます。

### halfwidth_katakana_to_fullwidth

[コード例を見る](../../examples/System.Text/WidthAndKanaConvert.md#halfwidth_katakana_to_fullwidth)

```rust
pub fn halfwidth_katakana_to_fullwidth(text: &str) -> String
```

半角カタカナ・半角カナ記号（`U+FF61..=U+FF9F`）を全角カタカナ・全角記号（`。`, `「`, `」`, `、`, `・`, `ー`, `゛`, `゜` 等）へ変換します（`to_fullwidth_with(text, WidthTargets::KATAKANA)` のショートカット）。濁点・半濁点は 1 文字へ合成され、英数字・漢字・ひらがな等の非カタカナ文字はそのまま保持されます。

* **引数：**
  * `text: &str` — 変換元の UTF-8 文字列
* **戻り値：** カタカナ部分のみ全角化された `String`

### fullwidth_katakana_to_halfwidth

[コード例を見る](../../examples/System.Text/WidthAndKanaConvert.md#fullwidth_katakana_to_halfwidth)

```rust
pub fn fullwidth_katakana_to_halfwidth(text: &str) -> String
```

全角カタカナおよび対応する全角記号（`。`, `「`, `」`, `、`, `・`, `ー`, `゛`, `゜`）を半角カタカナへ変換します（`to_halfwidth_with(text, WidthTargets::KATAKANA)` のショートカット）。`ガ`・`パ`・`ヴ`・`ヷ`・`ヺ` は 2 文字へ分解され、非対象文字はそのまま保持されます。

* **引数：**
  * `text: &str` — 変換元の UTF-8 文字列
* **戻り値：** カタカナ部分のみ半角化された `String`

### hiragana_to_katakana

[コード例を見る](../../examples/System.Text/WidthAndKanaConvert.md#hiragana_to_katakana)

```rust
pub fn hiragana_to_katakana(text: &str) -> String
```

ひらがな（`ぁ..=ゖ` [`0x3041..=0x3096`、小書き文字・`ゔ` 含む] および繰り返し記号 `ゝ`・`ゞ` [`0x309D..=0x309E`]）を対応する全角カタカナ（`ァ..=ヶ`・`ヴ`・`ヽ`・`ヾ`）へ変換します。

* **引数：**
  * `text: &str` — 変換元の UTF-8 文字列
* **戻り値：** 変換後の `String`
* **境界挙動：** 長音記号 `ー`・中黒 `・`・結合/独立濁点/半濁点・ASCII・漢字・半角カタカナはそのまま保持されます。

### katakana_to_hiragana

[コード例を見る](../../examples/System.Text/WidthAndKanaConvert.md#katakana_to_hiragana)

```rust
pub fn katakana_to_hiragana(text: &str) -> String
```

全角カタカナ（`ァ..=ヶ` [`0x30A1..=0x30F6`、`ヴ` 含む] および繰り返し記号 `ヽ`・`ヾ` [`0x30FD..=0x30FE`]）を対応するひらがな（`ぁ..=ゖ`・`ゔ`・`ゝ`・`ゞ`）へ変換します。

* **引数：**
  * `text: &str` — 変換元の UTF-8 文字列
* **戻り値：** 変換後の `String`
* **境界挙動：** 対応するひらがなが存在しない `ヷ`・`ヸ`・`ヹ`・`ヺ`（`U+30F7..=U+30FA`）、長音記号 `ー`・中黒 `・`・濁点/半濁点・ASCII・漢字・半角カタカナはそのまま保持されます。
