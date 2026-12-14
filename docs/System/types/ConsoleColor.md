[仕様トップ](../../index.md) > [System](../index.md) > ConsoleColor ｜ [この型のコード例一覧へ](../../../examples/System/types/ConsoleColor.md)

# ConsoleColor

コンソール出力の前景色（文字色）および背景色を指定するための ANSI / VT カラー列挙型です。標準 16 色に加え、既定色リセット（`Default`）・256 色パレット（`Ansi256(u8)`）・24-bit TrueColor（`Rgb(u8, u8, u8)`）をサポートします。

* **名前空間：** `dotrs::System::ConsoleColor`（`dotrs::prelude::ConsoleColor` でも再公開）
* **対応する .NET 11 型：** `System.ConsoleColor`
* **必要な Cargo Feature：** なし（常時有効）

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点**
> * **列挙子命名と拡張色空間：** `.NET 11` の `System.ConsoleColor` は `DarkBlue` / `DarkRed` のような 16 個の固定整数列挙値のみですが、`dotrs` では ANSI SGR に即した `Default` / `Black`〜`White` / `BrightBlack`〜`BrightWhite` に加え、256 色パレット `Ansi256(u8)` と 24-bit フルカラー `Rgb(u8, u8, u8)` をペイロード付き列挙型として統合しています。
> * **ANSI SGR シーケンス出力：** [`Console::set_foreground_color`](../Console.md#set_foreground_color) や [`Console::set_background_color`](../Console.md#set_background_color) に渡して使用するほか、`write_fg_ansi` / `write_bg_ansi` で任意の `String` バッファへ直接 SGR シーケンスを書き出せます。

---

## バリアント一覧

| バリアント | 前景色 ANSI SGR | 背景色 ANSI SGR | 説明 |
| :--- | :--- | :--- | :--- |
| `Default` | `\x1b[39m` | `\x1b[49m` | 端末既定の色に戻す（`#[default]` 指定） |
| `Black` | `\x1b[30m` | `\x1b[40m` | 黒（通常色 0） |
| `Red` | `\x1b[31m` | `\x1b[41m` | 赤（通常色 1） |
| `Green` | `\x1b[32m` | `\x1b[42m` | 緑（通常色 2） |
| `Yellow` | `\x1b[33m` | `\x1b[43m` | 黄（通常色 3） |
| `Blue` | `\x1b[34m` | `\x1b[44m` | 青（通常色 4） |
| `Magenta` | `\x1b[35m` | `\x1b[45m` | マゼンタ（通常色 5） |
| `Cyan` | `\x1b[36m` | `\x1b[46m` | シアン（通常色 6） |
| `White` | `\x1b[37m` | `\x1b[47m` | 白（通常色 7） |
| `BrightBlack` | `\x1b[90m` | `\x1b[100m` | 明るい黒 / 灰色（高輝度色 0） |
| `BrightRed` | `\x1b[91m` | `\x1b[101m` | 明るい赤（高輝度色 1） |
| `BrightGreen` | `\x1b[92m` | `\x1b[102m` | 明るい緑（高輝度色 2） |
| `BrightYellow` | `\x1b[93m` | `\x1b[103m` | 明るい黄（高輝度色 3） |
| `BrightBlue` | `\x1b[94m` | `\x1b[104m` | 明るい青（高輝度色 4） |
| `BrightMagenta` | `\x1b[95m` | `\x1b[105m` | 明るいマゼンタ（高輝度色 5） |
| `BrightCyan` | `\x1b[96m` | `\x1b[106m` | 明るいシアン（高輝度色 6） |
| `BrightWhite` | `\x1b[97m` | `\x1b[107m` | 明るい白（高輝度色 7） |
| `Ansi256(u8)` | `\x1b[38;5;{n}m` | `\x1b[48;5;{n}m` | xterm 256 色インデックス `0..=255` |
| `Rgb(u8, u8, u8)` | `\x1b[38;2;{r};{g};{b}m` | `\x1b[48;2;{r};{g};{b}m` | 24-bit TrueColor `(r, g, b)` |

---

## トレイト実装

| トレイト | 振る舞い |
| :--- | :--- |
| `Clone`, `Copy` | 値コピーとして軽量に複製 |
| `Default` | `ConsoleColor::Default` を返す |
| `PartialEq`, `Eq`, `Hash` | バリアントと色成分の一致で比較・ハッシュ化 |
| `core::fmt::Debug` | バリアント名および色成分を出力 |

---

## メソッド一覧

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `write_fg_ansi(self, out)` | 独自拡張 | `()` | 前景色用 ANSI SGR シーケンスを文字列へ追記 | [例](../../../examples/System/types/ConsoleColor.md#write_fg_ansi) |
| `write_bg_ansi(self, out)` | 独自拡張 | `()` | 背景色用 ANSI SGR シーケンスを文字列へ追記 | [例](../../../examples/System/types/ConsoleColor.md#write_bg_ansi) |

---

## メソッド詳細

### write_fg_ansi

[コード例を見る](../../../examples/System/types/ConsoleColor.md#write_fg_ansi)

```rust
pub fn write_fg_ansi(self, out: &mut String)
```

指定された前景色に対応する ANSI SGR エスケープシーケンスを `out` の末尾に追記します。[`Console::set_foreground_color`](../Console.md#set_foreground_color) の内部でも使用されます。

* **引数：**
  * `self` — 出力する前景色
  * `out: &mut String` — SGR シーケンスを追記する文字列バッファ
* **戻り値：** なし
* **境界挙動：** すべてのバリアント（`Ansi256(0..=255)` および `Rgb(0..=255, 0..=255, 0..=255)`）でパニックせず確定した ANSI SGR 文字列を追記します。

### write_bg_ansi

[コード例を見る](../../../examples/System/types/ConsoleColor.md#write_bg_ansi)

```rust
pub fn write_bg_ansi(self, out: &mut String)
```

指定された背景色に対応する ANSI SGR エスケープシーケンスを `out` の末尾に追記します。[`Console::set_background_color`](../Console.md#set_background_color) の内部でも使用されます。

* **引数：**
  * `self` — 出力する背景色
  * `out: &mut String` — SGR シーケンスを追記する文字列バッファ
* **戻り値：** なし
* **境界挙動：** すべてのバリアントでパニックせず確定した ANSI SGR 文字列を追記します。
