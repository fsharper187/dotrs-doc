[仕様トップ](../index.md) > [System.IO](./index.md) > TempFile ｜ [このクラスのコード例一覧へ](../../examples/System.IO/TempFile.md)

# TempFile

スコープを抜けて `Drop` されると自動的にファイルシステムから削除される RAII 一時ファイル `TempFile` です。暗号学的に安全な乱数（利用不能環境ではプロセス・スレッド・時刻・アトミック連番を混合した 128-bit 値）を用いた 32 桁の 16 進数文字列で一意なファイル名を生成し、既存ファイルと衝突しない排他作成（最大 16 回リトライ）を行います。

* **名前空間：** `dotrs::System::IO`（`dotrs::prelude::TempFile` でも再公開）
* **対応する .NET 11 型：** なし（`System.IO.Path.GetTempFileName` の競合状態・削除漏れを解消した `dotrs` 独自 RAII 拡張）
* **必要な Cargo Feature：** `fs`

```rust
pub struct TempFile { /* 内部フィールド非公開 */ }
```

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点**
> * **TOCTOU 競合を排した排他作成と自動削除：** .NET の `Path.GetTempFileName()` は作成後に手動削除が必要で、拡張子や作成先ディレクトリの制御が限定的です。`TempFile` は `CreateNewRw`（読み書き両用・新規作成専用）で安全に作成し、`Drop` 時に OS ハンドルを先にクローズしてから自動削除します（Windows での共有違反を防止）。
> * **直接 `Read` / `Write` / `Seek` 実装：** 内部の `File` に対して直接 `Read`・`Write`・`Seek` を委譲実装しているため、そのまま読み書きやシークを行えます。
> * **原子的保存 `persist` と失敗時の自動クリーンアップ：** [`persist`](#persist) は内部ハンドルを閉じたうえでターゲットパスへリネーム置換し、成功時のみ自動削除を解除します。リネームに失敗した場合は所有権ごと `Drop` されるため、一時ファイルが残留しません。
> * **接頭辞・接尾辞のサニタイズ：** [`with_prefix_suffix`](#with_prefix_suffix) はディレクトリトラバーサルを防ぐため、接頭辞・接尾辞に `/`、`\`、`\0` が含まれる場合に [`IoErrorKind::InvalidInput`](./types/IoError.md) を返します。

## 実装トレイト一覧

| トレイト | 提供メソッド / 備考 |
| :--- | :--- |
| [`Read`](./types/Read.md) | `read`（およびデフォルト実装 `read_exact`, `read_to_end`, `read_to_string`, `take`） |
| [`Write`](./types/Write.md) | `write`, `flush`（およびデフォルト実装 `write_all`） |
| [`Seek`](./types/Seek.md) | `seek`（およびデフォルト実装 `rewind`, `stream_position`） |
| `Drop` | 内部 `File` ハンドルを先に閉じたうえで、未保存・未 `keep` であればファイルを自動削除（削除エラーは無視） |

## メソッド一覧

### 固有メソッド

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `create` | `Path.GetTempFileName`（RAII 版） | [`IoResult<Self>`](./types/IoError.md) | OS 標準の一時ディレクトリ内に `dotrs_*.tmp` を作成します | [例](../../examples/System.IO/TempFile.md#create) |
| `create_in` | 独自拡張 | [`IoResult<Self>`](./types/IoError.md) | 指定ディレクトリ内に `dotrs_*.tmp` を作成します | [例](../../examples/System.IO/TempFile.md#create_in) |
| `with_prefix_suffix` | 独自拡張 | [`IoResult<Self>`](./types/IoError.md) | 指定ディレクトリ・接頭辞・接尾辞で一時ファイルを作成します | [例](../../examples/System.IO/TempFile.md#with_prefix_suffix) |
| `path` | 独自拡張 | [`Path<'_>`](./Path.md) | 作成した一時ファイルのパスを返します | [例](../../examples/System.IO/TempFile.md#path) |
| `as_file` | 独自拡張 | [`IoResult<&File>`](./File.md) | 内部の [`File`](./File.md) への不変参照を返します | [例](../../examples/System.IO/TempFile.md#as_file) |
| `as_file_mut` | 独自拡張 | [`IoResult<&mut File>`](./File.md) | 内部の [`File`](./File.md) への可変参照を返します | [例](../../examples/System.IO/TempFile.md#as_file_mut) |
| `persist` | 独自拡張 | [`IoResult<PathBuf>`](./types/PathBuf.md) | ハンドルを閉じて指定先へ移動・上書き確定し、自動削除を解除します | [例](../../examples/System.IO/TempFile.md#persist) |
| `keep` | 独自拡張 | [`PathBuf`](./types/PathBuf.md) | 自動削除を無効化し、ファイルを残したままパスを取り出します | [例](../../examples/System.IO/TempFile.md#keep) |

### トレイト実装メソッド

| メソッド | 実装トレイト | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `read` | [`Read`](./types/Read.md) | [`IoResult<usize>`](./types/IoError.md) | 一時ファイルから `buf` へバイト列を読み取ります | [例](../../examples/System.IO/TempFile.md#read) |
| `write` | [`Write`](./types/Write.md) | [`IoResult<usize>`](./types/IoError.md) | 一時ファイルへ `buf` のバイト列を書き込みます | [例](../../examples/System.IO/TempFile.md#write) |
| `flush` | [`Write`](./types/Write.md) | [`IoResult<()>`](./types/IoError.md) | 一時ファイルの書き込み内容を OS へフラッシュします | [例](../../examples/System.IO/TempFile.md#flush) |
| `seek` | [`Seek`](./types/Seek.md) | [`IoResult<u64>`](./types/IoError.md) | 一時ファイルの読み書き位置を移動します | [例](../../examples/System.IO/TempFile.md#seek) |

## メソッド詳細

### create
[コード例を見る](../../examples/System.IO/TempFile.md#create)

```rust
pub fn create() -> IoResult<Self>
```

[`Path::temp_dir()`](./Path.md#temp_dir) で取得した OS 標準の一時ディレクトリ内に、接頭辞 `"dotrs_"`・接尾辞 `".tmp"`（形式：`dotrs_<32桁16進数>.tmp`）の一時ファイルを新規作成して開きます。

* **引数：** なし
* **戻り値：** 新規作成された [`IoResult<TempFile>`](./types/IoError.md)
* **エラー条件：** 一時ディレクトリの取得失敗、ディレクトリへの書き込み権限不足、または最大 16 回の試行すべてでファイル名が衝突した場合（[`IoErrorKind::AlreadyExists`](./types/IoError.md)）にエラーを返します

### create_in
[コード例を見る](../../examples/System.IO/TempFile.md#create_in)

```rust
pub fn create_in(dir: impl AsPath) -> IoResult<Self>
```

指定したディレクトリ `dir` 内に、接頭辞 `"dotrs_"`・接尾辞 `".tmp"` で一時ファイルを新規作成して開きます。[`persist`](#persist) と組み合わせて同一ボリューム／同一ディレクトリ上で原子的リネームを行いたい場合に有用です。

* **引数：**
  * `dir: impl AsPath` — 一時ファイルを作成する親ディレクトリパス
* **戻り値：** [`IoResult<TempFile>`](./types/IoError.md)
* **エラー条件：** `dir` が空文字列の場合は [`IoErrorKind::InvalidInput`](./types/IoError.md)、`dir` が存在しない場合は [`IoErrorKind::NotFound`](./types/IoError.md) を返します

### with_prefix_suffix
[コード例を見る](../../examples/System.IO/TempFile.md#with_prefix_suffix)

```rust
pub fn with_prefix_suffix(dir: impl AsPath, prefix: &str, suffix: &str) -> IoResult<Self>
```

指定したディレクトリ `dir` 内に、任意の接頭辞 `prefix` と接尾辞 `suffix`（形式：`{prefix}<32桁16進数>{suffix}`）で一時ファイルを新規作成します。

* **引数：**
  * `dir: impl AsPath` — 作成先ディレクトリパス
  * `prefix: &str` — ファイル名先頭に付与する接頭辞
  * `suffix: &str` — ファイル名末尾に付与する接尾辞（拡張子等）
* **戻り値：** [`IoResult<TempFile>`](./types/IoError.md)
* **エラー条件：** `dir` が空文字列の場合、または `prefix` / `suffix` に `'/'`・`'\\'`・`'\0'`（NUL 文字）が含まれる場合は [`IoErrorKind::InvalidInput`](./types/IoError.md) を返します

### path
[コード例を見る](../../examples/System.IO/TempFile.md#path)

```rust
pub fn path(&self) -> Path<'_>
```

一時ファイルのフルパスまたは作成時ディレクトリ結合済みパスを [`Path<'_>`](./Path.md) として返します。

* **引数：** なし
* **戻り値：** 一時ファイルを指す [`Path<'_>`](./Path.md)

### as_file
[コード例を見る](../../examples/System.IO/TempFile.md#as_file)

```rust
pub fn as_file(&self) -> IoResult<&File>
```

内部で保持している [`File`](./File.md) ハンドルへの不変参照を取得します。`sync_all()` やファイルサイズ確認・ファイルロック等を直接呼び出す際に使用します。

* **引数：** なし
* **戻り値：** 内部 [`File`](./File.md) への不変参照を含む `IoResult<&File>`
* **エラー条件：** 内部ハンドルが既に閉じられている場合は [`IoErrorKind::InvalidInput`](./types/IoError.md) を返します

### as_file_mut
[コード例を見る](../../examples/System.IO/TempFile.md#as_file_mut)

```rust
pub fn as_file_mut(&mut self) -> IoResult<&mut File>
```

内部で保持している [`File`](./File.md) ハンドルへの可変参照を取得します。`BufWriter::new` へ渡す等、`File` としての操作が必要な場合に使用します。

* **引数：** なし
* **戻り値：** 内部 [`File`](./File.md) への可変参照を含む `IoResult<&mut File>`
* **エラー条件：** 内部ハンドルが既に閉じられている場合は [`IoErrorKind::InvalidInput`](./types/IoError.md) を返します

### persist
[コード例を見る](../../examples/System.IO/TempFile.md#persist)

```rust
pub fn persist(self, target: impl AsPath) -> IoResult<PathBuf>
```

内部のファイルハンドルを閉じたうえで、一時ファイルを指定パス `target` へリネーム（同一ファイルシステム上での原子的移動・既存ファイル上書き）し、自動削除を無効化して確定後の [`PathBuf`](./types/PathBuf.md) を返します。

* **引数：**
  * `target: impl AsPath` — 保存先の確定ファイルパス
* **戻り値：** 確定先のパスを格納した [`IoResult<PathBuf>`](./types/PathBuf.md)
* **境界挙動：** リネームに失敗して `Err` が返された場合でも `self` はドロップされるため、元の一時ファイルは自動的に削除されゴミファイルを残しません
* **エラー条件：** `target` が空文字列の場合は [`IoErrorKind::InvalidInput`](./types/IoError.md)、保存先親ディレクトリが存在しない場合や異なるボリューム間のリネーム失敗時は OS 起因の [`IoError`](./types/IoError.md) を返します

### keep
[コード例を見る](../../examples/System.IO/TempFile.md#keep)

```rust
pub fn keep(mut self) -> PathBuf
```

自動削除フラグを無効化し、内部ファイルハンドルを閉じたうえで、一時ファイルのパス [`PathBuf`](./types/PathBuf.md) を返します。呼び出し後はファイルシステム上に一時ファイルが残存します。

* **引数：** なし
* **戻り値：** 残存する一時ファイルの [`PathBuf`](./types/PathBuf.md)

### read
[コード例を見る](../../examples/System.IO/TempFile.md#read)

```rust
// impl Read for TempFile
fn read(&mut self, buf: &mut [u8]) -> IoResult<usize>
```

現在シーク位置から `buf` へバイト列を読み取ります（内部 [`File`](./File.md) の `Read::read` へ委譲）。

* **引数：**
  * `buf: &mut [u8]` — 読み取り先バッファ
* **戻り値：** 読み取ったバイト数（`Ok(usize)`）

### write
[コード例を見る](../../examples/System.IO/TempFile.md#write)

```rust
// impl Write for TempFile
fn write(&mut self, buf: &[u8]) -> IoResult<usize>
```

現在シーク位置へ `buf` のバイト列を書き込みます（内部 [`File`](./File.md) の `Write::write` へ委譲）。

* **引数：**
  * `buf: &[u8]` — 書き込むバイト列
* **戻り値：** 書き込んだバイト数（`Ok(usize)`）

### flush
[コード例を見る](../../examples/System.IO/TempFile.md#flush)

```rust
// impl Write for TempFile
fn flush(&mut self) -> IoResult<()>
```

一時ファイルの変更を OS に対してフラッシュします（内部 [`File`](./File.md) の `Write::flush` へ委譲）。

* **引数：** なし
* **戻り値：** 成功時は `Ok(())`

### seek
[コード例を見る](../../examples/System.IO/TempFile.md#seek)

```rust
// impl Seek for TempFile
fn seek(&mut self, pos: SeekFrom) -> IoResult<u64>
```

一時ファイルの読み書き位置を移動します（内部 [`File`](./File.md) の `Seek::seek` へ委譲）。書き込んだ内容を先頭から読み直す際に `SeekFrom::Start(0)`（または `rewind()`）で呼び出します。

* **引数：**
  * `pos: SeekFrom` — シーク基準とオフセット
* **戻り値：** 移動後の絶対位置（`Ok(u64)`）
