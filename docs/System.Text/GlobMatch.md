[仕様トップ](../index.md) > [System.Text](./index.md) > GlobMatch ｜ [このクラスのコード例一覧へ](../../examples/System.Text/GlobMatch.md)

# GlobMatch

非再帰・追加ヒープ確保ゼロ・Panic-Free で動作するワイルドカードおよびパスグロブ照合関数群です。汎用文字列向けの `glob_match` 系と、パス区切り（`/` と `\`）および再帰ディレクトリワイルドカード `**` を扱う `path_glob_match` 系を提供します。

* **名前空間：** `dotrs::System::Text::{glob_match, glob_match_ignore_ascii_case, path_glob_match, path_glob_match_ignore_ascii_case}`
* **対応する .NET 11 型：** なし（`dotrs` 独自拡張。`System.IO.Enumeration.FileSystemName` や `Microsoft.Extensions.FileSystemGlobbing` の軽量非再帰代替）
* **必要な Cargo Feature：** なし（常時有効）

> [!NOTE]
> **.NET 11 からの仕様変更・相違点**
> * **非再帰 2 ポインタによる線形時間保証：** 再帰バックトラッキングによる指数時間爆発を回避する 2 ポインタアルゴリズムを採用しています。`a*a*a*a*b` のような病的なパターンに対してもヒープ確保ゼロのまま線形時間で安全に `false` を返します。
> * **UTF-8 `char` 単位のクラスと安全なフォールバック：** `?` および文字クラス `[...]` は UTF-8 `char` 単位で照合され、`[あ-ん]` のような Unicode スカラー範囲にも対応します。閉じ括弧 `]` のない不正な `[abc` もエラーやパニックにせずリテラル `'['` として安全にフォールバック照合します。
> * **`glob_match` と `path_glob_match` のエスケープ差異：** `glob_match` 系では `\` を直後 1 文字のエスケープ文字として扱いますが、`path_glob_match` 系では Windows/Unix パス区切り `\` と混同しないよう `\` をパス区切りとして扱い、エスケープ処理は無効化されています。

---

## メソッド一覧

| 関数 | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `glob_match` | `FileSystemName.MatchesSimpleExpression` 相当 | `bool` | 文字列に対する非再帰ワイルドカード照合 | [例](../../examples/System.Text/GlobMatch.md#glob_match) |
| `glob_match_ignore_ascii_case` | `FileSystemName.MatchesSimpleExpression(..., ignoreCase: true)` 相当 | `bool` | ASCII 大文字・小文字を区別しない `glob_match` | [例](../../examples/System.Text/GlobMatch.md#glob_match_ignore_ascii_case) |
| `path_glob_match` | `Microsoft.Extensions.FileSystemGlobbing` 相当 | `bool` | `/`・`\` 区切りと `**` を意識したパスグロブ照合 | [例](../../examples/System.Text/GlobMatch.md#path_glob_match) |
| `path_glob_match_ignore_ascii_case` | なし | `bool` | ASCII 大文字・小文字を区別しない `path_glob_match` | [例](../../examples/System.Text/GlobMatch.md#path_glob_match_ignore_ascii_case) |

---

## メソッド詳細

### glob_match

[コード例を見る](../../examples/System.Text/GlobMatch.md#glob_match)

```rust
pub fn glob_match(pattern: &str, text: &str) -> bool
```

文字列 `text` がワイルドカードパターン `pattern` 全体に一致するかを判定します。

サポートするパターン構文：
* `*`：任意の 0 文字以上（連続する `***` は単一の `*` として扱います）
* `?`：任意の UTF-8 1 文字（`char`）
* `[...]`：文字クラス（`[abc]`, `[a-z]`, `[あ-ん]`, 先頭 `!` または `^` による否定、先頭 `]` と末尾 `-` のリテラル扱い、`\` によるクラス内エスケープ）。未閉じの `[` はリテラル `'['` として扱います。
* `\`：直後の 1 文字をエスケープしてリテラル照合（末尾単独の `\` はリテラル `'\'`）。

* **引数：**
  * `pattern: &str` — グロブパターン文字列
  * `text: &str` — 照合対象の文字列
* **戻り値：** `pattern` が `text` 全体に一致すれば `true`、一致しなければ `false`
* **境界挙動：**
  * `glob_match("", "")` は `true`、`glob_match("", "a")` は `false` を返します。
  * `[z-a]` のような逆順範囲は何の文字にも一致しません。

### glob_match_ignore_ascii_case

[コード例を見る](../../examples/System.Text/GlobMatch.md#glob_match_ignore_ascii_case)

```rust
pub fn glob_match_ignore_ascii_case(pattern: &str, text: &str) -> bool
```

ASCII 英字（`A..=Z` / `a..=z`）の大文字・小文字を区別せずに `glob_match` と同じワイルドカード照合を行います。ファイル拡張子や識別子の照合に適しています。文字クラス範囲（例：`[A-F]` や `[a-f]`）も ASCII 大文字・小文字の双方で一致判定されます。非 ASCII 文字は厳密一致で比較されます。

* **引数：**
  * `pattern: &str` — グロブパターン文字列
  * `text: &str` — 照合対象の文字列
* **戻り値：** ASCII 大文字・小文字を無視して一致すれば `true`

### path_glob_match

[コード例を見る](../../examples/System.Text/GlobMatch.md#path_glob_match)

```rust
pub fn path_glob_match(pattern: &str, path: &str) -> bool
```

パス区切り（`/` と `\` の双方を統一区切りとして扱います）を意識した非再帰パスグロブ照合を行います。

* 単一の `*`・`?`・`[...]` は単一セグメント内にのみ一致し、パス区切りを跨ぎません。
* 独立セグメント `**` は 0 個以上のディレクトリ階層に一致します（連続する `**/**` は単一の `**` として扱います）。
* パス区切り文字 `\` と混同しないよう、この関数では `\` によるエスケープは行いません。
* 連続する区切り文字（`//` や `\\`）およびセグメント中の `.` は正規化して照合されます。

* **引数：**
  * `pattern: &str` — パスグロブパターン（例：`"src/**/*.rs"`）
  * `path: &str` — 照合対象のパス文字列
* **戻り値：** 一致すれば `true`
* **境界挙動：**
  * `path_glob_match("crates/**", "crates")` や `path_glob_match("src/**/*.rs", "src/lib.rs")` は `0` 階層の `**` として `true` になります。
  * `path_glob_match(".", "./")` および `path_glob_match("/", "\\")` は `true`、`path_glob_match("", "/")` は `false` を返します。

### path_glob_match_ignore_ascii_case

[コード例を見る](../../examples/System.Text/GlobMatch.md#path_glob_match_ignore_ascii_case)

```rust
pub fn path_glob_match_ignore_ascii_case(pattern: &str, path: &str) -> bool
```

ASCII 英字の大文字・小文字を区別せずに `path_glob_match` を実行します。Windows パスや大文字・小文字が混在するファイルパスの照合に適しています。

* **引数：**
  * `pattern: &str` — パスグロブパターン
  * `path: &str` — 照合対象のパス文字列
* **戻り値：** ASCII 大文字・小文字を無視してパスが一致すれば `true`
