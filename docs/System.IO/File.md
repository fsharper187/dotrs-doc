[仕様トップ](../index.md) > [System.IO](./index.md) > File ｜ [このクラスのコード例一覧へ](../../examples/System.IO/File.md)

# File

OS のファイルハンドルを管理し、同期・非同期ストリーム読み書き（`Read` / `Write` / `Seek` / `AsyncRead` / `AsyncWrite`）、一括ファイル操作（全バイト・UTF-8 テキスト・行単位の読み書き／追記）、原子的書き込み置換（`write_atomic*`）、ファイルロック（`FileLockGuard`）、メタデータ取得・属性変更、ハードリンクおよびシンボリックリンク操作を提供する型 `File` です。スコープを抜けると内部の OS ハンドルが自動的にクローズされます。

* **名前空間：** `dotrs::System::IO`（`dotrs::prelude::File` でも再公開）
* **対応する .NET 11 型：** `System.IO.File`（静的ヘルパー群）および `System.IO.FileStream`（ストリーム・ロック操作）
* **必要な Cargo Feature：** `fs`

```rust
pub struct File { /* 内部フィールド非公開 */ }
```

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点**
> * **`File` と `FileStream` の統合：** .NET では一括操作の静的クラス `System.IO.File` とハンドル保持型 `System.IO.FileStream` が分離されていますが、`dotrs` では単一の `File` 型が静的ヘルパー関数とインスタンスのストリーミング操作の両方を提供します。
> * **UTF-8 専用テキスト I/O：** `read_all_text` / `read_lines` / `read_all_lines` / `write_all_text` / `write_all_lines` / `write_atomic_text` はすべて UTF-8 を前提とします。無効な UTF-8 バイト列を検出した場合は置換文字で埋めず [`IoErrorKind::InvalidUtf8`](./types/IoError.md) を返します。
> * **`write_all_lines` の OS 改行コード自動選択：** `write_all_lines` および `write_all_lines_async` は各行の末尾に OS 標準の改行コード（`dotrs_pal::env::NEW_LINE`: Windows では `"\r\n"`、Linux では `"\n"`）を付加します。
> * **原子的書き込み置換 (`write_atomic*`) の標準装備：** 対象ファイルと同一ディレクトリに一時ファイルを作成・フラッシュ（`sync_all`）したうえでリネーム置換するため、書き込み途中のクラッシュによる設定ファイル破損を防ぎます。
> * **RAII ファイルロックと `Arc<RawFile>` 共有：** `lock_exclusive` / `lock_shared` / `try_lock_*` はスコープ終了時に自動解放される [`FileLockGuard`](./types/FileLockGuard.md) を返します。また `AsyncRead` / `AsyncWrite` の各メソッドは内部で `dotrs_async::Task::run` を用いてブロッキングシステムコールをワーカースレッドへ逃がすため、非同期ランタイムのスレッドを占有しません。

## 実装トレイト一覧

| トレイト | 提供メソッド / 備考 |
| :--- | :--- |
| [`Read`](./types/Read.md) | `read`（およびデフォルト実装 `read_exact`, `read_to_end`, `read_to_string`, `take`） |
| [`Write`](./types/Write.md) | `write`, `flush`（およびデフォルト実装 `write_all`） |
| [`Seek`](./types/Seek.md) | `seek`（およびデフォルト実装 `rewind`, `stream_position`） |
| [`AsyncRead`](./types/AsyncRead.md) | `read_async`（およびデフォルト実装 `read_exact_async`, `read_to_end_async`, `read_to_string_async`） |
| [`AsyncWrite`](./types/AsyncWrite.md) | `write_async`, `flush_async`（およびデフォルト実装 `write_all_async`） |

## メソッド一覧

