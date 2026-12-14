[仕様トップ](../index.md) > System.Text.RegularExpressions ｜ [この名前空間のコード例一覧へ](../../examples/System.Text.RegularExpressions/index.md)

# System.Text.RegularExpressions

`dotrs::System::Text::RegularExpressions` は、外部クレート依存ゼロ・`#![no_std]` + `alloc`・`#![forbid(unsafe_code)]` 環境で動作する Pure Safe Rust の正規表現エンジンを提供する名前空間です。バックトラッキングを使用しない Thompson NFA + 非再帰 PikeVM により、悪意ある入力や複雑な量指定子に対しても線形時間実行（ReDoS 耐性）とスタック安全性を保証します。

* **必要な Cargo Feature：** `regex`（既定で有効）
* **prelude 再公開：** `use dotrs::prelude::*;` により `Regex`, `RegexError`, `RegexMatch`, `RegexOptions` がインポートされます（`Group`, `ValueMatch`, `ValueMatches`, `RegexMatches`, `RegexErrorKind` は `dotrs::System::Text::RegularExpressions::*` から参照してください）。

## 収録型・機能一覧

| 主役型 / 機能 | Rust パス | 対応する .NET 11 型 | 必要な Feature | 概要 |
| :--- | :--- | :--- | :--- | :--- |
| [Regex](./Regex.md) | `dotrs::System::Text::RegularExpressions::Regex` | `System.Text.RegularExpressions.Regex` | `regex` | Thompson NFA / 非再帰 PikeVM によるコンパイル済み正規表現。検索・キャプチャ・置換・分割・エスケープ/復元を提供 |

> [!NOTE]
> **補助型について**
> * 動作フラグ（`RegexOptions`）、一致結果とイテレータ（`RegexMatch` / `RegexMatches`, `Group`, `ValueMatch` / `ValueMatches`）、コンパイル時および復元時エラー（`RegexError` / `RegexErrorKind`）は、[Regex](./Regex.md) ページ内の各リンク先（`types/`）に整理されています。
