[仕様トップ](../../index.md) > [System.IO](../index.md) > PathBuf ｜ [この型のコード例一覧へ](../../../examples/System.IO/types/PathBuf.md)

# PathBuf

所有権を持つ可変 UTF-8 パスバッファ `PathBuf` です。内部に `String` を保持し、[`Path<'a>`](../Path.md) の解析・正規化・ファイルシステム操作メソッドをすべて備えつつ、`push` / `pop` / `set_extension` による破壊的なパス組み立てや `into_string` によるゼロコピー所有権変換を提供します。

* **名前空間：** `dotrs::System::IO`（`dotrs::prelude::PathBuf` でも再公開）
* **対応する .NET 11 型：** なし（不変 [`Path<'a>`](../Path.md) に対する可変所有型バッファ。組み立て用途は `System.IO.Path.Combine` 等に相当）
* **必要な Cargo Feature：** なし（常時有効。ただし `exists`・`is_file`・`is_dir`・`canonicalize` の 4 メソッドのみ **`fs`** Feature が必要）
* **導出トレイト：** `Clone`, `Debug`, `Default`, `PartialEq`, `Eq`, `PartialOrd`, `Ord`, `Hash`

```rust
#[derive(Clone, Debug, Default, PartialEq, Eq, PartialOrd, Ord, Hash)]
pub struct PathBuf { /* 内部フィールド非公開 */ }
```

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点**
> * **UTF-8 `String` ベースの所有型パス：** Rust 標準 `std::path::PathBuf`（`OsString` ベース）と異なり、内部表現が常に有効な UTF-8 `String` であるため、[`as_str`](#as_str) や [`into_string`](#into_string) が失敗せず常に $O(1)$ で変換できます。
> * **`push` における絶対パス上書き規約：** `child` が空文字列の場合は何もしません。`child.is_absolute()` が `true` の場合または `self` が空の場合は、既存内容をクリアして `child` で置き換えます。それ以外では末尾に `/` または `\` が無ければ `MAIN_SEPARATOR` を補ってから連結します。
> * **`set_extension` の安全戻り値：** ファイル名要素が存在しない場合（空パスやルートパス等）は変更せず `false` を返します。

## 実装トレイト一覧

| トレイト | 実装対象 | 動作概要 |
| :--- | :--- | :--- |
| `Default` | `PathBuf` | 空の `PathBuf::new()` を生成 |
| `Clone`, `Debug`, `PartialEq`, `Eq`, `PartialOrd`, `Ord`, `Hash` | `PathBuf` | 内部 `String` に基づく値複製・比較・ハッシュ計算 |
| `From<&str>` | `PathBuf` | `&str` から `String::from(s)` で生成 |
| `From<String>` | `PathBuf` | `String` の所有権を移動してゼロコピー生成 |
| `fmt::Display` | `PathBuf` | 内部文字列をそのまま出力 |
| [`AsPath`](./AsPath.md) | `PathBuf`, `&PathBuf` | `Path::new(&self.inner)` として borrow 返却 |

## メソッド一覧

### 生成・変換・可変組み立て

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `new` | 独自拡張 | `Self` | 空の `PathBuf` を生成します（`const fn`） | [例](../../../examples/System.IO/types/PathBuf.md#new) |
| `as_path` | 独自拡張 | [`Path<'_>`](../Path.md) | 内部文字列を参照する [`Path<'_>`](../Path.md) を返します | [例](../../../examples/System.IO/types/PathBuf.md#as_path) |
| `as_str` | 独自拡張 | `&str` | 内部の UTF-8 文字列スライスを返します | [例](../../../examples/System.IO/types/PathBuf.md#as_str) |
| `into_string` | 独自拡張 | `String` | `PathBuf` を消費して内部の `String` を取り出します | [例](../../../examples/System.IO/types/PathBuf.md#into_string) |
| `push` | `Path.Combine`（インプレース） | `()` | 子パス `child` を連結（または絶対パス時に置換）します | [例](../../../examples/System.IO/types/PathBuf.md#push) |
| `pop` | `Path.GetDirectoryName`（インプレース） | `bool` | 末尾のパス要素を取り除いて親ディレクトリへ短縮します | [例](../../../examples/System.IO/types/PathBuf.md#pop) |
| `set_extension` | `Path.ChangeExtension`（インプレース） | `bool` | 末尾ファイル名の拡張子をインプレースで変更・除去します | [例](../../../examples/System.IO/types/PathBuf.md#set_extension) |

### 解析・結合・正規化（[`Path`](../Path.md) 委譲メソッド）

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `join` | `Path.Combine` | `PathBuf` | `child` を結合した新しい `PathBuf` を返します | [例](../../../examples/System.IO/types/PathBuf.md#join) |
| `with_extension` | `Path.ChangeExtension` | `PathBuf` | 拡張子を変更した新しい `PathBuf` を返します | [例](../../../examples/System.IO/types/PathBuf.md#with_extension) |
| `file_name` | `Path.GetFileName` | `Option<&str>` | 末尾のファイル名（または最終ディレクトリ名）を返します | [例](../../../examples/System.IO/types/PathBuf.md#file_name) |
| `file_stem` | `Path.GetFileNameWithoutExtension` | `Option<&str>` | 拡張子を除いたファイル名ベース部分を返します | [例](../../../examples/System.IO/types/PathBuf.md#file_stem) |
| `extension` | `Path.GetExtension`（先頭 `.` なし） | `Option<&str>` | 拡張子部分（`.` なし）を返します | [例](../../../examples/System.IO/types/PathBuf.md#extension) |
| `parent` | `Path.GetDirectoryName` | [`Option<Path<'_>>`](../Path.md) | 親ディレクトリの [`Path<'_>`](../Path.md) を返します | [例](../../../examples/System.IO/types/PathBuf.md#parent) |
| `is_absolute` | `Path.IsPathRooted` 相当 | `bool` | 絶対パス形式であるかを判定します | [例](../../../examples/System.IO/types/PathBuf.md#is_absolute) |
| `is_relative` | `!Path.IsPathRooted` 相当 | `bool` | 相対パス形式であるかを判定します | [例](../../../examples/System.IO/types/PathBuf.md#is_relative) |
| `components` | 独自拡張 | [`PathComponents<'_>`](./PathComponent.md) | 論理コンポーネント列イテレータを返します | [例](../../../examples/System.IO/types/PathBuf.md#components) |
| `normalize` | `Path.GetFullPath`（論理部のみ） | `PathBuf` | OS 非アクセスで論理正規化した新しい `PathBuf` を返します | [例](../../../examples/System.IO/types/PathBuf.md#normalize) |
| `starts_with` | `string.StartsWith`（境界安全版） | `bool` | コンポーネント単位で `base` から始まるか判定します | [例](../../../examples/System.IO/types/PathBuf.md#starts_with) |
| `ends_with` | `string.EndsWith`（境界安全版） | `bool` | コンポーネント単位で `child` で終わるか判定します | [例](../../../examples/System.IO/types/PathBuf.md#ends_with) |
| `strip_prefix` | 独自拡張 | [`Option<Path<'_>>`](../Path.md) | 先頭の `base` コンポーネント列を取り除いた残余パスを返します | [例](../../../examples/System.IO/types/PathBuf.md#strip_prefix) |
| `relative_to` | `Path.GetRelativePath` | `Option<PathBuf>` | `base` から `self` への論理相対パスを算出します | [例](../../../examples/System.IO/types/PathBuf.md#relative_to) |

### ファイルシステム連携 (`feature = "fs"`)

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `exists` | `Path.Exists` | `bool` | パスが存在するかを判定します | [例](../../../examples/System.IO/types/PathBuf.md#exists) |
| `is_file` | `File.Exists` 相当 | `bool` | パスが通常ファイルであるかを判定します | [例](../../../examples/System.IO/types/PathBuf.md#is_file) |
| `is_dir` | `Directory.Exists` 相当 | `bool` | パスがディレクトリであるかを判定します | [例](../../../examples/System.IO/types/PathBuf.md#is_dir) |
| `canonicalize` | `Path.GetFullPath` + リンク解決 | [`IoResult<PathBuf>`](./IoError.md) | シンボリックリンクと `.` / `..` を解決した正規絶対パスを返します | [例](../../../examples/System.IO/types/PathBuf.md#canonicalize) |

## メソッド詳細

### new
[コード例を見る](../../../examples/System.IO/types/PathBuf.md#new)

```rust
pub const fn new() -> Self
```

空の文字列を保持する新しい `PathBuf` を生成します。`const` コンテキストでも利用でき、文字を追加するまでヒープ割り当てを行いません。

* **引数：** なし
* **戻り値：** 空の `PathBuf`

### as_path
[コード例を見る](../../../examples/System.IO/types/PathBuf.md#as_path)

```rust
pub fn as_path(&self) -> Path<'_>
```

内部文字列を借用した不変の [`Path<'_>`](../Path.md) スライスを返します。

* **引数：** なし
* **戻り値：** [`Path<'_>`](../Path.md)

### as_str
[コード例を見る](../../../examples/System.IO/types/PathBuf.md#as_str)

```rust
pub fn as_str(&self) -> &str
```

内部の UTF-8 パス文字列への不変参照 `&str` を返します。

* **引数：** なし
* **戻り値：** `&str`

### into_string
[コード例を見る](../../../examples/System.IO/types/PathBuf.md#into_string)

```rust
pub fn into_string(self) -> String
```

`PathBuf` を消費して内部の `String` を再割り当てなしで取り出します。

* **引数：** なし
* **戻り値：** 内部文字列 `String`

### push
[コード例を見る](../../../examples/System.IO/types/PathBuf.md#push)

```rust
pub fn push(&mut self, child: impl AsPath)
```

現在のパスに `child` を連結して自身を更新します。

* **引数：**
  * `child: impl AsPath` — 追加する子パス
* **戻り値：** なし（`()`）
* **境界挙動：**
  * `child` が空文字列の場合は何も変更しません。
  * `child.as_path().is_absolute()` が `true` の場合、または `self` が空の場合は、元の内容を消去して `child` に置き換えます。
  * 上記以外で `self` の末尾が `\` でも `/` でもない場合は、`MAIN_SEPARATOR` を 1 文字追加してから `child` を連結します。

### pop
[コード例を見る](../../../examples/System.IO/types/PathBuf.md#pop)

```rust
pub fn pop(&mut self) -> bool
```

現在のパスの末尾要素を切り捨て、親ディレクトリパス（`self.as_path().parent()` の長さまで短縮）へインプレース変更します。

* **引数：** なし
* **戻り値：** 親パスが存在して短縮された場合は `true`、ルートパスや空パスで親が存在しない場合は変更せず `false`

### set_extension
[コード例を見る](../../../examples/System.IO/types/PathBuf.md#set_extension)

```rust
pub fn set_extension(&mut self, ext: &str) -> bool
```

現在のパスのファイル名に付けられた拡張子を `ext` へインプレース変更します。`ext` 先頭の `.` は自動的に除去されます（`""` または `"."` 指定で拡張子削除）。

* **引数：**
  * `ext: &str` — 新しい拡張子（例：`"json"`, `".json"`, `""`）
* **戻り値：** 変更が行われた場合は `true`
* **境界挙動：** `self.file_name()` が `None` の場合（ルートや空パス等）は何も変更せず `false` を返します

### join
[コード例を見る](../../../examples/System.IO/types/PathBuf.md#join)

```rust
pub fn join(&self, child: impl AsPath) -> PathBuf
```

`self` を変更せずに `child` を連結した新しい `PathBuf` を返します（`self.as_path().join(child)` と等価）。

* **引数：**
  * `child: impl AsPath` — 連結する子パス
* **戻り値：** 新しい `PathBuf`

### with_extension
[コード例を見る](../../../examples/System.IO/types/PathBuf.md#with_extension)

```rust
pub fn with_extension(&self, ext: &str) -> PathBuf
```

`self` を変更せずに拡張子を `ext` へ置換・除去した新しい `PathBuf` を返します（`self.as_path().with_extension(ext)` と等価）。

* **引数：**
  * `ext: &str` — 新しい拡張子
* **戻り値：** 新しい `PathBuf`

### file_name
[コード例を見る](../../../examples/System.IO/types/PathBuf.md#file_name)

```rust
pub fn file_name(&self) -> Option<&str>
```

末尾のファイル名またはディレクトリ名を返します（[`Path::file_name`](../Path.md#file_name) に委譲）。

* **引数：** なし
* **戻り値：** 末尾要素がある場合は `Some(&str)`、ルートや空パスの場合は `None`

### file_stem
[コード例を見る](../../../examples/System.IO/types/PathBuf.md#file_stem)

```rust
pub fn file_stem(&self) -> Option<&str>
```

最後の拡張子を除いたファイル名ベース部分を返します（[`Path::file_stem`](../Path.md#file_stem) に委譲）。

* **引数：** なし
* **戻り値：** ベース名がある場合は `Some(&str)`、それ以外は `None`

### extension
[コード例を見る](../../../examples/System.IO/types/PathBuf.md#extension)

```rust
pub fn extension(&self) -> Option<&str>
```

最後の `.` 以降の拡張子文字列（`.` を含まない）を返します（[`Path::extension`](../Path.md#extension) に委譲）。

* **引数：** なし
* **戻り値：** 拡張子がある場合は `Some(&str)`、それ以外は `None`

### parent
[コード例を見る](../../../examples/System.IO/types/PathBuf.md#parent)

```rust
pub fn parent(&self) -> Option<Path<'_>>
```

親ディレクトリの [`Path<'_>`](../Path.md) を返します（[`Path::parent`](../Path.md#parent) に委譲）。

* **引数：** なし
* **戻り値：** 親パスが存在する場合は `Some(Path<'_>)`、ルートや空パスの場合は `None`

### is_absolute
[コード例を見る](../../../examples/System.IO/types/PathBuf.md#is_absolute)

```rust
pub fn is_absolute(&self) -> bool
```

絶対パス形式かどうかを判定します（[`Path::is_absolute`](../Path.md#is_absolute) に委譲）。

* **引数：** なし
* **戻り値：** 絶対パスであれば `true`、そうでなければ `false`

### is_relative
[コード例を見る](../../../examples/System.IO/types/PathBuf.md#is_relative)

```rust
pub fn is_relative(&self) -> bool
```

相対パス形式かどうかを判定します（[`Path::is_relative`](../Path.md#is_relative) に委譲）。

* **引数：** なし
* **戻り値：** 相対パスであれば `true`、絶対パスであれば `false`

### components
[コード例を見る](../../../examples/System.IO/types/PathBuf.md#components)

```rust
pub fn components(&self) -> PathComponents<'_>
```

論理コンポーネントを走査する [`PathComponents<'_>`](./PathComponent.md) イテレータを返します（[`Path::components`](../Path.md#components) に委譲）。

* **引数：** なし
* **戻り値：** [`PathComponents<'_>`](./PathComponent.md)

### normalize
[コード例を見る](../../../examples/System.IO/types/PathBuf.md#normalize)

```rust
pub fn normalize(&self) -> PathBuf
```

OS へアクセスせず論理正規化を行った新しい `PathBuf` を返します（[`Path::normalize`](../Path.md#normalize) に委譲）。

* **引数：** なし
* **戻り値：** 正規化後の `PathBuf`

### starts_with
[コード例を見る](../../../examples/System.IO/types/PathBuf.md#starts_with)

```rust
pub fn starts_with(&self, base: impl AsPath) -> bool
```

コンポーネント単位で `base` から始まるか判定します（[`Path::starts_with`](../Path.md#starts_with) に委譲）。

* **引数：**
  * `base: impl AsPath` — 接頭パス
* **戻り値：** 先頭一致すれば `true`、そうでなければ `false`

### ends_with
[コード例を見る](../../../examples/System.IO/types/PathBuf.md#ends_with)

```rust
pub fn ends_with(&self, child: impl AsPath) -> bool
```

コンポーネント単位で `child` で終わるか判定します（[`Path::ends_with`](../Path.md#ends_with) に委譲）。

* **引数：**
  * `child: impl AsPath` — 末尾パス
* **戻り値：** 末尾一致すれば `true`、そうでなければ `false`

### strip_prefix
[コード例を見る](../../../examples/System.IO/types/PathBuf.md#strip_prefix)

```rust
pub fn strip_prefix(&self, base: impl AsPath) -> Option<Path<'_>>
```

コンポーネント単位で先頭の `base` を取り除いた残余パスを返します（[`Path::strip_prefix`](../Path.md#strip_prefix) に委譲）。

* **引数：**
  * `base: impl AsPath` — 取り除く接頭パス
* **戻り値：** 一致した場合は `Some(Path<'_>)`、一致しない場合は `None`

### relative_to
[コード例を見る](../../../examples/System.IO/types/PathBuf.md#relative_to)

```rust
pub fn relative_to(&self, base: impl AsPath) -> Option<PathBuf>
```

`base` から `self` への論理相対パスを算出します（[`Path::relative_to`](../Path.md#relative_to) に委譲）。

* **引数：**
  * `base: impl AsPath` — 起点パス
* **戻り値：** 算出可能な場合は `Some(PathBuf)`、不能な場合は `None`

### exists
[コード例を見る](../../../examples/System.IO/types/PathBuf.md#exists)

> **必要な Feature：** `fs`

```rust
#[cfg(feature = "fs")]
pub fn exists(&self) -> bool
```

パスがファイルシステム上に存在するかを判定します（[`Path::exists`](../Path.md#exists) に委譲）。

* **引数：** なし
* **戻り値：** 存在すれば `true`、そうでなければ `false`

### is_file
[コード例を見る](../../../examples/System.IO/types/PathBuf.md#is_file)

> **必要な Feature：** `fs`

```rust
#[cfg(feature = "fs")]
pub fn is_file(&self) -> bool
```

パスが通常ファイルであるかを判定します（[`Path::is_file`](../Path.md#is_file) に委譲）。

* **引数：** なし
* **戻り値：** 通常ファイルであれば `true`、そうでなければ `false`

### is_dir
[コード例を見る](../../../examples/System.IO/types/PathBuf.md#is_dir)

> **必要な Feature：** `fs`

```rust
#[cfg(feature = "fs")]
pub fn is_dir(&self) -> bool
```

パスがディレクトリであるかを判定します（[`Path::is_dir`](../Path.md#is_dir) に委譲）。

* **引数：** なし
* **戻り値：** ディレクトリであれば `true`、そうでなければ `false`

### canonicalize
[コード例を見る](../../../examples/System.IO/types/PathBuf.md#canonicalize)

> **必要な Feature：** `fs`

```rust
#[cfg(feature = "fs")]
pub fn canonicalize(&self) -> IoResult<PathBuf>
```

シンボリックリンクと `.` / `..` を解決した正規の絶対パスを返します（[`Path::canonicalize`](../Path.md#canonicalize) に委譲）。

* **引数：** なし
* **戻り値：** [`IoResult<PathBuf>`](./IoError.md)
* **エラー条件：** パスが存在しない場合等は [`IoError`](./IoError.md) を返します
