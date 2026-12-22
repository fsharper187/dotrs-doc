[サンプル集トップ](../index.md) > System.Text.Toml ｜ [仕様リファレンスへ戻る](../../docs/System.Text.Toml/index.md)

# System.Text.Toml コード例一覧

`dotrs::System::Text::Toml` 名前空間の主役型・関数群に対応するコード例ページ一覧です（要 `feature = "toml"`、`default` / `offline` feature に含まれ、`fs` を自動有効化）。`dotrs::prelude` には収録されないため、各サンプルでは `dotrs::System::Text::Toml::...` を明示的にインポートしています。

| 主役型 / 機能 | コード例 | 仕様リファレンス | 主な収録内容 |
| :--- | :--- | :--- | :--- |
| `TomlFunctions` | [TomlFunctions](./TomlFunctions.md) | [仕様](../../docs/System.Text.Toml/TomlFunctions.md) | 文字列/ストリーム/ファイル入出力、原子的保存、構造体との `FromToml` / `ToToml` 往復変換 |
| `TomlValue` | [TomlValue](./TomlValue.md) | [仕様](../../docs/System.Text.Toml/TomlValue.md) | 7 種 TOML 値の生成・判定・抽出、構造的等価比較、型変換 |
| `TomlTable` | [TomlTable](./TomlTable.md) | [仕様](../../docs/System.Text.Toml/TomlTable.md) | 挿入順保持の追加・上書き・削除、クォート対応ドットパス操作、反復処理 |
| `TomlDocument` | [TomlDocument](./TomlDocument.md) | [仕様](../../docs/System.Text.Toml/TomlDocument.md) | コメント・書式・改行コードを保持した無損失パース、部分編集、書き戻し |
| `TomlDateTime` | [TomlDateTime](./TomlDateTime.md) | [仕様](../../docs/System.Text.Toml/TomlDateTime.md) | RFC 3339 解析、閏秒処理、`DateOnly` / `TimeOnly` / `OffsetDateTime` 等との変換 |
