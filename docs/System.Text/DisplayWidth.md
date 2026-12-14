[仕様トップ](../index.md) > [System.Text](./index.md) > DisplayWidth ｜ [このクラスのコード例一覧へ](../../examples/System.Text/DisplayWidth.md)

# DisplayWidth

Unicode Standard Annex #11（East Asian Width）および UnicodeData に基づいて、文字および UTF-8 文字列の端末表示カラム幅（0 / 1 / 2 カラム）を計算し、表示幅の上限に沿って安全に切り詰める関数群です。C0/C1 制御文字や結合文字・異体字セレクタを幅 0 として扱い、日本語環境での Ambiguous（曖昧幅）文字のカラム数切り替え（[`AmbiguousWidth`](./types/AmbiguousWidth.md)）にも対応します。

* **名前空間：** `dotrs::System::Text::{char_width, char_width_cjk, char_width_with, display_width, display_width_cjk, display_width_with, truncate_by_width}`
* **対応する .NET 11 型：** なし（`dotrs` 独自拡張）
* **必要な Cargo Feature：** なし（常時有効）

> [!NOTE]
> **.NET 11 からの仕様変更・相違点**
> * **UAX #11 機械生成テーブルによる二分探索：** ゼロ幅文字（368 区間）・全角文字（123 区間）・曖昧幅文字（176 区間）の定義済みテーブルを二分探索し、ASCII 印字文字・制御文字・半角カタカナには高速パスを用いて $O(\log N)$〜$O(1)$ でカラム幅を算出します。
> * **曖昧幅（Ambiguous）の明示制御：** `○`, `☆`, `Ω`, `①`, `─` 等の East Asian Width `A` 文字を 1 カラムとする通常系（`char_width` / `display_width`）と、2 カラムとする CJK レガシー端末向け（`char_width_cjk` / `display_width_cjk`）、および [`AmbiguousWidth`](./types/AmbiguousWidth.md) を引数で切り替える `*_with` 版を提供します。
> * **結合文字・異体字セレクタを分断しないゼロコピー切り詰め：** `truncate_by_width` は元の `&str` に対するスライスをコピーなしで返し、全角文字の途中分断や既に出力した基底文字の直後の結合文字・IVS の切り離しを防ぎます。

---

## 関連型

* [`AmbiguousWidth`](./types/AmbiguousWidth.md) — 曖昧幅文字を 1 カラム（`Narrow`）または 2 カラム（`Wide`）のどちらで扱うかを指定する列挙型

---

## メソッド一覧

