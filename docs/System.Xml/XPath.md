[仕様トップ](../index.md) > [System.Xml](./index.md) > XPath ｜ [このクラスのコード例一覧へ](../../examples/System.Xml/XPath.md)

# XPath

事前解析済みの安全・非再帰 XPath サブセット式 [`XPathExpr`](#xpathexpr)、名前空間接頭辞マップ [`XmlNamespaceMap`](#xmlnamespacemap)、および `XDocument` に対して XPath クエリを実行するモジュール直下関数 6 件の仕様リファレンスです。

* **名前空間：** `dotrs::System::Xml`（`dotrs::prelude` 非収録のため `use dotrs::System::Xml::{XPathExpr, XmlNamespaceMap, select_elements};` のように明示的にインポートします）
* **対応する .NET 11 型・API：** `System.Xml.XPath.XPathExpression`、`System.Xml.XmlNamespaceManager`、`System.Xml.XPath.Extensions`（いずれも XPath サブセット対応の簡易版）
* **必要な Cargo Feature：** `xml`（`default` / `offline` Feature に含まれます）

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点・セキュリティ設計**
> * **例外廃止・Panic-Free・非再帰評価：** すべての解析・評価処理は例外を送出せず `XmlResult<T>`（`Result<T, XmlError>`）を返します。評価はスタック再帰を使わない反復ループで実装されており、深いツリーに対するスタックオーバーフローを防ぎます。構文不正はすべて `XmlErrorKind::InvalidPath` を返します。
> * **安全・限定された XPath サブセット：** 任意の式評価・外部関数呼び出し・XPath 演算子（`and`, `or`, `!=`, 比較演算）・関数（`text()`, `contains()`, `last()`, `position()` 等）・親軸（`..`）・軸指定子（`child::`, `descendant::` 等）には非対応です。未対応の述語や構文は `XmlErrorKind::InvalidPath` で即時拒否されます。
> * **事前解析型 `XPathExpr` の公開範囲：** `XPathExpr` は現時点で `parse` による事前構文検証・解析結果の保持のみを公開しており、`XPathExpr` を直接渡して評価する公開メソッドはありません。クエリ実行時はモジュール直下の `select_*` 関数 6 件（または `XDocument::xpath_*` メソッド）へ `&str` を渡します。
> * **属性セレクタ `@...` の位置制限と挙動：** 属性セレクタは式の末尾でのみ指定でき、途中に記述すると `XmlErrorKind::InvalidPath` になります。また名前空間宣言属性（`xmlns` / `xmlns:*`）は属性マッチング・取得対象から除外されます。`select_elements*` に `@...` を含む式を渡した場合は、末尾の属性セレクタを無視して要素ステップに一致した `XElement` 群を返します。
> * **重複除去なし：** 複数ステップで子孫軸（`//`）を連続させた場合（例：`//a//b` で `a` が入れ子になっている構造）、評価処理はノードの重複除去を行わないため同一要素が複数回返されることがあります。
> * **空文書の扱い：** `doc.root()` が `None` の空文書であっても先に `XPathExpr::parse(expr)?` が実行されるため、不正な式は空文書に対しても `XmlErrorKind::InvalidPath` を返します。有効な式の場合は `Ok(Vec::new())`（`select_first_element*` は `Ok(None)`）を返します。

---

## サポートする XPath サブセット文法

### 軸・ステップ

| 記法 | 動作 | 備考 |
| :--- | :--- | :--- |
| `/step` | 絶対パス（子軸） | 文書ルート要素に対して先頭ステップを照合します |
| `//step` | 子孫軸 | 文書ルート自身および全子孫（相対位置では現在要素の全子孫）から照合します |
| `.` | 自己ノード | 現在ノード（文書評価開始時はルート要素）をそのまま次ステップへ渡します。`.` に述語は付与できません |
| `step`（先頭 `/` なし） | 相対パス（子軸） | `XDocument` に直接渡すとルート要素の直下子要素から照合します |
| `@name` | 属性セレクタ | 式の末尾でのみ指定できます。`select_values*` で非 `xmlns` 属性値を取得します |

### 名前テスト

| 記法 | 動作 | エラー条件 |
| :--- | :--- | :--- |
| `*` | ワイルドカード | 任意の要素名・属性名に一致します |
| `local` | ローカル名照合 | 名前空間 URI を問わず `name.local_name() == local` で一致します |
| `prefix:local` | QName 照合 | ローカル名一致に加え、① `ns_map` の登録 URI、② 対象要素スコープの `xmlns:prefix` URI、③ 接頭辞リテラル比較の順で解決します |
| `{uri}local` | Clark 記法照合 | `name.namespace_name() == uri` かつ `name.local_name() == local` で一致します（`{}local` は空名前空間 URI） |

* 名前テストが空文字列、`prefix:local` で接頭辞／ローカル名が空または `:` が複数、`{uri}local` で閉じ `}` が欠落またはローカル名が空の場合は `XmlErrorKind::InvalidPath` を返します。

### 述語（複数連結 `[p1][p2]` で論理 AND 評価）

| 記法 | 動作 | 備考 |
| :--- | :--- | :--- |
| `[N]` | 1 始まり位置述語 | 現在の候補リストの `N` 番目（1 始まり）のみ残します。`[0]` または範囲外は空になります。ASCII 数字のみで `usize` 超過時は `InvalidPath` |
| `[@attr]` | 属性存在述語 | 名前テスト `attr` に一致する非 `xmlns` 属性を持つ要素を残します |
| `[@attr='val']` / `[@attr="val"]` | 属性値完全一致述語 | 名前テスト `attr` に一致する非 `xmlns` 属性の値が `val` と完全一致する要素を残します |
| `[child='val']` / `[child="val"]` | 子要素テキスト一致述語 | 名前テスト `child` に一致する直下子要素の `.value()` が `val` と完全一致する要素を残します |

* 引用符（`'` または `"`）・`[`・`{` が閉じられていない、余分な `]` がある、ステップ名が空（例：`[1]`）、空述語 `[]`、リテラル値が引用符で囲まれていない場合はすべて `XmlErrorKind::InvalidPath` を返します。
* `'...'` / `"..."`・`{...}`・`[...]` の内部にある `/` はステップ区切りとして扱われません。

---

## 定義とフィールド・トレイト実装一覧

### XmlNamespaceMap

```rust
#[derive(Clone, Debug, Default)]
pub struct XmlNamespaceMap {
    entries: Dictionary<String, String>, // 非公開
}
```

XPath クエリ評価時に使用する「接頭辞 → 名前空間 URI」マップです。すべてのフィールドは非公開です。

* **対応する .NET 11 型：** `System.Xml.XmlNamespaceManager`（接頭辞マップ機能の簡易版）
* **実装トレイト一覧：** `Clone`, `Debug`, `Default`（`PartialEq`, `Eq`, `Hash`, `Display` 等は未実装）

### XPathExpr

```rust
#[derive(Clone, Debug)]
pub struct XPathExpr {
    is_absolute: bool,           // 非公開
    steps: Vec<XPathStep>,       // 非公開
    attr_target: Option<NameTest>, // 非公開
}
```

事前解析済みの安全・非再帰 XPath サブセット式です。すべてのフィールドは非公開です。

* **対応する .NET 11 型：** `System.Xml.XPath.XPathExpression`
* **実装トレイト一覧：** `Clone`, `Debug`（`Default`, `PartialEq`, `Eq`, `Hash`, `Display` 等は未実装）

---

## メソッド・関数一覧

### XmlNamespaceMap（3 件）

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `new` | `new XmlNamespaceManager(...)` 相当 | `Self` | 空の名前空間マップを生成します | [例](../../examples/System.Xml/XPath.md#xmlnamespacemap_new) |
| `add_namespace` | `XmlNamespaceManager.AddNamespace(string, string)` | `()` | 接頭辞に対応する名前空間 URI を登録・上書きします | [例](../../examples/System.Xml/XPath.md#xmlnamespacemap_add_namespace) |
| `lookup` | `XmlNamespaceManager.LookupNamespace(string)` | `Option<&str>` | 登録済み接頭辞から名前空間 URI を検索します | [例](../../examples/System.Xml/XPath.md#xmlnamespacemap_lookup) |

### XPathExpr（1 件）

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `parse` | `XPathExpression.Compile(string)` 相当 | `XmlResult<Self>` | XPath サブセット式文字列を解析・検証します | [例](../../examples/System.Xml/XPath.md#xpathexpr_parse) |

### モジュール直下 XPath クエリ関数（6 件）

| 関数 | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `select_elements` | `Extensions.XPathSelectElements(XNode, string)` | `XmlResult<Vec<&'a XElement>>` | 文書から XPath に一致する全要素を返します | [例](../../examples/System.Xml/XPath.md#select_elements) |
| `select_elements_with_ns` | `Extensions.XPathSelectElements(XNode, string, IXmlNamespaceResolver)` | `XmlResult<Vec<&'a XElement>>` | 名前空間マップ付きで一致する全要素を返します | [例](../../examples/System.Xml/XPath.md#select_elements_with_ns) |
| `select_first_element` | `Extensions.XPathSelectElement(XNode, string)` | `XmlResult<Option<&'a XElement>>` | 文書から最初に一致する要素を返します | [例](../../examples/System.Xml/XPath.md#select_first_element) |
| `select_first_element_with_ns` | `Extensions.XPathSelectElement(XNode, string, IXmlNamespaceResolver)` | `XmlResult<Option<&'a XElement>>` | 名前空間マップ付きで最初に一致する要素を返します | [例](../../examples/System.Xml/XPath.md#select_first_element_with_ns) |
| `select_values` | `Extensions.XPathEvaluate(XNode, string)` サブセット | `XmlResult<Vec<String>>` | 一致する要素テキストまたは属性値の一覧を返します | [例](../../examples/System.Xml/XPath.md#select_values) |
| `select_values_with_ns` | `Extensions.XPathEvaluate(XNode, string, IXmlNamespaceResolver)` サブセット | `XmlResult<Vec<String>>` | 名前空間マップ付きで要素テキストまたは属性値の一覧を返します | [例](../../examples/System.Xml/XPath.md#select_values_with_ns) |

---

## メソッド詳細

### xmlnamespacemap_new

```rust
pub fn new() -> Self
```

空の `XmlNamespaceMap` を生成します。

* **引数：** なし
* **戻り値：** 登録エントリ 0 件の `XmlNamespaceMap`（`XmlNamespaceMap::default()` と同一）。

[コード例を見る](../../examples/System.Xml/XPath.md#xmlnamespacemap_new)

### xmlnamespacemap_add_namespace

```rust
pub fn add_namespace(&mut self, prefix: impl Into<String>, uri: impl Into<String>)
```

接頭辞に名前空間 URI を登録します。内部の `Dictionary<String, String>` に格納します。

* **引数：**
  * `prefix` — 登録する名前空間接頭辞（`&str` または `String` など `Into<String>` 実装型）。
  * `uri` — 紐付ける名前空間 URI（`&str` または `String` など `Into<String>` 実装型）。
* **戻り値：** なし
* **境界挙動：** 既に同じ `prefix` が登録されている場合、新しい `uri` で上書きされます。既定では接頭辞の妥当性検証や予約接頭辞の拒否は行いません。

[コード例を見る](../../examples/System.Xml/XPath.md#xmlnamespacemap_add_namespace)

### xmlnamespacemap_lookup

```rust
pub fn lookup(&self, prefix: &str) -> Option<&str>
```

指定した接頭辞に対応する名前空間 URI を検索します。

* **引数：** `prefix` — 検索対象の接頭辞。
* **戻り値：** 登録済みの場合は `Some(&str)`、未登録の場合は `None`。

[コード例を見る](../../examples/System.Xml/XPath.md#xmlnamespacemap_lookup)

### xpathexpr_parse

```rust
pub fn parse(expr: &str) -> XmlResult<Self>
```

XPath サブセット式文字列を解析し、事前解析済み `XPathExpr` を返します。

* **引数：** `expr` — 解析対象の XPath 式文字列。前後の空白は `str::trim()` で除去されます。
* **戻り値：** 解析に成功した場合は `Ok(XPathExpr)`。
* **エラー条件・境界挙動：** 以下の場合に `Err(XmlErrorKind::InvalidPath)` を返します。
  * トリム後が空文字列、またはステップも属性セレクタも存在しない（例：`"/"` や `"//"`）。
  * 未閉じの引用符（`'` / `"`）・`[`・`{`、または余分な `]` がある。
  * 属性セレクタ `@...` が式の末尾以外に配置されている。
  * ステップ名が空（例：`"[1]"`）、名前テストが空、`prefix:local` の形式不正、Clark 記法 `{uri}local` の閉じ `}` 欠落またはローカル名空。
  * 述語が空 `[]`、位置述語 `[N]` が `usize` 表現範囲外、値比較リテラルが `'...'` / `"..."` で囲まれていない、または未対応の述語表記。

[コード例を見る](../../examples/System.Xml/XPath.md#xpathexpr_parse)

### select_elements

```rust
pub fn select_elements<'a>(doc: &'a XDocument, expr: &str) -> XmlResult<Vec<&'a XElement>>
```

名前空間マップなしで `doc` に対して XPath サブセット式を実行し、一致した全要素への借用スライス一覧を返します。

* **引数：**
  * `doc` — 検索対象の `XDocument`。
  * `expr` — 実行する XPath サブセット式。
* **戻り値：** 一致要素群 `Ok(Vec<&'a XElement>)`。`doc.root()` が `None` の場合は `Ok(Vec::new())`。
* **エラー条件・境界挙動：**
  * 式構文が不正な場合は空文書であっても `Err(XmlErrorKind::InvalidPath)` を返します。
  * `prefix:local` を使用した場合、対象要素スコープ上の `xmlns:prefix` 宣言、次いで接頭辞リテラル一致の順で照合します。
  * 式末尾に `@attr` が付いている場合、`attr_target` は無視され、その直前の要素ステップに一致した要素群を返します。

[コード例を見る](../../examples/System.Xml/XPath.md#select_elements)

### select_elements_with_ns

```rust
pub fn select_elements_with_ns<'a>(
    doc: &'a XDocument,
    expr: &str,
    ns_map: &XmlNamespaceMap,
) -> XmlResult<Vec<&'a XElement>>
```

名前空間接頭辞マップ `ns_map` を指定して `doc` に対して XPath サブセット式を実行し、一致した全要素を返します。文書内で使用されている接頭辞と異なるクエリ側接頭辞でも URI が一致すれば照合できます。

* **引数：**
  * `doc` — 検索対象の `XDocument`。
  * `expr` — 実行する XPath サブセット式。
  * `ns_map` — 接頭辞から名前空間 URI を解決するための `XmlNamespaceMap`。
* **戻り値：** 一致要素群 `Ok(Vec<&'a XElement>)`。`doc.root()` が `None` の場合は `Ok(Vec::new())`。
* **エラー条件・境界挙動：**
  * `ns_map` 内の解決が文書スコープの `xmlns` 宣言より優先されます。`ns_map` に未登録の接頭辞は文書スコープ宣言、次いで接頭辞リテラル比較へフォールバックします。
  * 式構文が不正な場合は `Err(XmlErrorKind::InvalidPath)` を返します。

[コード例を見る](../../examples/System.Xml/XPath.md#select_elements_with_ns)

### select_first_element

```rust
pub fn select_first_element<'a>(doc: &'a XDocument, expr: &str) -> XmlResult<Option<&'a XElement>>
```

名前空間マップなしで `doc` に対して XPath サブセット式を実行し、最初に一致した要素を返します。

* **引数：**
  * `doc` — 検索対象の `XDocument`。
  * `expr` — 実行する XPath サブセット式。
* **戻り値：** 一致要素が 1 件以上あれば先頭要素の `Ok(Some(&'a XElement))`、0 件または空文書なら `Ok(None)`。
* **エラー条件・境界挙動：** 内部で [`select_elements`](#select_elements) 相当の評価を実行して先頭要素を取り出します。式構文が不正な場合は `Err(XmlErrorKind::InvalidPath)` を返します。

[コード例を見る](../../examples/System.Xml/XPath.md#select_first_element)

### select_first_element_with_ns

```rust
pub fn select_first_element_with_ns<'a>(
    doc: &'a XDocument,
    expr: &str,
    ns_map: &XmlNamespaceMap,
) -> XmlResult<Option<&'a XElement>>
```

名前空間接頭辞マップ `ns_map` を指定して `doc` に対して XPath サブセット式を実行し、最初に一致した要素を返します。

* **引数：**
  * `doc` — 検索対象の `XDocument`。
  * `expr` — 実行する XPath サブセット式。
  * `ns_map` — 接頭辞解決用の `XmlNamespaceMap`。
* **戻り値：** 一致要素が 1 件以上あれば先頭要素の `Ok(Some(&'a XElement))`、0 件または空文書なら `Ok(None)`。
* **エラー条件・境界挙動：** 内部で [`select_elements_with_ns`](#select_elements_with_ns) 相当の評価を実行して先頭要素を取り出します。式構文が不正な場合は `Err(XmlErrorKind::InvalidPath)` を返します。

[コード例を見る](../../examples/System.Xml/XPath.md#select_first_element_with_ns)

### select_values

```rust
pub fn select_values(doc: &XDocument, expr: &str) -> XmlResult<Vec<String>>
```

名前空間マップなしで `doc` に対して XPath サブセット式を実行し、一致した要素のテキスト値（`XElement::value()`）または末尾 `@attr` で指定された属性値の一覧を返します。

* **引数：**
  * `doc` — 検索対象の `XDocument`。
  * `expr` — 実行する XPath サブセット式。
* **戻り値：** 抽出した文字列値一覧 `Ok(Vec<String>)`。`doc.root()` が `None` の場合は `Ok(Vec::new())`。
* **エラー条件・境界挙動：**
  * 式末尾に `@name_test` がある場合は、一致した各要素の属性のうち名前空間宣言属性（`xmlns` / `xmlns:*`）を除き、テストに一致する属性値を出現順に追加します。
  * `@name_test` がない場合は、一致した各要素の `XElement::value()` を返します。
  * 式構文が不正な場合は `Err(XmlErrorKind::InvalidPath)` を返します。

[コード例を見る](../../examples/System.Xml/XPath.md#select_values)

### select_values_with_ns

```rust
pub fn select_values_with_ns(
    doc: &XDocument,
    expr: &str,
    ns_map: &XmlNamespaceMap,
) -> XmlResult<Vec<String>>
```

名前空間接頭辞マップ `ns_map` を指定して `doc` に対して XPath サブセット式を実行し、一致した要素テキスト値または末尾 `@attr` の属性値の一覧を返します。

* **引数：**
  * `doc` — 検索対象の `XDocument`。
  * `expr` — 実行する XPath サブセット式。
  * `ns_map` — 要素ステップおよび属性セレクタの名前空間接頭辞を解決する `XmlNamespaceMap`。
* **戻り値：** 抽出した文字列値一覧 `Ok(Vec<String>)`。`doc.root()` が `None` の場合は `Ok(Vec::new())`。
* **エラー条件・境界挙動：** 名前空間解決の優先順位（`ns_map` → 文書スコープ宣言 → 接頭辞リテラル比較）および属性抽出ルールは [`select_values`](#select_values) と一致します。式構文が不正な場合は `Err(XmlErrorKind::InvalidPath)` を返します。

[コード例を見る](../../examples/System.Xml/XPath.md#select_values_with_ns)
