[サンプル集トップ](../index.md) > System.IO.Compression ｜ [仕様リファレンスへ戻る](../../docs/System.IO.Compression/index.md)

# System.IO.Compression コード例一覧

`dotrs::System::IO::Compression` 名前空間の主役型・主要機能に対応するコンパイル可能な `#![no_std]` + `alloc`・Panic-Free コード例ページ一覧です（`compression` Feature 有効時。`HttpCompression` のみ `net` Feature 併用が必要、`dotrs::prelude` 非収録のため明示 `use` 必須）。

| 主役型 / 機能 | コード例 | 仕様リファレンス | 主な収録内容 |
| :--- | :--- | :--- | :--- |
| `DeflateStream` | [DeflateStream](./DeflateStream.md) | [仕様](../../docs/System.IO.Compression/DeflateStream.md) | RFC 1951 生 Deflate の同期・非同期ストリーム圧縮/展開、一括ヘルパー関数 |
| `ZLibStream` | [ZLibStream](./ZLibStream.md) | [仕様](../../docs/System.IO.Compression/ZLibStream.md) | RFC 1950 ZLib コンテナ、事前定義辞書（`FDICT`）展開、累計 Adler-32 参照、一括関数 |
| `GZipStream` | [GZipStream](./GZipStream.md) | [仕様](../../docs/System.IO.Compression/GZipStream.md) | RFC 1952 GZip ヘッダ設定/取得、同期・非同期ストリーム、マルチメンバー展開、一括関数 |
| `ZstandardStream` | [ZstandardStream](./ZstandardStream.md) | [仕様](../../docs/System.IO.Compression/ZstandardStream.md) | RFC 8878 Zstandard 同期・非同期ストリーム、辞書圧縮/展開、ウィンドウ・出力上限制御 |
| `ZstdDictionary` | [ZstdDictionary](./ZstdDictionary.md) | [仕様](../../docs/System.IO.Compression/ZstdDictionary.md) | `ZSTD_DICT_MAGIC`、フォーマット済み/Raw 辞書の解析、FastCover 学習、直列化 |
| `ZipArchive` | [ZipArchive](./ZipArchive.md) | [仕様](../../docs/System.IO.Compression/ZipArchive.md) | Read / Create / Update、Method 93、ZIP64、エントリ作成/読取/削除、日本語復元 |
| `ZipFile` | [ZipFile](./ZipFile.md) | [仕様](../../docs/System.IO.Compression/ZipFile.md) | ディレクトリ ZIP 化と安全展開の同期・非同期・キャンセル対応 API |
| `HttpCompression` | [HttpCompression](./HttpCompression.md) | [仕様](../../docs/System.IO.Compression/HttpCompression.md) | `GZip`/`ZLib`/`Deflate`/`Zstandard` ContentDecoder 実装と `HttpClientBuilder` 一括登録 |
