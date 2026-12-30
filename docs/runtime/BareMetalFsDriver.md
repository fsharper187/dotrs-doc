[仕様トップ](../index.md) > [runtime](./index.md) > BareMetalFsDriver ｜ [このトレイトのコード例一覧へ](../../examples/runtime/BareMetalFsDriver.md)

# BareMetalFsDriver

ベアメタル（`x86_64-unknown-none`）や UEFI（`x86_64-unknown-uefi`）のベアメタルモード、独自 OS 向けに外部ファイルシステム実装を `dotrs` の I/O 層（`System::IO::File`, `Directory` 等）へ接続するためのオブジェクト安全トレイトです。

* **名前空間：** `dotrs::runtime`
* **対応する .NET 11 型：** なし（`dotrs` 独自拡張）
* **必要な Cargo Feature：** なし（常時有効。`standalone-runtime` の有効／無効を問わず全 5 ターゲットで公開）

> [!NOTE]
> **設計上の重要ポイント**
> * **オブジェクト安全性（dyn 互換）の保証：** [`try_register_fs_driver`](./Runtime.md#try_register_fs_driver) へ `&'static dyn BareMetalFsDriver` として登録できるよう、トレイト内に関連定数・ジェネリックメソッドを持たせていません。`open` フラグ定数（`OPEN_*`）と `seek` 基準定数（`SEEK_*`）は [`BareMetalFileStat`](./types/BareMetalFileStat.md) に定義されています。
> * **デフォルト実装による段階的実装：** `flush` と `close` は既定で `Ok(())`、それ以外の全メソッドは既定で `Err(`[`RuntimeErrorKind::UnsupportedPlatform`](./types/RuntimeError.md)`)` を返します。読み取り専用 FS など、必要なメソッドのみを上書き実装できます。
> * **`Send + Sync` 要件：** グローバル VTable に格納されるため、`Send + Sync` を満たす必要があります。
> * **UEFI Boot Services との優先順位：** UEFI Boot Services 中に明示登録された場合は本ドライバが優先され、未登録の場合は起動 FAT ボリュームの `EFI_SIMPLE_FILE_SYSTEM_PROTOCOL` が読み取り専用で使用されます。

## メソッド一覧

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :---: |
| `open(&self, path, flags)` | なし | `Result<u64, RuntimeError>` | パスを開いて不透明ハンドル（`u64`）を返す | [例](../../examples/runtime/BareMetalFsDriver.md#open) |
| `read(&self, handle, buf)` | なし | `Result<usize, RuntimeError>` | ハンドルから `buf` へ読み取り、読込バイト数を返す | [例](../../examples/runtime/BareMetalFsDriver.md#read) |
| `write(&self, handle, buf)` | なし | `Result<usize, RuntimeError>` | ハンドルへ `buf` を書き込み、書込バイト数を返す | [例](../../examples/runtime/BareMetalFsDriver.md#write) |
| `seek(&self, handle, offset, whence)` | なし | `Result<u64, RuntimeError>` | ファイル位置を移動し、新しい先頭からの位置を返す | [例](../../examples/runtime/BareMetalFsDriver.md#seek) |
| `flush(&self, handle)` | なし | `Result<(), RuntimeError>` | バッファ済み書き込みを永続層へ反映（既定：`Ok(())`） | [例](../../examples/runtime/BareMetalFsDriver.md#flush) |
| `file_stat(&self, handle)` | なし | `Result<BareMetalFileStat, RuntimeError>` | オープン済みハンドルのファイル属性を取得 | [例](../../examples/runtime/BareMetalFsDriver.md#file_stat) |
| `set_len(&self, handle, size)` | なし | `Result<(), RuntimeError>` | ハンドルが指すファイルの長さを変更 | [例](../../examples/runtime/BareMetalFsDriver.md#set_len) |
| `close(&self, handle)` | なし | `Result<(), RuntimeError>` | ハンドルを解放（既定：`Ok(())`） | [例](../../examples/runtime/BareMetalFsDriver.md#close) |
| `stat(&self, path)` | なし | `Result<BareMetalFileStat, RuntimeError>` | パス指定でファイル・ディレクトリの属性を取得 | [例](../../examples/runtime/BareMetalFsDriver.md#stat) |
| `read_dir(&self, path)` | なし | `Result<Vec<(String, BareMetalFileStat)>, RuntimeError>` | ディレクトリ内のエントリ名と属性の一覧を取得 | [例](../../examples/runtime/BareMetalFsDriver.md#read_dir) |
| `create_dir(&self, path)` | なし | `Result<(), RuntimeError>` | 新しいディレクトリを作成 | [例](../../examples/runtime/BareMetalFsDriver.md#create_dir) |
| `remove_file(&self, path)` | なし | `Result<(), RuntimeError>` | ファイルを削除 | [例](../../examples/runtime/BareMetalFsDriver.md#remove_file) |
| `remove_dir(&self, path)` | なし | `Result<(), RuntimeError>` | ディレクトリを削除 | [例](../../examples/runtime/BareMetalFsDriver.md#remove_dir) |
| `rename(&self, from, to)` | なし | `Result<(), RuntimeError>` | パスをリネームまたは移動 | [例](../../examples/runtime/BareMetalFsDriver.md#rename) |

## メソッド詳細

### open

[コード例を見る](../../examples/runtime/BareMetalFsDriver.md#open)

```rust
fn open(&self, _path: &str, _flags: u32) -> Result<u64, RuntimeError>
```

指定されたパスをビットフラグ `flags` で開き、ドライバ管理下の不透明なハンドル番号（`u64`）を返します。

* **引数：**
  * `path: &str` — 開く対象パス。
  * `flags: u32` — [`BareMetalFileStat::OPEN_READ`](./types/BareMetalFileStat.md) / `OPEN_WRITE` / `OPEN_CREATE` / `OPEN_CREATE_NEW` / `OPEN_TRUNCATE` / `OPEN_APPEND` のビット論理和。
* **戻り値：** 割り当てられたハンドル値（`Ok(u64)`）。
* **既定実装 / エラー条件：** 既定で `Err(RuntimeErrorKind::UnsupportedPlatform)` を返します。不在時は `NotFound`、既存衝突時は `AlreadyExists`、権限不足時は `PermissionDenied` を返すことを推奨します。

### read

[コード例を見る](../../examples/runtime/BareMetalFsDriver.md#read)

```rust
fn read(&self, _handle: u64, _buf: &mut [u8]) -> Result<usize, RuntimeError>
```

オープン済みハンドルから現在位置以降のバイト列を読み取り、`buf` へ格納します。

* **引数：**
  * `handle: u64` — `open` が返したハンドル。
  * `buf: &mut [u8]` — 読み取り先バッファ。
* **戻り値：** 読み取ったバイト数（終端到達時は `Ok(0)`）。
* **既定実装：** `Err(RuntimeErrorKind::UnsupportedPlatform)`。

### write

[コード例を見る](../../examples/runtime/BareMetalFsDriver.md#write)

```rust
fn write(&self, _handle: u64, _buf: &[u8]) -> Result<usize, RuntimeError>
```

オープン済みハンドルへ `buf` の内容を書き込みます。

* **引数：**
  * `handle: u64` — `open` が返したハンドル。
  * `buf: &[u8]` — 書き込むバイト列。
* **戻り値：** 書き込んだバイト数。
* **既定実装：** `Err(RuntimeErrorKind::UnsupportedPlatform)`。

### seek

[コード例を見る](../../examples/runtime/BareMetalFsDriver.md#seek)

```rust
fn seek(&self, _handle: u64, _offset: i64, _whence: u8) -> Result<u64, RuntimeError>
```

ハンドルの読み書き位置を移動し、ファイル先頭からの新しいバイト位置を返します。

* **引数：**
  * `handle: u64` — `open` が返したハンドル。
  * `offset: i64` — 基準位置からの相対オフセット（バイト）。
  * `whence: u8` — [`BareMetalFileStat::SEEK_START`](./types/BareMetalFileStat.md) (`0`)、`SEEK_CURRENT` (`1`)、`SEEK_END` (`2`)。
* **戻り値：** 移動後の先頭からの位置（`u64`）。
* **既定実装：** `Err(RuntimeErrorKind::UnsupportedPlatform)`。

### flush

[コード例を見る](../../examples/runtime/BareMetalFsDriver.md#flush)

```rust
fn flush(&self, _handle: u64) -> Result<(), RuntimeError>
```

ハンドルに紐づく未反映の書き込みデータを下層ストレージへフラッシュします。

* **引数：** `handle: u64` — `open` が返したハンドル。
* **戻り値：** 成功時は `Ok(())`。
* **既定実装：** 何もせず `Ok(())`。

### file_stat

[コード例を見る](../../examples/runtime/BareMetalFsDriver.md#file_stat)

```rust
fn file_stat(&self, _handle: u64) -> Result<BareMetalFileStat, RuntimeError>
```

オープン済みハンドルに対応する [`BareMetalFileStat`](./types/BareMetalFileStat.md) を取得します。

* **引数：** `handle: u64` — `open` が返したハンドル。
* **戻り値：** ファイルの属性情報。
* **既定実装：** `Err(RuntimeErrorKind::UnsupportedPlatform)`。

### set_len

[コード例を見る](../../examples/runtime/BareMetalFsDriver.md#set_len)

```rust
fn set_len(&self, _handle: u64, _size: u64) -> Result<(), RuntimeError>
```

オープン済みハンドルのファイルサイズを `size` バイトへ切り詰めまたは拡張します。

* **引数：**
  * `handle: u64` — `open` が返したハンドル。
  * `size: u64` — 新しいバイト長。
* **戻り値：** 成功時は `Ok(())`。
* **既定実装：** `Err(RuntimeErrorKind::UnsupportedPlatform)`。

### close

[コード例を見る](../../examples/runtime/BareMetalFsDriver.md#close)

```rust
fn close(&self, _handle: u64) -> Result<(), RuntimeError>
```

`open` で割り当てられたハンドルを閉じて関連資源を解放します。

* **引数：** `handle: u64` — 閉じるハンドル。
* **戻り値：** 成功時は `Ok(())`。
* **既定実装：** 何もせず `Ok(())`。

### stat

[コード例を見る](../../examples/runtime/BareMetalFsDriver.md#stat)

```rust
fn stat(&self, _path: &str) -> Result<BareMetalFileStat, RuntimeError>
```

指定パスのファイルまたはディレクトリの属性情報（[`BareMetalFileStat`](./types/BareMetalFileStat.md)）を取得します。

* **引数：** `path: &str` — 対象パス。
* **戻り値：** 対象エントリの属性情報。
* **既定実装：** `Err(RuntimeErrorKind::UnsupportedPlatform)`。

### read_dir

[コード例を見る](../../examples/runtime/BareMetalFsDriver.md#read_dir)

```rust
fn read_dir(&self, _path: &str) -> Result<Vec<(String, BareMetalFileStat)>, RuntimeError>
```

指定ディレクトリ直下のエントリ名と属性情報のペア一覧を返します。

* **引数：** `path: &str` — 列挙対象ディレクトリパス。
* **戻り値：** `(エントリ名, BareMetalFileStat)` のベクタ。
* **既定実装：** `Err(RuntimeErrorKind::UnsupportedPlatform)`。

### create_dir

[コード例を見る](../../examples/runtime/BareMetalFsDriver.md#create_dir)

```rust
fn create_dir(&self, _path: &str) -> Result<(), RuntimeError>
```

指定パスに新しいディレクトリを作成します。

* **引数：** `path: &str` — 作成するディレクトリパス。
* **戻り値：** 成功時は `Ok(())`。
* **既定実装：** `Err(RuntimeErrorKind::UnsupportedPlatform)`。

### remove_file

[コード例を見る](../../examples/runtime/BareMetalFsDriver.md#remove_file)

```rust
fn remove_file(&self, _path: &str) -> Result<(), RuntimeError>
```

指定パスの通常ファイルを削除します。

* **引数：** `path: &str` — 削除対象ファイルパス。
* **戻り値：** 成功時は `Ok(())`。
* **既定実装：** `Err(RuntimeErrorKind::UnsupportedPlatform)`。

### remove_dir

[コード例を見る](../../examples/runtime/BareMetalFsDriver.md#remove_dir)

```rust
fn remove_dir(&self, _path: &str) -> Result<(), RuntimeError>
```

指定パスのディレクトリを削除します。

* **引数：** `path: &str` — 削除対象ディレクトリパス。
* **戻り値：** 成功時は `Ok(())`。
* **既定実装：** `Err(RuntimeErrorKind::UnsupportedPlatform)`。

### rename

[コード例を見る](../../examples/runtime/BareMetalFsDriver.md#rename)

```rust
fn rename(&self, _from: &str, _to: &str) -> Result<(), RuntimeError>
```

ファイルまたはディレクトリを `from` から `to` へリネーム／移動します。

* **引数：**
  * `from: &str` — 元のパス。
  * `to: &str` — 変更後のパス。
* **戻り値：** 成功時は `Ok(())`。
* **既定実装：** `Err(RuntimeErrorKind::UnsupportedPlatform)`。
