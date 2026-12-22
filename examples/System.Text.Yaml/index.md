[サンプル集トップ](../index.md) > System.Text.Yaml ｜ [仕様リファレンスへ戻る](../../docs/System.Text.Yaml/index.md)

# System.Text.Yaml コード例一覧

`dotrs::System::Text::Yaml` 名前空間の主役型・関数群に対応するコード例ページ一覧です（要 `feature = "yaml"`、`default` / `offline` feature に含まれ、`fs` を自動有効化）。`dotrs::prelude` には収録されないため、各サンプルでは `dotrs::System::Text::Yaml::...` を明示的にインポートしています。

| 主役型 / 機能 | コード例 | 仕様リファレンス | 主な収録内容 |
| :--- | :--- | :--- | :--- |
| `YamlFunctions` | [YamlFunctions](./YamlFunctions.md) | [仕様](../../docs/System.Text.Yaml/YamlFunctions.md) | 単一/マルチドキュメントの文字列・ストリーム・ファイル入出力、原子的保存、`FromYaml` / `ToYaml` 変換 |
| `YamlValue` | [YamlValue](./YamlValue.md) | [仕様](../../docs/System.Text.Yaml/YamlValue.md) | 動的 YAML 値の生成・判定・抽出、タグ付き値、構造的等価比較 |
| `YamlMapping` | [YamlMapping](./YamlMapping.md) | [仕様](../../docs/System.Text.Yaml/YamlMapping.md) | 挿入順保持の追加・上書き・削除、ドット＋配列インデックスパス操作、反復処理 |
| `YamlDocument` | [YamlDocument](./YamlDocument.md) | [仕様](../../docs/System.Text.Yaml/YamlDocument.md) | コメント・空白・改行コード・元スタイルを保持した無損失パース、部分編集、書き戻し |
| `YamlDocumentStream` | [YamlDocumentStream](./YamlDocumentStream.md) | [仕様](../../docs/System.Text.Yaml/YamlDocumentStream.md) | マルチドキュメントストリームの無損失解析、文書ごとの編集・再出力 |
| `YamlDateTime` | [YamlDateTime](./YamlDateTime.md) | [仕様](../../docs/System.Text.Yaml/YamlDateTime.md) | RFC 3339 / YAML Timestamp の表現・解析・構成要素操作 |