| 関数 | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `char_width` | なし | `usize` | 1 文字の表示幅を既定（`Narrow`）で返却 | [例](../../examples/System.Text/DisplayWidth.md#char_width) |
| `char_width_cjk` | なし | `usize` | 1 文字の表示幅を CJK（`Wide`）で返却 | [例](../../examples/System.Text/DisplayWidth.md#char_width_cjk) |
| `char_width_with` | なし | `usize` | 1 文字の表示幅を `AmbiguousWidth` 指定で返却 | [例](../../examples/System.Text/DisplayWidth.md#char_width_with) |
| `display_width` | なし | `usize` | 文字列の表示幅を既定（`Narrow`）で計算 | [例](../../examples/System.Text/DisplayWidth.md#display_width) |
| `display_width_cjk` | なし | `usize` | 文字列の表示幅を CJK（`Wide`）で計算 | [例](../../examples/System.Text/DisplayWidth.md#display_width_cjk) |
| `display_width_with` | なし | `usize` | 文字列の表示幅を `AmbiguousWidth` 指定で計算 | [例](../../examples/System.Text/DisplayWidth.md#display_width_with) |
| `truncate_by_width` | なし | `&str` | 指定カラム数以下に収まる最大の UTF-8 スライスを返却 | [例](../../examples/System.Text/DisplayWidth.md#truncate_by_width) |

---

## メソッド詳細

### char_width

[コード例を見る](../../examples/System.Text/DisplayWidth.md#char_width)

```rust
pub fn char_width(ch: char) -> usize
```

1 文字 `ch` の端末表示幅（`0`, `1`, または `2` カラム）を既定設定（`AmbiguousWidth::Narrow`）で返します。

* **引数：**
  * `ch: char` — 対象の Unicode スカラー値
* **戻り値：** カラム数（`0` / `1` / `2`）
* **境界挙動：**
  * ASCII 印字文字（`0x20..=0x7E`）および半角カタカナ（`U+FF61..=U+FF9F`）は `1`。
  * C0 / DEL / C1 制御文字（`0x00..=0x1F`, `0x7F..=0x9F`）、結合文字（`\u{0301}`, `\u{3099}`, `\u{309A}`）、ゼロ幅スペース（`\u{200B}`）、異体字セレクタ（`\u{FE0F}`, `\u{E0100}`）、BOM（`\u{FEFF}`）は `0`。
  * ひらがな・全角カタカナ・漢字・全角英数・絵文字等は `2`。
  * `○` / `☆` / `Ω` / `①` / `─` 等の Ambiguous 文字は `1`。

### char_width_cjk

[コード例を見る](../../examples/System.Text/DisplayWidth.md#char_width_cjk)

```rust
pub fn char_width_cjk(ch: char) -> usize
```

1 文字 `ch` の端末表示幅を CJK 環境向け設定（`AmbiguousWidth::Wide`）で返します。Ambiguous（曖昧幅）文字が `2` カラムとして評価されます。

* **引数：**
  * `ch: char` — 対象の Unicode スカラー値
* **戻り値：** カラム数（`0` / `1` / `2`）

### char_width_with

[コード例を見る](../../examples/System.Text/DisplayWidth.md#char_width_with)

```rust
pub fn char_width_with(ch: char, ambiguous: AmbiguousWidth) -> usize
```

1 文字 `ch` の端末表示幅を [`AmbiguousWidth`](./types/AmbiguousWidth.md) の指定に従って返します。

* **引数：**
  * `ch: char` — 対象の Unicode スカラー値
  * `ambiguous: AmbiguousWidth` — 曖昧幅文字の扱い（`Narrow` = `1`、`Wide` = `2`）
* **戻り値：** カラム数（`0` / `1` / `2`）

### display_width

[コード例を見る](../../examples/System.Text/DisplayWidth.md#display_width)

```rust
pub fn display_width(text: &str) -> usize
```

文字列 `text` 全体の表示幅を既定設定（`AmbiguousWidth::Narrow`）で合算します。

* **引数：**
  * `text: &str` — 対象の UTF-8 文字列
* **戻り値：** 合計表示カラム数（オーバーフロー時は `usize::MAX` に飽和）

### display_width_cjk

[コード例を見る](../../examples/System.Text/DisplayWidth.md#display_width_cjk)

```rust
pub fn display_width_cjk(text: &str) -> usize
```

文字列 `text` 全体の表示幅を CJK 環境向け設定（`AmbiguousWidth::Wide`）で合算します。

* **引数：**
  * `text: &str` — 対象の UTF-8 文字列
* **戻り値：** 合計表示カラム数

### display_width_with

[コード例を見る](../../examples/System.Text/DisplayWidth.md#display_width_with)

```rust
pub fn display_width_with(text: &str, ambiguous: AmbiguousWidth) -> usize
```

文字列 `text` に含まれる全 `char` の表示幅を [`AmbiguousWidth`](./types/AmbiguousWidth.md) の指定に従って `saturating_add` で合算します。

* **引数：**
  * `text: &str` — 対象の UTF-8 文字列
  * `ambiguous: AmbiguousWidth` — 曖昧幅文字の扱い
* **戻り値：** 合計表示カラム数

### truncate_by_width

[コード例を見る](../../examples/System.Text/DisplayWidth.md#truncate_by_width)

```rust
pub fn truncate_by_width(text: &str, max_columns: usize, ambiguous: AmbiguousWidth) -> &str
```

表示幅の合計が `max_columns` 以下となる最大の先頭 UTF-8 スライスを返します。全角文字（2 カラム）が残り 1 カラムに収まらない場合はその手前で打ち切り、既に出力された基底文字の直後に続く結合文字（`\u{3099}` 等）や異体字セレクタ（`\u{E0100}` 等）は幅 `0` であるため切り離さずにスライスへ含めます。

* **引数：**
  * `text: &str` — 切り詰め対象の UTF-8 文字列
  * `max_columns: usize` — 許容する最大表示カラム数
  * `ambiguous: AmbiguousWidth` — 曖昧幅文字の扱い
* **戻り値：** `text` の先頭から `max_columns` 以下に収まる `&str` スライス
* **境界挙動：**
  * `max_columns == 0` または `text.is_empty()` の場合は常に `""` を返します（先頭が幅 `0` の結合文字であっても `max_columns == 0` なら `""`）。
  * 先頭文字の幅が `max_columns` を超える場合（例：`truncate_by_width("あいう", 1, AmbiguousWidth::Narrow)`）は `""` を返します。
  * `text` 全体の表示幅が `max_columns` 以下の場合は `text` 全体をそのまま返します。
