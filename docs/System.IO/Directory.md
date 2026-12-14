[仕様トップ](../index.md) > [System.IO](./index.md) > Directory ｜ [このクラスのコード例一覧へ](../../examples/System.IO/Directory.md)

# Directory

ディレクトリの存在確認・作成・階層一括作成・直下列挙・非再帰階層走査・非再帰一括削除・自己コピー防止付き一括コピー・シンボリックリンク作成・ディスク空き容量取得を提供する操作型 `Directory` です。すべてのメソッドは静的関連関数として提供されます。

* **名前空間：** `dotrs::System::IO`（`dotrs::prelude::Directory` でも再公開）
* **対応する .NET 11 型：** `System.IO.Directory`
* **必要な Cargo Feature：** `fs`

```rust
pub struct Directory;
```

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点**
> * **非再帰スタックによる安全な階層操作：** [`walk_dir`](#walk_dir)・[`walk_dir_with_options`](#walk_dir_with_options)・[`delete_all`](#delete_all)・[`copy_all`](#copy_all) はすべてシステムコールスタックのオーバーフローを防ぐため、再帰呼び出しではなく `Vec` スタックによる反復ループで実装されています。
> * **循環シンボリックリンクの自動検出と既定深さ上限：** `walk_dir` の既定オプション（`WalkOptions::default()`）では `follow_symlinks = false`, `max_depth = Some(256)` が適用されます。`follow_symlinks = true` 指定時も訪問済みディレクトリの `(dev, ino)`（または正規化パス）を記録し、循環シンボリックリンクによる無限ループを防止します。
> * **`delete_all` におけるリンク先実体の保護：** `delete_all` は途中のシンボリックリンクやルート自体がシンボリックリンクであってもリンク先ディレクトリの中身へ踏み込まず、リンクエントリ自体のみを削除します。
> * **`copy_all` における自己サブディレクトリ複製の拒否：** コピー元とコピー先の正規パスを比較し、コピー元自身またはそのサブディレクトリ（未作成の子パスを含む）へのコピーを試みた場合は [`IoErrorKind::InvalidInput`](./types/IoError.md) を返して即座に拒否します。
> * **例外廃止と `AsPath` 統一引数：** 失敗し得る操作はすべて [`IoResult<T>`](./types/IoError.md) を返し、パス引数は [`impl AsPath`](./types/AsPath.md) で統一しています。

## メソッド一覧

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `exists` | `Directory.Exists` | `bool` | 指定パスがディレクトリとして存在するかを判定します | [例](../../examples/System.IO/Directory.md#exists) |
| `create` | `Directory.CreateDirectory`（単層） | [`IoResult<()>`](./types/IoError.md) | 親ディレクトリが存在する前提で単一のディレクトリを作成します | [例](../../examples/System.IO/Directory.md#create) |
| `create_all` | `Directory.CreateDirectory` | [`IoResult<()>`](./types/IoError.md) | 不足している親ディレクトリも含めて多層ディレクトリを作成します | [例](../../examples/System.IO/Directory.md#create_all) |
| `delete` | `Directory.Delete(path, false)` | [`IoResult<()>`](./types/IoError.md) | 空のディレクトリを 1 つ削除します | [例](../../examples/System.IO/Directory.md#delete) |
| `read_dir` | `Directory.GetFileSystemEntries` 相当 | [`IoResult<Vec<DirEntry>>`](./types/DirEntry.md) | 指定ディレクトリ直下のエントリ一覧を取得します | [例](../../examples/System.IO/Directory.md#read_dir) |
| `walk_dir` | `Directory.EnumerateFileSystemEntries`（既定走査） | [`IoResult<Vec<WalkEntry>>`](./types/WalkOptions.md) | 既定オプション（非追従・最大深さ 256）で配下を非再帰走査します | [例](../../examples/System.IO/Directory.md#walk_dir) |
| `walk_dir_with_options` | `EnumerationOptions` 付き列挙 | [`IoResult<Vec<WalkEntry>>`](./types/WalkOptions.md) | 指定した [`WalkOptions`](./types/WalkOptions.md) に従って配下を非再帰走査します | [例](../../examples/System.IO/Directory.md#walk_dir_with_options) |
| `delete_all` | `Directory.Delete(path, true)` | [`IoResult<()>`](./types/IoError.md) | 非空ディレクトリを配下ごと非再帰で削除します（リンク先本体は保護） | [例](../../examples/System.IO/Directory.md#delete_all) |
| `copy_all` | 独自拡張 | [`IoResult<()>`](./types/IoError.md) | ディレクトリ階層全体を非再帰でコピーします | [例](../../examples/System.IO/Directory.md#copy_all) |
| `create_symlink` | `Directory.CreateSymbolicLink` | [`IoResult<()>`](./types/IoError.md) | ディレクトリ向けのシンボリックリンクを作成します | [例](../../examples/System.IO/Directory.md#create_symlink) |
| `space_info` | `DriveInfo`（空き容量プロパティ群） | [`IoResult<DiskSpaceInfo>`](./types/WalkOptions.md) | パスが属するボリュームの総容量・空き容量情報を取得します | [例](../../examples/System.IO/Directory.md#space_info) |

## メソッド詳細

### exists
[コード例を見る](../../examples/System.IO/Directory.md#exists)

```rust
pub fn exists(path: impl AsPath) -> bool
```

指定されたパスが存在し、かつディレクトリ（またはディレクトリへのシンボリックリンク）であるかを判定します。

* **引数：**
  * `path: impl AsPath` — 判定対象のパス
* **戻り値：** ディレクトリが存在する場合は `true`、存在しない場合・通常ファイルの場合・権限不足等で確認できない場合は `false`

### create
[コード例を見る](../../examples/System.IO/Directory.md#create)

```rust
pub fn create(path: impl AsPath) -> IoResult<()>
```

単一の新しいディレクトリを作成します。親ディレクトリが存在しない場合や、対象パスが既に存在する場合はエラーを返します（親ディレクトリごと作成する場合は [`create_all`](#create_all) を使用してください）。

* **引数：**
  * `path: impl AsPath` — 作成するディレクトリのパス
* **戻り値：** 作成に成功した場合は `Ok(())`
* **エラー条件：** 親ディレクトリが存在しない場合は [`IoErrorKind::NotFound`](./types/IoError.md)、既に同名エントリが存在する場合は [`IoErrorKind::AlreadyExists`](./types/IoError.md)、権限不足時は [`IoErrorKind::PermissionDenied`](./types/IoError.md) を返します

### create_all
[コード例を見る](../../examples/System.IO/Directory.md#create_all)

```rust
pub fn create_all(path: impl AsPath) -> IoResult<()>
```

不足している親ディレクトリをルート側から順番にたどり、対象ディレクトリまでを一括作成します。対象パスが既にディレクトリとして存在する場合や空パスの場合はエラーにせず `Ok(())` を返します。

* **引数：**
  * `path: impl AsPath` — 作成するディレクトリのパス
* **戻り値：** 成功時（または既存ディレクトリ時）は `Ok(())`
* **境界挙動：** 並行処理により途中で別スレッド・別プロセスが同一ディレクトリを作成済みとなった場合もエラーにせず正常終了します
* **エラー条件：** 親パスに通常ファイルが存在する場合や権限不足の場合は [`IoError`](./types/IoError.md) を返します

### delete
[コード例を見る](../../examples/System.IO/Directory.md#delete)

```rust
pub fn delete(path: impl AsPath) -> IoResult<()>
```

空のディレクトリを 1 つ削除します。中身を含むディレクトリを削除する場合は [`delete_all`](#delete_all) を使用してください。

* **引数：**
  * `path: impl AsPath` — 削除する空ディレクトリのパス
* **戻り値：** 削除に成功した場合は `Ok(())`
* **エラー条件：** ディレクトリが空でない場合は [`IoErrorKind::DirectoryNotEmpty`](./types/IoError.md)、存在しない場合は [`IoErrorKind::NotFound`](./types/IoError.md) を返します

### read_dir
[コード例を見る](../../examples/System.IO/Directory.md#read_dir)

```rust
pub fn read_dir(path: impl AsPath) -> IoResult<Vec<DirEntry>>
```

指定ディレクトリ直下に存在するすべてのエントリ（`.` と `..` を除く）を取得し、[`DirEntry`](./types/DirEntry.md) のベクタとして返します。エントリの並び順は OS・ファイルシステムに依存します。

* **引数：**
  * `path: impl AsPath` — 列挙対象ディレクトリのパス
* **戻り値：** 直下エントリのベクタを含む [`IoResult<Vec<DirEntry>>`](./types/IoError.md)
* **エラー条件：** パスが存在しない場合は [`IoErrorKind::NotFound`](./types/IoError.md)、アクセス権限がない場合は [`IoErrorKind::PermissionDenied`](./types/IoError.md) を返します

### walk_dir
[コード例を見る](../../examples/System.IO/Directory.md#walk_dir)

```rust
pub fn walk_dir(path: impl AsPath) -> IoResult<Vec<WalkEntry>>
```

既定の [`WalkOptions::default()`](./types/WalkOptions.md)（シンボリックリンク非追従 `follow_symlinks: false`、最大深さ `max_depth: Some(256)`）で、指定ディレクトリ配下のエントリを深さ優先・非再帰スタックで走査します。

* **引数：**
  * `path: impl AsPath` — 走査の起点となるディレクトリのパス
* **戻り値：** 各エントリと深さ（起点直下が `depth = 1`）を格納した [`IoResult<Vec<WalkEntry>>`](./types/WalkOptions.md)
* **エラー条件：** 起点ディレクトリまたは走査中サブディレクトリの読み取りに失敗した場合は [`IoError`](./types/IoError.md) を返します

### walk_dir_with_options
[コード例を見る](../../examples/System.IO/Directory.md#walk_dir_with_options)

```rust
pub fn walk_dir_with_options(
    path: impl AsPath,
    options: WalkOptions,
) -> IoResult<Vec<WalkEntry>>
```

[`WalkOptions`](./types/WalkOptions.md)（シンボリックリンク追従有無および最大走査深さ）を指定して、ディレクトリ配下を非再帰走査します。

* **引数：**
  * `path: impl AsPath` — 走査起点ディレクトリのパス
  * `options: WalkOptions` — 走査オプション（`follow_symlinks`, `max_depth`）
* **戻り値：** [`IoResult<Vec<WalkEntry>>`](./types/WalkOptions.md)
* **境界挙動：**
  * `options.max_depth == Some(0)` の場合は起点ディレクトリのオープン可否を検査したうえで空ベクタ `Ok(Vec::new())` を返します。
  * `options.follow_symlinks == true` の場合は訪問済みディレクトリの識別情報を追跡し、循環リンクを検出した場合は二重に降りず停止します。
* **エラー条件：** 起点または走査対象サブディレクトリの読み取りに失敗した場合は [`IoError`](./types/IoError.md) を返します

### delete_all
[コード例を見る](../../examples/System.IO/Directory.md#delete_all)

```rust
pub fn delete_all(path: impl AsPath) -> IoResult<()>
```

指定ディレクトリおよび配下のファイル・サブディレクトリを非再帰スタックで一括削除します。

* **引数：**
  * `path: impl AsPath` — 削除対象ディレクトリのパス
* **戻り値：** すべて削除できた場合は `Ok(())`
* **境界挙動：** 削除対象ルートまたは配下エントリがシンボリックリンクである場合、リンク先ディレクトリの中身は削除せずシンボリックリンク自体のみを取り除きます
* **エラー条件：** 対象パスが存在しない場合は [`IoErrorKind::NotFound`](./types/IoError.md)、削除権限がない場合やロック中のファイルが存在する場合は [`IoError`](./types/IoError.md) を返します

### copy_all
[コード例を見る](../../examples/System.IO/Directory.md#copy_all)

```rust
pub fn copy_all(from: impl AsPath, to: impl AsPath, overwrite: bool) -> IoResult<()>
```

コピー元ディレクトリ `from` の階層構造（サブディレクトリ・通常ファイル・シンボリックリンク）をコピー先 `to` へ非再帰スタックで複製します。

* **引数：**
  * `from: impl AsPath` — コピー元ディレクトリのパス
  * `to: impl AsPath` — コピー先ディレクトリのパス
  * `overwrite: bool` — コピー先に同名ファイルや同名シンボリックリンクが既に存在する場合に上書きするかどうか
* **戻り値：** 階層全体のコピーに成功した場合は `Ok(())`
* **境界挙動：**
  * `from` と `to` が同じディレクトリを指している場合、または `to` が `from` のサブディレクトリ（未作成ディレクトリ配下を含む）である場合は、無限複製を防ぐため実行前に [`IoErrorKind::InvalidInput`](./types/IoError.md) で拒否します。
  * シンボリックリンクはリンクターゲットを保持したシンボリックリンクとしてコピー先へ再作成されます。
* **エラー条件：**
  * `from` がディレクトリでない場合、または `to` が空文字列・自己配下である場合は [`IoErrorKind::InvalidInput`](./types/IoError.md) を返します。
  * `overwrite == false` でコピー先に同名ファイルが既に存在する場合は [`IoErrorKind::AlreadyExists`](./types/IoError.md) を返します。

### create_symlink
[コード例を見る](../../examples/System.IO/Directory.md#create_symlink)

```rust
pub fn create_symlink(target: impl AsPath, link: impl AsPath) -> IoResult<()>
```

ディレクトリ向けのシンボリックリンクを `link` の位置に作成し、リンク先として `target` を設定します（Windows ではディレクトリ属性フラグ付きリンクとして作成されます）。ファイル向けシンボリックリンクには [`File::create_symlink`](./File.md#create_symlink) を使用してください。

* **引数：**
  * `target: impl AsPath` — リンク先ディレクトリパス（相対パス指定時は `link` の親ディレクトリ基準として解釈されます）
  * `link: impl AsPath` — 作成するシンボリックリンク自身のパス
* **戻り値：** 作成に成功した場合は `Ok(())`
* **エラー条件：** 権限不足（Windows の開発者モード無効時等）の場合は [`IoErrorKind::PermissionDenied`](./types/IoError.md)、既に存在する場合は [`IoErrorKind::AlreadyExists`](./types/IoError.md) を返します

### space_info
[コード例を見る](../../examples/System.IO/Directory.md#space_info)

```rust
pub fn space_info(path: impl AsPath) -> IoResult<DiskSpaceInfo>
```

指定パスが存在する（またはこれから作成される予定の親ディレクトリが存在する）ファイルシステム／ドライブの総容量・空き容量・利用可能容量をバイト単位で取得します。

* **引数：**
  * `path: impl AsPath` — 調査対象のディレクトリまたはファイルパス（未作成ファイル名でも親ディレクトリが存在すれば解決可能です）
* **戻り値：** 総容量・総空き容量・利用可能空き容量を格納した [`IoResult<DiskSpaceInfo>`](./types/WalkOptions.md)
* **エラー条件：** 対象パスおよび親ディレクトリが存在しない場合は [`IoErrorKind::NotFound`](./types/IoError.md) を返します
