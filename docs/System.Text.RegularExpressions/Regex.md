[仕様トップ](../index.md) > [System.Text.RegularExpressions](./index.md) > Regex ｜ [このクラスのコード例一覧へ](../../examples/System.Text.RegularExpressions/Regex.md)

# Regex

Pure Safe Rust・Thompson NFA / 非再帰 PikeVM により線形時間実行を保証するコンパイル済み正規表現エンジンです。`Arc` ベースでプログラムとグループ名を共有し、内部に `Mutex` 保護の再利用可能な実行スクラッチプール（最大 8 スロット）を保持しているため、1 つの `Regex` インスタンスを複数スレッドから安全に共有して並列検索できます。

* **名前空間：** `dotrs::System::Text::RegularExpressions`（`dotrs::prelude::Regex` でも再公開）
* **対応する .NET 11 型：** `System.Text.RegularExpressions.Regex`
* **必要な Cargo Feature：** `regex`（既定で有効）
* **実装トレイト：** `Clone`（プログラムとパターンを `Arc` 共有し新しい空スクラッチプールを作成）、`Debug`

```rust
pub struct Regex { /* 内部フィールド非公開 */ }
```

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点**
> * **例外なし・`Result<Regex, RegexError>` でコンパイル：** `create` / `create_with_options` および `unescape` は不正構文時にパニックや例外を起こさず [`RegexError`](./types/RegexError.md) を返します。また、検索系メソッド（`is_match`・`match_first`・`matches` 等）は実行時タイムアウトや再帰深さ例外を一切発生させません。
> * **ReDoS 完全耐性と安全上限：** `(a+)+b` や `(a|aa)*b` のようなバックトラッキング爆発パターンでも、入力長に比例する線形時間で終了します。コンパイル時 DoS 防御として括弧ネスト最大 128、単一量指定子最大 1,000、NFA 命令最大 16,384、コンパイル展開ステップ最大 65,536 の上限を設けています。
> * **UTF-8 バイト位置と char 単位マッチング：** すべての `index` / `start` / `length` / `end` は UTF-16 文字単位ではなく **UTF-8 バイトオフセット**です。文字クラス（`[あ-ん]`, `[一-龠]`, `[^0-9]` 等）は Unicode スカラー値（`char`）単位で照合します。
> * **ASCII 限定ルール：** `IGNORE_CASE`（`(?i)`）は ASCII 英字（`A-Z` / `a-z`）のみ大文字・小文字を同一視します。短縮記法 `\d`・`\w`・`\s`（および否定 `\D`・`\W`・`\S`）と単語境界 `\b`・`\B` も ASCII 文字集合（`0-9`, `A-Za-z0-9_`, `\t`..`\r`・`' '`）基準で判定されます。
> * **非対応構文：** 後方参照（`\1`..`\9`, `\k<name>`）、先読み/後読み（`(?=...)`, `(?!...)`, `(?<=...)`, `(?<!...)`）、アトミックグループ（`(?>...)`）、Unicode プロパティ（`\p{...}`, `\P{...}`）は線形時間モデル外のためコンパイル時に [`RegexErrorKind::UnsupportedFeature`](./types/RegexError.md) となります。
> * **静的インスタンスメソッドとの分離：** .NET の静的ヘルパー（`Regex.IsMatch(input, pattern)` 等）は設けず、明示的にコンパイル済みの `Regex` を生成して呼び出す設計です。`escape` と `unescape` のみ関連関数として提供します。

## サポートされる構文と置換テンプレート

### 正規表現パターン構文

| 分類 | 対応構文 | 備考 |
| :--- | :--- | :--- |
| リテラル・メタ文字 | 文字、`\.`, `\\`, `\n`, `\r`, `\t`, `\0`, `\a`, `\f`, `\v`, `\e`, `\xHH`, `\uHHHH`, `\u{H..HHHHHH}` | `\u{...}` は 1〜6 桁の有効な Unicode スカラー値 |
| 文字クラス・短縮記法 | `.`、`[abc]`、`[a-z]`、`[^...]`、`[あ-ん]`、`\d`, `\D`, `\w`, `\W`, `\s`, `\S` | 先頭の `]` / `^]` / `-` はリテラル扱い。クラス内 `\b` は BS (`0x08`) |
| アンカー | `^`, `$`, `\A`, `\z`, `\b`, `\B` | `MULTILINE` 時は `^`・`$` が行頭/行末（`\r\n` と `\n`）に一致 |
| 選択・量指定子 | `a\|b`, `*`, `+`, `?`, `{n}`, `{n,}`, `{n,m}` と各非貪欲版 `*?`, `+?`, `??`, `{n,m}?` | 単一量指定子の繰り返し上限は 1,000 |
| グループ・フラグ | `(expr)`, `(?:expr)`, `(?<name>expr)`, `(?imsxn-imsxn)`, `(?imsxn-imsxn:expr)` | グループ名は ASCII 英字または `_` 開始、2 文字目以降は英数字・`_` |

