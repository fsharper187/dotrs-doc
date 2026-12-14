[仕様トップ](../../index.md) > [System.IO](../index.md) > FileType ｜ [この型のコード例一覧へ](../../../examples/System.IO/types/FileType.md)

# FileType

ファイルシステム上のエントリ種別を表す列挙型です。[`FileMetadata::file_type`](./FileMetadata.md#file_type) および [`DirEntry::file_type`](./DirEntry.md#file_type) が返します。

* **名前空間：** `dotrs::System::IO`（`dotrs::prelude` には含まれないため `dotrs::System::IO::FileType` をインポートして使用します）
* **対応する .NET 11 型：** `System.IO.FileAttributes`（`Directory` / `ReparsePoint` 等から種別のみを抽出した列挙型に相当）
* **必要な Cargo Feature：** `fs`
* **導出トレイト：** `Clone`, `Copy`, `Debug`, `PartialEq`, `Eq`

```rust
#[derive(Clone, Copy, Debug, PartialEq, Eq)]
pub enum FileType {
    File,
    Directory,
    Symlink,
    Other,
}
```

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点**
> * **種別専用 4 バリアントの排他的列挙：** .NET の `FileAttributes` はビットフラグ列挙型（読み取り専用・隠しファイル・ディレクトリ・リパースポイント等が混在）ですが、`dotrs` ではファイル実体種別を排他的な `FileType`（4 バリアント）に分離し、読み取り専用属性は [`FileMetadata::is_readonly`](./FileMetadata.md#is_readonly)、リンク判定は `is_symlink()` として独立させています。
> * **`Symlink` とリンク先追従の違い：** [`File::symlink_metadata`](../File.md#symlink_metadata) や [`Directory::read_dir`](../Directory.md#read_dir) のようにリンク先を追従しない取得ではシンボリックリンクが `FileType::Symlink` となります。一方 [`File::metadata`](../File.md#metadata) ではリンク先実体の種別（`File` または `Directory` 等）が返ります。

## バリアント一覧

| バリアント | ペイロード | 意味 / 発生条件 |
| :--- | :--- | :--- |
| `File` | なし | 通常のファイル |
| `Directory` | なし | ディレクトリ（フォルダ） |
| `Symlink` | なし | シンボリックリンク（非追従メタデータやディレクトリ列挙で判定された場合） |
| `Other` | なし | FIFO・ソケット・デバイスファイルなど上記以外の特殊ファイル |
