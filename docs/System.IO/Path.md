[仕様トップ](../index.md) > [System.IO](./index.md) > Path ｜ [このクラスのコード例一覧へ](../../examples/System.IO/Path.md)

# Path (`Path<'a>`, `MAIN_SEPARATOR`)

UTF-8 文字列スライス `&'a str` をゼロアロケーションでラップする不変パススライス型 `Path<'a>` および OS 標準パス区切り定数 `MAIN_SEPARATOR` です。パス結合・親ディレクトリ・拡張子・コンポーネント走査・論理正規化・相対パス算出に加え、`feature = "fs"` 有効時にはファイル存在確認や正規絶対パス解決（`canonicalize`）を提供します。

* **名前空間：** `dotrs::System::IO`（`Path` は `dotrs::prelude::Path` でも再公開）
* **対応する .NET 11 型：** `System.IO.Path`（静的ヘルパーメソッド群をゼロアロケーション値型 `Path<'a>` へ再設計。`MAIN_SEPARATOR` は `Path.DirectorySeparatorChar` に相当）
* **必要な Cargo Feature：** なし（常時有効。ただし `exists`・`is_file`・`is_dir`・`canonicalize`・`temp_dir` の 5 メソッドのみ **`fs`** Feature が必要）
* **導出トレイト：** `Clone`, `Copy`, `Debug`, `PartialEq`, `Eq`, `PartialOrd`, `Ord`, `Hash`（および `fmt::Display`・[`AsPath`](./types/AsPath.md) 実装）
* **関連型：**
  * 所有型パスバッファ：[`PathBuf`](./types/PathBuf.md)
  * パス引数統一トレイト：[`AsPath`](./types/AsPath.md)
  * コンポーネント走査型：[`PathComponent` / `PathComponents`](./types/PathComponent.md)