### 置換テンプレート記法（`replace` / `replace_count`）

| 記号 | 展開内容 | 備考 |
| :--- | :--- | :--- |
| `$$` | リテラルの `$` | — |
| `$&` / `$0` | 一致した部分文字列全体 | — |
| `$n` / `$nn` | グループ番号 `n`（1〜2 桁）の一致文字列 | 2 桁の数値が総グループ数以上なら先頭 1 桁のグループ＋2 桁目文字として解釈 |
| `${n}` | グループ番号 `n`（任意桁）の一致文字列 | 該当グループ未一致時は空文字列 |
| `${name}` | 名前付きグループ `name` の一致文字列 | 未知の名前や未一致時は空文字列 |
| `` $` `` | 入力文字列の一致開始位置より前の部分 | — |
| `$'` | 入力文字列の一致終了位置より後の部分 | — |
| `$_` | 入力文字列全体 | — |

## メソッド一覧

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `create` | `new Regex(String)` | `Result<Self, RegexError>` | 既定オプションで正規表現をコンパイルします | [例](../../examples/System.Text.RegularExpressions/Regex.md#create) |
| `create_with_options` | `new Regex(String, RegexOptions)` | `Result<Self, RegexError>` | オプションを指定して正規表現をコンパイルします | [例](../../examples/System.Text.RegularExpressions/Regex.md#create_with_options) |
| `pattern` | `Regex.ToString()` | `&str` | 生成元のパターン文字列を返します | [例](../../examples/System.Text.RegularExpressions/Regex.md#pattern) |
| `options` | `Regex.Options` | [`RegexOptions`](./types/RegexOptions.md) | 生成時に指定されたオプションを返します（`const fn`） | [例](../../examples/System.Text.RegularExpressions/Regex.md#options) |
| `group_names` | `Regex.GetGroupNames()` | `&[String]` | `"0"` を先頭とする全キャプチャグループ名一覧を返します | [例](../../examples/System.Text.RegularExpressions/Regex.md#group_names) |
| `group_index` | `Regex.GroupNumberFromName(String)` | `Option<usize>` | グループ名に対応するグループ番号を返します | [例](../../examples/System.Text.RegularExpressions/Regex.md#group_index) |
| `is_match` | `Regex.IsMatch(String)` | `bool` | 入力文字列内に一致する箇所が存在するかを判定します | [例](../../examples/System.Text.RegularExpressions/Regex.md#is_match) |
| `count` | `Regex.Count(String)` | `usize` | 重複しない一致件数を返します | [例](../../examples/System.Text.RegularExpressions/Regex.md#count) |
| `enumerate_matches` | `Regex.EnumerateMatches(ReadOnlySpan<char>)` | [`ValueMatches<'r, 't>`](./types/ValueMatch.md) | キャプチャ追跡なしの軽量一致イテレータを返します | [例](../../examples/System.Text.RegularExpressions/Regex.md#enumerate_matches) |
| `match_first` | `Regex.Match(String)` | `Option<RegexMatch<'t>>` | 最初の一致と全キャプチャグループを取得します | [例](../../examples/System.Text.RegularExpressions/Regex.md#match_first) |
| `matches` | `Regex.Matches(String)` | [`RegexMatches<'r, 't>`](./types/RegexMatch.md) | 重複しない全一致（キャプチャ付き）イテレータを返します | [例](../../examples/System.Text.RegularExpressions/Regex.md#matches) |
| `replace` | `Regex.Replace(String, String)` | `String` | すべての一致を置換テンプレート文字列で置換します | [例](../../examples/System.Text.RegularExpressions/Regex.md#replace) |
| `replace_count` | `Regex.Replace(String, String, Int32)` | `String` | 先頭から最大 `max_replacements` 件を置換します | [例](../../examples/System.Text.RegularExpressions/Regex.md#replace_count) |
| `replace_with` | `Regex.Replace(String, MatchEvaluator)` | `String` | すべての一致をクロージャの戻り値で置換します | [例](../../examples/System.Text.RegularExpressions/Regex.md#replace_with) |
| `split` | `Regex.Split(String)` | `Vec<&'t str>` | パターン一致箇所を区切りとして入力を分割します | [例](../../examples/System.Text.RegularExpressions/Regex.md#split) |
| `split_count` | `Regex.Split(String, Int32)` | `Vec<&'t str>` | 最大 `max_parts` 個の部分文字列へ分割します | [例](../../examples/System.Text.RegularExpressions/Regex.md#split_count) |
| `escape` | `Regex.Escape(String)` | `String` | メタ文字と空白類をバックスラッシュでエスケープします | [例](../../examples/System.Text.RegularExpressions/Regex.md#escape) |
| `unescape` | `Regex.Unescape(String)` | `Result<String, RegexError>` | エスケープ済み文字列を元の文字列へ復元します | [例](../../examples/System.Text.RegularExpressions/Regex.md#unescape) |

## メソッド詳細

### create
[コード例を見る](../../examples/System.Text.RegularExpressions/Regex.md#create)

```rust
pub fn create(pattern: &str) -> Result<Self, RegexError>
```

既定のオプション [`RegexOptions::NONE`](./types/RegexOptions.md#定数一覧) で正規表現パターンを解析し、NFA プログラムと先頭プリフィルタをコンパイルして `Regex` を生成します。

* **引数：**
  * `pattern: &str` — 正規表現パターン文字列（空文字列 `""` も有効で、各文字境界にゼロ長一致します）
* **戻り値：** コンパイル済み `Ok(Regex)`
* **エラー条件：**
  * 構文不正・非対応構文・制限超過がある場合に [`RegexError`](./types/RegexError.md) を返します。

### create_with_options
[コード例を見る](../../examples/System.Text.RegularExpressions/Regex.md#create_with_options)

```rust
pub fn create_with_options(pattern: &str, options: RegexOptions) -> Result<Self, RegexError>
```

[`RegexOptions`](./types/RegexOptions.md) を指定して正規表現パターンを解析・コンパイルします。

* **引数：**
  * `pattern: &str` — 正規表現パターン文字列
  * `options: RegexOptions` — 初期適用する動作オプションのビットフラグ
* **戻り値：** コンパイル済み `Ok(Regex)`
* **エラー条件：**
  * `create` と同じく、不正な構文や上限超過（ネスト深さ > 128、量指定子 > 1,000、NFA 状態数 > 16,384、展開ステップ > 65,536 等）時に [`RegexError`](./types/RegexError.md) を返します。

### pattern
[コード例を見る](../../examples/System.Text.RegularExpressions/Regex.md#pattern)

```rust
pub fn pattern(&self) -> &str
```

コンパイル時に渡された元の正規表現パターン文字列への参照を返します。

* **引数：** なし
* **戻り値：** パターン文字列スライス

### options
[コード例を見る](../../examples/System.Text.RegularExpressions/Regex.md#options)

```rust
pub const fn options(&self) -> RegexOptions
```

`create_with_options` 等でインスタンス生成時に指定された [`RegexOptions`](./types/RegexOptions.md) を返します（パターン内のインラインフラグによる動的変化は含みません）。

* **引数：** なし
* **戻り値：** 生成時の `RegexOptions`

### group_names
[コード例を見る](../../examples/System.Text.RegularExpressions/Regex.md#group_names)

```rust
pub fn group_names(&self) -> &[String]
```

グループ番号順に並んだキャプチャグループ名一覧を返します。要素 0 は常に全体一致を表す `"0"` であり、無名キャプチャグループ `(expr)` には 1 始まりの文字列番号（`"1"`, `"2"`, ...）が割り当てられます。

* **引数：** なし
* **戻り値：** グループ名スライス（要素数 1 以上）

### group_index
[コード例を見る](../../examples/System.Text.RegularExpressions/Regex.md#group_index)

```rust
pub fn group_index(&self, name: &str) -> Option<usize>
```

グループ名（`"0"` や無名グループ番号文字列 `"1"` も含む）に対応する 0 始まりのグループ番号を返します。

* **引数：**
  * `name: &str` — 検索するグループ名
* **戻り値：** 存在する場合は `Some(usize)`、存在しない場合は `None`

### is_match
[コード例を見る](../../examples/System.Text.RegularExpressions/Regex.md#is_match)

```rust
pub fn is_match(&self, input: &str) -> bool
```

`input` 内にパターンと一致する箇所が 1 つでも存在するかを判定します。キャプチャスロット追跡や終端探索を行わず、最初の一致が成立した時点で即座に `true` を返すため高速です。

* **引数：**
  * `input: &str` — 検索対象の入力文字列
* **戻り値：** 一致が存在すれば `true`、存在しなければ `false`

### count
[コード例を見る](../../examples/System.Text.RegularExpressions/Regex.md#count)

```rust
pub fn count(&self, input: &str) -> usize
```

`input` 内の重複しない一致件数を数えます。内部では `enumerate_matches(input).count()` を使用するためキャプチャグループ構築コストがかかりません。

* **引数：**
  * `input: &str` — 検索対象の入力文字列
* **戻り値：** 一致件数（空パターン `""` で文字数 $N$ の文字列を検索した場合は $N + 1$ を返します）

### enumerate_matches
[コード例を見る](../../examples/System.Text.RegularExpressions/Regex.md#enumerate_matches)

```rust
pub fn enumerate_matches<'r, 't>(&'r self, input: &'t str) -> ValueMatches<'r, 't>
```

キャプチャグループの割り当てを行わずに、一致した全体範囲（開始バイト位置・バイト長・部分文字列スライス [`ValueMatch`](./types/ValueMatch.md)）のみを順次生成する軽量イテレータを返します。

* **引数：**
  * `input: &'t str` — 検索対象の入力文字列
* **戻り値：** [`ValueMatches<'r, 't>`](./types/ValueMatch.md) イテレータ
* **境界挙動：** ゼロ長一致が発生した場合は無限ループを防ぐため、次の検索位置を直後の UTF-8 文字 1 文字分（末尾到達時は終端として終了）進めます。

### match_first
[コード例を見る](../../examples/System.Text.RegularExpressions/Regex.md#match_first)

```rust
pub fn match_first<'t>(&self, input: &'t str) -> Option<RegexMatch<'t>>
```

`input` 内で最左最優先の最初の一致を検索し、全体一致および全キャプチャグループを含む [`RegexMatch<'t>`](./types/RegexMatch.md) を返します。

* **引数：**
  * `input: &'t str` — 検索対象の入力文字列
* **戻り値：** 一致時は `Some(RegexMatch<'t>)`、不一致時は `None`

### matches
[コード例を見る](../../examples/System.Text.RegularExpressions/Regex.md#matches)

```rust
pub fn matches<'r, 't>(&'r self, input: &'t str) -> RegexMatches<'r, 't>
```

`input` 内の重複しないすべての一致を、全キャプチャグループ情報付き [`RegexMatch<'t>`](./types/RegexMatch.md) として先頭から順に生成するイテレータを返します。

* **引数：**
  * `input: &'t str` — 検索対象の入力文字列
* **戻り値：** [`RegexMatches<'r, 't>`](./types/RegexMatch.md) イテレータ

### replace
[コード例を見る](../../examples/System.Text.RegularExpressions/Regex.md#replace)

```rust
pub fn replace(&self, input: &str, replacement: &str) -> String
```

`input` 内の重複しないすべての一致箇所を、置換テンプレート `replacement` を展開した文字列で置き換えた新しい `String` を返します。`replacement` に `$` が含まれない場合はキャプチャ追跡なしの高速パスで置換されます。

* **引数：**
  * `input: &str` — 置換対象の元文字列
  * `replacement: &str` — 置換テンプレート文字列（`$$`, `$&`, `$0`, `$1`..`$99`, `${n}`, `${name}`, `` $` ``, `$'`, `$_` に対応）
* **戻り値：** 置換後の文字列（1 件も一致しない場合は `input` と同一内容の `String`）

### replace_count
[コード例を見る](../../examples/System.Text.RegularExpressions/Regex.md#replace_count)

```rust
pub fn replace_count(&self, input: &str, replacement: &str, max_replacements: usize) -> String
```

`input` の先頭から最大 `max_replacements` 件までの一致を `replacement` で置換し、残りの一致は元の文字列のまま保持します。

* **引数：**
  * `input: &str` — 置換対象の元文字列
  * `replacement: &str` — 置換テンプレート文字列
  * `max_replacements: usize` — 置換する最大件数（`0` の場合は置換を行わず `String::from(input)` を返します）
* **戻り値：** 置換後の文字列

### replace_with
[コード例を見る](../../examples/System.Text.RegularExpressions/Regex.md#replace_with)

```rust
pub fn replace_with<F>(&self, input: &str, mut replacer: F) -> String
where
    F: FnMut(&RegexMatch<'_>) -> String,
```

すべての一致箇所についてクロージャ `replacer` を呼び出し、その戻り値で置き換えた新しい `String` を返します。内部では単相化コード肥大化を防ぐため動的ディスパッチ（`&mut dyn FnMut`）を経由して実行されます。

* **引数：**
  * `input: &str` — 置換対象の元文字列
  * `replacer: F` — 各一致結果 [`&RegexMatch<'_>`](./types/RegexMatch.md) を受け取り置換後文字列を返すクロージャ
* **戻り値：** 置換後の文字列

### split
[コード例を見る](../../examples/System.Text.RegularExpressions/Regex.md#split)

```rust
pub fn split<'t>(&self, input: &'t str) -> Vec<&'t str>
```

パターンに一致する箇所をすべて区切り境界として `input` を分割し、ゼロコピーの部分文字列スライス列 `Vec<&'t str>` を返します。内部では `self.split_count(input, 0)` と同等に動作します。

* **引数：**
  * `input: &'t str` — 分割対象の文字列
* **戻り値：** 分割された部分文字列スライスのベクタ
* **境界挙動：**
  * 先頭や末尾が一致した場合や区切りが連続した場合も空スライス `""` が結果に含まれます（例：`","` で `",a,,b,"` を分割すると `["", "a", "", "b", ""]`）。
  * 1 度も一致しない場合（または `input` が空で不一致の場合）は `[input]` の 1 要素を返します。

### split_count
[コード例を見る](../../examples/System.Text.RegularExpressions/Regex.md#split_count)

```rust
pub fn split_count<'t>(&self, input: &'t str, max_parts: usize) -> Vec<&'t str>
```

パターンに一致する箇所を区切りとして、`input` を最大 `max_parts` 個の部分文字列スライスに分割します。

* **引数：**
  * `input: &'t str` — 分割対象の文字列
  * `max_parts: usize` — 返却する要素数の上限（`0` を指定した場合は無制限分割）
* **戻り値：** 分割された部分文字列スライスのベクタ（`max_parts == 1` の場合は分割せず `[input]` を返します）

### escape
[コード例を見る](../../examples/System.Text.RegularExpressions/Regex.md#escape)

```rust
pub fn escape(text: &str) -> String
```

.NET `Regex.Escape` に準拠し、正規表現メタ文字（`\`, `*`, `+`, `?`, `|`, `{`, `[`, `(`, `)`, `^`, `$`, `.`, `#`, `' '`）の前に `\` を付加し、制御空白文字（`\t`, `\n`, `\r`, `\x0c`）をそれぞれ `\t`, `\n`, `\r`, `\f` へ変換します。

* **引数：**
  * `text: &str` — リテラルとして扱いたい元文字列
* **戻り値：** エスケープ済みパターン文字列

### unescape
[コード例を見る](../../examples/System.Text.RegularExpressions/Regex.md#unescape)

```rust
pub fn unescape(text: &str) -> Result<String, RegexError>
```

.NET `Regex.Unescape` に準拠し、`escape` でエスケープされた文字列や各種エスケープシーケンス（`\n`, `\r`, `\t`, `\0`, `\a`, `\f`, `\v`, `\e`, `\xHH`, `\uHHHH`, `\u{H..HHHHHH}`, および非英数字記号のエスケープ `\*` 等）を元の文字列へ復元します。

* **引数：**
  * `text: &str` — エスケープされた文字列
* **戻り値：** 復元された `Ok(String)`
* **エラー条件：**
  * 末尾が単独の `\` で終わっている場合や未知の英数字エスケープ（`\q` 等）が含まれる場合は [`RegexErrorKind::InvalidEscape`](./types/RegexError.md) を返します。
  * `\xHH` / `\uHHHH` / `\u{...}` の桁数不足・不正 16 進文字・サロゲート領域や範囲外スカラー値・未閉じ括弧がある場合は [`RegexErrorKind::InvalidHexEscape`](./types/RegexError.md) を返します。
