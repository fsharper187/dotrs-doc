[仕様トップ](../../index.md) > [System.IO](../index.md) > FileMetadata ｜ [この型のコード例一覧へ](../../../examples/System.IO/types/FileMetadata.md)

# FileMetadata

ファイル・ディレクトリ・シンボリックリンクのメタデータ情報（エントリ種別、シンボリックリンクフラグ、バイト長、読み取り専用属性、更新日時・作成日時）を保持する構造体です。[`File::metadata`](../File.md#metadata)、[`File::symlink_metadata`](../File.md#symlink_metadata)、[`DirEntry::metadata`](./DirEntry.md#metadata)、[`DirEntry::symlink_metadata`](./DirEntry.md#symlink_metadata) から返されます。

* **名前空間：** `dotrs::System::IO`（`dotrs::prelude::FileMetadata` でも再公開）
* **対応する .NET 11 型：** `System.IO.FileInfo` / `System.IO.DirectoryInfo`（メタデータ属性プロパティ群。スナップショット値型として分離）
* **必要な Cargo Feature：** `fs`
* **導出トレイト：** `Clone`, `Debug`, `PartialEq`, `Eq`

```rust
#[derive(Clone, Debug, PartialEq, Eq)]
pub struct FileMetadata { /* 内部フィールド非公開 */ }
```

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点**
> * **不変スナップショット値型：** .NET の `FileInfo` / `DirectoryInfo` はファイル操作メソッドと属性プロパティを兼務し `Refresh()` を要するミュータブルクラスですが、`FileMetadata` は取得時点の属性のみを保持する不変の値型です。すべての公開メソッドは `const fn` として定義されています。
> * **UTC と JST の時刻型分離：** .NET の `DateTime`（`Kind` 混在）とは異なり、更新日時・作成日時は協定世界時の [`UtcDateTime`](../../System/UtcDateTime.md)（`modified()`, `created()`）と日本標準時の [`JstDateTime`](../../System/JstDateTime.md)（`modified_jst()`, `created_jst()`）として型レベルで分離された `Option` で返されます。
> * **シンボリックリンク追従有無の明示：** `File::metadata` / `DirEntry::metadata` はリンク先を追従して対象実体のメタデータを返し、`File::symlink_metadata` / `DirEntry::symlink_metadata` はリンク自体のメタデータ（`file_type() == FileType::Symlink` かつ `is_symlink() == true`）を返します。

## メソッド一覧

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `file_type` | `FileSystemInfo.Attributes`（種別部） | [`FileType`](./FileType.md) | エントリの種別を返します（`const fn`） | [例](../../../examples/System.IO/types/FileMetadata.md#file_type) |
| `is_file` | 独自拡張（`FileInfo.Exists` 相当） | `bool` | 通常ファイルであるかを判定します（`const fn`） | [例](../../../examples/System.IO/types/FileMetadata.md#is_file) |
| `is_dir` | `Attributes.HasFlag(Directory)` | `bool` | ディレクトリであるかを判定します（`const fn`） | [例](../../../examples/System.IO/types/FileMetadata.md#is_dir) |
| `is_symlink` | `FileSystemInfo.LinkTarget != null` 相当 | `bool` | シンボリックリンクであるかを判定します（`const fn`） | [例](../../../examples/System.IO/types/FileMetadata.md#is_symlink) |
| `len` | `FileInfo.Length` | `u64` | エントリのバイト長を返します（`const fn`） | [例](../../../examples/System.IO/types/FileMetadata.md#len) |
| `is_empty` | `FileInfo.Length == 0` 相当 | `bool` | バイト長が `0` であるかを判定します（`const fn`） | [例](../../../examples/System.IO/types/FileMetadata.md#is_empty) |
| `is_readonly` | `FileInfo.IsReadOnly` | `bool` | 読み取り専用属性が付与されているかを判定します（`const fn`） | [例](../../../examples/System.IO/types/FileMetadata.md#is_readonly) |
| `modified` | `FileSystemInfo.LastWriteTimeUtc` | [`Option<UtcDateTime>`](../../System/UtcDateTime.md) | 最終更新日時を UTC で返します（`const fn`） | [例](../../../examples/System.IO/types/FileMetadata.md#modified) |
| `modified_jst` | 独自拡張（JST 変換版） | [`Option<JstDateTime>`](../../System/JstDateTime.md) | 最終更新日時を JST（UTC+09:00）で返します（`const fn`） | [例](../../../examples/System.IO/types/FileMetadata.md#modified_jst) |
| `created` | `FileSystemInfo.CreationTimeUtc` | [`Option<UtcDateTime>`](../../System/UtcDateTime.md) | 作成日時を UTC で返します（`const fn`） | [例](../../../examples/System.IO/types/FileMetadata.md#created) |
| `created_jst` | 独自拡張（JST 変換版） | [`Option<JstDateTime>`](../../System/JstDateTime.md) | 作成日時を JST（UTC+09:00）で返します（`const fn`） | [例](../../../examples/System.IO/types/FileMetadata.md#created_jst) |

## メソッド詳細

### file_type
[コード例を見る](../../../examples/System.IO/types/FileMetadata.md#file_type)

```rust
pub const fn file_type(&self) -> FileType
```

メタデータが表すファイルシステムエントリの種別 [`FileType`](./FileType.md) を返します。

* **引数：** なし
* **戻り値：** [`FileType`](./FileType.md)（`File` / `Directory` / `Symlink` / `Other`）

### is_file
[コード例を見る](../../../examples/System.IO/types/FileMetadata.md#is_file)

```rust
pub const fn is_file(&self) -> bool
```

`self.file_type()` が [`FileType::File`](./FileType.md) と一致するかを判定します。

* **引数：** なし
* **戻り値：** 通常ファイルであれば `true`、それ以外は `false`
* **境界挙動：** シンボリックリンクに対して `symlink_metadata` で取得した場合は `FileType::Symlink` となるため `false` を返します

### is_dir
[コード例を見る](../../../examples/System.IO/types/FileMetadata.md#is_dir)

```rust
pub const fn is_dir(&self) -> bool
```

`self.file_type()` が [`FileType::Directory`](./FileType.md) と一致するかを判定します。

* **引数：** なし
* **戻り値：** ディレクトリであれば `true`、それ以外は `false`

### is_symlink
[コード例を見る](../../../examples/System.IO/types/FileMetadata.md#is_symlink)

```rust
pub const fn is_symlink(&self) -> bool
```

このエントリがシンボリックリンクであるかどうかを返します。

* **引数：** なし
* **戻り値：** シンボリックリンクであれば `true`、それ以外は `false`
* **境界挙動：** [`File::metadata`](../File.md#metadata) のようにリンク先を追従して取得した場合はリンク先実体の属性が格納されるため `false` になります。リンク自体を判定するには [`File::symlink_metadata`](../File.md#symlink_metadata) または [`DirEntry::symlink_metadata`](./DirEntry.md#symlink_metadata) を使用してください

### len
[コード例を見る](../../../examples/System.IO/types/FileMetadata.md#len)

```rust
pub const fn len(&self) -> u64
```

エントリのサイズをバイト単位で返します。

* **引数：** なし
* **戻り値：** バイト数（`u64`）
* **境界挙動：** 通常ファイル以外（ディレクトリ等）における値は OS およびファイルシステムの仕様に依存します

### is_empty
[コード例を見る](../../../examples/System.IO/types/FileMetadata.md#is_empty)

```rust
pub const fn is_empty(&self) -> bool
```

エントリのバイト長が `0`（`self.len == 0`）であるかを判定します。

* **引数：** なし
* **戻り値：** バイト長が `0` であれば `true`、`1` 以上であれば `false`

### is_readonly
[コード例を見る](../../../examples/System.IO/types/FileMetadata.md#is_readonly)

```rust
pub const fn is_readonly(&self) -> bool
```

エントリに読み取り専用属性が設定されているかを判定します。属性の切り替えには [`File::set_readonly`](../File.md#set_readonly) を使用します。

* **引数：** なし
* **戻り値：** 読み取り専用であれば `true`、書き込み可能であれば `false`

### modified
[コード例を見る](../../../examples/System.IO/types/FileMetadata.md#modified)

```rust
pub const fn modified(&self) -> Option<UtcDateTime>
```

最終更新日時を協定世界時（[`UtcDateTime`](../../System/UtcDateTime.md)）で返します。

* **引数：** なし
* **戻り値：** 取得できた場合は `Some(UtcDateTime)`、OS またはファイルシステムが更新日時をサポートしない場合は `None`

### modified_jst
[コード例を見る](../../../examples/System.IO/types/FileMetadata.md#modified_jst)

```rust
pub const fn modified_jst(&self) -> Option<JstDateTime>
```

最終更新日時を日本標準時（[`JstDateTime`](../../System/JstDateTime.md)、UTC+09:00）へ変換して返します。

* **引数：** なし
* **戻り値：** 取得できた場合は `Some(JstDateTime)`、`modified()` が `None` の場合は `None`

### created
[コード例を見る](../../../examples/System.IO/types/FileMetadata.md#created)

```rust
pub const fn created(&self) -> Option<UtcDateTime>
```

作成日時を協定世界時（[`UtcDateTime`](../../System/UtcDateTime.md)）で返します。

* **引数：** なし
* **戻り値：** 取得できた場合は `Some(UtcDateTime)`、OS・ファイルシステム（一部の Linux 環境等）で作成時刻が取得できない場合は `None`

### created_jst
[コード例を見る](../../../examples/System.IO/types/FileMetadata.md#created_jst)

```rust
pub const fn created_jst(&self) -> Option<JstDateTime>
```

作成日時を日本標準時（[`JstDateTime`](../../System/JstDateTime.md)、UTC+09:00）へ変換して返します。

* **引数：** なし
* **戻り値：** 取得できた場合は `Some(JstDateTime)`、`created()` が `None` の場合は `None`
