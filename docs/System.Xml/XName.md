[仕様トップ](../index.md) > [System.Xml](./index.md) > XName ｜ [このクラスのコード例一覧へ](../../examples/System.Xml/XName.md)

# XName / XNamespace

XML 展開名（名前空間 URI とローカル名の組：`XName`）、XML 名前空間 URI（`XNamespace`）、および予約済み名前空間 URI 定数（`XML_NS_URI` / `XMLNS_URI`）を提供する値型群です。Clark 記法（`"{http://example.com}item"`）の解析・出力と、`NCName` 規則に基づく検証付き構築に対応します。

* **名前空間：** `dotrs::System::Xml`（`dotrs::prelude` には収録されないため、`use dotrs::System::Xml::{XName, XNamespace, XML_NS_URI, XMLNS_URI};` 等で明示的にインポートします）
* **対応する .NET 11 型：** `System.Xml.Linq.XName`、`System.Xml.Linq.XNamespace`（定数 2 件は `dotrs` 独自公開）
* **必要な Cargo Feature：** `xml`（`encoding` と `fs` を自動有効化）
* **導出トレイト：**
  * `XName`：`Clone`, `Debug`, `PartialEq`, `Eq`, `PartialOrd`, `Ord`, `Hash`（加えて `Display`, `From<&str>` を手動実装）
  * `XNamespace`：`Clone`, `Debug`, `Default`, `PartialEq`, `Eq`, `PartialOrd`, `Ord`, `Hash`（加えて `Display`, `From<&str>`, `From<String>` を手動実装）

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点・セキュリティ設計**
> * **非 LINQ 単一 `System::Xml` 統合：** `.NET` では `System.Xml.Linq` に配置される `XName` / `XNamespace` を、`dotrs` では単一名前空間 `dotrs::System::Xml` に統合しています。
> * **グローバル名前空間インターンプールの廃止：** `.NET` の `XName.Get` / `XNamespace.Get` はプロセス全体のアトミックなキャッシュへ登録して参照同一性を保証しますが、`dotrs` では `String` を直接保持する軽量な値型（`Clone` / `PartialEq` / `Eq` / `Ord` / `Hash` 対応）とし、グローバル可変状態やロックを持たない `#![no_std]` 安全設計としています。
> * **演算子 `+` の廃止と `get_name` / `new`：** `.NET` の `ns + "local"` 演算子オーバーロードは提供しません。[`XNamespace::get_name`](#xnamespace_get_name) または [`XName::new`](#xname_new) を使用してください。
> * **検証なし構築と検証付き構築の明確な分離：** [`XName::new`](#xname_new)・[`XName::local`](#xname_local)・`From<&str>`・[`XNamespace::new`](#xnamespace_new) は構文検証を行わずにそのまま格納します。ローカル名の `NCName` 検証（`':'` 禁止・文字種検査・UTF-8 バイト長 `65_536` 上限）を必須にしたい場合は [`XName::create`](#xname_create) または [`XName::parse`](#xname_parse) を使用してください。
> * **Clark 記法の `From<&str>` と `parse()` の差異：** `From<&str>` は先頭 `'{'` かつ `'}'` を含めば無検証で分割（`"{}item"` や `"{urn:a}"` もそのまま格納）しますが、[`XName::parse`](#xname_parse) は空文字列・未閉じ `'{'`・空 URI（`"{}item"`）・空ローカル名（`"{urn:a}"`）・不正 `NCName` をすべて `XmlErrorKind::InvalidName`（長さ超過時は `QuotaExceeded`）で拒否します。
> * **`Display` 出力形式：** `XName` の `Display` は名前空間が空ならローカル名のみ、非空なら Clark 記法 `"{uri}local"` で出力します。`XNamespace` の `Display` は URI 文字列そのものを出力します。

---

## モジュール直下公開定数

[定数利用例を見る](../../examples/System.Xml/XName.md#constants_usage)

| 定数 | 型 | 値 | 説明 |
| :--- | :--- | :--- | :--- |
| [`XML_NS_URI`](#xml_ns_uri) | `&'static str` | `"http://www.w3.org/XML/1998/namespace"` | Namespaces in XML 1.0 で予約済みの `xml` 接頭辞の名前空間 URI |
| [`XMLNS_URI`](#xmlns_uri) | `&'static str` | `"http://www.w3.org/2000/xmlns/"` | Namespaces in XML 1.0 で予約済みの `xmlns` 接頭辞の名前空間 URI |

### xml_ns_uri

```rust
pub const XML_NS_URI: &str = "http://www.w3.org/XML/1998/namespace";
```

Namespaces in XML 1.0 で予約されている `xml` 接頭辞（例：`xml:lang`、`xml:space`）の名前空間 URI です。[`XNamespace::xml()`](#xnamespace_xml) が返す URI と一致します。

### xmlns_uri

```rust
pub const XMLNS_URI: &str = "http://www.w3.org/2000/xmlns/";
```

Namespaces in XML 1.0 で予約されている `xmlns` 接頭辞および `xmlns` 属性自体の名前空間 URI です。[`XNamespace::xmlns()`](#xnamespace_xmlns) が返す URI と一致します。

---

## 関連補助型（同一 `dotrs::System::Xml` 名前空間）

* [`XElement`](./XElement.md) — `XName` / `XNamespace` を利用する XML 要素ノード
* `XmlError` / `XmlErrorKind` / `XmlResult<T>` — `XName::create` / `XName::parse` の戻り値エラー型

---

## `XNamespace` 構造体

### 内部表現（`XNamespace`）

```rust
#[derive(Clone, Debug, Default, PartialEq, Eq, PartialOrd, Ord, Hash)]
pub struct XNamespace {
    uri: String,
}
```

| フィールド | 可視性 | 型 | 説明 |
| :--- | :--- | :--- | :--- |
| `uri` | 非公開 | `String` | 名前空間 URI 文字列（空名前空間の場合は `""`） |

### XNamespace の実装トレイト

[トレイト利用例を見る](../../examples/System.Xml/XName.md#xnamespace_trait_usage)

| トレイト | 実装種別 | 動作概要 |
| :--- | :--- | :--- |
| `Clone` | 導出（`#[derive]`） | URI 文字列を複製します |
| `Debug` | 導出（`#[derive]`） | 構造体フィールドをデバッグ形式で出力します |
| `Default` | 導出（`#[derive]`） | [`XNamespace::none()`](#xnamespace_none) と同一の空名前空間を生成します |
| `PartialEq`, `Eq` | 導出（`#[derive]`） | URI 文字列の完全一致で比較します |
| `PartialOrd`, `Ord` | 導出（`#[derive]`） | URI 文字列の辞書順で順序比較します |
| `Hash` | 導出（`#[derive]`） | URI 文字列に基づきハッシュ値を計算します |
| `core::fmt::Display` | 手動実装 | `self.uri` をそのまま出力します（空名前空間なら空出力） |
| `From<&str>` | 手動実装 | `XNamespace::new(uri)` に委譲して構築します |
| `From<String>` | 手動実装 | 所有権を移動して `XNamespace { uri }` を構築します |

※ `XNamespace` は `Copy`・`FromStr`・`Add` を実装していません。

### メソッド一覧（`XNamespace`：全 7 件）

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `none` | `XNamespace.None` | `Self` | 空名前空間（名前空間なし）を返します（`const fn`） | [例](../../examples/System.Xml/XName.md#xnamespace_none) |
| `xml` | `XNamespace.Xml` | `Self` | 予約 `xml` 名前空間を返します | [例](../../examples/System.Xml/XName.md#xnamespace_xml) |
| `xmlns` | `XNamespace.Xmlns` | `Self` | 予約 `xmlns` 名前空間を返します | [例](../../examples/System.Xml/XName.md#xnamespace_xmlns) |
| `new` | `XNamespace.Get(string)` | `Self` | 任意の URI 文字列から `XNamespace` を構築します | [例](../../examples/System.Xml/XName.md#xnamespace_new) |
| `as_str` | `XNamespace.NamespaceName` | `&str` | 名前空間 URI 文字列を返します | [例](../../examples/System.Xml/XName.md#xnamespace_as_str) |
| `is_empty` | `string.IsNullOrEmpty(NamespaceName)` | `bool` | 空名前空間かどうかを判定します | [例](../../examples/System.Xml/XName.md#xnamespace_is_empty) |
| `get_name` | `XNamespace.GetName(string)` | `XName` | この名前空間とローカル名から `XName` を生成します | [例](../../examples/System.Xml/XName.md#xnamespace_get_name) |

---

## `XName` 構造体

### 内部表現（`XName`）

```rust
#[derive(Clone, Debug, PartialEq, Eq, PartialOrd, Ord, Hash)]
pub struct XName {
    namespace: XNamespace,
    local_name: String,
}
```

| フィールド | 可視性 | 型 | 説明 |
| :--- | :--- | :--- | :--- |
| `namespace` | 非公開 | `XNamespace` | 名前空間 URI（なしの場合は空名前空間） |
| `local_name` | 非公開 | `String` | 要素または属性のローカル名 |

### XName の実装トレイト

[トレイト利用例を見る](../../examples/System.Xml/XName.md#xname_trait_usage)

| トレイト | 実装種別 | 動作概要 |
| :--- | :--- | :--- |
| `Clone` | 導出（`#[derive]`） | `namespace` と `local_name` を複製します |
| `Debug` | 導出（`#[derive]`） | 構造体フィールドをデバッグ形式で出力します |
| `PartialEq`, `Eq` | 導出（`#[derive]`） | `namespace` と `local_name` の両方が一致するとき等値とします |
| `PartialOrd`, `Ord` | 導出（`#[derive]`） | 最初に `namespace`、同値なら `local_name` の辞書順で比較します |
| `Hash` | 導出（`#[derive]`） | `namespace` と `local_name` の組からハッシュ値を計算します |
| `core::fmt::Display` | 手動実装 | 名前空間が空なら `local_name`、非空なら Clark 記法 `"{namespace}local_name"` で出力します |
| `From<&str>` | 手動実装 | 先頭 `'{'` かつ `'}'` を含む場合は `{uri}local` として無検証で分割し、それ以外は `XName::local(s)` として構築します |

※ `XName` は `Default`・`Copy`・`FromStr`・`From<String>` を実装していません。構文検証付きで解析したい場合は [`XName::parse`](#xname_parse) を使用してください。

### メソッド一覧（`XName`：全 7 件）

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `new` | `XNamespace.GetName(string)` | `Self` | 名前空間とローカル名から `XName` を構築します | [例](../../examples/System.Xml/XName.md#xname_new) |
| `local` | `XName.Get(string)` | `Self` | 名前空間なしのローカル名から `XName` を構築します | [例](../../examples/System.Xml/XName.md#xname_local) |
| `create` | `XName.Get(string, string)`（検証付き） | `XmlResult<Self>` | ローカル名を `NCName` 検証して `XName` を生成します | [例](../../examples/System.Xml/XName.md#xname_create) |
| `parse` | `XName.Get(string)`（Clark 検証付き） | `XmlResult<Self>` | Clark 記法またはローカル名を厳格検証して解析します | [例](../../examples/System.Xml/XName.md#xname_parse) |
| `local_name` | `XName.LocalName` | `&str` | ローカル名を返します | [例](../../examples/System.Xml/XName.md#xname_local_name) |
| `namespace` | `XName.Namespace` | `&XNamespace` | 名前空間への参照を返します | [例](../../examples/System.Xml/XName.md#xname_namespace) |
| `namespace_name` | `XName.NamespaceName` | `&str` | 名前空間 URI 文字列を返します | [例](../../examples/System.Xml/XName.md#xname_namespace_name) |

---

## メソッド詳細

### xnamespace_none
[コード例を見る](../../examples/System.Xml/XName.md#xnamespace_none)

```rust
pub const fn none() -> Self
```

空名前空間（名前空間 URI が `""` である `XNamespace`）を返します。`const fn` のため、定数や静的変数の初期化にも使用できます。

* **引数：** なし
* **戻り値：** 空の `XNamespace`
* **エラー・境界挙動：** エラーやパニックは発生しません。`is_empty()` は常に `true`、`as_str()` は `""` を返します。

### xnamespace_xml
[コード例を見る](../../examples/System.Xml/XName.md#xnamespace_xml)

```rust
pub fn xml() -> Self
```

予約済み `xml` 名前空間（`XML_NS_URI` = `"http://www.w3.org/XML/1998/namespace"`）を返します。

* **引数：** なし
* **戻り値：** `xml` 名前空間の `XNamespace`
* **エラー・境界挙動：** エラーやパニックは発生しません。

### xnamespace_xmlns
[コード例を見る](../../examples/System.Xml/XName.md#xnamespace_xmlns)

```rust
pub fn xmlns() -> Self
```

予約済み `xmlns` 名前空間（`XMLNS_URI` = `"http://www.w3.org/2000/xmlns/"`）を返します。

* **引数：** なし
* **戻り値：** `xmlns` 名前空間の `XNamespace`
* **エラー・境界挙動：** エラーやパニックは発生しません。

### xnamespace_new
[コード例を見る](../../examples/System.Xml/XName.md#xnamespace_new)

```rust
pub fn new(uri: impl Into<String>) -> Self
```

任意の URI 文字列から `XNamespace` を構築します。

* **引数：**
  * `uri: impl Into<String>` — 名前空間 URI 文字列（空文字列を指定すると空名前空間になります）
* **戻り値：** 構築された `XNamespace`
* **エラー・境界挙動：** URI の RFC 3986 構文検証は行いません。予約 URI 規則の検証は XML 読み書き時に実施されます。

### xnamespace_as_str
[コード例を見る](../../examples/System.Xml/XName.md#xnamespace_as_str)

```rust
pub fn as_str(&self) -> &str
```

保持している名前空間 URI 文字列をスライスで返します。

* **引数：** なし
* **戻り値：** 名前空間 URI `&str`（空名前空間の場合は `""`）
* **エラー・境界挙動：** エラーやパニックは発生しません。

### xnamespace_is_empty
[コード例を見る](../../examples/System.Xml/XName.md#xnamespace_is_empty)

```rust
pub fn is_empty(&self) -> bool
```

この名前空間が空名前空間（`""`）かどうかを判定します。

* **引数：** なし
* **戻り値：** 空であれば `true`、非空であれば `false`
* **エラー・境界挙動：** エラーやパニックは発生しません。

### xnamespace_get_name
[コード例を見る](../../examples/System.Xml/XName.md#xnamespace_get_name)

```rust
pub fn get_name(&self, local_name: impl Into<String>) -> XName
```

この名前空間を複製し、指定したローカル名 `local_name` と組み合わせた `XName` を返します。

* **引数：**
  * `local_name: impl Into<String>` — ローカル名
* **戻り値：** 生成された `XName`
* **エラー・境界挙動：** ローカル名の `NCName` 検証は行いません。検証が必要な場合は [`XName::create`](#xname_create) を使用してください。

### xname_new
[コード例を見る](../../examples/System.Xml/XName.md#xname_new)

```rust
pub fn new(namespace: XNamespace, local_name: impl Into<String>) -> Self
```

名前空間 `namespace` とローカル名 `local_name` を組み合わせて `XName` を構築します。

* **引数：**
  * `namespace: XNamespace` — 名前空間
  * `local_name: impl Into<String>` — ローカル名
* **戻り値：** 生成された `XName`
* **エラー・境界挙動：** 構文検証は行いません。XML 妥当性検証が必要な場合は [`create`](#xname_create) または出力時の検査を利用してください。

### xname_local
[コード例を見る](../../examples/System.Xml/XName.md#xname_local)

```rust
pub fn local(local_name: impl Into<String>) -> Self
```

空名前空間（`XNamespace::none()`）とローカル名 `local_name` から `XName` を構築します。

* **引数：**
  * `local_name: impl Into<String>` — ローカル名
* **戻り値：** 名前空間なしの `XName`
* **エラー・境界挙動：** 構文検証は行いません。検証が必要な場合は [`parse`](#xname_parse) または [`create`](#xname_create)`("", local_name)` を使用してください。

### xname_create
[コード例を見る](../../examples/System.Xml/XName.md#xname_create)

```rust
pub fn create(namespace_uri: &str, local_name: &str) -> XmlResult<Self>
```

ローカル名 `local_name` を Namespaces in XML 1.0 の `NCName` 規則（先頭文字・後続文字・コロン `':'` 禁止・最大 UTF-8 バイト長 `65_536`）で検証したうえで `XName` を生成します。

* **引数：**
  * `namespace_uri: &str` — 名前空間 URI 文字列（空文字列 `""` で名前空間なし）
  * `local_name: &str` — 検証対象のローカル名
* **戻り値：** 妥当な場合は `Ok(XName)`
* **エラー・境界挙動：**
  * `local_name` が空、先頭が `NCNameStartChar` でない、または `':'` 等の非 `NCNameChar` を含む場合は `XmlErrorKind::InvalidName` を返します。
  * `local_name.len() > 65_536` の場合は `XmlErrorKind::QuotaExceeded` を返します。
  * `namespace_uri` 文字列自体の形式検証は行いません。

### xname_parse
[コード例を見る](../../examples/System.Xml/XName.md#xname_parse)

```rust
pub fn parse(expanded_name: &str) -> XmlResult<Self>
```

Clark 記法（`"{http://example.com}item"`）または名前空間なしローカル名（`"item"`）を解析・検証して `XName` を生成します。

* **引数：**
  * `expanded_name: &str` — 解析対象の文字列
* **戻り値：** 解析に成功した場合は `Ok(XName)`
* **エラー・境界挙動：**
  * 空文字列 `""` の場合は `XmlErrorKind::InvalidName` を返します。
  * 先頭が `'{'` の場合：最初の `'}'` で URI とローカル名に分割します。
    * 閉じ `'}'` が存在しない（例：`"{unclosed"`）→ `XmlErrorKind::InvalidName`
    * URI 部が空（例：`"{}item"`）→ `XmlErrorKind::InvalidName`
    * ローカル名部が空（例：`"{urn:a}"`）→ `XmlErrorKind::InvalidName`
    * ローカル名部が `NCName` 違反（`':'` 混入等）→ `XmlErrorKind::InvalidName`、UTF-8 バイト長 `> 65_536` → `XmlErrorKind::QuotaExceeded`
    * URI 部が非空であれば URI 文字列自体の形式検証は行いません。
  * 先頭が `'{'` でない場合：`expanded_name` 全体を `NCName` 検証（長さ上限 `65_536`）し、`XNamespace::none()` 付きの `XName` を返します。

### xname_local_name
[コード例を見る](../../examples/System.Xml/XName.md#xname_local_name)

```rust
pub fn local_name(&self) -> &str
```

展開名のローカル名部分をスライスで返します。

* **引数：** なし
* **戻り値：** ローカル名 `&str`
* **エラー・境界挙動：** エラーやパニックは発生しません。

### xname_namespace
[コード例を見る](../../examples/System.Xml/XName.md#xname_namespace)

```rust
pub fn namespace(&self) -> &XNamespace
```

展開名が保持する `XNamespace` への不変参照を返します。

* **引数：** なし
* **戻り値：** `&XNamespace`（名前空間なし時は `is_empty() == true`）
* **エラー・境界挙動：** エラーやパニックは発生しません。

### xname_namespace_name
[コード例を見る](../../examples/System.Xml/XName.md#xname_namespace_name)

```rust
pub fn namespace_name(&self) -> &str
```

展開名の名前空間 URI 文字列を返します。`self.namespace().as_str()` と同等です。

* **引数：** なし
* **戻り値：** 名前空間 URI `&str`（名前空間なしの場合は `""`）
* **エラー・境界挙動：** エラーやパニックは発生しません。
