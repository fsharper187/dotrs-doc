[仕様トップ](../../index.md) > [System.Text.RegularExpressions](../index.md) > RegexError ｜ [この型のコード例一覧へ](../../../examples/System.Text.RegularExpressions/types/RegexError.md)

# RegexError (`RegexError`, `RegexErrorKind`)

[`Regex::create`](../Regex.md#create)・[`Regex::create_with_options`](../Regex.md#create_with_options)・[`Regex::unescape`](../Regex.md#unescape) で発生する構文解析・コンパイル・制限超過・復元エラーを表す構造体 [`RegexError`](#regexerror) と、全 14 種の原因分類を表す列挙型 [`RegexErrorKind`](#regexerrorkind) です。

* **名前空間：** `dotrs::System::Text::RegularExpressions`（`RegexError` は `dotrs::prelude::RegexError` でも再公開）
* **対応する .NET 11 型：** `System.Text.RegularExpressions.RegexParseException` / `RegexParseError`
* **必要な Cargo Feature：** `regex`（既定で有効）

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点**
> * **コンパイル時/復元時エラーの `Result` 返却：** .NET のように例外を送出せず、構造化された `RegexError` を `Err` で返します。検索実行時のタイムアウトやバックトラック例外はありません。
> * **UTF-8 バイト位置報告：** `offset()` はエラー発生箇所の UTF-8 バイトオフセットを返します（コンパイル時のNFA制限超過など、パターン全体の問題の場合は `0` になることがあります）。
> * **ヒープ確保なしの静的説明メッセージ：** `message()` は `&'static str` を返し、追加アロケーションなしで理由を参照できます。

---

## 型定義一覧

### `RegexError`

```rust
#[derive(Clone, Debug, PartialEq, Eq)]
pub struct RegexError { /* 内部フィールド非公開 */ }
```

* **導出トレイト：** `Clone`, `Debug`, `PartialEq`, `Eq`
* **トレイト実装：**
  * `impl core::fmt::Display for RegexError` — `"正規表現エラー (位置 {offset}): {message}"` 形式で出力します。
  * `impl core::error::Error for RegexError`

### `RegexErrorKind`

```rust
#[derive(Clone, Copy, Debug, PartialEq, Eq)]
pub enum RegexErrorKind {
    EmptyGroupName,
    InvalidGroupName,
    DuplicateGroupName,
    UnclosedParenthesis,
    UnmatchedClosingParenthesis,
    UnclosedCharClass,
    InvalidCharRange,
    InvalidEscape,
    InvalidHexEscape,
    InvalidQuantifier,
    QuantifierTargetMissing,
    NestingTooDeep,
    PatternTooLarge,
    UnsupportedFeature,
}
```

* **導出トレイト：** `Clone`, `Copy`, `Debug`, `PartialEq`, `Eq`

#### バリアント一覧

| バリアント | 発生条件 |
| :--- | :--- |
| `EmptyGroupName` | 名前付きグループ `(?<>...)` のグループ名が空だった |
| `InvalidGroupName` | `(?<name` の `>` が閉じていない、先頭が数字等、または英数字・`_` 以外の文字がグループ名に含まれていた |
| `DuplicateGroupName` | 同一パターン内で同じ名前付きグループ名が重複定義された |
| `UnclosedParenthesis` | 開き括弧 `(`・`(?`・インラインフラググループに対応する閉じ括弧 `)` がない |
| `UnmatchedClosingParenthesis` | 対応する開き括弧 `(` のない閉じ括弧 `)` が現れた |
| `UnclosedCharClass` | 文字クラス `[...]`（`[]`・`[^]` 等を含む）が `]` で閉じられていない |
| `InvalidCharRange` | 文字クラス範囲 `[start-end]` で `start > end` になった、または略記クラス（`\d` 等）を範囲端点に使用した |
| `InvalidEscape` | 末尾の単独 `\`、未定義の英数字エスケープ（`\q` 等）、または文字クラス内のアンカーエスケープが指定された |
| `InvalidHexEscape` | `\xHH`・`\uHHHH`・`\u{...}` の桁数不足、不正 16 進文字、空 `\u{}`、7 桁以上、サロゲートや範囲外の Unicode スカラー値が指定された |
| `InvalidQuantifier` | 量指定子の連続（`a**`, `a*??` 等）、不正な `{n,m}` 構文、または `min > max` が指定された |
| `QuantifierTargetMissing` | 先頭・選択直後・アンカー直後・インラインフラグ直後など量指定できる式がない位置に `*`, `+`, `?`, `{n,m}` が現れた |
| `NestingTooDeep` | 括弧グループのネスト深さが上限（`128`）を超えた |
| `PatternTooLarge` | 量指定子の上限（`1,000`）超過、NFA 状態数上限（`16,384`）超過、またはコンパイル展開ステップ上限（`65,536`）超過 |
| `UnsupportedFeature` | 後方参照（`\1`..`\9`, `\k<...>`）、先読み/後読み、アトミックグループ、Unicode プロパティ（`\p{...}`, `\P{...}`）、未対応インラインフラグ等が指定された |

---

## メソッド一覧 (`RegexError`)

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `new` | 独自拡張 | `Self` | 分類・バイト位置・メッセージを指定して `RegexError` を生成します（`const fn`） | [例](../../../examples/System.Text.RegularExpressions/types/RegexError.md#regexerror_new) |
| `kind` | `RegexParseException.Error` | `RegexErrorKind` | エラー分類を返します（`const fn`） | [例](../../../examples/System.Text.RegularExpressions/types/RegexError.md#regexerror_kind) |
| `offset` | `RegexParseException.Offset` | `usize` | エラー発生位置（UTF-8 バイト位置）を返します（`const fn`） | [例](../../../examples/System.Text.RegularExpressions/types/RegexError.md#regexerror_offset) |
| `message` | `Exception.Message` | `&'static str` | 日本語の静的エラーメッセージを返します（`const fn`） | [例](../../../examples/System.Text.RegularExpressions/types/RegexError.md#regexerror_message) |

## メソッド詳細 (`RegexError`)

### regexerror_new
[コード例を見る](../../../examples/System.Text.RegularExpressions/types/RegexError.md#regexerror_new)

```rust
pub const fn new(kind: RegexErrorKind, offset: usize, message: &'static str) -> Self
```

エラー分類・発生 UTF-8 バイト位置・静的メッセージを指定して `RegexError` を生成します。

* **引数：**
  * `kind: RegexErrorKind` — エラー分類
  * `offset: usize` — 入力文字列内の発生 UTF-8 バイト位置
  * `message: &'static str` — 日本語説明メッセージ
* **戻り値：** 新しい `RegexError`

### regexerror_kind
[コード例を見る](../../../examples/System.Text.RegularExpressions/types/RegexError.md#regexerror_kind)

```rust
pub const fn kind(&self) -> RegexErrorKind
```

エラーの原因分類 [`RegexErrorKind`](#regexerrorkind) を返します。

* **引数：** なし
* **戻り値：** `RegexErrorKind`

### regexerror_offset
[コード例を見る](../../../examples/System.Text.RegularExpressions/types/RegexError.md#regexerror_offset)

```rust
pub const fn offset(&self) -> usize
```

エラーが検出された入力パターンまたはエスケープ文字列内の UTF-8 バイトオフセットを返します。

* **引数：** なし
* **戻り値：** 0 始まりのバイト位置

### regexerror_message
[コード例を見る](../../../examples/System.Text.RegularExpressions/types/RegexError.md#regexerror_message)

```rust
pub const fn message(&self) -> &'static str
```

エラー理由を示す日本語の説明メッセージを返します。

* **引数：** なし
* **戻り値：** `&'static str`