### ファイル開閉・ハンドル操作・ロック

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `open` | `File.OpenRead` | [`IoResult<Self>`](./types/IoError.md) | 既存ファイルを読み取り専用で開きます | [例](../../examples/System.IO/File.md#open) |
| `create` | `File.Create` | [`IoResult<Self>`](./types/IoError.md) | ファイルを新規作成（既存時は長さ 0 へ切り詰め）して書き込み用に開きます | [例](../../examples/System.IO/File.md#create) |
| `create_new` | `FileMode.CreateNew` | [`IoResult<Self>`](./types/IoError.md) | ファイルが存在しない場合のみ新規作成します（既存時は `AlreadyExists`） | [例](../../examples/System.IO/File.md#create_new) |
| `open_rw` | `FileMode.OpenOrCreate`（読み書き） | [`IoResult<Self>`](./types/IoError.md) | 読み書き両用で開きます（存在しない場合は新規作成） | [例](../../examples/System.IO/File.md#open_rw) |
| `append` | `FileMode.Append` | [`IoResult<Self>`](./types/IoError.md) | 末尾追記モードで開きます（存在しない場合は新規作成） | [例](../../examples/System.IO/File.md#append) |
| `len` | `FileStream.Length` | [`IoResult<u64>`](./types/IoError.md) | 開いているファイルのバイト長を返します | [例](../../examples/System.IO/File.md#len) |
| `is_empty` | `FileStream.Length == 0` 相当 | [`IoResult<bool>`](./types/IoError.md) | 開いているファイルが空（0 バイト）かを判定します | [例](../../examples/System.IO/File.md#is_empty) |
| `set_len` | `FileStream.SetLength` | [`IoResult<()>`](./types/IoError.md) | ファイルポインタを動かさずにファイル長を変更します | [例](../../examples/System.IO/File.md#set_len) |
| `sync_all` | `FileStream.Flush(true)` | [`IoResult<()>`](./types/IoError.md) | 変更内容とメタデータを OS ストレージへ同期フラッシュします | [例](../../examples/System.IO/File.md#sync_all) |
| `lock_exclusive` | `FileStream.Lock`（RAII 版） | [`IoResult<FileLockGuard>`](./types/FileLockGuard.md) | ブロッキングで排他ロックを取得し、ガードを返します | [例](../../examples/System.IO/File.md#lock_exclusive) |
| `try_lock_exclusive` | 独自拡張 | [`IoResult<Option<FileLockGuard>>`](./types/FileLockGuard.md) | ノンブロッキングで排他ロックを試みます（競合時は `Ok(None)`） | [例](../../examples/System.IO/File.md#try_lock_exclusive) |
| `lock_shared` | 独自拡張 | [`IoResult<FileLockGuard>`](./types/FileLockGuard.md) | ブロッキングで共有ロックを取得し、ガードを返します | [例](../../examples/System.IO/File.md#lock_shared) |
| `try_lock_shared` | 独自拡張 | [`IoResult<Option<FileLockGuard>>`](./types/FileLockGuard.md) | ノンブロッキングで共有ロックを試みます（競合時は `Ok(None)`） | [例](../../examples/System.IO/File.md#try_lock_shared) |
| `unlock` | `FileStream.Unlock` | [`IoResult<()>`](./types/IoError.md) | 保持しているファイルロックを解放します | [例](../../examples/System.IO/File.md#unlock) |

### 同期一括操作・メタデータ・リンク・原子的書き込み

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `exists` | `File.Exists` | `bool` | 指定パスが通常ファイルとして存在するかを判定します | [例](../../examples/System.IO/File.md#exists) |
| `metadata` | `FileInfo`（追従属性取得） | [`IoResult<FileMetadata>`](./types/FileMetadata.md) | シンボリックリンクを追従してメタデータを取得します | [例](../../examples/System.IO/File.md#metadata) |
| `symlink_metadata` | `ResolveLinkTarget` なし属性取得 | [`IoResult<FileMetadata>`](./types/FileMetadata.md) | シンボリックリンクを追従せずにメタデータを取得します | [例](../../examples/System.IO/File.md#symlink_metadata) |
| `set_modified` | `File.SetLastWriteTimeUtc` | [`IoResult<()>`](./types/IoError.md) | ファイルの最終更新日時を [`UtcDateTime`](../System/UtcDateTime.md) で設定します | [例](../../examples/System.IO/File.md#set_modified) |
| `set_readonly` | `File.SetAttributes`（ReadOnly） | [`IoResult<()>`](./types/IoError.md) | ファイルの読み取り専用属性を設定・解除します | [例](../../examples/System.IO/File.md#set_readonly) |
| `read_all_bytes` | `File.ReadAllBytes` | [`IoResult<Vec<u8>>`](./types/IoError.md) | ファイルの全バイトを一括で読み取ります | [例](../../examples/System.IO/File.md#read_all_bytes) |
| `read_all_text` | `File.ReadAllText` | [`IoResult<String>`](./types/IoError.md) | ファイル全体を UTF-8 テキストとして一括で読み取ります | [例](../../examples/System.IO/File.md#read_all_text) |
| `write_all_bytes` | `File.WriteAllBytes` | [`IoResult<()>`](./types/IoError.md) | バイト列をファイルへ一括書き込みします（新規作成／上書き） | [例](../../examples/System.IO/File.md#write_all_bytes) |
| `write_all_text` | `File.WriteAllText` | [`IoResult<()>`](./types/IoError.md) | UTF-8 テキストをファイルへ一括書き込みします（新規作成／上書き） | [例](../../examples/System.IO/File.md#write_all_text) |
| `append_all_bytes` | `File.AppendAllBytes` | [`IoResult<()>`](./types/IoError.md) | ファイル末尾へバイト列を追記します | [例](../../examples/System.IO/File.md#append_all_bytes) |
| `append_all_text` | `File.AppendAllText` | [`IoResult<()>`](./types/IoError.md) | ファイル末尾へ UTF-8 テキストを追記します | [例](../../examples/System.IO/File.md#append_all_text) |
| `read_lines` | `File.ReadLines` | [`IoResult<Lines<BufReader<File>>>`](./types/Lines.md) | 1 行ずつ遅延読み取りする [`Lines`](./types/Lines.md) イテレータを返します | [例](../../examples/System.IO/File.md#read_lines) |
| `read_all_lines` | `File.ReadAllLines` | [`IoResult<Vec<String>>`](./types/IoError.md) | 全行を `Vec<String>` として一括読み取りします | [例](../../examples/System.IO/File.md#read_all_lines) |
| `write_all_lines` | `File.WriteAllLines` | [`IoResult<()>`](./types/IoError.md) | 各行を OS 改行コード付きで一括書き込みします | [例](../../examples/System.IO/File.md#write_all_lines) |
| `write_atomic` | 独自拡張 | [`IoResult<()>`](./types/IoError.md) | 一時ファイル経由でバイト列を原子的に書き込み・置換します | [例](../../examples/System.IO/File.md#write_atomic) |
| `write_atomic_text` | 独自拡張 | [`IoResult<()>`](./types/IoError.md) | 一時ファイル経由で UTF-8 テキストを原子的に書き込み・置換します | [例](../../examples/System.IO/File.md#write_atomic_text) |
| `copy` | `File.Copy` | [`IoResult<()>`](./types/IoError.md) | ファイルをコピーします（`overwrite` 指定対応） | [例](../../examples/System.IO/File.md#copy) |
| `rename` | `File.Move` | [`IoResult<()>`](./types/IoError.md) | ファイルを移動またはリネームします | [例](../../examples/System.IO/File.md#rename) |
| `delete` | `File.Delete` | [`IoResult<()>`](./types/IoError.md) | ファイルを削除します | [例](../../examples/System.IO/File.md#delete) |
| `create_hard_link` | 独自拡張 | [`IoResult<()>`](./types/IoError.md) | 既存ファイルへのハードリンクを作成します | [例](../../examples/System.IO/File.md#create_hard_link) |
| `create_symlink` | `File.CreateSymbolicLink` | [`IoResult<()>`](./types/IoError.md) | シンボリックリンクを作成します（リンク先の種別を自動判定） | [例](../../examples/System.IO/File.md#create_symlink) |
| `read_link` | `File.ResolveLinkTarget`（非再帰） | [`IoResult<PathBuf>`](./types/PathBuf.md) | シンボリックリンクが指しているターゲットパスを読み取ります | [例](../../examples/System.IO/File.md#read_link) |

### 非同期一括操作・原子的書き込み（`Task::run` ベース）

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `open_async` | 独自拡張 | [`IoResult<Self>`](./types/IoError.md) | 非同期ワーカースレッド上で既存ファイルを読み取り専用で開きます | [例](../../examples/System.IO/File.md#open_async) |
| `create_async` | 独自拡張 | [`IoResult<Self>`](./types/IoError.md) | 非同期ワーカースレッド上でファイルを新規作成・切り詰めして開きます | [例](../../examples/System.IO/File.md#create_async) |
| `read_all_bytes_async` | `File.ReadAllBytesAsync` | [`IoResult<Vec<u8>>`](./types/IoError.md) | ファイルの全バイトを非同期で一括読み取りします | [例](../../examples/System.IO/File.md#read_all_bytes_async) |
| `read_all_text_async` | `File.ReadAllTextAsync` | [`IoResult<String>`](./types/IoError.md) | ファイル全体を UTF-8 テキストとして非同期で一括読み取りします | [例](../../examples/System.IO/File.md#read_all_text_async) |
| `write_all_bytes_async` | `File.WriteAllBytesAsync` | [`IoResult<()>`](./types/IoError.md) | バイト列を非同期で一括書き込みします | [例](../../examples/System.IO/File.md#write_all_bytes_async) |
| `write_all_text_async` | `File.WriteAllTextAsync` | [`IoResult<()>`](./types/IoError.md) | UTF-8 テキストを非同期で一括書き込みします | [例](../../examples/System.IO/File.md#write_all_text_async) |
| `append_all_bytes_async` | `File.AppendAllBytesAsync` | [`IoResult<()>`](./types/IoError.md) | ファイル末尾へバイト列を非同期で追記します | [例](../../examples/System.IO/File.md#append_all_bytes_async) |
| `append_all_text_async` | `File.AppendAllTextAsync` | [`IoResult<()>`](./types/IoError.md) | ファイル末尾へ UTF-8 テキストを非同期で追記します | [例](../../examples/System.IO/File.md#append_all_text_async) |
| `read_all_lines_async` | `File.ReadAllLinesAsync` | [`IoResult<Vec<String>>`](./types/IoError.md) | 全行を非同期で一括読み取りします | [例](../../examples/System.IO/File.md#read_all_lines_async) |
| `write_all_lines_async` | `File.WriteAllLinesAsync` | `impl Future<Output = IoResult<()>>` | 各行を OS 改行コード付きで非同期一括書き込みします | [例](../../examples/System.IO/File.md#write_all_lines_async) |
| `write_atomic_async` | 独自拡張 | [`IoResult<()>`](./types/IoError.md) | 非同期ワーカー上でバイト列を原子的に書き込み・置換します | [例](../../examples/System.IO/File.md#write_atomic_async) |
| `write_atomic_text_async` | 独自拡張 | [`IoResult<()>`](./types/IoError.md) | 非同期ワーカー上で UTF-8 テキストを原子的に書き込み・置換します | [例](../../examples/System.IO/File.md#write_atomic_text_async) |

### トレイト実装メソッド

| メソッド | 実装トレイト | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `read` | [`Read`](./types/Read.md) | [`IoResult<usize>`](./types/IoError.md) | 現在位置から `buf` へ同期読み取りを行います | [例](../../examples/System.IO/File.md#read) |
| `write` | [`Write`](./types/Write.md) | [`IoResult<usize>`](./types/IoError.md) | 現在位置へ `buf` の同期書き込みを行います | [例](../../examples/System.IO/File.md#write) |
| `flush` | [`Write`](./types/Write.md) | [`IoResult<()>`](./types/IoError.md) | OS ファイルハンドルをフラッシュします | [例](../../examples/System.IO/File.md#flush) |
| `seek` | [`Seek`](./types/Seek.md) | [`IoResult<u64>`](./types/IoError.md) | [`SeekFrom`](./types/SeekFrom.md) 基準でファイル位置を移動します | [例](../../examples/System.IO/File.md#seek) |
| `read_async` | [`AsyncRead`](./types/AsyncRead.md) | [`IoResult<usize>`](./types/IoError.md) | ワーカースレッド上で非同期読み取りを行います | [例](../../examples/System.IO/File.md#read_async) |
| `write_async` | [`AsyncWrite`](./types/AsyncWrite.md) | [`IoResult<usize>`](./types/IoError.md) | ワーカースレッド上で非同期書き込みを行います | [例](../../examples/System.IO/File.md#write_async) |
| `flush_async` | [`AsyncWrite`](./types/AsyncWrite.md) | [`IoResult<()>`](./types/IoError.md) | ワーカースレッド上で非同期フラッシュを行います | [例](../../examples/System.IO/File.md#flush_async) |

## メソッド詳細

### open
[コード例を見る](../../examples/System.IO/File.md#open)

```rust
pub fn open(path: impl AsPath) -> IoResult<Self>
```

指定された既存ファイルを読み取り専用モード（`FileOpenMode::Read`）で開きます。

* **引数：**
  * `path: impl AsPath` — 開くファイルのパス
* **戻り値：** [`IoResult<File>`](./types/IoError.md)
* **エラー条件：** ファイルが存在しない場合は [`IoErrorKind::NotFound`](./types/IoError.md)、権限不足時は [`IoErrorKind::PermissionDenied`](./types/IoError.md) を返します

### create
[コード例を見る](../../examples/System.IO/File.md#create)

```rust
pub fn create(path: impl AsPath) -> IoResult<Self>
```

ファイルを書き込み用に作成します（`FileOpenMode::Create`）。既に同名ファイルが存在する場合は内容を長さ `0` に切り詰めて上書きします。

* **引数：**
  * `path: impl AsPath` — 作成するファイルのパス
* **戻り値：** [`IoResult<File>`](./types/IoError.md)
* **エラー条件：** 親ディレクトリが存在しない場合は [`IoErrorKind::NotFound`](./types/IoError.md)、対象がディレクトリの場合や権限不足時は [`IoError`](./types/IoError.md) を返します

### create_new
[コード例を見る](../../examples/System.IO/File.md#create_new)

```rust
pub fn create_new(path: impl AsPath) -> IoResult<Self>
```

ファイルが存在しない場合のみ新規作成して書き込み用に開きます（`FileOpenMode::CreateNew`）。既存ファイルの上書きを防ぎたい場合やロックファイル作成に有用です。

* **引数：**
  * `path: impl AsPath` — 新規作成するファイルのパス
* **戻り値：** [`IoResult<File>`](./types/IoError.md)
* **エラー条件：** 既にファイル（またはエントリ）が存在する場合は [`IoErrorKind::AlreadyExists`](./types/IoError.md) を返します

### open_rw
[コード例を見る](../../examples/System.IO/File.md#open_rw)

```rust
pub fn open_rw(path: impl AsPath) -> IoResult<Self>
```

読み取りおよび書き込みの両用モード（`FileOpenMode::OpenOrCreate`）でファイルを開きます。ファイルが存在しない場合は新規作成され、既に存在する場合は既存内容を保持したまま開きます。

* **引数：**
  * `path: impl AsPath` — 開くまたは作成するファイルのパス
* **戻り値：** [`IoResult<File>`](./types/IoError.md)
* **エラー条件：** 親ディレクトリが存在しない場合や読み取り専用ファイルを開こうとした場合は [`IoError`](./types/IoError.md) を返します

### append
[コード例を見る](../../examples/System.IO/File.md#append)

```rust
pub fn append(path: impl AsPath) -> IoResult<Self>
```

末尾追記モード（`FileOpenMode::Append`）でファイルを開きます。存在しない場合は新規作成されます。書き込みは常にファイル末尾へ追記されます。

* **引数：**
  * `path: impl AsPath` — 追記対象ファイルのパス
* **戻り値：** [`IoResult<File>`](./types/IoError.md)
* **エラー条件：** 親ディレクトリが存在しない場合や権限不足時は [`IoError`](./types/IoError.md) を返します

### len
[コード例を見る](../../examples/System.IO/File.md#len)

```rust
pub fn len(&self) -> IoResult<u64>
```

開いているファイルハンドルから現在のファイルサイズをバイト単位で取得します。

* **引数：** なし
* **戻り値：** ファイル長（`Ok(u64)`）
* **エラー条件：** OS からのサイズ問い合わせが失敗した場合は [`IoError`](./types/IoError.md) を返します

### is_empty
[コード例を見る](../../examples/System.IO/File.md#is_empty)

```rust
pub fn is_empty(&self) -> IoResult<bool>
```

`self.len()? == 0` によりファイルが空（0 バイト）かどうかを判定します。

* **引数：** なし
* **戻り値：** 0 バイトであれば `Ok(true)`、1 バイト以上であれば `Ok(false)`
* **エラー条件：** `self.len()` がエラーとなった場合はその [`IoError`](./types/IoError.md) を返します

### set_len
[コード例を見る](../../examples/System.IO/File.md#set_len)

```rust
pub fn set_len(&self, size: u64) -> IoResult<()>
```

現在のファイルポインタ（読み書き位置）を変更せずに、ファイルのサイズを `size` バイトへ変更します。

* **引数：**
  * `size: u64` — 新しいファイルサイズ（バイト単位）
* **戻り値：** 成功時は `Ok(())`
* **境界挙動：** 現在の長さより小さい `size` を指定した場合は末尾データが切り詰められ、現在の長さより大きい `size` を指定した場合は拡張部分が `0u8` で埋められます（シーク位置自体は維持されます）
* **エラー条件：** 書き込み権限なしで開かれたハンドルに対して呼び出した場合やディスク容量不足時は [`IoError`](./types/IoError.md) を返します

### sync_all
[コード例を見る](../../examples/System.IO/File.md#sync_all)

```rust
pub fn sync_all(&self) -> IoResult<()>
```

OS 側のバッファにある未書き出しデータおよびメタデータを永続ストレージへフラッシュ同期します。

* **引数：** なし
* **戻り値：** 成功時は `Ok(())`
* **エラー条件：** ディスク I/O エラーや対象ハンドルが無効な場合は [`IoError`](./types/IoError.md) を返します

### lock_exclusive
[コード例を見る](../../examples/System.IO/File.md#lock_exclusive)

```rust
pub fn lock_exclusive(&self) -> IoResult<FileLockGuard>
```

他のプロセスまたは別ハンドルが共有／排他ロックを保持している場合は解放されるまでブロッキング待機し、ファイル全体に対する排他ロックを取得して [`FileLockGuard`](./types/FileLockGuard.md) を返します。

* **引数：** なし
* **戻り値：** 解放用 RAII ガードを含む [`IoResult<FileLockGuard>`](./types/FileLockGuard.md)
* **エラー条件：** ロック取得のシステムコールが失敗した場合は [`IoError`](./types/IoError.md) を返します

### try_lock_exclusive
[コード例を見る](../../examples/System.IO/File.md#try_lock_exclusive)

```rust
pub fn try_lock_exclusive(&self) -> IoResult<Option<FileLockGuard>>
```

ブロッキングせずに排他ロックの取得を試みます。他の共有／排他ロックと競合している場合は即座に `Ok(None)` を返します。

* **引数：** なし
* **戻り値：** 取得成功時は `Ok(Some(FileLockGuard))`、競合時は `Ok(None)`
* **エラー条件：** 競合以外の OS エラーが発生した場合は `Err(IoError)` を返します

### lock_shared
[コード例を見る](../../examples/System.IO/File.md#lock_shared)

```rust
pub fn lock_shared(&self) -> IoResult<FileLockGuard>
```

他のハンドルが排他ロックを保持している場合は解放されるまでブロッキング待機し、ファイル全体に対する共有ロック（複数の読み取り側で同時に保持可能）を取得して [`FileLockGuard`](./types/FileLockGuard.md) を返します。

* **引数：** なし
* **戻り値：** [`IoResult<FileLockGuard>`](./types/FileLockGuard.md)
* **エラー条件：** OS 側のロック取得が失敗した場合は [`IoError`](./types/IoError.md) を返します

### try_lock_shared
[コード例を見る](../../examples/System.IO/File.md#try_lock_shared)

```rust
pub fn try_lock_shared(&self) -> IoResult<Option<FileLockGuard>>
```

ブロッキングせずに共有ロックの取得を試みます。既に排他ロックが保持されている場合は待機せず `Ok(None)` を返します。

* **引数：** なし
* **戻り値：** 取得成功時は `Ok(Some(FileLockGuard))`、排他ロックとの競合時は `Ok(None)`
* **エラー条件：** 競合以外の OS エラーが発生した場合は `Err(IoError)` を返します

### unlock
[コード例を見る](../../examples/System.IO/File.md#unlock)

```rust
pub fn unlock(&self) -> IoResult<()>
```

この `File` ハンドルが保持しているロックを直接解放します。通常は `lock_*` が返す [`FileLockGuard`](./types/FileLockGuard.md) の `Drop` または [`FileLockGuard::unlock`](./types/FileLockGuard.md#unlock) を使用することを推奨します。

* **引数：** なし
* **戻り値：** 解放成功時は `Ok(())`
* **エラー条件：** OS 側のロック解放に失敗した場合は [`IoError`](./types/IoError.md) を返します

### exists
[コード例を見る](../../examples/System.IO/File.md#exists)

```rust
pub fn exists(path: impl AsPath) -> bool
```

指定されたパスが存在し、かつ通常ファイル（または通常ファイルへの有効なシンボリックリンク）であるかを判定します。

* **引数：**
  * `path: impl AsPath` — 判定対象パス
* **戻り値：** 通常ファイルとして存在すれば `true`、存在しない場合・ディレクトリである場合・壊れたシンボリックリンクの場合は `false`

### metadata
[コード例を見る](../../examples/System.IO/File.md#metadata)

```rust
pub fn metadata(path: impl AsPath) -> IoResult<FileMetadata>
```

指定パスの [`FileMetadata`](./types/FileMetadata.md) を取得します。パスがシンボリックリンクの場合はリンク先を追従し、ターゲット実体のメタデータを返します。

* **引数：**
  * `path: impl AsPath` — メタデータを取得するファイルまたはディレクトリのパス
* **戻り値：** [`IoResult<FileMetadata>`](./types/FileMetadata.md)
* **エラー条件：** パスが存在しない場合や壊れたシンボリックリンクの場合は [`IoErrorKind::NotFound`](./types/IoError.md) を返します

### symlink_metadata
[コード例を見る](../../examples/System.IO/File.md#symlink_metadata)

```rust
pub fn symlink_metadata(path: impl AsPath) -> IoResult<FileMetadata>
```

シンボリックリンクを追従せずに、パス自身の [`FileMetadata`](./types/FileMetadata.md) を取得します。リンク先が存在しない壊れたシンボリックリンクに対してもリンク自身のメタデータを取得できます。

* **引数：**
  * `path: impl AsPath` — 調査対象パス
* **戻り値：** [`IoResult<FileMetadata>`](./types/FileMetadata.md)
* **エラー条件：** パス自体が存在しない場合は [`IoErrorKind::NotFound`](./types/IoError.md) を返します

### set_modified
[コード例を見る](../../examples/System.IO/File.md#set_modified)

```rust
pub fn set_modified(path: impl AsPath, time: UtcDateTime) -> IoResult<()>
```

指定ファイルの最終更新日時を [`UtcDateTime`](../System/UtcDateTime.md)（Unix ナノ秒精度、ファイルシステムの分解能に丸められます）で更新します。

* **引数：**
  * `path: impl AsPath` — 対象ファイルパス
  * `time: UtcDateTime` — 設定する UTC 更新日時
* **戻り値：** 成功時は `Ok(())`
* **エラー条件：** ファイルが存在しない場合は [`IoErrorKind::NotFound`](./types/IoError.md)、権限不足時は [`IoErrorKind::PermissionDenied`](./types/IoError.md) を返します

### set_readonly
[コード例を見る](../../examples/System.IO/File.md#set_readonly)

```rust
pub fn set_readonly(path: impl AsPath, readonly: bool) -> IoResult<()>
```

指定ファイルの読み取り専用属性を設定（`readonly = true`）または解除（`readonly = false`）します。

* **引数：**
  * `path: impl AsPath` — 対象ファイルパス
  * `readonly: bool` — 読み取り専用にする場合は `true`、書き込み可能に戻す場合は `false`
* **戻り値：** 成功時は `Ok(())`
* **エラー条件：** 対象が存在しない場合や権限変更が許可されていない場合は [`IoError`](./types/IoError.md) を返します

### read_all_bytes
[コード例を見る](../../examples/System.IO/File.md#read_all_bytes)

```rust
pub fn read_all_bytes(path: impl AsPath) -> IoResult<Vec<u8>>
```

指定ファイルを読み取り専用で開き、先頭から終端（EOF）までの全バイト列を `Vec<u8>` に読み取って返します。ファイル長が取得できた場合は事前に容量を予約して読み取ります。

* **引数：**
  * `path: impl AsPath` — 読み取るファイルのパス
* **戻り値：** ファイル内容全バイトを格納した [`IoResult<Vec<u8>>`](./types/IoError.md)
* **エラー条件：** ファイルが存在しない場合や読み取り I/O エラー時は [`IoError`](./types/IoError.md) を返します

### read_all_text
[コード例を見る](../../examples/System.IO/File.md#read_all_text)

```rust
pub fn read_all_text(path: impl AsPath) -> IoResult<String>
```

指定ファイルの全バイトを読み取り、有効な UTF-8 文字列として検証・変換した `String` を返します。

* **引数：**
  * `path: impl AsPath` — 読み取るテキストファイルのパス
* **戻り値：** [`IoResult<String>`](./types/IoError.md)
* **エラー条件：** ファイル内容に不正な UTF-8 バイト列が含まれていた場合は [`IoErrorKind::InvalidUtf8`](./types/IoError.md) を返します

### write_all_bytes
[コード例を見る](../../examples/System.IO/File.md#write_all_bytes)

```rust
pub fn write_all_bytes(path: impl AsPath, bytes: &[u8]) -> IoResult<()>
```

指定パスを新規作成（既存の場合は長さ 0 に切り詰め）して開き、`bytes` の全バイトを書き込みます。

* **引数：**
  * `path: impl AsPath` — 書き込み先ファイルパス
  * `bytes: &[u8]` — 書き込むバイト列
* **戻り値：** 成功時は `Ok(())`
* **エラー条件：** 親ディレクトリ不在・権限不足・ディスク容量不足時は [`IoError`](./types/IoError.md) を返します

### write_all_text
[コード例を見る](../../examples/System.IO/File.md#write_all_text)

```rust
pub fn write_all_text(path: impl AsPath, text: &str) -> IoResult<()>
```

UTF-8 文字列 `text` のバイト列をファイルへ一括書き込みします（既存ファイルは上書き）。

* **引数：**
  * `path: impl AsPath` — 書き込み先ファイルパス
  * `text: &str` — 書き込む UTF-8 文字列
* **戻り値：** 成功時は `Ok(())`

### append_all_bytes
[コード例を見る](../../examples/System.IO/File.md#append_all_bytes)

```rust
pub fn append_all_bytes(path: impl AsPath, bytes: &[u8]) -> IoResult<()>
```

指定パスを末尾追記モードで開き（存在しなければ新規作成）、`bytes` を末尾へ一括追記します。

* **引数：**
  * `path: impl AsPath` — 追記先ファイルパス
  * `bytes: &[u8]` — 追記するバイト列
* **戻り値：** 成功時は `Ok(())`

### append_all_text
[コード例を見る](../../examples/System.IO/File.md#append_all_text)

```rust
pub fn append_all_text(path: impl AsPath, text: &str) -> IoResult<()>
```

UTF-8 文字列 `text` をファイル末尾へ一括追記します（存在しなければ新規作成）。

* **引数：**
  * `path: impl AsPath` — 追記先ファイルパス
  * `text: &str` — 追記する UTF-8 文字列
* **戻り値：** 成功時は `Ok(())`

### read_lines
[コード例を見る](../../examples/System.IO/File.md#read_lines)

```rust
pub fn read_lines(path: impl AsPath) -> IoResult<Lines<BufReader<File>>>
```

指定ファイルを開いて [`BufReader<File>`](./BufReader.md) でラップし、1 行ずつ遅延反復する [`Lines<BufReader<File>>`](./types/Lines.md) イテレータを返します。巨大なファイルをメモリに全展開せずに行処理する場合に最適です。各行末尾の `\n` と `\r\n` は自動的に除去されます。

* **引数：**
  * `path: impl AsPath` — 読み取るファイルのパス
* **戻り値：** [`IoResult<Lines<BufReader<File>>>`](./types/Lines.md)
* **エラー条件：** オープン時のエラーは即座に返却し、反復中の I/O エラーや不正 UTF-8 はイテレータ要素の `Some(Err(IoError))` として返します

### read_all_lines
[コード例を見る](../../examples/System.IO/File.md#read_all_lines)

```rust
pub fn read_all_lines(path: impl AsPath) -> IoResult<Vec<String>>
```

ファイルの全行（末尾の `\n` / `\r\n` 除去済み）を読み取り、`Vec<String>` として一括返却します。

* **引数：**
  * `path: impl AsPath` — 読み取るファイルのパス
* **戻り値：** 全行のベクタを含む [`IoResult<Vec<String>>`](./types/IoError.md)
* **エラー条件：** オープン失敗、読み取り I/O エラー、または不正 UTF-8 検出時（[`IoErrorKind::InvalidUtf8`](./types/IoError.md)）にエラーを返します

### write_all_lines
[コード例を見る](../../examples/System.IO/File.md#write_all_lines)

```rust
pub fn write_all_lines<I, S>(path: impl AsPath, lines: I) -> IoResult<()>
where
    I: IntoIterator<Item = S>,
    S: AsRef<str>,
```

イテレータ `lines` の各要素を連結し、各行末尾に OS 標準の改行コード（`dotrs_pal::env::NEW_LINE`: Windows は `\r\n`、Linux は `\n`）を付加してファイルへ一括書き込みします。`&[&str]` や `&[String]`、`Vec<String>` などをそのまま渡せます。

* **引数：**
  * `path: impl AsPath` — 書き込み先ファイルパス
  * `lines: I` — `AsRef<str>` 要素を列挙するイテレータ
* **戻り値：** 成功時は `Ok(())`

### write_atomic
[コード例を見る](../../examples/System.IO/File.md#write_atomic)

```rust
pub fn write_atomic(path: impl AsPath, bytes: &[u8]) -> IoResult<()>
```

`path` と同じ親ディレクトリに一時ファイル（`.tmp_<32桁16進数>.atomic`）を作成して `bytes` を全量書き込み、`sync_all()` でストレージ同期したうえで `path` へ原子的リネーム置換を行います。

* **引数：**
  * `path: impl AsPath` — 最終保存先のファイルパス
  * `bytes: &[u8]` — 書き込むバイト列
* **戻り値：** 原子的置換に成功した場合は `Ok(())`
* **境界挙動：**
  * `path` に親ディレクトリ部分がない単一ファイル名（例：`"config.json"`）が渡された場合はカレントディレクトリ `"."` に一時ファイルを作成します。
  * 書き込みやリネーム（例：置換先が既存ディレクトリの場合など）に失敗した場合は、作成された一時ファイルは `Drop` によって自動削除され、既存の `path` の内容も破壊されません。
* **エラー条件：** `path` が空文字列の場合や親ディレクトリを特定できない場合は [`IoErrorKind::InvalidInput`](./types/IoError.md)、親ディレクトリが存在しない場合は [`IoErrorKind::NotFound`](./types/IoError.md) を返します

### write_atomic_text
[コード例を見る](../../examples/System.IO/File.md#write_atomic_text)

```rust
pub fn write_atomic_text(path: impl AsPath, text: &str) -> IoResult<()>
```

[`write_atomic`](#write_atomic) の UTF-8 テキスト版です。`text.as_bytes()` を一時ファイル経由で原子的に書き込み・置換します。

* **引数：**
  * `path: impl AsPath` — 最終保存先のファイルパス
  * `text: &str` — 書き込む UTF-8 文字列
* **戻り値：** 成功時は `Ok(())`

### copy
[コード例を見る](../../examples/System.IO/File.md#copy)

```rust
pub fn copy(from: impl AsPath, to: impl AsPath, overwrite: bool) -> IoResult<()>
```

ファイルを `from` から `to` へコピーします。`overwrite == false` のときに `to` が既に存在するとエラーになります。

* **引数：**
  * `from: impl AsPath` — コピー元ファイルパス
  * `to: impl AsPath` — コピー先ファイルパス
  * `overwrite: bool` — コピー先の既存ファイルを上書き許可する場合は `true`
* **戻り値：** コピー成功時は `Ok(())`
* **エラー条件：** `from` が存在しない場合は [`IoErrorKind::NotFound`](./types/IoError.md)、`overwrite == false` で `to` が既に存在する場合は [`IoErrorKind::AlreadyExists`](./types/IoError.md) を返します

### rename
[コード例を見る](../../examples/System.IO/File.md#rename)

```rust
pub fn rename(from: impl AsPath, to: impl AsPath) -> IoResult<()>
```

ファイル（またはディレクトリ）の名前変更または移動を行います。同一ファイルシステム内では原子的置換として動作します。

* **引数：**
  * `from: impl AsPath` — 変更前のパス
  * `to: impl AsPath` — 変更後のパス
* **戻り値：** 成功時は `Ok(())`
* **エラー条件：** `from` が存在しない場合は [`IoErrorKind::NotFound`](./types/IoError.md)、異なるファイルシステム間での移動など OS が許可しない場合は [`IoError`](./types/IoError.md) を返します

### delete
[コード例を見る](../../examples/System.IO/File.md#delete)

```rust
pub fn delete(path: impl AsPath) -> IoResult<()>
```

指定されたファイルを削除します。

* **引数：**
  * `path: impl AsPath` — 削除対象ファイルのパス
* **戻り値：** 削除成功時は `Ok(())`
* **エラー条件：** ファイルが存在しない場合は [`IoErrorKind::NotFound`](./types/IoError.md)、権限不足や別ハンドルが排他保持中の場合は [`IoError`](./types/IoError.md) を返します

### create_hard_link
[コード例を見る](../../examples/System.IO/File.md#create_hard_link)

```rust
pub fn create_hard_link(original: impl AsPath, link: impl AsPath) -> IoResult<()>
```

既存の通常ファイル `original` に対して同じ実体データを指すハードリンク `link` を作成します。元のパスを削除してもリンク先が残っていればデータは保持されます。

* **引数：**
  * `original: impl AsPath` — リンク元となる既存ファイルパス
  * `link: impl AsPath` — 新しく作成するハードリンクのパス
* **戻り値：** 作成成功時は `Ok(())`
* **エラー条件：** `original` が存在しない場合は [`IoErrorKind::NotFound`](./types/IoError.md)、`link` が既に存在する場合は [`IoErrorKind::AlreadyExists`](./types/IoError.md) を返します

### create_symlink
[コード例を見る](../../examples/System.IO/File.md#create_symlink)

```rust
pub fn create_symlink(target: impl AsPath, link: impl AsPath) -> IoResult<()>
```

シンボリックリンク `link` を作成し、リンク先として `target` を設定します。`target` が相対パスの場合は `link` の親ディレクトリ基準でディレクトリかどうかを自動判定し、ファイル／ディレクトリのいずれに対するリンクも作成します（明示的にディレクトリ向けリンクを作成する場合は [`Directory::create_symlink`](./Directory.md#create_symlink) を使用できます）。

* **引数：**
  * `target: impl AsPath` — リンク先のパス
  * `link: impl AsPath` — 作成するシンボリックリンクのパス
* **戻り値：** 作成成功時は `Ok(())`
* **エラー条件：** Windows で開発者モード無効・管理者権限なし等により権限がない場合は [`IoErrorKind::PermissionDenied`](./types/IoError.md)、既に存在する場合は [`IoErrorKind::AlreadyExists`](./types/IoError.md) を返します

### read_link
[コード例を見る](../../examples/System.IO/File.md#read_link)

```rust
pub fn read_link(path: impl AsPath) -> IoResult<PathBuf>
```

シンボリックリンク `path` 自体が保持しているターゲットパスを 1 段階だけ読み取り、[`PathBuf`](./types/PathBuf.md) として返します。リンク先が存在しない壊れたシンボリックリンクでもターゲットパスを読み取れます。

* **引数：**
  * `path: impl AsPath` — 読み取るシンボリックリンクのパス
* **戻り値：** ターゲットパスを格納した [`IoResult<PathBuf>`](./types/PathBuf.md)
* **エラー条件：** 対象が存在しない場合は [`IoErrorKind::NotFound`](./types/IoError.md)、シンボリックリンクではない場合は [`IoErrorKind::InvalidInput`](./types/IoError.md) 等を返します

### open_async
[コード例を見る](../../examples/System.IO/File.md#open_async)

```rust
pub async fn open_async(path: impl AsPath) -> IoResult<Self>
```

`dotrs_async::Task::run` を用いてワーカースレッド上で既存ファイルを読み取り専用モードで非同期に開きます。

* **引数：**
  * `path: impl AsPath` — 開くファイルのパス
* **戻り値：** [`IoResult<File>`](./types/IoError.md)

### create_async
[コード例を見る](../../examples/System.IO/File.md#create_async)

```rust
pub async fn create_async(path: impl AsPath) -> IoResult<Self>
```

`dotrs_async::Task::run` を用いてワーカースレッド上でファイルを新規作成（既存時は切り詰め）して非同期に開きます。

* **引数：**
  * `path: impl AsPath` — 作成するファイルのパス
* **戻り値：** [`IoResult<File>`](./types/IoError.md)

### read_all_bytes_async
[コード例を見る](../../examples/System.IO/File.md#read_all_bytes_async)

```rust
pub async fn read_all_bytes_async(path: impl AsPath) -> IoResult<Vec<u8>>
```

ワーカースレッド上で [`read_all_bytes`](#read_all_bytes) を非同期実行し、ファイルの全バイトを取得します。

* **引数：**
  * `path: impl AsPath` — 読み取るファイルのパス
* **戻り値：** [`IoResult<Vec<u8>>`](./types/IoError.md)

### read_all_text_async
[コード例を見る](../../examples/System.IO/File.md#read_all_text_async)

```rust
pub async fn read_all_text_async(path: impl AsPath) -> IoResult<String>
```

ワーカースレッド上で [`read_all_text`](#read_all_text) を非同期実行し、UTF-8 テキスト全体を取得します。

* **引数：**
  * `path: impl AsPath` — 読み取るファイルのパス
* **戻り値：** [`IoResult<String>`](./types/IoError.md)

### write_all_bytes_async
[コード例を見る](../../examples/System.IO/File.md#write_all_bytes_async)

```rust
pub async fn write_all_bytes_async(path: impl AsPath, bytes: &[u8]) -> IoResult<()>
```

`path` と `bytes` を所有型へ複製したうえでワーカースレッド上へ送り、全バイトを一括書き込みします。

* **引数：**
  * `path: impl AsPath` — 書き込み先ファイルパス
  * `bytes: &[u8]` — 書き込むバイト列
* **戻り値：** [`IoResult<()>`](./types/IoError.md)

### write_all_text_async
[コード例を見る](../../examples/System.IO/File.md#write_all_text_async)

```rust
pub async fn write_all_text_async(path: impl AsPath, text: &str) -> IoResult<()>
```

UTF-8 文字列 `text` をワーカースレッド上で非同期に一括書き込みします。

* **引数：**
  * `path: impl AsPath` — 書き込み先ファイルパス
  * `text: &str` — 書き込む UTF-8 文字列
* **戻り値：** [`IoResult<()>`](./types/IoError.md)

### append_all_bytes_async
[コード例を見る](../../examples/System.IO/File.md#append_all_bytes_async)

```rust
pub async fn append_all_bytes_async(path: impl AsPath, bytes: &[u8]) -> IoResult<()>
```

ワーカースレッド上でファイル末尾へバイト列を非同期に追記します。

* **引数：**
  * `path: impl AsPath` — 追記先ファイルパス
  * `bytes: &[u8]` — 追記するバイト列
* **戻り値：** [`IoResult<()>`](./types/IoError.md)

### append_all_text_async
[コード例を見る](../../examples/System.IO/File.md#append_all_text_async)

```rust
pub async fn append_all_text_async(path: impl AsPath, text: &str) -> IoResult<()>
```

ワーカースレッド上でファイル末尾へ UTF-8 テキストを非同期に追記します。

* **引数：**
  * `path: impl AsPath` — 追記先ファイルパス
  * `text: &str` — 追記する UTF-8 文字列
* **戻り値：** [`IoResult<()>`](./types/IoError.md)

### read_all_lines_async
[コード例を見る](../../examples/System.IO/File.md#read_all_lines_async)

```rust
pub async fn read_all_lines_async(path: impl AsPath) -> IoResult<Vec<String>>
```

ワーカースレッド上で全行を読み取り（`\n` / `\r\n` 除去済み）、`Vec<String>` として返却します。

* **引数：**
  * `path: impl AsPath` — 読み取るファイルのパス
* **戻り値：** [`IoResult<Vec<String>>`](./types/IoError.md)

### write_all_lines_async
[コード例を見る](../../examples/System.IO/File.md#write_all_lines_async)

```rust
pub fn write_all_lines_async<I, S>(
    path: impl AsPath,
    lines: I,
) -> impl Future<Output = IoResult<()>>
where
    I: IntoIterator<Item = S>,
    S: AsRef<str>,
```

呼び出し時点で `lines` を OS 改行コード付きのバイト列へエンコードしたうえで、`Future` を返します（`.await` によりワーカースレッドで書き込みを実行します）。借用イテレータ `&["a", "b"]` を返り値 `Future` のライフタイムに縛られずそのまま渡せます。

* **引数：**
  * `path: impl AsPath` — 書き込み先ファイルパス
  * `lines: I` — `AsRef<str>` 要素を列挙するイテレータ
* **戻り値：** 完了時に `IoResult<()>` を出力する `Future`

### write_atomic_async
[コード例を見る](../../examples/System.IO/File.md#write_atomic_async)

```rust
pub async fn write_atomic_async(path: impl AsPath, bytes: &[u8]) -> IoResult<()>
```

ワーカースレッド上で [`write_atomic`](#write_atomic) を実行し、同一ディレクトリの一時ファイル経由でバイト列を原子的に書き込み・置換します。

* **引数：**
  * `path: impl AsPath` — 保存先ファイルパス
  * `bytes: &[u8]` — 書き込むバイト列
* **戻り値：** [`IoResult<()>`](./types/IoError.md)

### write_atomic_text_async
[コード例を見る](../../examples/System.IO/File.md#write_atomic_text_async)

```rust
pub async fn write_atomic_text_async(path: impl AsPath, text: &str) -> IoResult<()>
```

ワーカースレッド上で [`write_atomic_text`](#write_atomic_text) を実行し、UTF-8 テキストを原子的に書き込み・置換します。

* **引数：**
  * `path: impl AsPath` — 保存先ファイルパス
  * `text: &str` — 書き込む UTF-8 文字列
* **戻り値：** [`IoResult<()>`](./types/IoError.md)

### read
[コード例を見る](../../examples/System.IO/File.md#read)

```rust
// impl Read for File
fn read(&mut self, buf: &mut [u8]) -> IoResult<usize>
```

現在のファイルポインタ位置から最大 `buf.len()` バイトを読み取り、位置を進めます。

* **引数：**
  * `buf: &mut [u8]` — 読み取りデータを格納するバッファ
* **戻り値：** 読み取ったバイト数（EOF 到達時は `Ok(0)`）

### write
[コード例を見る](../../examples/System.IO/File.md#write)

```rust
// impl Write for File
fn write(&mut self, buf: &[u8]) -> IoResult<usize>
```

現在のファイルポインタ位置（追記モード時はファイル末尾）へ `buf` のバイト列を書き込みます。

* **引数：**
  * `buf: &[u8]` — 書き込むバイト列
* **戻り値：** 書き込まれたバイト数（`Ok(usize)`）

### flush
[コード例を見る](../../examples/System.IO/File.md#flush)

```rust
// impl Write for File
fn flush(&mut self) -> IoResult<()>
```

OS のファイルハンドルに対してフラッシュを実行します。

* **引数：** なし
* **戻り値：** 成功時は `Ok(())`

### seek
[コード例を見る](../../examples/System.IO/File.md#seek)

```rust
// impl Seek for File
fn seek(&mut self, pos: SeekFrom) -> IoResult<u64>
```

[`SeekFrom`](./types/SeekFrom.md) で指定された基準位置からファイルポインタを移動し、移動後の先頭からのバイト位置を返します。

* **引数：**
  * `pos: SeekFrom` — 移動基準（`Start(u64)` / `Current(i64)` / `End(i64)`）
* **戻り値：** 更新後のバイト位置（`Ok(u64)`）
* **エラー条件：** `SeekFrom::Start(n)` で `n > i64::MAX as u64` を指定した場合、または移動後の位置が負になる場合は [`IoErrorKind::InvalidInput`](./types/IoError.md) 等を返します

### read_async
[コード例を見る](../../examples/System.IO/File.md#read_async)

```rust
// impl AsyncRead for File
async fn read_async(&mut self, buf: &mut [u8]) -> IoResult<usize>
```

`dotrs_async::Task::run` を通じてワーカースレッド上で OS ファイル読み取りを実行し、結果を `buf` へコピーします。

* **引数：**
  * `buf: &mut [u8]` — 読み取り先バッファ
* **戻り値：** 読み取ったバイト数（`buf.is_empty()` 時はタスク起動せず即座に `Ok(0)`）
* **エラー条件：** 読み取りサイズがバッファ長を超えた場合は [`IoErrorKind::InvalidData`](./types/IoError.md)、その他のエラーは OS 起因の [`IoError`](./types/IoError.md) を返します

### write_async
[コード例を見る](../../examples/System.IO/File.md#write_async)

```rust
// impl AsyncWrite for File
async fn write_async(&mut self, buf: &[u8]) -> IoResult<usize>
```

`buf` が空でない場合に `buf.to_vec()` をワーカースレッドへ送り、非同期でファイルへ書き込みます。

* **引数：**
  * `buf: &[u8]` — 書き込むバイト列
* **戻り値：** 書き込まれたバイト数（`buf.is_empty()` 時はタスク起動せず即座に `Ok(0)`）

### flush_async
[コード例を見る](../../examples/System.IO/File.md#flush_async)

```rust
// impl AsyncWrite for File
async fn flush_async(&mut self) -> IoResult<()>
```

ワーカースレッド上で OS ファイルハンドルのフラッシュを非同期実行します。

* **引数：** なし
* **戻り値：** 成功時は `Ok(())`
