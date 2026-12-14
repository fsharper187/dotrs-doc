[サンプル集トップ](../index.md) > System.IO ｜ [仕様リファレンスへ戻る](../../docs/System.IO/index.md)

# System.IO コード例一覧

`dotrs::System::IO` 名前空間の主役型・主要機能に対応するコンパイル可能な Panic-Free コード例ページ一覧です。

| 主役型 / 機能 | コード例 | 仕様リファレンス | 主な収録内容 |
| :--- | :--- | :--- | :--- |
| `Cursor` | [Cursor](./Cursor.md) | [仕様](../../docs/System.IO/Cursor.md) | インメモリ `Read` / `BufRead` / `Seek` / `Write` / 非同期読み書き |
| `SliceCursor` | [SliceCursor](./SliceCursor.md) | [仕様](../../docs/System.IO/SliceCursor.md) | LE/BE 整数・浮動小数点数読み取り、ゼロコピー切り出し、先読み |
| `BufReader` | [BufReader](./BufReader.md) | [仕様](../../docs/System.IO/BufReader.md) | バッファ付き読み取り、`BufRead` 行走査、バッファ内シーク |
| `BufWriter` | [BufWriter](./BufWriter.md) | [仕様](../../docs/System.IO/BufWriter.md) | バッファ付き書き込み、明示フラッシュ、`into_inner` 取り出し |
| `StreamCopy` | [StreamCopy](./StreamCopy.md) | [仕様](../../docs/System.IO/StreamCopy.md) | `copy` / `copy_async` によるストリーム間全量転送、`Take` 制限コピー |
| `Path` | [Path](./Path.md) | [仕様](../../docs/System.IO/Path.md) | パス解析、結合、論理正規化、`relative_to`、FS 連携・`MAIN_SEPARATOR` |
| `File` | [File](./File.md) | [仕様](../../docs/System.IO/File.md) | 開閉、一括読み書き、行操作、ロック、`write_atomic`、非同期ストリーム |
| `Directory` | [Directory](./Directory.md) | [仕様](../../docs/System.IO/Directory.md) | 作成、直下列挙、非再帰走査、階層コピー・削除、ディスク容量取得 |
| `TempFile` | [TempFile](./TempFile.md) | [仕様](../../docs/System.IO/TempFile.md) | 自動削除一時ファイル、読み書き、`persist` 原子的確定、`keep` |
| `TempDirectory` | [TempDirectory](./TempDirectory.md) | [仕様](../../docs/System.IO/TempDirectory.md) | 自動削除一時ディレクトリ（`TempDir` 別名含む）、配下構築、`keep` |
| `PollingWatcher` | [PollingWatcher](./PollingWatcher.md) | [仕様](../../docs/System.IO/PollingWatcher.md) | スナップショット差分による作成・更新・削除・リネーム検出 |
| `FileSystemWatcher` | [FileSystemWatcher](./FileSystemWatcher.md) | [仕様](../../docs/System.IO/FileSystemWatcher.md) | OS ネイティブイベント監視・タイムアウト待機・非同期受信 |
