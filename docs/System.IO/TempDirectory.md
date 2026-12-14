[仕様トップ](../index.md) > [System.IO](./index.md) > TempDirectory ｜ [このクラスのコード例一覧へ](../../examples/System.IO/TempDirectory.md)

# TempDirectory (`TempDirectory`, `TempDir`)

スコープを抜けて `Drop` されると配下のファイルやサブディレクトリごと自動的に削除される RAII 一時ディレクトリ `TempDirectory`（および短縮型エイリアス `TempDir`）です。暗号学的に安全な乱数（利用不能時はフォールバック混合値）から 32 桁の 16 進数名を生成し、衝突しない新しいディレクトリを作成します（最大 16 回リトライ）。

* **名前空間：** `dotrs::System::IO`（`dotrs::prelude::TempDirectory` および `dotrs::prelude::TempDir` でも再公開）
* **対応する .NET 11 型：** `System.IO.Directory.CreateTempSubdirectory`（`Drop` による自動クリーンアップを追加した RAII 拡張）
* **必要な Cargo Feature：** `fs`

```rust
pub struct TempDirectory { /* 内部フィールド非公開 */ }

pub type TempDir = TempDirectory;
```

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点**
> * **RAII による自動全削除：** .NET の `Directory.CreateTempSubdirectory` は `DirectoryInfo` を返すのみで自動削除されませんが、`TempDirectory` はスコープ終了時（`Drop`）に内部で [`Directory::delete_all`](./Directory.md#delete_all) を実行し、ネストされた配下ファイル・サブディレクトリごと一括削除します。
> * **非再帰削除とリンク先保護：** `Drop` 時の削除は [`Directory::delete_all`](./Directory.md#delete_all) に委譲されるため、一時ディレクトリ内部にシンボリックリンクを作成してもリンク先外部ディレクトリの中身は削除されません。
> * **短縮別名 `TempDir`：** `pub type TempDir = TempDirectory;` が定義されており、`TempDir::create()` のように短い名前でも同一のメソッド群を呼び出せます。
> * **接頭辞のサニタイズ：** [`with_prefix`](#with_prefix) ではディレクトリトラバーサル防止のため、接頭辞に `/`・`\`・`\0` を含む入力を [`IoErrorKind::InvalidInput`](./types/IoError.md) で拒否します。

## トレイト実装

* **`impl Drop for TempDirectory`**
  * [`keep`](#keep) が呼び出されていない場合、[`Directory::delete_all`](./Directory.md#delete_all) を呼び出して一時ディレクトリとその配下全体を削除します（`Drop` 中の削除エラーは無視されます）。

## メソッド一覧

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `create` | `Directory.CreateTempSubdirectory()` | [`IoResult<Self>`](./types/IoError.md) | OS 標準一時ディレクトリ内に `dotrs_dir_*` を作成します | [例](../../examples/System.IO/TempDirectory.md#create) |
| `create_in` | 独自拡張 | [`IoResult<Self>`](./types/IoError.md) | 指定した親ディレクトリ内に `dotrs_dir_*` を作成します | [例](../../examples/System.IO/TempDirectory.md#create_in) |
| `with_prefix` | `Directory.CreateTempSubdirectory(prefix)` 相当 | [`IoResult<Self>`](./types/IoError.md) | 指定した親ディレクトリと接頭辞で一時ディレクトリを作成します | [例](../../examples/System.IO/TempDirectory.md#with_prefix) |
| `path` | `DirectoryInfo.FullName` | [`Path<'_>`](./Path.md) | 作成した一時ディレクトリのパスを返します | [例](../../examples/System.IO/TempDirectory.md#path) |
| `keep` | 独自拡張 | [`PathBuf`](./types/PathBuf.md) | 自動削除を無効化し、ディレクトリを残したままパスを返します | [例](../../examples/System.IO/TempDirectory.md#keep) |

## メソッド詳細

### create
[コード例を見る](../../examples/System.IO/TempDirectory.md#create)

```rust
pub fn create() -> IoResult<Self>
```

[`Path::temp_dir()`](./Path.md#temp_dir) で取得した OS 標準の一時ディレクトリ内に、接頭辞 `"dotrs_dir_"`（形式：`dotrs_dir_<32桁16進数>`）で新しい一時ディレクトリを作成します。

* **引数：** なし
* **戻り値：** 新規作成された [`IoResult<TempDirectory>`](./types/IoError.md)
* **エラー条件：** 一時ディレクトリパスの取得失敗、作成権限不足、または最大 16 回リトライしても衝突が解消しない場合（[`IoErrorKind::AlreadyExists`](./types/IoError.md)）にエラーを返します

### create_in
[コード例を見る](../../examples/System.IO/TempDirectory.md#create_in)

```rust
pub fn create_in(dir: impl AsPath) -> IoResult<Self>
```

指定した親ディレクトリ `dir` 内に、接頭辞 `"dotrs_dir_"` で一時ディレクトリを作成します。

* **引数：**
  * `dir: impl AsPath` — 作成先の親ディレクトリパス
* **戻り値：** [`IoResult<TempDirectory>`](./types/IoError.md)
* **エラー条件：** `dir` が空文字列の場合は [`IoErrorKind::InvalidInput`](./types/IoError.md)、`dir` が存在しない場合は [`IoErrorKind::NotFound`](./types/IoError.md) を返します

### with_prefix
[コード例を見る](../../examples/System.IO/TempDirectory.md#with_prefix)

```rust
pub fn with_prefix(dir: impl AsPath, prefix: &str) -> IoResult<Self>
```

指定した親ディレクトリ `dir` 内に、任意の接頭辞 `prefix`（形式：`{prefix}<32桁16進数>`）を付けて一時ディレクトリを作成します。

* **引数：**
  * `dir: impl AsPath` — 作成先の親ディレクトリパス
  * `prefix: &str` — ディレクトリ名の接頭辞
* **戻り値：** [`IoResult<TempDirectory>`](./types/IoError.md)
* **エラー条件：** `dir` が空文字列の場合、または `prefix` に `'/'`・`'\\'`・`'\0'`（NUL 文字）が含まれる場合は [`IoErrorKind::InvalidInput`](./types/IoError.md) を返します

### path
[コード例を見る](../../examples/System.IO/TempDirectory.md#path)

```rust
pub fn path(&self) -> Path<'_>
```

一時ディレクトリのパスを [`Path<'_>`](./Path.md) として返します。配下にファイルやサブディレクトリを作成する際の起点として使用します。

* **引数：** なし
* **戻り値：** 一時ディレクトリを指す [`Path<'_>`](./Path.md)

### keep
[コード例を見る](../../examples/System.IO/TempDirectory.md#keep)

```rust
pub fn keep(mut self) -> PathBuf
```

自動削除フラグを無効化し、ディレクトリとその中身を削除せずに残したまま [`PathBuf`](./types/PathBuf.md) を返します。デバッグ用にテスト成果物を残したい場合などに使用します。

* **引数：** なし
* **戻り値：** 残存する一時ディレクトリの [`PathBuf`](./types/PathBuf.md)
