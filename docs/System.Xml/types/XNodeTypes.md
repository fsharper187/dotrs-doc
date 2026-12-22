[仕様トップ](../../index.md) > [System.Xml](../index.md) > XNodeTypes ｜ [この型のコード例一覧へ](../../../examples/System.Xml/types/XNodeTypes.md)

# XNode / XAttribute / XDeclaration / XDocumentType

[`XDocument`](../XDocument.md) および `XElement` の論理ツリーを構成する 4 つのノード・属性・宣言補助型です。

* **名前空間：** `dotrs::System::Xml::{XNode, XAttribute, XDeclaration, XDocumentType}`（`dotrs::prelude` には含まれないため明示的にインポートします）
* **対応する .NET 11 型：** `System.Xml.Linq.XNode` / `XAttribute` / `XDeclaration` / `XDocumentType`
* **必要な Cargo Feature：** `xml`（`dotrs` クレートで `features = ["xml"]` を指定すると `encoding` と `fs` も自動有効化されます）

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点・設計方針**
> * **非 LINQ 方針による単一 `dotrs::System::Xml` 統合：** `.NET 11` では `System.Xml.Linq` に置かれる型ですが、`dotrs` では単一の `dotrs::System::Xml` 名前空間に集約されています。
> * **継承階層ではなく列挙型 `XNode`：** Rust の所有権モデルに適合させるため、基底クラス継承ではなく 6 バリアントの代数データ型 `enum XNode` として定義されています。`XAttribute` は `XNode` のバリアントではなく要素が保持する独立型、`XDeclaration` は `XDocument` の宣言スロット、`XDocumentType` は `XNode::DocumentType` のペイロードです。
> * **`XAttribute::with_prefix` の空接頭辞正規化：** `prefix` に `Some("")` を渡した場合は `.filter(|p| !p.is_empty())` により内部で `None` へ正規化されます。
> * **名前空間宣言属性の判定規則：** [`XAttribute::is_namespace_declaration`](#xattribute_is_namespace_declaration) は `name.namespace_name() == XMLNS_URI`、または `prefix.is_none()` かつ `name.namespace().is_empty()` かつ `name.local_name() == "xmlns"`、または `prefix == Some("xmlns")` のいずれかを満たすときに `true` を返します。
> * **公開フィールド型とシリアライズ時の注意：** `XDeclaration` と `XDocumentType` は軽量な全公開フィールド構造体です。シリアライズ時、`XDeclaration::standalone` は `"yes"` のとき `standalone="yes"`、それ以外の `Some(_)` は `standalone="no"` として出力されます。`XDocumentType` の各フィールドは `XmlWriter::write_doctype` により検証（ルート名・引用符・`"]>"` 混入禁止）されます。
> * **例外廃止と Panic-Free：** これら 4 型のコンストラクタ・アクセサはいずれも失敗せず、パニックしません。

---

## 定義

```rust
#[derive(Clone, Debug, PartialEq, Eq)]
pub enum XNode {
    Element(XElement),
    Text(String),
    CData(String),
    Comment(String),
    ProcessingInstruction { target: String, data: String },
    DocumentType(XDocumentType),
}

#[derive(Clone, Debug, PartialEq, Eq)]
pub struct XAttribute { /* 内部フィールド非公開 */ }

#[derive(Clone, Debug, PartialEq, Eq)]
pub struct XDeclaration {
    pub version: String,
    pub encoding: Option<String>,
    pub standalone: Option<String>,
}

#[derive(Clone, Debug, PartialEq, Eq)]
pub struct XDocumentType {
    pub name: String,
    pub public_id: Option<String>,
    pub system_id: Option<String>,
    pub internal_subset: Option<String>,
}
```

`XAttribute` の内部フィールド（`name: XName`, `prefix: Option<String>`, `value: String`）は非公開です。`XAttribute` には全 7 件、`XDeclaration` には 1 件の公開メソッドがあります。`XNode` と `XDocumentType` に公開メソッドはありません。

---

## バリアント・フィールド一覧

### `XNode` バリアント（全 6 件）

| バリアント | ペイロード | 説明 | コード例 |
| :--- | :--- | :--- | :--- |
| `Element` | `XElement` | XML 要素ノード | [例](../../../examples/System.Xml/types/XNodeTypes.md#xnode_usage) |
| `Text` | `String` | テキストノード（`xml:space="preserve"` 下の有意空白も含む） | [例](../../../examples/System.Xml/types/XNodeTypes.md#xnode_usage) |
| `CData` | `String` | `<![CDATA[...]]>` 区間の本文 | [例](../../../examples/System.Xml/types/XNodeTypes.md#xnode_usage) |
| `Comment` | `String` | `<!--...-->` コメントの本文 | [例](../../../examples/System.Xml/types/XNodeTypes.md#xnode_usage) |
| `ProcessingInstruction` | `{ target: String, data: String }` | `<?target data?>` 処理命令のターゲット名とデータ部 | [例](../../../examples/System.Xml/types/XNodeTypes.md#xnode_usage) |
| `DocumentType` | `XDocumentType` | `<!DOCTYPE ...>` 文書型宣言情報 | [例](../../../examples/System.Xml/types/XNodeTypes.md#xnode_usage) |

### `XDeclaration` フィールド（全 3 件）

| フィールド | 型 | 説明 |
| :--- | :--- | :--- |
| `version` | `String` | XML バージョン文字列（通常 `"1.0"`。解析時に未取得の場合は `"1.0"` が既定設定される） |
| `encoding` | `Option<String>` | XML 宣言の `encoding` 属性値（例：`Some("UTF-8")`） |
| `standalone` | `Option<String>` | XML 宣言の `standalone` 属性値（例：`Some("yes")` / `Some("no")`） |

### `XDocumentType` フィールド（全 4 件）

| フィールド | 型 | 説明 |
| :--- | :--- | :--- |
| `name` | `String` | DOCTYPE で宣言されたルート要素名 |
| `public_id` | `Option<String>` | `PUBLIC` 識別子文字列（存在時） |
| `system_id` | `Option<String>` | `SYSTEM` 識別子文字列（存在時） |
| `internal_subset` | `Option<String>` | `[...]` 内の内部サブセット本文（存在時） |

---

## トレイト実装一覧

| 型 | トレイト | 振る舞い・仕様 |
| :--- | :--- | :--- |
| `XNode` | `Clone`, `Debug`, `PartialEq`, `Eq` | 子要素・文字列をすべてディープコピー・デバッグ出力・構造的等価比較します |
| `XAttribute` | `Clone`, `Debug`, `PartialEq`, `Eq` | `name`・`prefix`・`value` を複製・デバッグ出力・構造的等価比較します（接頭辞の違いも比較に含まれます） |
| `XDeclaration` | `Clone`, `Debug`, `PartialEq`, `Eq` | `version`・`encoding`・`standalone` を複製・デバッグ出力・構造的等価比較します |
| `XDocumentType` | `Clone`, `Debug`, `PartialEq`, `Eq` | `name`・`public_id`・`system_id`・`internal_subset` を複製・デバッグ出力・構造的等価比較します |

> 4 型いずれも `Copy`・`Default`・`Hash`・`PartialOrd`・`Ord`・`core::fmt::Display` は実装していません。

---

## メソッド・利用例一覧

### `XNode`（メソッドなし・利用例）

| 項目 | 対応する .NET 11 API | 概要 | コード例 |
| :--- | :--- | :--- | :--- |
| `xnode_usage` | `XNode` 派生型群 | 全 6 バリアントの構築とパターンマッチ走査 | [例](../../../examples/System.Xml/types/XNodeTypes.md#xnode_usage) |

### `XAttribute`（全 7 件）

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `new` | `new XAttribute(XName, object)` | `Self` | 接頭辞なしの新しい属性ノードを生成する | [例](../../../examples/System.Xml/types/XNodeTypes.md#xattribute_new) |
| `with_prefix` | 独自拡張 | `Self` | 元の接頭辞を保持した属性ノードを生成する | [例](../../../examples/System.Xml/types/XNodeTypes.md#xattribute_with_prefix) |
| `name` | `XAttribute.Name` | `&XName` | 属性の展開名（`XName`）への参照を返す | [例](../../../examples/System.Xml/types/XNodeTypes.md#xattribute_name) |
| `prefix` | 独自拡張 | `Option<&str>` | 保持されている接頭辞を返す | [例](../../../examples/System.Xml/types/XNodeTypes.md#xattribute_prefix) |
| `value` | `XAttribute.Value` (get) | `&str` | 属性値文字列への参照を返す | [例](../../../examples/System.Xml/types/XNodeTypes.md#xattribute_value) |
| `set_value` | `XAttribute.Value` (set) | `()` | 属性値を新しい文字列へ置き換える | [例](../../../examples/System.Xml/types/XNodeTypes.md#xattribute_set_value) |
| `is_namespace_declaration` | `XAttribute.IsNamespaceDeclaration` | `bool` | `xmlns` または `xmlns:prefix` 名前空間宣言かを判定する | [例](../../../examples/System.Xml/types/XNodeTypes.md#xattribute_is_namespace_declaration) |

### `XDeclaration`（全 1 件）

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `new` | `new XDeclaration(string, string?, string?)` | `Self` | 新しい XML 宣言ノードを生成する | [例](../../../examples/System.Xml/types/XNodeTypes.md#xdeclaration_new) |

### `XDocumentType`（メソッドなし・利用例）

| 項目 | 対応する .NET 11 API | 概要 | コード例 |
| :--- | :--- | :--- | :--- |
| `xdocumenttype_usage` | `new XDocumentType(...)` | 4 公開フィールドの構築と `XNode::DocumentType` での参照 | [例](../../../examples/System.Xml/types/XNodeTypes.md#xdocumenttype_usage) |

---

## メソッド詳細

### xnode_usage

[コード例を見る](../../../examples/System.Xml/types/XNodeTypes.md#xnode_usage)

`XNode` は公開メソッドを持ちません。全 6 バリアント（`Element`, `Text`, `CData`, `Comment`, `ProcessingInstruction { target, data }`, `DocumentType`）を直接構築し、`match` 式で網羅的に判別・処理します。

### xattribute_new

[コード例を見る](../../../examples/System.Xml/types/XNodeTypes.md#xattribute_new)

```rust
pub fn new(name: XName, value: impl Into<String>) -> Self
```

接頭辞を持たない（`prefix == None`）新しい `XAttribute` を生成します。

* **引数：**
  * `name: XName` — 属性の展開名。
  * `value: impl Into<String>` — 属性値。
* **戻り値：** `prefix == None` で初期化された `XAttribute`。
* **エラー条件 / 境界挙動：** 失敗しません。名前空間 URI が空でない属性を `to_xml_string` 等で出力する際は、必要に応じて接頭辞（`p1`, `p2`, ...）が自動補完されます。

### xattribute_with_prefix

[コード例を見る](../../../examples/System.Xml/types/XNodeTypes.md#xattribute_with_prefix)

```rust
pub fn with_prefix(name: XName, prefix: Option<String>, value: impl Into<String>) -> Self
```

元の接頭辞情報を保持した `XAttribute` を生成します。XML 解析時に元の接頭辞を保持したり、`xmlns:p` 宣言属性を手動構築したりする場合に使用します。

* **引数：**
  * `name: XName` — 属性の展開名。
  * `prefix: Option<String>` — 保持する接頭辞。`Some("")`（空文字列）は自動的に `None` へ正規化されます。
  * `value: impl Into<String>` — 属性値。
* **戻り値：** 指定接頭辞を保持する `XAttribute`。
* **エラー条件 / 境界挙動：** 失敗しません。

### xattribute_name

[コード例を見る](../../../examples/System.Xml/types/XNodeTypes.md#xattribute_name)

```rust
pub fn name(&self) -> &XName
```

属性の展開名（`XName`）への不変参照を返します。

* **引数：** なし
* **戻り値：** `&XName`。
* **エラー条件 / 境界挙動：** 失敗しません。

### xattribute_prefix

[コード例を見る](../../../examples/System.Xml/types/XNodeTypes.md#xattribute_prefix)

```rust
pub fn prefix(&self) -> Option<&str>
```

属性に保持されている接頭辞への参照を返します。

* **引数：** なし
* **戻り値：** 接頭辞が設定されていれば `Some(&str)`、未設定（または `with_prefix` に空文字列を渡した場合）は `None`。
* **エラー条件 / 境界挙動：** 失敗しません。

### xattribute_value

[コード例を見る](../../../examples/System.Xml/types/XNodeTypes.md#xattribute_value)

```rust
pub fn value(&self) -> &str
```

属性値文字列への不変参照を返します。

* **引数：** なし
* **戻り値：** `&str`。
* **エラー条件 / 境界挙動：** 失敗しません。

### xattribute_set_value

[コード例を見る](../../../examples/System.Xml/types/XNodeTypes.md#xattribute_set_value)

```rust
pub fn set_value(&mut self, value: impl Into<String>)
```

属性値を指定した文字列で上書きします。

* **引数：**
  * `value: impl Into<String>` — 新しい属性値。
* **戻り値：** なし（`()`）。
* **エラー条件 / 境界挙動：** 失敗しません。文字の XML エスケープおよび許容文字検査はシリアライズ時に行われます。

### xattribute_is_namespace_declaration

[コード例を見る](../../../examples/System.Xml/types/XNodeTypes.md#xattribute_is_namespace_declaration)

```rust
pub fn is_namespace_declaration(&self) -> bool
```

この属性がデフォルト名前空間宣言（`xmlns="..."`）または接頭辞付き名前空間宣言（`xmlns:prefix="..."`）であるかを判定します。

* **引数：** なし
* **戻り値：** 以下のいずれかに該当する場合は `true`、通常属性の場合は `false`。
  1. `self.name.namespace_name() == XMLNS_URI`（`"http://www.w3.org/2000/xmlns/"`）
  2. `self.prefix.is_none() && self.name.namespace().is_empty() && self.name.local_name() == "xmlns"`
  3. `self.prefix.as_deref() == Some("xmlns")`
* **エラー条件 / 境界挙動：** 失敗しません。

### xdeclaration_new

[コード例を見る](../../../examples/System.Xml/types/XNodeTypes.md#xdeclaration_new)

```rust
pub fn new(
    version: impl Into<String>,
    encoding: Option<String>,
    standalone: Option<String>,
) -> Self
```

新しい `XDeclaration` を生成します。

* **引数：**
  * `version: impl Into<String>` — XML バージョン（通常 `"1.0"`）。
  * `encoding: Option<String>` — `encoding` 属性値（例：`Some(String::from("UTF-8"))`、または `None`）。
  * `standalone: Option<String>` — `standalone` 属性値（例：`Some(String::from("yes"))` / `Some(String::from("no"))`、または `None`）。
* **戻り値：** 3 フィールドにそのまま格納した `XDeclaration`。
* **エラー条件 / 境界挙動：** 失敗しません。コンストラクタ時点では値検証を行わないため、シリアライズ時の `XmlWriter` 設定に委ねられます。

### xdocumenttype_usage

[コード例を見る](../../../examples/System.Xml/types/XNodeTypes.md#xdocumenttype_usage)

`XDocumentType` は公開メソッドを持たず、4 つの公開フィールド（`name`, `public_id`, `system_id`, `internal_subset`）を直接構築または参照して利用します。[`XDocument::document_type`](../XDocument.md#document_type) で取得するか、`XNode::DocumentType(dt)` として文書へ格納できます。
