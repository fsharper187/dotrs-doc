[仕様トップ](../../index.md) > [System.IO](../index.md) > DirEntry ｜ [この型のコード例一覧へ](../../../examples/System.IO/types/DirEntry.md)

# DirEntry

[`Directory::read_dir`](../Directory.md#read_dir) が返すディレクトリ内の単一エントリ情報です（また [`WalkEntry`](./WalkOptions.md) の `entry` フィールドとしても格納されます）。各エントリのパス・ファイル名・エントリ種別・シンボリックリンクフラグを保持し、必要に応じたメタデータ取得メソッドを提供します。

* **名前空間：** `dotrs::System::IO`（`dotrs::prelude` には含まれないため `dotrs::System::IO::DirEntry` をインポートして使用します）
* **対応する .NET 11 型：** `System.IO.FileSystemInfo`（`DirectoryInfo.EnumerateFileSystemInfos` の要素に相当）
* **必要な Cargo Feature：** `fs`
* **導出トレイト：** `Clone`, `Debug`, `PartialEq`, `Eq`

```rust
#[derive(Clone, Debug, PartialEq, Eq)]
pub struct DirEntry { /* 内部フィールド非公開 */ }
```

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点**
> * **親パス結合済みのスナップショット構造体：** [`Directory::read_dir`](../Directory.md#read_dir) 実行時に親パスとエントリ名を結合した [`PathBuf`](./PathBuf.md) および種別情報をあらかじめ構築して保持するため、`path()`・`file_name()`・`file_type()`・`is_file()`・`is_dir()`・`is_symlink()` は追加のシステムコールを発行せず即座に取得できます。
> * **`.` / `..` エントリの除外：** ディレクトリ列挙時にカレント `.` と親 `..` はプラットフォーム層で除外されるため、`DirEntry` には実際の子エントリのみが含まれます。
> * **メタデータのオンデマンド取得：** ファイルサイズやタイムスタンプ等の詳細情報が必要な場合のみ、[`metadata`](#metadata)（リンク追従）または [`symlink_metadata`](#symlink_metadata)（リンク非追従）を呼び出します。

## メソッド一覧

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `path` | `FileSystemInfo.FullName` 相当 | [`Path<'_>`](../Path.md) | エントリのパス参照を返します | [例](../../../examples/System.IO/types/DirEntry.md#path) |
| `into_path_buf` | 独自拡張 | [`PathBuf`](./PathBuf.md) | エントリを消費して所有権付き [`PathBuf`](./PathBuf.md) を取り出します | [例](../../../examples/System.IO/types/DirEntry.md#into_path_buf) |
| `file_name` | `FileSystemInfo.Name` | `&str` | 親ディレクトリ部分を除いたエントリ名のみを返します | [例](../../../examples/System.IO/types/DirEntry.md#file_name) |
| `file_type` | `Attributes`（種別） | [`FileType`](./FileType.md) | エントリ種別（`File` / `Directory` / `Symlink` / `Other`）を返します（`const fn`） | [例](../../../examples/System.IO/types/DirEntry.md#file_type) |
| `is_file` | `is FileInfo` 相当 | `bool` | 通常ファイルであるかを判定します（`const fn`） | [例](../../../examples/System.IO/types/DirEntry.md#is_file) |
| `is_dir` | `is DirectoryInfo` 相当 | `bool` | ディレクトリであるかを判定します（`const fn`） | [例](../../../examples/System.IO/types/DirEntry.md#is_dir) |
| `is_symlink` | `LinkTarget != null` 相当 | `bool` | シンボリックリンクであるかを判定します（`const fn`） | [例](../../../examples/System.IO/types/DirEntry.md#is_symlink) |
| `metadata` | `FileInfo` / `DirectoryInfo` 属性取得 | [`IoResult<FileMetadata>`](./IoError.md) | リンク先を追従して詳細メタデータを取得します | [例](../../../examples/System.IO/types/DirEntry.md#metadata) |
| `symlink_metadata` | `ResolveLinkTarget` なし属性取得 | [`IoResult<FileMetadata>`](./IoError.md) | リンク先を追従せずにこのエントリ自体のメタデータを取得します | [例](../../../examples/System.IO/types/DirEntry.md#symlink_metadata) |

## メソッド詳細

### path
[コード例を見る](../../../examples/System.IO/types/DirEntry.md#path)

```rust
pub fn path(&self) -> Path<'_>
```

親ディレクトリパスとエントリ名を結合したパススライス [`Path<'_>`](../Path.md) を返します。

* **引数：** なし
* **戻り値：** エントリを指す [`Path<'_>`](../Path.md)

### into_path_buf
[コード例を見る](../../../examples/System.IO/types/DirEntry.md#into_path_buf)

```rust
pub fn into_path_buf(self) -> PathBuf
```

`DirEntry` を消費し、内部に保持していた [`PathBuf`](./PathBuf.md) を再割り当てなしで取り出します。

* **引数：** なし
* **戻り値：** エントリパスを保持する [`PathBuf`](./PathBuf.md)

### file_name
[コード例を見る](../../../examples/System.IO/types/DirEntry.md#file_name)

```rust
pub fn file_name(&self) -> &str
```

親パスを含まない末尾のエントリ名（ファイル名またはサブディレクトリ名）を返します。

* **引数：** なし
* **戻り値：** エントリ名文字列スライス `&str`

### file_type
[コード例を見る](../../../examples/System.IO/types/DirEntry.md#file_type)

```rust
pub const fn file_type(&self) -> FileType
```

ディレクトリ列挙時に記録されたエントリ種別 [`FileType`](./FileType.md) を返します。追加のシステムコールは発生しません。

* **引数：** なし
* **戻り値：** [`FileType`](./FileType.md)

### is_file
[コード例を見る](../../../examples/System.IO/types/DirEntry.md#is_file)

```rust
pub const fn is_file(&self) -> bool
```

`self.file_type()` が [`FileType::File`](./FileType.md) であるかを判定します。

* **引数：** なし
* **戻り値：** 通常ファイルであれば `true`、それ以外は `false`
* **境界挙動：** ファイルを指すシンボリックリンクであっても列挙時点の非追従種別は `FileType::Symlink` のため `false` を返します

### is_dir
[コード例を見る](../../../examples/System.IO/types/DirEntry.md#is_dir)

```rust
pub const fn is_dir(&self) -> bool
```

`self.file_type()` が [`FileType::Directory`](./FileType.md) であるかを判定します。

* **引数：** なし
* **戻り値：** ディレクトリであれば `true`、それ以外は `false`
* **境界挙動：** ディレクトリを指すシンボリックリンクであっても列挙時点の非追従種別は `FileType::Symlink` のため `false` を返します

### is_symlink
[コード例を見る](../../../examples/System.IO/types/DirEntry.md#is_symlink)

```rust
pub const fn is_symlink(&self) -> bool
```

このエントリがシンボリックリンクであるかどうかを返します。

* **引数：** なし
* **戻り値：** シンボリックリンクであれば `true`、それ以外は `false`

### metadata
[コード例を見る](../../../examples/System.IO/types/DirEntry.md#metadata)

```rust
pub fn metadata(&self) -> IoResult<FileMetadata>
```

エントリがシンボリックリンクであればリンク先を追従し、対象実体の [`FileMetadata`](./FileMetadata.md) を OS から取得して返します。

* **引数：** なし
* **戻り値：** [`IoResult<FileMetadata>`](./IoError.md)
* **エラー条件：** エントリが列挙後に削除された場合や壊れたシンボリックリンクの場合は [`IoErrorKind::NotFound`](./IoError.md) 等を返します

### symlink_metadata
[コード例を見る](../../../examples/System.IO/types/DirEntry.md#symlink_metadata)

```rust
pub fn symlink_metadata(&self) -> IoResult<FileMetadata>
```

シンボリックリンクを追従せずに、エントリ自身の [`FileMetadata`](./FileMetadata.md) を OS から取得して返します。

* **引数：** なし
* **戻り値：** [`IoResult<FileMetadata>`](./IoError.md)
* **エラー条件：** エントリが削除された場合やアクセス権限がない場合は [`IoError`](./IoError.md) を返します
