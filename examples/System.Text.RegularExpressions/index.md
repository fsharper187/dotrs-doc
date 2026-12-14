[サンプル集トップ](../index.md) > System.Text.RegularExpressions ｜ [仕様リファレンスへ戻る](../../docs/System.Text.RegularExpressions/index.md)

# System.Text.RegularExpressions コード例一覧

`dotrs::System::Text::RegularExpressions` 名前空間の主役型 `Regex` および補助型に対応するコンパイル可能な Panic-Free コード例ページ一覧です（`feature = "regex"`）。

| 主役型 / 機能 | コード例 | 仕様リファレンス | 主な収録内容 |
| :--- | :--- | :--- | :--- |
| `Regex` | [Regex](./Regex.md) | [仕様](../../docs/System.Text.RegularExpressions/Regex.md) | コンパイル、一致判定・件数計測、軽量/キャプチャ反復、テンプレート/クロージャ置換、分割、`escape` / `unescape` |

## 補助型のコード例

* [`RegexOptions`](./types/RegexOptions.md) — `IGNORE_CASE`・`MULTILINE`・`SINGLELINE`・`IGNORE_PATTERN_WHITESPACE`・`EXPLICIT_CAPTURE` のビット演算
* [`RegexMatch` / `RegexMatches`](./types/RegexMatch.md) — 一致位置・文字列・番号/名前付きグループ参照および連続一致の反復
* [`Group`](./types/Group.md) — キャプチャ成否・UTF-8 バイト位置・長さ・グループ名の取得
* [`ValueMatch` / `ValueMatches`](./types/ValueMatch.md) — キャプチャなしのゼロアロケーション軽量一致結果と反復
* [`RegexError` / `RegexErrorKind`](./types/RegexError.md) — 全 14 種の構文エラー分類・バイト位置・メッセージの検査
