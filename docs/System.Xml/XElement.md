[仕様トップ](../index.md) > [System.Xml](./index.md) > XElement ｜ [このクラスのコード例一覧へ](../../examples/System.Xml/XElement.md)

# XElement

XML の要素ノード（タグ名・接頭辞・属性リスト・子ノード列）を表現する値型構造体です。名前空間対応の属性・要素操作、非再帰の深さ優先走査、名前空間解決、インデント整形・重複 `xmlns` 宣言抑制付きシリアライズ、および安全・非再帰な XPath サブセット検索を単一の型で提供します。

* **名前空間：** `dotrs::System::Xml::XElement`（`dotrs::prelude` には収録されないため、`use dotrs::System::Xml::XElement;` 等で明示的にインポートします）
* **対応する .NET 11 型：** `System.Xml.Linq.XElement`
* **必要な Cargo Feature：** `xml`（`encoding` と `fs` を自動有効化）
* **導出トレイト：** `Clone`, `Debug`, `PartialEq`, `Eq`（加えて `FromXml`, `ToXml` を実装）

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点・セキュリティ設計**
> * **非 LINQ 単一 `System::Xml` 統合：** `dotrs` では `.NET` の `System.Xml` と `System.Xml.Linq` を分割せず、ストリーミング API（[`XmlReader`](./XmlReader.md) 等）とツリー API（`XDocument` / `XElement` / [`XName`](./XName.md) 等）を単一名前空間 `dotrs::System::Xml` に統合しています。`dotrs::prelude` には含まれません。
> * **全走査・シリアライズの非再帰設計：** [`value`](#value)・[`descendants`](#descendants)・[`descendants_named`](#descendants_named)・[`to_xml_string`](#to_xml_string) 系・[`xpath_elements`](#xpath_elements) 系の内部走査はすべてヒープ上の明示スタックを用いた非再帰アルゴリズムであり、深いネスト要素でもスタックオーバーフローを起こしません。
> * **親参照を持たない独立値型と名前空間解決の範囲：** Rust の所有権モデルに合わせ、`XElement` は親要素への参照を保持しません。そのため [`get_default_namespace`](#get_default_namespace)・[`get_namespace_of_prefix`](#get_namespace_of_prefix)・[`get_prefix_of_namespace`](#get_prefix_of_namespace) は親要素へ遡らず、**この要素自身**の `xmlns` 属性・自身の名前空間・自身の接頭辞のみを調べます（`.NET` の同名メソッドが祖先を辿る点と異なります）。
> * **等価比較は構造比較：** `PartialEq` / `Eq` は `name`・`prefix`・`attributes`・`nodes` の完全一致比較です。`.NET` の `XNode.DeepEquals` のような正規化比較や、接頭辞の違いを無視した比較とは異なります。
> * **重複 `xmlns` 宣言の自動抑制と自動接頭辞補完：** [`to_xml_string`](#to_xml_string) および [`to_xml_string_with_options`](#to_xml_string_with_options) は、すべての `SaveOptions` バリアントで親スコープと重複する `xmlns` 宣言を自動抑制します。未宣言の要素名前空間にはデフォルト `xmlns="..."` を、未宣言の通常属性名前空間には連番接頭辞（`p1`, `p2`, ...）の `xmlns:pN="..."` 宣言を自動補完します。
> * **`value()` と `set_value()` の意味論：** [`value`](#value) は `.NET` の `XElement.Value` と同様に子孫の `XNode::Text` および `XNode::CData` のみを出現順に連結し、`Comment` / `ProcessingInstruction` / `DocumentType` は除外します。[`set_value`](#set_value) は既存子ノードをすべて置換し、空文字列なら子ノード列を空にします。
> * **Panic-Free・例外廃止：** 名前検証エラー・非許容文字・不正 XPath 式等はパニックせず `XmlResult<T>`（`XmlError`）として返されます。また [`set_attribute_value`](#set_attribute_value) 等のミューテーションは `Result` を返さず安全に完了します。
> * **コンストラクタでの構文非検証：** [`new`](#new)・[`with_value`](#with_value)・[`from_parts`](#from_parts)・[`add_attribute`](#add_attribute) 等は生成時に XML 文字や名前空間整合性の厳密検証を行いません。構文上の妥当性検証は [`to_xml_string`](#to_xml_string) 系で出力する際に実施されます。

---

## 関連補助型（同一 `dotrs::System::Xml` 名前空間）

* [`XName` / `XNamespace`](./XName.md) — XML 展開名および名前空間 URI
* `XAttribute` — 要素の属性ノード（名前・任意接頭辞・値）
* `XNode` — 要素の子ノード列挙型（`Element` / `Text` / `CData` / `Comment` / `ProcessingInstruction` / `DocumentType`）
* `XDocumentType` — DTD 宣言ノード情報
* `SaveOptions` — XML 文字列化時の整形オプション（`None` / `DisableFormatting` / `OmitDuplicateNamespaces`）
* `XmlNamespaceMap` — XPath 評価時に用いる接頭辞 → 名前空間 URI マップ
* `XmlError` / `XmlErrorKind` / `XmlResult<T>` — エラー詳細・分類・共通 `Result` エイリアス
* `FromXml` / `ToXml` — XML 要素と Rust 型間の変換トレイト

---

## 内部表現

```rust
#[derive(Clone, Debug, PartialEq, Eq)]
pub struct XElement {
    name: XName,
    prefix: Option<String>,
    attributes: Vec<XAttribute>,
    nodes: Vec<XNode>,
}
```

| フィールド | 可視性 | 型 | 説明 |
| :--- | :--- | :--- | :--- |
| `name` | 非公開 | [`XName`](./XName.md) | 要素の展開名（名前空間 URI とローカル名の組） |
| `prefix` | 非公開 | `Option<String>` | シリアライズ時に優先使用する元の名前空間接頭辞（空文字列は `None` に正規化） |
| `attributes` | 非公開 | `Vec<XAttribute>` | 出現順に保持される属性リスト（`xmlns` 宣言属性を含む） |
| `nodes` | 非公開 | `Vec<XNode>` | 出現順に保持される子ノード列（要素・テキスト・CDATA・コメント・処理命令・DTD） |

---

## 実装トレイト一覧

[トレイト利用例を見る](../../examples/System.Xml/XElement.md#trait_usage)

| トレイト | 実装種別 | 動作概要 |
| :--- | :--- | :--- |
| `Clone` | 導出（`#[derive]`） | `name`・`prefix`・全属性・全子ノードを深さごと複製します |
| `Debug` | 導出（`#[derive]`） | 構造体フィールドをデバッグ形式で出力します |
| `PartialEq` | 導出（`#[derive]`） | `name`・`prefix`・`attributes`・`nodes` が順序を含めてすべて一致するとき `true` を返します |
| `Eq` | 導出（`#[derive]`） | 反射律・対称律・推移律を満たす同値関係です |
| `FromXml` | 手動実装 | `from_xml_element(element: &XElement) -> XmlResult<Self>` により `Ok(element.clone())` を返します |
| `ToXml` | 手動実装 | `to_xml_element(&self, name: XName) -> XElement` により自身を複製し、`set_name(name)` で要素名を差し替えて返します（`prefix`・`attributes`・`nodes` は維持されます） |

※ `XElement` は `Default`・`Copy`・`PartialOrd`・`Ord`・`Hash`・`Display`・`FromStr`・`Index`・`IndexMut` を実装していません。文字列化には [`to_xml_string`](#to_xml_string) または [`to_xml_string_with_options`](#to_xml_string_with_options) を使用してください。

---

## メソッド一覧（全 36 件）

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `new` | `new XElement(XName)` | `Self` | 空の要素ノードを生成します | [例](../../examples/System.Xml/XElement.md#new) |
| `with_value` | `new XElement(XName, object)` | `Self` | 単一テキスト値を持つ要素ノードを生成します | [例](../../examples/System.Xml/XElement.md#with_value) |
| `from_parts` | 独自拡張 | `Self` | 接頭辞・属性・子ノードを一括指定して要素を構築します | [例](../../examples/System.Xml/XElement.md#from_parts) |
| `name` | `XElement.Name`（get） | `&XName` | 要素の展開名への参照を返します | [例](../../examples/System.Xml/XElement.md#name) |
| `set_name` | `XElement.Name`（set） | `()` | 要素の展開名を変更します | [例](../../examples/System.Xml/XElement.md#set_name) |
| `prefix` | 独自拡張 | `Option<&str>` | 保持している元の接頭辞を返します | [例](../../examples/System.Xml/XElement.md#prefix) |
| `set_prefix` | 独自拡張 | `()` | 元の接頭辞を設定または解除します | [例](../../examples/System.Xml/XElement.md#set_prefix) |
| `value` | `XElement.Value`（get） | `String` | 子孫の `Text` と `CData` のみを連結した文字列を返します | [例](../../examples/System.Xml/XElement.md#value) |
| `set_value` | `XElement.Value`（set） | `()` | 既存子ノードを置換してテキスト内容を設定します | [例](../../examples/System.Xml/XElement.md#set_value) |
| `attributes` | `XElement.Attributes()` | `&[XAttribute]` | 属性リストのスライス参照を返します | [例](../../examples/System.Xml/XElement.md#attributes) |
| `attributes_mut` | 独自拡張 | `&mut Vec<XAttribute>` | 属性リストへの可変参照を返します | [例](../../examples/System.Xml/XElement.md#attributes_mut) |
| `attribute` | `XElement.Attribute(XName)` | `Option<&XAttribute>` | 指定展開名と一致する最初の属性を返します | [例](../../examples/System.Xml/XElement.md#attribute) |
| `attribute_value` | `(string?)elem.Attribute(XName)` | `Option<&str>` | 指定展開名を持つ属性の値を返します | [例](../../examples/System.Xml/XElement.md#attribute_value) |
| `attribute_by_local` | 独自拡張 | `Option<&XAttribute>` | 名前空間宣言を除きローカル名一致の最初の属性を返します | [例](../../examples/System.Xml/XElement.md#attribute_by_local) |
| `set_attribute_value` | `XElement.SetAttributeValue(XName, object?)` | `()` | 属性を追加・更新または削除（`None`）します | [例](../../examples/System.Xml/XElement.md#set_attribute_value) |
| `add_attribute` | `XContainer.Add(XAttribute)` | `()` | 属性ノードを追加または同名属性を置換します | [例](../../examples/System.Xml/XElement.md#add_attribute) |
| `nodes` | `XContainer.Nodes()` | `&[XNode]` | 直下の子ノード列スライスを返します | [例](../../examples/System.Xml/XElement.md#nodes) |
| `nodes_mut` | 独自拡張 | `&mut Vec<XNode>` | 直下の子ノード列への可変参照を返します | [例](../../examples/System.Xml/XElement.md#nodes_mut) |
| `add_node` | `XContainer.Add(XNode)` | `()` | 任意の子ノードを末尾に追加します | [例](../../examples/System.Xml/XElement.md#add_node) |
| `add_element` | `XContainer.Add(XElement)` | `()` | 子要素を末尾に追加します | [例](../../examples/System.Xml/XElement.md#add_element) |
| `add_text` | `XContainer.Add(string)` | `()` | 非空テキストノードを末尾に追加します | [例](../../examples/System.Xml/XElement.md#add_text) |
| `remove_nodes` | `XContainer.RemoveNodes()` | `()` | すべての子ノードを削除します | [例](../../examples/System.Xml/XElement.md#remove_nodes) |
| `element` | `XContainer.Element(XName)` | `Option<&XElement>` | 直下で指定展開名を持つ最初の子要素を返します | [例](../../examples/System.Xml/XElement.md#element) |
| `element_mut` | 独自拡張 | `Option<&mut XElement>` | 直下で指定展開名を持つ最初の子要素の可変参照を返します | [例](../../examples/System.Xml/XElement.md#element_mut) |
| `element_by_local` | 独自拡張 | `Option<&XElement>` | 直下で指定ローカル名を持つ最初の子要素を返します | [例](../../examples/System.Xml/XElement.md#element_by_local) |
| `elements` | `XContainer.Elements()` | `impl Iterator<Item = &XElement>` | 直下の全子要素を出現順に巡回するイテレータを返します | [例](../../examples/System.Xml/XElement.md#elements) |
| `elements_named` | `XContainer.Elements(XName)` | `impl Iterator<Item = &'a XElement>` | 直下の指定展開名を持つ全子要素を巡回します | [例](../../examples/System.Xml/XElement.md#elements_named) |
| `descendants` | `XContainer.Descendants()` | `Vec<&XElement>` | 全子孫要素を文書順（非再帰）で収集して返します | [例](../../examples/System.Xml/XElement.md#descendants) |
| `descendants_named` | `XContainer.Descendants(XName)` | `Vec<&XElement>` | 指定展開名を持つ全子孫要素を文書順で収集して返します | [例](../../examples/System.Xml/XElement.md#descendants_named) |
| `get_default_namespace` | `XElement.GetDefaultNamespace()` | `XNamespace` | この要素自身のデフォルト名前空間を返します | [例](../../examples/System.Xml/XElement.md#get_default_namespace) |
| `get_namespace_of_prefix` | `XElement.GetNamespaceOfPrefix(string)` | `Option<XNamespace>` | この要素上で接頭辞に対応する名前空間を解決します | [例](../../examples/System.Xml/XElement.md#get_namespace_of_prefix) |
| `get_prefix_of_namespace` | `XElement.GetPrefixOfNamespace(XNamespace)` | `Option<&str>` | この要素上で名前空間に対応する接頭辞を返します | [例](../../examples/System.Xml/XElement.md#get_prefix_of_namespace) |
| `to_xml_string` | `XNode.ToString()` | `XmlResult<String>` | インデント整形（`SaveOptions::None`）で XML 文字列化します | [例](../../examples/System.Xml/XElement.md#to_xml_string) |
| `to_xml_string_with_options` | `XNode.ToString(SaveOptions)` | `XmlResult<String>` | 指定 `SaveOptions` で XML 文字列化します | [例](../../examples/System.Xml/XElement.md#to_xml_string_with_options) |
| `xpath_elements` | `Extensions.XPathSelectElements` | `XmlResult<Vec<&XElement>>` | XPath サブセットで一致する要素群を返します | [例](../../examples/System.Xml/XElement.md#xpath_elements) |
| `xpath_elements_with_ns` | `Extensions.XPathSelectElements(string, IXmlNamespaceResolver)` | `XmlResult<Vec<&XElement>>` | 名前空間マップ付き XPath サブセットで要素群を返します | [例](../../examples/System.Xml/XElement.md#xpath_elements_with_ns) |

---

## メソッド詳細

### new
[コード例を見る](../../examples/System.Xml/XElement.md#new)

```rust
pub fn new(name: XName) -> Self
```

指定した展開名 `name` を持つ空の要素ノードを生成します。

* **引数：**
  * `name: XName` — 要素の展開名（名前空間とローカル名）
* **戻り値：** `prefix: None`、属性空、子ノード空の `XElement`
* **エラー・境界挙動：** エラーやパニックは発生しません。`name` に対する XML 妥当性検証は行われず、出力時（[`to_xml_string`](#to_xml_string) 等）に検証されます。

### with_value
[コード例を見る](../../examples/System.Xml/XElement.md#with_value)

```rust
pub fn with_value(name: XName, value: impl Into<String>) -> Self
```

展開名 `name` と単一のテキスト内容 `value` を持つ要素ノードを生成します。内部的には [`new`](#new) の後に [`set_value`](#set_value) を呼び出します。

* **引数：**
  * `name: XName` — 要素の展開名
  * `value: impl Into<String>` — テキスト内容（`&str` や `String` 等）
* **戻り値：** 生成された `XElement`
* **エラー・境界挙動：** `value` が空文字列の場合は子ノードが空（`nodes().is_empty() == true`）になります。エラーやパニックは発生しません。

### from_parts
[コード例を見る](../../examples/System.Xml/XElement.md#from_parts)

```rust
pub fn from_parts(
    name: XName,
    prefix: Option<String>,
    attributes: Vec<XAttribute>,
    nodes: Vec<XNode>,
) -> Self
```

展開名・接頭辞・属性リスト・子ノード列を直接指定して `XElement` を構築します。パーサーやツリー変換ロジックからの一括生成に適しています。

* **引数：**
  * `name: XName` — 要素の展開名
  * `prefix: Option<String>` — 出力時に使用する元の接頭辞
  * `attributes: Vec<XAttribute>` — 要素の属性リスト
  * `nodes: Vec<XNode>` — 要素の子ノード列
* **戻り値：** 構築された `XElement`
* **エラー・境界挙動：** `prefix` に `Some(String::new())` を渡した場合は内部で `None` に正規化されます。属性の重複や名前空間整合性の検証は行いません。

### name
[コード例を見る](../../examples/System.Xml/XElement.md#name)

```rust
pub fn name(&self) -> &XName
```

この要素の展開名（[`XName`](./XName.md)）への不変参照を返します。

* **引数：** なし
* **戻り値：** 要素名 `&XName`
* **エラー・境界挙動：** エラーやパニックは発生しません。

### set_name
[コード例を見る](../../examples/System.Xml/XElement.md#set_name)

```rust
pub fn set_name(&mut self, name: XName)
```

この要素の展開名を `name` に差し替えます。

* **引数：**
  * `name: XName` — 新しい展開名
* **戻り値：** なし（`()`）
* **エラー・境界挙動：** `prefix` フィールドは自動変更されません。名前空間や接頭辞を含めて変更したい場合は必要に応じて [`set_prefix`](#set_prefix) も呼び出してください。

### prefix
[コード例を見る](../../examples/System.Xml/XElement.md#prefix)

```rust
pub fn prefix(&self) -> Option<&str>
```

要素が保持している元の名前空間接頭辞（例：`p:item` の `"p"`）を返します。

* **引数：** なし
* **戻り値：** 接頭辞がある場合は `Some(&str)`、ない場合は `None`
* **エラー・境界挙動：** 空文字列接頭辞は [`from_parts`](#from_parts) / [`set_prefix`](#set_prefix) で `None` に正規化されるため、返却される `Some(p)` は常に非空です。

### set_prefix
[コード例を見る](../../examples/System.Xml/XElement.md#set_prefix)

```rust
pub fn set_prefix(&mut self, prefix: Option<String>)
```

要素の接頭辞を設定または解除します。

* **引数：**
  * `prefix: Option<String>` — 新しい接頭辞（`None` または空文字列で解除）
* **戻り値：** なし（`()`）
* **エラー・境界挙動：** `Some(String::new())` は `None` に正規化されます。`name` フィールドの名前空間 URI との整合検証は出力時に行われます。

### value
[コード例を見る](../../examples/System.Xml/XElement.md#value)

```rust
pub fn value(&self) -> String
```

この要素配下にある全子孫の `XNode::Text` および `XNode::CData` を、文書出現順に連結した文字列を返します。非再帰の明示スタックで走査するため、深い階層でもスタックを消費しません。

* **引数：** なし
* **戻り値：** 連結されたテキスト `String`（対象ノードがなければ空文字列）
* **エラー・境界挙動：** `XNode::Comment`・`XNode::ProcessingInstruction`・`XNode::DocumentType` は無視されます。エラーやパニックは発生しません。

### set_value
[コード例を見る](../../examples/System.Xml/XElement.md#set_value)

```rust
pub fn set_value(&mut self, value: impl Into<String>)
```

既存の子ノード（子要素・コメント・処理命令・CDATA 等を含むすべて）を削除し、指定したテキスト内容で置き換えます。

* **引数：**
  * `value: impl Into<String>` — 設定するテキスト文字列
* **戻り値：** なし（`()`）
* **エラー・境界挙動：** 変換後の文字列が空文字列の場合は `XNode::Text` を追加せず、子ノード列は空になります。属性・要素名・接頭辞は変更されません。

### attributes
[コード例を見る](../../examples/System.Xml/XElement.md#attributes)

```rust
pub fn attributes(&self) -> &[XAttribute]
```

この要素が保持するすべての属性（`xmlns` および `xmlns:prefix` の名前空間宣言属性を含む）をスライス参照で返します。

* **引数：** なし
* **戻り値：** 属性スライス `&[XAttribute]`
* **エラー・境界挙動：** 属性がない場合は空スライスを返します。

### attributes_mut
[コード例を見る](../../examples/System.Xml/XElement.md#attributes_mut)

```rust
pub fn attributes_mut(&mut self) -> &mut Vec<XAttribute>
```

内部の属性ベクタへの可変参照を返します。順序変更・条件フィルタ・一括挿入等の直接編集に利用します。

* **引数：** なし
* **戻り値：** 属性ベクタへの可変参照 `&mut Vec<XAttribute>`
* **エラー・境界挙動：** 重複属性名チェック等は呼び出し側の責務となります。

### attribute
[コード例を見る](../../examples/System.Xml/XElement.md#attribute)

```rust
pub fn attribute(&self, name: &XName) -> Option<&XAttribute>
```

指定した展開名 `name`（名前空間 URI とローカル名の組）と一致する最初の属性を線形探索で返します。

* **引数：**
  * `name: &XName` — 検索する属性の展開名
* **戻り値：** 一致する属性があれば `Some(&XAttribute)`、なければ `None`
* **エラー・境界挙動：** `xmlns` 宣言属性であっても展開名が一致すれば返却されます。通常属性では、デフォルト名前空間は要素のみに適用されるため無接頭辞属性の名前空間は空（`XNamespace::none()`）で照合します。

### attribute_value
[コード例を見る](../../examples/System.Xml/XElement.md#attribute_value)

```rust
pub fn attribute_value(&self, name: &XName) -> Option<&str>
```

指定した展開名 `name` を持つ属性の値文字列を直接返します。`self.attribute(name).map(XAttribute::value)` と同等です。

* **引数：**
  * `name: &XName` — 検索する属性の展開名
* **戻り値：** 属性が存在する場合は `Some(&str)`、存在しない場合は `None`
* **エラー・境界挙動：** エラーやパニックは発生しません。

### attribute_by_local
[コード例を見る](../../examples/System.Xml/XElement.md#attribute_by_local)

```rust
pub fn attribute_by_local(&self, local_name: &str) -> Option<&XAttribute>
```

名前空間宣言属性（`xmlns` / `xmlns:prefix`）を除外し、ローカル名が `local_name` と一致する最初の通常属性を返します。

* **引数：**
  * `local_name: &str` — 検索する属性のローカル名
* **戻り値：** 一致する属性があれば `Some(&XAttribute)`、なければ `None`
* **エラー・境界挙動：** 名前空間 URI は区別しないため、同一ローカル名で別名前空間の属性が複数ある場合は先に格納された属性が返されます。名前空間を厳密に区別する場合は [`attribute`](#attribute) を使用してください。

### set_attribute_value
[コード例を見る](../../examples/System.Xml/XElement.md#set_attribute_value)

```rust
pub fn set_attribute_value(&mut self, name: XName, value: Option<&str>)
```

展開名 `name` の属性を追加・更新、または削除します（`.NET` の `XElement.SetAttributeValue` 整合）。

* **引数：**
  * `name: XName` — 対象属性の展開名
  * `value: Option<&str>` — `Some(v)` で追加または値更新、`None` で削除
* **戻り値：** なし（`()`）
* **エラー・境界挙動：**
  * 既存属性がある場合：`Some(v)` なら元の格納位置と接頭辞を保ったまま値のみを更新し、`None` ならその属性を削除します。
  * 既存属性がない場合：`Some(v)` なら `XAttribute::new(name, v)`（`prefix: None`）を末尾に追加し、`None` なら何もしません。

### add_attribute
[コード例を見る](../../examples/System.Xml/XElement.md#add_attribute)

```rust
pub fn add_attribute(&mut self, attr: XAttribute)
```

`XAttribute` ノードを要素に追加します。すでに同じ展開名（`a.name() == attr.name()`）の属性が存在する場合は、その位置の要素を `attr` で丸ごと置換します（接頭辞も上書きされます）。

* **引数：**
  * `attr: XAttribute` — 追加または置換する属性ノード
* **戻り値：** なし（`()`）
* **エラー・境界挙動：** 重複エラーを返さず常に上書き置換されます。新規属性の場合は末尾に追加されます。

### nodes
[コード例を見る](../../examples/System.Xml/XElement.md#nodes)

```rust
pub fn nodes(&self) -> &[XNode]
```

この要素直下に格納されているすべての子ノード（要素・テキスト・CDATA・コメント・処理命令・DTD）を出現順スライスで返します。

* **引数：** なし
* **戻り値：** 子ノードスライス `&[XNode]`
* **エラー・境界挙動：** 子ノードがない場合は空スライスを返します。

### nodes_mut
[コード例を見る](../../examples/System.Xml/XElement.md#nodes_mut)

```rust
pub fn nodes_mut(&mut self) -> &mut Vec<XNode>
```

直下の子ノードベクタへの可変参照を返します。任意位置への挿入や削除・並び替えに使用します。

* **引数：** なし
* **戻り値：** 子ノードベクタへの可変参照 `&mut Vec<XNode>`
* **エラー・境界挙動：** エラーやパニックは発生しません。

### add_node
[コード例を見る](../../examples/System.Xml/XElement.md#add_node)

```rust
pub fn add_node(&mut self, node: XNode)
```

任意種別の `XNode`（要素・テキスト・CDATA・コメント・処理命令・DTD）を子ノード列の末尾に追加します。

* **引数：**
  * `node: XNode` — 追加する子ノード
* **戻り値：** なし（`()`）
* **エラー・境界挙動：** 空の `XNode::Text("")` であってもそのまま追加されます（空テキストを抑止したい場合は [`add_text`](#add_text) を使用してください）。

### add_element
[コード例を見る](../../examples/System.Xml/XElement.md#add_element)

```rust
pub fn add_element(&mut self, element: XElement)
```

子要素を `XNode::Element(element)` として子ノード列の末尾に追加します。

* **引数：**
  * `element: XElement` — 追加する子要素
* **戻り値：** なし（`()`）
* **エラー・境界挙動：** エラーやパニックは発生しません。

### add_text
[コード例を見る](../../examples/System.Xml/XElement.md#add_text)

```rust
pub fn add_text(&mut self, text: impl Into<String>)
```

文字列が非空の場合のみ、`XNode::Text` として子ノード列の末尾に追加します。

* **引数：**
  * `text: impl Into<String>` — 追加するテキスト文字列
* **戻り値：** なし（`()`）
* **エラー・境界挙動：** 変換後の文字列が空文字列のときは何もしません。隣接する既存テキストノードとの自動マージは行わず、別ノードとして末尾に追加します。

### remove_nodes
[コード例を見る](../../examples/System.Xml/XElement.md#remove_nodes)

```rust
pub fn remove_nodes(&mut self)
```

この要素直下のすべての子ノード（子要素・テキスト・CDATA・コメント・処理命令・DTD）を削除します。

* **引数：** なし
* **戻り値：** なし（`()`）
* **エラー・境界挙動：** 要素名・接頭辞・属性は保持されます。

### element
[コード例を見る](../../examples/System.Xml/XElement.md#element)

```rust
pub fn element(&self, name: &XName) -> Option<&XElement>
```

直下の子要素のうち、展開名 `name` が一致する最初の子要素を返します。孫以降の子孫要素は検索対象外です。

* **引数：**
  * `name: &XName` — 検索する子要素の展開名
* **戻り値：** 見つかった場合は `Some(&XElement)`、なければ `None`
* **エラー・境界挙動：** 同一ローカル名でも名前空間 URI が異なれば区別されます。

### element_mut
[コード例を見る](../../examples/System.Xml/XElement.md#element_mut)

```rust
pub fn element_mut(&mut self, name: &XName) -> Option<&mut XElement>
```

直下の子要素のうち、展開名 `name` が一致する最初の子要素への可変参照を返します。

* **引数：**
  * `name: &XName` — 検索する子要素の展開名
* **戻り値：** 見つかった場合は `Some(&mut XElement)`、なければ `None`
* **エラー・境界挙動：** 孫以降の子孫要素は検索対象外です。

### element_by_local
[コード例を見る](../../examples/System.Xml/XElement.md#element_by_local)

```rust
pub fn element_by_local(&self, local_name: &str) -> Option<&XElement>
```

名前空間 URI を問わず、直下でローカル名が `local_name` と一致する最初の子要素を返します。

* **引数：**
  * `local_name: &str` — 検索する子要素のローカル名
* **戻り値：** 見つかった場合は `Some(&XElement)`、なければ `None`
* **エラー・境界挙動：** 同一ローカル名で別名前空間の要素が複数ある場合は先に現れた要素が返ります。名前空間で区別する場合は [`element`](#element) を使用してください。

### elements
[コード例を見る](../../examples/System.Xml/XElement.md#elements)

```rust
pub fn elements(&self) -> impl Iterator<Item = &XElement>
```

直下に存在するすべての `XNode::Element` を出現順に返す遅延イテレータです。テキスト・コメント・処理命令等の非要素ノードは読み飛ばされます。

* **引数：** なし
* **戻り値：** 直下の子要素を順に返すイテレータ
* **エラー・境界挙動：** ヒープ割り当ては行いません。

### elements_named
[コード例を見る](../../examples/System.Xml/XElement.md#elements_named)

```rust
pub fn elements_named<'a>(&'a self, name: &'a XName) -> impl Iterator<Item = &'a XElement>
```

直下に存在する子要素のうち、展開名 `name` が一致するものだけを出現順に返す遅延イテレータです。

* **引数：**
  * `name: &'a XName` — 抽出対象の展開名
* **戻り値：** 条件に一致する直下の子要素を順に返すイテレータ
* **エラー・境界挙動：** 戻り値イテレータは `self` と `name` の両方のライフタイム `'a` を借用します。

### descendants
[コード例を見る](../../examples/System.Xml/XElement.md#descendants)

```rust
pub fn descendants(&self) -> Vec<&XElement>
```

この要素配下のすべての子孫要素を、深さ優先・行きがけ順（文書出現順）で非再帰収集して返します。

* **引数：** なし
* **戻り値：** 全子孫要素への参照を格納した `Vec<&XElement>`
* **エラー・境界挙動：** `self` 自身は戻り値に含まれません。子要素がなければ空の `Vec` を返します。

### descendants_named
[コード例を見る](../../examples/System.Xml/XElement.md#descendants_named)

```rust
pub fn descendants_named(&self, name: &XName) -> Vec<&XElement>
```

この要素配下の全子孫要素のうち、展開名 `name` が一致するものだけを文書出現順（非再帰）で収集して返します。

* **引数：**
  * `name: &XName` — 抽出対象の展開名
* **戻り値：** 一致する子孫要素への参照を格納した `Vec<&XElement>`
* **エラー・境界挙動：** `self` 自身は戻り値に含まれません。

### get_default_namespace
[コード例を見る](../../examples/System.Xml/XElement.md#get_default_namespace)

```rust
pub fn get_default_namespace(&self) -> XNamespace
```

この要素自身で宣言されているデフォルト名前空間（`xmlns="..."`）、または接頭辞を持たない場合に要素自身が属する名前空間を返します。

* **引数：** なし
* **戻り値：** 解決された [`XNamespace`](./XName.md)
* **エラー・境界挙動：** 以下の優先順で判定します。
  1. `self.attributes` のうち `attr.is_namespace_declaration() && attr.prefix().is_none() && attr.name().local_name() == "xmlns"` を満たす最初の属性値（`xmlns=""` なら空名前空間）
  2. `self.prefix.is_none()` の場合は `self.name.namespace().clone()`
  3. いずれも該当しない場合は `XNamespace::none()`
  親要素の宣言は参照しません。

### get_namespace_of_prefix
[コード例を見る](../../examples/System.Xml/XElement.md#get_namespace_of_prefix)

```rust
pub fn get_namespace_of_prefix(&self, prefix: &str) -> Option<XNamespace>
```

この要素上の宣言および予約規則から、指定接頭辞 `prefix` に対応する名前空間 URI を解決します。

* **引数：**
  * `prefix: &str` — 解決したい接頭辞（例：`"p"`, `"xml"`, `"xmlns"`）
* **戻り値：** 解決できた場合は `Some(XNamespace)`、未定義の場合は `None`
* **エラー・境界挙動：** 以下の優先順で判定します。
  1. `prefix == "xml"` → `Some(XNamespace::xml())`（[`XML_NS_URI`](./XName.md#xml_ns_uri)）
  2. `prefix == "xmlns"` → `Some(XNamespace::xmlns())`（[`XMLNS_URI`](./XName.md#xmlns_uri)）
  3. `self.attributes` 内の `xmlns:<prefix>="..."` 宣言（最初の一致）
  4. `self.prefix.as_deref() == Some(prefix)` かつ `!self.name.namespace().is_empty()` なら要素自身の名前空間
  5. それ以外は `None`（親要素の宣言は参照しません）

### get_prefix_of_namespace
[コード例を見る](../../examples/System.Xml/XElement.md#get_prefix_of_namespace)

```rust
pub fn get_prefix_of_namespace(&self, ns: &XNamespace) -> Option<&str>
```

この要素上の宣言および予約規則から、指定名前空間 `ns` に対応する接頭辞を検索します。

* **引数：**
  * `ns: &XNamespace` — 検索対象の名前空間
* **戻り値：** 接頭辞が見つかれば `Some(&str)`、見つからなければ `None`
* **エラー・境界挙動：** 以下の優先順で判定します。
  1. `ns.as_str() == XML_NS_URI` → `Some("xml")`
  2. `ns.as_str() == XMLNS_URI` → `Some("xmlns")`
  3. `self.attributes` 内の `attr.is_namespace_declaration() && attr.prefix() == Some("xmlns") && attr.value() == ns.as_str()` を満たす最初の属性のローカル名（デフォルト名前空間 `xmlns="..."` は対象外）
  4. `self.name.namespace() == ns` かつ `self.prefix` が `Some(p)` なら `Some(p)`
  5. それ以外は `None`（親要素の宣言は参照しません）

### to_xml_string
[コード例を見る](../../examples/System.Xml/XElement.md#to_xml_string)

```rust
pub fn to_xml_string(&self) -> XmlResult<String>
```

`XElement` 単体を `SaveOptions::None`（インデント整形・重複 `xmlns` 宣言抑制・XML 宣言なし・フラグメント準拠）で XML 文字列へ非再帰シリアライズします。[`to_xml_string_with_options`](#to_xml_string_with_options)`(SaveOptions::None)` と同等です。

* **引数：** なし
* **戻り値：** 生成された XML 文字列 `Ok(String)`
* **エラー・境界挙動：**
  * 要素名・属性名・接頭辞が XML 構文違反なら `InvalidName`（長さ上限超過時は `QuotaExceeded`）を返します。
  * 予約接頭辞 `xml` / `xmlns` への不正束縛や、`xmlns:p=""` の解除は `InvalidNamespace` を返します。
  * テキスト・属性値・コメント・処理命令・CDATA 内の非許容文字は `InvalidCharacter`、不正な CDATA（`]]>` 混入）は `InvalidCData`、不正コメント（`--` 混入や末尾 `-`）は `InvalidComment`、不正 PI は `InvalidProcessingInstruction` を返します。
  * 未宣言の要素名前空間にはデフォルト `xmlns="..."` が、親のデフォルト名前空間を空名前空間へ戻す要素には `xmlns=""` が、未宣言の通常属性名前空間には `xmlns:p1="..."` 等の接頭辞宣言が自動補完されます。

### to_xml_string_with_options
[コード例を見る](../../examples/System.Xml/XElement.md#to_xml_string_with_options)

```rust
pub fn to_xml_string_with_options(&self, options: SaveOptions) -> XmlResult<String>
```

指定した `SaveOptions` に従って `XElement` 単体を XML 文字列へ非再帰シリアライズします。XML 宣言は出力されません（`omit_xml_declaration = true`、`ConformanceLevel::Fragment`）。

* **引数：**
  * `options: SaveOptions` — 整形オプション（`None` / `DisableFormatting` / `OmitDuplicateNamespaces`）
* **戻り値：** 生成された XML 文字列 `Ok(String)`
* **エラー・境界挙動：**
  * `SaveOptions::DisableFormatting` のときはインデント・改行なし（コンパクト出力）になり、`SaveOptions::None` および `SaveOptions::OmitDuplicateNamespaces` のときは 2 スペースインデント＋LF 改行で整形出力されます。
  * 現在の実装ではいずれのバリアントでも親スコープと重複する `xmlns` 宣言を自動抑制します。
  * エラー条件は [`to_xml_string`](#to_xml_string) と同一です。
  * 接頭辞なし属性に名前空間 URI が付いている場合、同一要素内で宣言済みの接頭辞があればそれを再利用し、なければ `p1`, `p2`, ... の自動接頭辞を付与します（親要素で宣言済みの接頭辞は自動検索されない点に留意してください）。

### xpath_elements
[コード例を見る](../../examples/System.Xml/XElement.md#xpath_elements)

```rust
pub fn xpath_elements(&self, expr: &str) -> XmlResult<Vec<&XElement>>
```

この要素を基点として、安全・非再帰な XPath サブセット式 `expr` に一致する要素群を返します。

* **対応する XPath サブセット構文：**
  * 軸：`/`（直下の子要素）、`//`（子孫要素）、`.`（この要素自身）
  * 名前テスト：`*`（ワイルドカード）、ローカル名（例：`item`）、接頭辞付き名（例：`p:item`）、Clark 記法（例：`{urn:ns}item`）
  * 述語：`[n]`（1 始まり位置。`[0]` は常に空結果）、`[@attr]`（属性存在）、`[@attr='v']` / `[@attr="v"]`（属性値完全一致）、`[child='v']` / `[child="v"]`（直下子要素の `value()` 完全一致）
* **引数：**
  * `expr: &str` — XPath サブセット式
* **戻り値：** 一致した要素参照の `Vec<&XElement>`
* **エラー・境界挙動：**
  * 要素基点評価では、`self` 自身は子軸（`a/b` や `/a/b`）・子孫軸（`//b`）の先頭候補に含まれず、`self` の子／子孫から探索が始まります（`.` を指定したときのみ `self` を含みます）。
  * 末尾の属性セレクタ `@attr` を含む式でも戻り値は要素群であり、ステップが空で `@attr` のみなら `vec![self]` を返します。
  * 空式、引用符や括弧の未閉じ、余分な `]`、空ステップ名、不正な QName / Clark 記法、未対応述語、範囲外の位置数値、末尾以外の `@...`、有効ステップなしの場合は `Err(XmlError)`（`XmlErrorKind::InvalidPath`）を返します。

### xpath_elements_with_ns
[コード例を見る](../../examples/System.Xml/XElement.md#xpath_elements_with_ns)

```rust
pub fn xpath_elements_with_ns(
    &self,
    expr: &str,
    ns_map: &XmlNamespaceMap,
) -> XmlResult<Vec<&XElement>>
```

接頭辞から名前空間 URI を解決するための `XmlNamespaceMap` を指定して、XPath サブセット式 `expr` に一致する要素群を返します。

* **引数：**
  * `expr: &str` — XPath サブセット式
  * `ns_map: &XmlNamespaceMap` — クエリ内の接頭辞 → 名前空間 URI マップ
* **戻り値：** 一致した要素参照の `Vec<&XElement>`
* **エラー・境界挙動：**
  * `prefix:local` 形式の名前テストでは、まず `ns_map.lookup(prefix)` で URI を解決し、未登録であれば対象要素自身の [`get_namespace_of_prefix`](#get_namespace_of_prefix) を参照し、それも `None` であれば要素の元の接頭辞 `elem.prefix() == Some(prefix)` と照合します。
  * 構文エラー条件（`XmlErrorKind::InvalidPath`）および軸の基点挙動は [`xpath_elements`](#xpath_elements) と同一です。
