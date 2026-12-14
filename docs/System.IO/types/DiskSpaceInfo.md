[仕様トップ](../../index.md) > [System.IO](../index.md) > DiskSpaceInfo ｜ [この型のコード例一覧へ](../../../examples/System.IO/types/DiskSpaceInfo.md)

# DiskSpaceInfo

指定パスが属するボリューム／ファイルシステムの総容量および空き容量をバイト単位で表す値型です。`Directory::space_info` の戻り値として使用されます。

* **名前空間：** `dotrs::System::IO::DiskSpaceInfo`
* **対応する .NET 11 型：** `System.IO.DriveInfo`（`TotalSize` / `TotalFreeSpace` / `AvailableFreeSpace` プロパティ群に相当）
* **必要な Cargo Feature：** `fs`（既定で有効）

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点**
> * **ドライブ列挙ではなくパス単位の問い合わせ：** `.NET 11` では `DriveInfo` クラスでドライブ文字やマウント名を指定しますが、`dotrs` では `Directory::space_info(path)` に任意のディレクトリやファイルパスを渡して `DiskSpaceInfo` を取得します。
> * **未作成ファイルパスの親解決：** `Directory::space_info` は、指定パスが既存のディレクトリ・ファイルである場合だけでなく、末尾がパス区切り文字でない未作成ファイルパスで親ディレクトリが存在する場合も、親ディレクトリのボリューム容量を取得できます。
> * **符号なし 64 ビット値による表現：** `.NET 11` の `Int64`（`i64`）ではなく `u64` で総容量・空き容量・利用可能容量を保持します。

## フィールド一覧

| フィールド | 型 | 説明 |
| :--- | :--- | :--- |
| `total_bytes` | `u64` | ファイルシステム／ボリューム全体の総容量（バイト単位） |
| `free_bytes` | `u64` | ファイルシステム上の空き容量全体（バイト単位、管理者用予約領域などを含む） |
| `available_bytes` | `u64` | 現在の実行ユーザーが利用可能な実質的空き容量（バイト単位、通常 `available_bytes <= free_bytes <= total_bytes` を満たします） |

## トレイト実装一覧

| トレイト | 振る舞い・仕様 |
| :--- | :--- |
| `Clone`, `Copy`, `Debug` | 容量情報のコピー・複製・デバッグ出力 |
| `PartialEq`, `Eq` | 3 つのバイト数フィールドの完全一致による等価比較 |