```rust
#[derive(Clone, Copy, Debug, PartialEq, Eq, PartialOrd, Ord, Hash)]
pub struct Path<'a>(/* 内部フィールド非公開 */);
```

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点**
> * **UTF-8 (`&'a str`) 前提の `Copy` 値型：** Rust 標準 `std::path::Path`（`OsStr` ベース）および .NET の `System.IO.Path`（静的メソッド群）とは異なり、`Path<'a>` は有効な UTF-8 文字列スライスを保持する `Copy` 可能な軽量値型です。所有権付き可変パスは [`PathBuf`](./types/PathBuf.md) として分離しています。
> * **`/` と `\` のクロスプラットフォーム統一解析：** `components`・`normalize`・`starts_with`・`ends_with`・`strip_prefix`・`relative_to`・`file_name`・`parent` は実行 OS を問わず `/` と `\` の双方をパス区切りとして扱います。Windows ドライブプレフィックス（例：`D:` と `d:`）の比較は ASCII 大文字・小文字を区別しません。
> * **コンポーネント単位の境界安全比較：** `starts_with` / `ends_with` / `strip_prefix` は単純な文字列部分一致ではなくコンポーネント境界で比較するため、`Path::new("/var/app2").starts_with("/var/app")` は誤一致せず `false` になります。
> * **ドットファイル名の安全判定：** `.gitignore` のように先頭が `.` で他の `.` を含まないファイル名では、`file_stem()` が `Some(".gitignore")`、`extension()` が `None` を返します。
> * **純粋論理正規化 (`normalize`) と OS 解決 (`canonicalize`) の分離：** [`normalize`](#normalize) は OS へアクセスせず `.` 除去・`..` 畳み込み・`MAIN_SEPARATOR` 統一を行います。シンボリックリンク解決を含む OS パス解決には `feature = "fs"` の [`canonicalize`](#canonicalize) を使用します。
> * **例外廃止：** 失敗し得る OS 操作（`canonicalize`, `temp_dir`）は [`IoResult<PathBuf>`](./types/IoError.md) を返し、存在しないパスへの `relative_to` や `parent` 等は `Option` を返します。

## 定数一覧

| 定数 | 型 | 値 / 説明 |
| :--- | :--- | :--- |
| `MAIN_SEPARATOR` | `char` | OS 標準のパス区切り文字。Windows（`target_os = "windows"`）では `'\\'`、Linux（`target_os = "linux"`）では `'/'` が定義されています。 |

## メソッド一覧

### 生成・変換・基本判定

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `new` | 独自拡張 | `Self` | 文字列スライスから `Path<'a>` をゼロコストで構築します（`const fn`） | [例](../../examples/System.IO/Path.md#new) |
| `as_str` | 独自拡張 | `&'a str` | 内部の UTF-8 文字列スライスをそのまま返します（`const fn`） | [例](../../examples/System.IO/Path.md#as_str) |
| `to_path_buf` | 独自拡張 | [`PathBuf`](./types/PathBuf.md) | 所有権を持つ [`PathBuf`](./types/PathBuf.md) へ複製変換します | [例](../../examples/System.IO/Path.md#to_path_buf) |
| `is_absolute` | `Path.IsPathRooted` 相当 | `bool` | パスが絶対パス形式であるかを判定します | [例](../../examples/System.IO/Path.md#is_absolute) |
| `is_relative` | `!Path.IsPathRooted` 相当 | `bool` | パスが相対パス形式であるかを判定します | [例](../../examples/System.IO/Path.md#is_relative) |

### コンポーネント走査・比較・正規化

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `components` | 独自拡張 | [`PathComponents<'a>`](./types/PathComponent.md) | `/` と `\` を統一区切りとして論理コンポーネント列を走査します | [例](../../examples/System.IO/Path.md#components) |
| `normalize` | `Path.GetFullPath`（論理部のみ） | [`PathBuf`](./types/PathBuf.md) | OS へアクセスせず `.` / `..` と区切り文字を論理正規化します | [例](../../examples/System.IO/Path.md#normalize) |
| `starts_with` | `string.StartsWith`（境界安全版） | `bool` | コンポーネント単位で先頭が `base` と一致するか判定します | [例](../../examples/System.IO/Path.md#starts_with) |
| `ends_with` | `string.EndsWith`（境界安全版） | `bool` | コンポーネント単位で末尾が `child` と一致するか判定します | [例](../../examples/System.IO/Path.md#ends_with) |
| `strip_prefix` | 独自拡張 | `Option<Path<'a>>` | 先頭の `base` コンポーネント列を除去した残余パスを返します | [例](../../examples/System.IO/Path.md#strip_prefix) |
| `relative_to` | `Path.GetRelativePath(base, path)` | `Option<PathBuf>` | `base` から `self` への論理相対パスを算出します | [例](../../examples/System.IO/Path.md#relative_to) |

### 要素抽出・結合・拡張子変更

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `file_name` | `Path.GetFileName` | `Option<&'a str>` | 末尾のファイル名（または最終ディレクトリ名）を返します | [例](../../examples/System.IO/Path.md#file_name) |
| `file_stem` | `Path.GetFileNameWithoutExtension` | `Option<&'a str>` | 拡張子を除いたファイル名ベース部分を返します | [例](../../examples/System.IO/Path.md#file_stem) |
| `extension` | `Path.GetExtension`（先頭 `.` なし） | `Option<&'a str>` | 拡張子部分（`.` を含まない）を返します | [例](../../examples/System.IO/Path.md#extension) |
| `parent` | `Path.GetDirectoryName` | `Option<Path<'a>>` | 親ディレクトリのパスを返します | [例](../../examples/System.IO/Path.md#parent) |
| `join` | `Path.Combine` | [`PathBuf`](./types/PathBuf.md) | 子パス `child` を連結した新しい [`PathBuf`](./types/PathBuf.md) を返します | [例](../../examples/System.IO/Path.md#join) |
| `with_extension` | `Path.ChangeExtension` | [`PathBuf`](./types/PathBuf.md) | 拡張子を置換・除去した新しい [`PathBuf`](./types/PathBuf.md) を返します | [例](../../examples/System.IO/Path.md#with_extension) |
| `combine` | `Path.Combine(string, string)` | [`PathBuf`](./types/PathBuf.md) | 2 つのパスを結合する静的ヘルパーです（`Path<'static>`） | [例](../../examples/System.IO/Path.md#combine) |

### ファイルシステム連携 (`feature = "fs"`)

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `exists` | `Path.Exists` | `bool` | パス上にファイルまたはディレクトリが存在するかを判定します | [例](../../examples/System.IO/Path.md#exists) |
| `is_file` | `File.Exists` 相当 | `bool` | パスが通常ファイルを指しているかを判定します | [例](../../examples/System.IO/Path.md#is_file) |
| `is_dir` | `Directory.Exists` 相当 | `bool` | パスがディレクトリを指しているかを判定します | [例](../../examples/System.IO/Path.md#is_dir) |
| `canonicalize` | `Path.GetFullPath` + リンク解決 | [`IoResult<PathBuf>`](./types/IoError.md) | シンボリックリンクと `.` / `..` を解決した正規絶対パスを返します | [例](../../examples/System.IO/Path.md#canonicalize) |
| `temp_dir` | `Path.GetTempPath` | [`IoResult<PathBuf>`](./types/IoError.md) | OS の一時ディレクトリパスを取得します（`Path<'static>`） | [例](../../examples/System.IO/Path.md#temp_dir) |

## メソッド詳細

### new
[コード例を見る](../../examples/System.IO/Path.md#new)

```rust
pub const fn new(path: &'a str) -> Self
```

UTF-8 文字列スライス `path` をそのままラップした `Path<'a>` を構築します。メモリの確保や文字列の正規化は一切行いません。`const` コンテキストで呼び出せます。

* **引数：**
  * `path: &'a str` — パス文字列スライス
* **戻り値：** `Path<'a>`

### as_str
[コード例を見る](../../examples/System.IO/Path.md#as_str)

```rust
pub const fn as_str(self) -> &'a str
```

`Path<'a>` が内部に保持している元の UTF-8 文字列スライスを返します。

* **引数：** なし
* **戻り値：** 元の文字列スライス `&'a str`

### to_path_buf
[コード例を見る](../../examples/System.IO/Path.md#to_path_buf)

```rust
pub fn to_path_buf(self) -> PathBuf
```

内容をコピーし、所有権を持つ可変パスバッファ [`PathBuf`](./types/PathBuf.md) を生成します。

* **引数：** なし
* **戻り値：** 新しい [`PathBuf`](./types/PathBuf.md)

### is_absolute
[コード例を見る](../../examples/System.IO/Path.md#is_absolute)

```rust
pub fn is_absolute(self) -> bool
```

パスが絶対パス形式かどうかを判定します。以下のいずれかに一致する場合に `true` を返します。

1. 先頭が ASCII 英字 1 文字 + `:` + 区切り文字（`/` または `\`）で始まる場合（例：`D:\work`、`D:/work`）
2. 先頭が `/` または `\` で始まる場合（例：`/var/log`、`\\server\share`）

* **引数：** なし
* **戻り値：** 絶対パス形式であれば `true`、それ以外は `false`
* **境界挙動：** ドライブ文字のみの `"D:"` やドライブ相対パスの `"D:foo"`、および空文字列 `""` は `false` を返します

### is_relative
[コード例を見る](../../examples/System.IO/Path.md#is_relative)

```rust
pub fn is_relative(self) -> bool
```

パスが相対パス形式かどうか（`!self.is_absolute()`）を判定します。

* **引数：** なし
* **戻り値：** 相対パス形式であれば `true`、絶対パスであれば `false`

### components
[コード例を見る](../../examples/System.IO/Path.md#components)

```rust
pub fn components(self) -> PathComponents<'a>
```

`/` と `\` の双方を区切り文字としてパスを論理コンポーネント単位で分解し、イテレータ [`PathComponents<'a>`](./types/PathComponent.md) を返します。連続する区切り文字、末尾区切り文字、および途中の `.` セグメントは走査時に正規化スキップされます。

* **引数：** なし
* **戻り値：** [`PathComponents<'a>`](./types/PathComponent.md)

### normalize
[コード例を見る](../../examples/System.IO/Path.md#normalize)

```rust
pub fn normalize(self) -> PathBuf
```

OS ファイルシステムへ一切アクセスせず、純粋な文字列・コンポーネント規則のみで論理正規化（途中の `.` 除去、`..` の畳み込み、区切り文字の `MAIN_SEPARATOR` への統一）を行った新しい [`PathBuf`](./types/PathBuf.md) を返します。

* **引数：** なし
* **戻り値：** 論理正規化済みの [`PathBuf`](./types/PathBuf.md)
* **境界挙動：**
  * 空パス `""` は空の `PathBuf::new()` を返します。
  * ルート直下の `..` 超過（例：`"/../../x/./y/"`）はルートより上へ遡らず、`"{MAIN_SEPARATOR}x{MAIN_SEPARATOR}y"` となります。
  * 相対パスで打ち消しきれずに先頭へ残る `..`（例：`"./a/../../b/."`）は `"..{MAIN_SEPARATOR}b"` のように先頭へ保持されます。
  * 畳み込みの結果すべての要素が消えた場合（例：`"a/.."` や `"."`）は `"."` を返します。

### starts_with
[コード例を見る](../../examples/System.IO/Path.md#starts_with)

```rust
pub fn starts_with(self, base: impl AsPath) -> bool
```

論理コンポーネント単位で `self` が `base` から始まっているかを判定します。Windows ドライブプレフィックス（例：`D:` と `d:`）は ASCII 大文字・小文字を区別せずに比較します。

* **引数：**
  * `base: impl AsPath` — 比較する接頭パス
* **戻り値：** コンポーネント単位で前方一致すれば `true`、一致しなければ `false`
* **境界挙動：** `"/var/app2".starts_with("/var/app")` はコンポーネント `"app2"` と `"app"` が異なるため `false` になります。また `"D:a".starts_with("D:/")` は `RootDir` の有無が異なるため `false` になります

### ends_with
[コード例を見る](../../examples/System.IO/Path.md#ends_with)

```rust
pub fn ends_with(self, child: impl AsPath) -> bool
```

論理コンポーネント単位で `self` が `child` で終わっているかを判定します。

* **引数：**
  * `child: impl AsPath` — 比較する末尾パス
* **戻り値：** コンポーネント単位で後方一致すれば `true`、一致しなければ `false`
* **境界挙動：** `"/a/b/xc.txt".ends_with("c.txt")` はコンポーネント境界が一致しないため `false` になります

### strip_prefix
[コード例を見る](../../examples/System.IO/Path.md#strip_prefix)

```rust
pub fn strip_prefix(self, base: impl AsPath) -> Option<Path<'a>>
```

論理コンポーネント単位で `self` の先頭から `base` を取り除き、残余パスを表す `Path<'a>` をゼロコピーで返します。

* **引数：**
  * `base: impl AsPath` — 取り除く接頭パス
* **戻り値：** `self.starts_with(base)` が真であれば残余パスの `Some(Path<'a>)`、先頭一致しない場合は `None`
* **境界挙動：** 返される `Path<'a>` は残余部分の末尾区切りを除去した元のスライス参照を保持します（完全に一致して残余が無い場合は空文字列 `Path::new("")` となります）

### relative_to
[コード例を見る](../../examples/System.IO/Path.md#relative_to)

```rust
pub fn relative_to(self, base: impl AsPath) -> Option<PathBuf>
```

`base` を起点として `self` へ到達するための相対パスを、双方のパスを論理正規化したうえで算出します。

* **引数：**
  * `base: impl AsPath` — 起点となるパス
* **戻り値：** 相対パスが算出できた場合は `Some(PathBuf)`、算出不能な場合は `None`
* **境界挙動：**
  * `self` と `base` が論理的に同一パスである場合は `Some(PathBuf::from("."))` を返します。
  * `self` または `base` のいずれかが空文字列の場合、プレフィックス（ドライブ名・UNC 等）が異なる場合、絶対パスと相対パスが混在している場合、または `base` 側に相殺できない `..` が多く起点から先へ辿れない場合（例：`"b".relative_to("../a")`）は `None` を返します。

### file_name
[コード例を見る](../../examples/System.IO/Path.md#file_name)

```rust
pub fn file_name(self) -> Option<&'a str>
```

末尾の区切り文字（`/`・`\`）を除いたうえで、最後のパス要素（ファイル名またはディレクトリ名）を返します。

* **引数：** なし
* **戻り値：** 末尾要素の文字列スライス `Some(&'a str)`。ルートパス（`"/"`, `"D:\\"` 等）や空文字列 `""` などファイル名要素が存在しない場合は `None`

### file_stem
[コード例を見る](../../examples/System.IO/Path.md#file_stem)

```rust
pub fn file_stem(self) -> Option<&'a str>
```

[`file_name`](#file_name) から最後の `.` 以降の拡張子を取り除いた幹名（ステム）を返します。

* **引数：** なし
* **戻り値：** 拡張子を除いた名前の `Some(&'a str)`。`file_name()` が `None` の場合は `None`
* **境界挙動：** `".gitignore"` のように先頭文字が `.` で他に `.` を持たないファイル名では、ファイル名全体 `Some(".gitignore")` を返します。`"archive.tar.gz"` のように複数の `.` がある場合は最後の `.` の手前（`Some("archive.tar")`）を返します

### extension
[コード例を見る](../../examples/System.IO/Path.md#extension)

```rust
pub fn extension(self) -> Option<&'a str>
```

[`file_name`](#file_name) に含まれる拡張子（最後の `.` より後ろの文字列、`.` 自体は含めない）を返します。

* **引数：** なし
* **戻り値：** 拡張子文字列の `Some(&'a str)`
* **境界挙動：**
  * 拡張子が無い場合、`.gitignore` のように先頭にしか `.` が無い場合、または `"file."` のように末尾が `.` で終わっている場合は `None` を返します。
  * `"archive.tar.gz"` の場合は最後の拡張子 `Some("gz")` を返します。

### parent
[コード例を見る](../../examples/System.IO/Path.md#parent)

```rust
pub fn parent(self) -> Option<Path<'a>>
```

末尾の要素を取り除いた親ディレクトリのパスを返します。

* **引数：** なし
* **戻り値：** 親パスが存在する場合は `Some(Path<'a>)`、ルートパス（`"/"`, `"D:\\"`, `"D:"`）や空文字列 `""` でそれ以上親を辿れない場合は `None`
* **境界挙動：** `"config.json"` のように区切り文字を含まない単一相対パスの親は `Some(Path::new(""))` を返します

### join
[コード例を見る](../../examples/System.IO/Path.md#join)

```rust
pub fn join(self, child: impl AsPath) -> PathBuf
```

`self` に `child` を連結した新しい [`PathBuf`](./types/PathBuf.md) を生成して返します。連結規則は [`PathBuf::push`](./types/PathBuf.md#push) と同一です。

* **引数：**
  * `child: impl AsPath` — 連結する子パス
* **戻り値：** 連結後の [`PathBuf`](./types/PathBuf.md)
* **境界挙動：** `child` が絶対パス（`is_absolute() == true`）の場合は `self` を破棄して `child` のみを持つ `PathBuf` を返します。`child` が空文字列の場合は `self` の複製を返します

### with_extension
[コード例を見る](../../examples/System.IO/Path.md#with_extension)

```rust
pub fn with_extension(self, ext: &str) -> PathBuf
```

ファイル名の拡張子を `ext` に変更した新しい [`PathBuf`](./types/PathBuf.md) を返します。`ext` の先頭に `.` が含まれている場合（例：`".csv"`）は自動的に 1 つ取り除いて扱います。

* **引数：**
  * `ext: &str` — 新しい拡張子（例：`"csv"` または `".csv"`。空文字列 `""` または `"."` で拡張子除去）
* **戻り値：** 拡張子変更後の [`PathBuf`](./types/PathBuf.md)
* **境界挙動：** [`file_name`](#file_name) が `None`（ルートや空文字列等）の場合は変更せず `self.to_path_buf()` をそのまま返します

### exists
[コード例を見る](../../examples/System.IO/Path.md#exists)

> **必要な Feature：** `fs`

```rust
#[cfg(feature = "fs")]
pub fn exists(self) -> bool
```

ファイルシステム上にパスが存在するかどうか（ファイル・ディレクトリのいずれかを問わず）を判定します。

* **引数：** なし
* **戻り値：** 存在する場合は `true`、存在しない場合や権限エラー等で確認できない場合は `false`

### is_file
[コード例を見る](../../examples/System.IO/Path.md#is_file)

> **必要な Feature：** `fs`

```rust
#[cfg(feature = "fs")]
pub fn is_file(self) -> bool
```

パスが通常ファイルとして存在しているかを判定します。

* **引数：** なし
* **戻り値：** 通常ファイルであれば `true`、存在しない場合やディレクトリ等の場合は `false`

### is_dir
[コード例を見る](../../examples/System.IO/Path.md#is_dir)

> **必要な Feature：** `fs`

```rust
#[cfg(feature = "fs")]
pub fn is_dir(self) -> bool
```

パスがディレクトリとして存在しているかを判定します。

* **引数：** なし
* **戻り値：** ディレクトリであれば `true`、存在しない場合やファイル等の場合は `false`

### canonicalize
[コード例を見る](../../examples/System.IO/Path.md#canonicalize)

> **必要な Feature：** `fs`

```rust
#[cfg(feature = "fs")]
pub fn canonicalize(self) -> IoResult<PathBuf>
```

OS のファイルシステム API を用いてシンボリックリンク、`.`、`..`、および相対パスをすべて解決した正規の絶対パスを返します。

* **引数：** なし
* **戻り値：** 正規絶対パスを格納した [`IoResult<PathBuf>`](./types/IoError.md)
* **エラー条件：** 対象パスが存在しない場合は [`IoErrorKind::NotFound`](./types/IoError.md)、アクセス権限がない場合は [`IoErrorKind::PermissionDenied`](./types/IoError.md) などの [`IoError`](./types/IoError.md) を返します

### combine
[コード例を見る](../../examples/System.IO/Path.md#combine)

```rust
// impl Path<'static>
pub fn combine(base: impl AsPath, child: impl AsPath) -> PathBuf
```

.NET の `Path.Combine(base, child)` に相当する静的パス結合ヘルパーです。内部で `base.as_path().join(child)` を実行します。

* **引数：**
  * `base: impl AsPath` — ベースとなるパス
  * `child: impl AsPath` — 結合する子パス
* **戻り値：** 結合後の [`PathBuf`](./types/PathBuf.md)

### temp_dir
[コード例を見る](../../examples/System.IO/Path.md#temp_dir)

> **必要な Feature：** `fs`

```rust
// impl Path<'static>
#[cfg(feature = "fs")]
pub fn temp_dir() -> IoResult<PathBuf>
```

現在の OS が提供する一時ディレクトリパス（.NET の `Path.GetTempPath()` に相当）を取得して返します。

* **引数：** なし
* **戻り値：** 一時ディレクトリのパスを格納した [`IoResult<PathBuf>`](./types/IoError.md)
* **エラー条件：** OS 側で一時ディレクトリパスの取得に失敗した場合は [`IoError`](./types/IoError.md) を返します
