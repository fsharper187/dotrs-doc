[仕様トップ](../../index.md) > [System.IO](../index.md) > WalkEntry ｜ [この型のコード例一覧へ](../../../examples/System.IO/types/WalkEntry.md)

# WalkEntry

`Directory::walk_dir` および `Directory::walk_dir_with_options` によって返される、階層深さ付きの走査エントリ情報です。

* **名前空間：** `dotrs::System::IO::WalkEntry`
* **対応する .NET 11 型：** なし（dotrs 独自拡張）
* **必要な Cargo Feature：** `fs`（既定で有効）

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点**
> * **深さ情報の明示保持：** `.NET 11` の `Directory.EnumerateFileSystemEntries` や `DirectoryInfo.EnumerateFileSystemInfos` はエントリ単体のみを返しますが、`dotrs` の `WalkEntry` はルートからの階層深さ `depth` をペアで保持します。
> * **遅延反復ではなく確定結果の保持：** `Directory::walk_dir` / `Directory::walk_dir_with_options` は非再帰スタックにより走査結果を `Vec<WalkEntry>` として構築して返します（ルート直下が `depth = 1`）。

## フィールド一覧

| フィールド | 型 | 説明 |
| :--- | :--- | :--- |
| `entry` | `DirEntry` | 走査で検出された単一のファイル／ディレクトリ／シンボリックリンクエントリ情報 |
| `depth` | `usize` | 走査開始ルートディレクトリからの階層深さ（ルート直下のエントリが `1`、その直下のサブディレクトリ内が `2` となります） |

## トレイト実装一覧

| トレイト | 振る舞い・仕様 |
| :--- | :--- |
| `Clone`, `Debug` | エントリ情報の複製・デバッグ出力 |
| `PartialEq`, `Eq` | `entry` と `depth` の双方による等価比較 |
