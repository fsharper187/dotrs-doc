[サンプル集トップ](../index.md) > System.Formats.Tar ｜ [仕様リファレンスへ戻る](../../docs/System.Formats.Tar/index.md)

# System.Formats.Tar コード例一覧

`dotrs::System::Formats::Tar` 名前空間の主役型に対応するコード例ページ一覧です（要 `feature = "compression"`、`default` / `offline` feature に含まれ、`encoding` と `fs` を自動有効化）。`dotrs::prelude` には収録されないため、各サンプルでは `dotrs::System::Formats::Tar::...` を明示的にインポートしています。

| 主役型 / 機能 | コード例 | 仕様リファレンス | 主な収録内容 |
| :--- | :--- | :--- | :--- |
| `TarReader` | [TarReader](./TarReader.md) | [仕様](../../docs/System.Formats.Tar/TarReader.md) | 同期・非同期エントリ逐次読み取り、クォータ指定、PAX / GNU 拡張ヘッダ・macOS 署名検出 |
| `TarWriter` | [TarWriter](./TarWriter.md) | [仕様](../../docs/System.Formats.Tar/TarWriter.md) | PAX 自動昇格・厳格 USTAR 出力、ストリームからの書き出し、非同期出力と終端確定 |
| `TarFile` | [TarFile](./TarFile.md) | [仕様](../../docs/System.Formats.Tar/TarFile.md) | `.tar` / `.tar.gz` / `.tgz` / `.tar.zst` / `.tzst` の作成・自動判別展開・キャンセル・安全保護 |
