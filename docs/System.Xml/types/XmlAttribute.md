[仕様トップ](../../index.md) > [System.Xml](../index.md) > XmlAttribute ｜ [この型のコード例一覧へ](../../../examples/System.Xml/types/XmlAttribute.md)

# XmlAttribute

[`XmlReader`](../XmlReader.md) が現在の要素（`XmlNodeType::Element`）または XML 宣言（`XmlNodeType::XmlDeclaration`）上で公開する属性情報（または擬似属性情報）を表す構造体です。

* **名前空間：** `dotrs::System::Xml::XmlAttribute`（`dotrs::prelude` には収録されないため明示的にインポートします）
* **対応する .NET 11 型：** なし（`dotrs` 独自拡張。`.NET` では `XmlReader` が `XmlNodeType.Attribute` ノードへ移動して属性を読み取るのに対し、`dotrs` では [`XmlReader::attributes`](../XmlReader.md#attributes) から `&[XmlAttribute]` スライスとして一括参照します）
* **必要な Cargo Feature：** `xml`（`encoding` と `fs` を自動有効化）

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点・設計**
> * **属性ノード移動なしのフラット公開：** `XmlReader` は `MoveToFirstAttribute` / `MoveToNextAttribute` を持たず、要素または XML 宣言ノード滞在中に対象ノードの全属性を `XmlAttribute` のスライス（`&[XmlAttribute]`）として公開します。
> * **名前空間宣言属性と XML 宣言擬似属性：** `XmlNodeType::Element` では `xmlns` および `xmlns:*` の宣言属性も `attributes()` に含まれます（`xmlns` 属性の `namespace_uri` は `XMLNS_URI`、`xmlns:p` の `prefix` は `"xmlns"` / `local_name` は `"p"` / `namespace_uri` は `XMLNS_URI`）。`XmlNodeType::XmlDeclaration` では `version`、および存在する場合に `encoding`・`standalone` が擬似属性（`prefix` / `namespace_uri` は空文字列）として格納されます。
> * **Namespaces in XML 1.0 準拠：** デフォルト名前空間（`xmlns="..."`）は接頭辞を持たない通常属性には適用されないため、`prefix` が空の通常属性の `namespace_uri` は常に空文字列 `""` です。また `XmlReaderSettings::process_namespaces` が `false` の場合、すべての属性で `prefix` と `namespace_uri` は空文字列、`local_name` は `name` と同一になります。
> * **属性値の空白正規化（XML 1.0 §3.3.3）：** `value` には実体参照・数値文字参照の展開と空白正規化が適用済みです。生のタブ（`\t`）・LF（`\n`）・CR（`\r`）・CRLF（`\r\n`）は半角空白 `' '` へ変換されますが、数値文字参照（`&#x9;`・`&#xA;`・`&#xD;`）は元の制御文字のまま保持されます。

---

## 定義

```rust
#[derive(Clone, Debug, PartialEq, Eq)]
pub struct XmlAttribute {
    pub name: String,
    pub local_name: String,
    pub prefix: String,
    pub namespace_uri: String,
    pub value: String,
}
```

---

## フィールド一覧（5 件）

[コード例を見る](../../../examples/System.Xml/types/XmlAttribute.md#xmlattribute_usage)

| フィールド | 型 | 説明 |
| :--- | :--- | :--- |
| `name` | `String` | XML ソース上の完全な属性名（修飾名 `QName`、例：`"p:id"`、`"id"`、`"xmlns:p"`） |
| `local_name` | `String` | 接頭辞を除いたローカル名（例：`"p:id"` なら `"id"`、`"xmlns:p"` なら `"p"`）。`process_namespaces == false` 時は `name` と同じ |
| `prefix` | `String` | 名前空間接頭辞（例：`"p:id"` なら `"p"`、接頭辞なしや `process_namespaces == false` 時は空文字列 `""`） |
| `namespace_uri` | `String` | 解決済みの名前空間 URI（例：`"urn:p"`）。接頭辞なしの通常属性または `process_namespaces == false` 時は空文字列 `""`。`xml:*` は `XML_NS_URI`、`xmlns` / `xmlns:*` は `XMLNS_URI` |
| `value` | `String` | 実体参照・文字参照を展開し、XML 1.0 §3.3.3 空白正規化を適用した属性値 |

---

## トレイト実装一覧

| トレイト | 振る舞い・仕様 |
| :--- | :--- |
| `Clone` | 5 つの `String` フィールドをディープコピーします |
| `Debug` | 構造体名と全フィールドのデバッグ表現を出力します |
| `PartialEq`, `Eq` | 全 5 フィールドがすべて一致する場合に等価と判定します |

> `Default`、`Copy`、`Hash`、`PartialOrd`、`Ord`、`Display` は実装していません。また固有メソッドは持ちません。構築・フィールド参照・パターンマッチおよび比較の実例は [コード例（xmlattribute_usage）](../../../examples/System.Xml/types/XmlAttribute.md#xmlattribute_usage) を参照してください。
