[仕様トップ](../../index.md) > [System.Xml](../index.md) > XmlTraits ｜ [この型のコード例一覧へ](../../../examples/System.Xml/types/XmlTraits.md)

# XmlTraits

`XElement` と任意の Rust 型との相互変換を担う [`FromXml`](#fromxml)・[`ToXml`](#toxml) トレイト、および構造体デコード時の要素パス付きエラー生成と未知子要素検証を支援する [`XmlElementDecoder<'a>`](#xmlelementdecodera) の仕様リファレンスです。

* **名前空間：** `dotrs::System::Xml`（`dotrs::prelude` 非収録のため `use dotrs::System::Xml::{FromXml, ToXml, XmlElementDecoder};` のように明示的にインポートします）
* **対応する .NET 11 型：** なし（`dotrs` 独自機能。リフレクション非依存の型変換トレイトおよびデコード補助型）
* **必要な Cargo Feature：** `xml`（`default` / `offline` Feature に含まれます）

> [!NOTE]
> **設計方針・`.NET 11` からの相違点・境界制約**
> * **リフレクション非依存の静的ディスパッチ：** `System.Xml.Serialization.XmlSerializer` のような実行時リフレクションは使用せず、`FromXml` / `ToXml` トレイトと `XmlElementDecoder<'a>` の手動実装で型安全かつ `#![no_std]` 対応の変換を行います。文字列からの一括変換・出力には [`from_xml_str`](../XmlIoAndConvert.md#from_xml_str)・[`to_xml_string`](../XmlIoAndConvert.md#to_xml_string) を使用します。
> * **数値変換時のエラー種別の違い：** 符号付き整数（`i8`, `i16`, `i32`, `isize`）の `FromXml` は [`XmlConvert::to_i64`](../XmlConvert.md#to_i64) の結果を `try_from` で絞り込むため、`i64` 内の型範囲外は `XmlErrorKind::ValueOutOfRange` になりますが、書式不正や `i64` 全体の範囲外は `XmlErrorKind::InvalidValue` になります。符号なし整数（`u8`, `u16`, `u32`, `usize`）も [`XmlConvert::to_u64`](../XmlConvert.md#to_u64) の結果を `try_from` で絞り込むため、`u64` 内の型範囲外は `ValueOutOfRange`、負値・書式不正・`u64` 全体の範囲外は `InvalidValue` になります。
> * **`&str` は `ToXml` のみ実装：** 借用ライフタイムをまたいで `&str` を復元できないため、`FromXml` は `String` のみに実装されています（標準実装は `FromXml` が 26 型、`ToXml` が 27 型）。
> * **`Option<T>` の表現：** `Option<T>::to_xml_element` は `None` に対して `xsi:nil="true"` 等の属性を付けず空要素 `XElement::new(name)` を生成します。`Option<T>::from_xml_element` は `element.nodes().is_empty()` が `true` の場合に `Ok(None)` を返すため、空白テキストノードを含む `<tag>   </tag>` は `Some(...)` として `T::from_xml_element` へ渡ります（属性のみの空要素 `<tag id="1"/>` は `nodes()` が空のため `Ok(None)`）。
> * **`finish_strict` の検証範囲：** `XmlElementDecoder::finish_strict` が検査するのは **未知の子要素** のみです。属性アクセス（`require_attr` / `optional_attr`）も内部で記録しますが、現時点の `finish_strict` は未知の属性を拒否しません。
> * **ローカル名照合とエラーパス上書き：** `XmlElementDecoder` の全検索系メソッドは名前空間 URI を問わず `local_name` で照合します。また `require_child` / `optional_child` / `children_named` は子要素の変換エラーに対して `e.with_path(...)` でパスを上書きするため、深いネストの要素パス（例：`/root/child/port`）を保持したい場合は [`subelement`](#xmlelementdecoder_subelement) を使用してください。

---

## FromXml

```rust
pub trait FromXml: Sized {
    fn from_xml_element(element: &XElement) -> XmlResult<Self>;
}
```

XML 要素（`&XElement`）から任意の Rust 型へ復元するためのトレイトです。

* **スーパートレイト：** `Sized`
* **必須メソッド：** `from_xml_element`
* **デフォルト実装メソッド：** なし
* **標準実装型数：** 26 型（[一覧表](#fromxml-標準実装型一覧26-型)）

## ToXml

```rust
pub trait ToXml {
    fn to_xml_element(&self, name: XName) -> XElement;
}
```

任意の Rust 型を指定した要素名 `name: XName` の `XElement` へ変換するためのトレイトです。

* **スーパートレイト：** なし
* **必須メソッド：** `to_xml_element`
* **デフォルト実装メソッド：** なし
* **標準実装型数：** 27 型（[一覧表](#toxml-標準実装型一覧27-型)）

## `XmlElementDecoder<'a>`

```rust
pub struct XmlElementDecoder<'a> {
    element: &'a XElement,          // 非公開
    path_prefix: String,            // 非公開
    visited_children: BTreeSet<&'a str>, // 非公開
    visited_attrs: BTreeSet<&'a str>,    // 非公開
}
```

要素パス付きエラー（例：`/server/port`、`/server/@name`、`/server/item[2]`）を自動生成する構造体デコーダ補助です。すべてのフィールドは非公開です。

* **実装トレイト一覧：** `Clone`, `Copy`, `Debug`, `Default`, `PartialEq`, `Eq`, `Hash`, `Display` 等の標準トレイトは実装されていません（`finish_strict(self)` は検証時に所有権を消費します）。

---

## メソッド一覧

| 要素 | 所属 | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `from_xml_element` | `FromXml` | `XmlResult<Self>` | `XElement` から値を復元します（必須メソッド） | [例](../../../examples/System.Xml/types/XmlTraits.md#fromxml_from_xml_element) |
| `to_xml_element` | `ToXml` | `XElement` | 値を指定要素名の `XElement` へ変換します（必須メソッド） | [例](../../../examples/System.Xml/types/XmlTraits.md#toxml_to_xml_element) |
| `from_element` | `XmlElementDecoder<'a>` | `Self` | 要素のローカル名を初期パスとしてデコーダを生成します | [例](../../../examples/System.Xml/types/XmlTraits.md#xmlelementdecoder_from_element) |
| `with_path` | `XmlElementDecoder<'a>` | `Self` | 明示ルートパスを指定してデコーダを生成します | [例](../../../examples/System.Xml/types/XmlTraits.md#xmlelementdecoder_with_path) |
| `require_child` | `XmlElementDecoder<'a>` | `XmlResult<T>` | 必須子要素を取得して `T: FromXml` へ変換します | [例](../../../examples/System.Xml/types/XmlTraits.md#xmlelementdecoder_require_child) |
| `optional_child` | `XmlElementDecoder<'a>` | `XmlResult<Option<T>>` | 任意子要素を取得して `Option<T>` へ変換します | [例](../../../examples/System.Xml/types/XmlTraits.md#xmlelementdecoder_optional_child) |
| `children_named` | `XmlElementDecoder<'a>` | `XmlResult<Vec<T>>` | 指定ローカル名の全子要素を `Vec<T>` へ変換します | [例](../../../examples/System.Xml/types/XmlTraits.md#xmlelementdecoder_children_named) |
| `require_attr` | `XmlElementDecoder<'a>` | `XmlResult<T>` | 必須属性値を取得しパーサ関数で変換します | [例](../../../examples/System.Xml/types/XmlTraits.md#xmlelementdecoder_require_attr) |
| `optional_attr` | `XmlElementDecoder<'a>` | `XmlResult<Option<T>>` | 任意属性値を取得し存在すればパーサ関数で変換します | [例](../../../examples/System.Xml/types/XmlTraits.md#xmlelementdecoder_optional_attr) |
| `subelement` | `XmlElementDecoder<'a>` | `XmlResult<XmlElementDecoder<'a>>` | 必須子要素向けデコーダをパス継承付きで返します | [例](../../../examples/System.Xml/types/XmlTraits.md#xmlelementdecoder_subelement) |
| `finish_strict` | `XmlElementDecoder<'a>` | `XmlResult<()>` | 未読の未知子要素が残っていないか厳格検証します | [例](../../../examples/System.Xml/types/XmlTraits.md#xmlelementdecoder_finish_strict) |

---

## FromXml 標準実装型一覧（26 型）

| # | 型 | 変換元・規則 | エラー条件 |
| ---: | :--- | :--- | :--- |
| 1 | `XElement` | `element.clone()` をそのまま返します | 失敗しません |
| 2 | `String` | `element.value()` を返します | 失敗しません |
| 3 | `bool` | [`XmlConvert::to_boolean`](../XmlConvert.md#to_boolean)`(&element.value())` | `"true"`, `"false"`, `"1"`, `"0"` 以外で `InvalidValue` |
| 4 | `i8` | `XmlConvert::to_i64` 後に `i8::try_from` | 構文不正・`i64` 範囲外は `InvalidValue`、`i8` 範囲外は `ValueOutOfRange` |
| 5 | `i16` | `XmlConvert::to_i64` 後に `i16::try_from` | 構文不正・`i64` 範囲外は `InvalidValue`、`i16` 範囲外は `ValueOutOfRange` |
| 6 | `i32` | `XmlConvert::to_i64` 後に `i32::try_from` | 構文不正・`i64` 範囲外は `InvalidValue`、`i32` 範囲外は `ValueOutOfRange` |
| 7 | `i64` | `XmlConvert::to_i64` 後に `i64::try_from` | 構文不正・`i64` 範囲外は `InvalidValue` |
| 8 | `isize` | `XmlConvert::to_i64` 後に `isize::try_from` | 構文不正・`i64` 範囲外は `InvalidValue`、`isize` 範囲外は `ValueOutOfRange` |
| 9 | `u8` | `XmlConvert::to_u64` 後に `u8::try_from` | 構文不正・負値・`u64` 範囲外は `InvalidValue`、`u8` 範囲外は `ValueOutOfRange` |
| 10 | `u16` | `XmlConvert::to_u64` 後に `u16::try_from` | 構文不正・負値・`u64` 範囲外は `InvalidValue`、`u16` 範囲外は `ValueOutOfRange` |
| 11 | `u32` | `XmlConvert::to_u64` 後に `u32::try_from` | 構文不正・負値・`u64` 範囲外は `InvalidValue`、`u32` 範囲外は `ValueOutOfRange` |
| 12 | `u64` | `XmlConvert::to_u64` 後に `u64::try_from` | 構文不正・負値・`u64` 範囲外は `InvalidValue` |
| 13 | `usize` | `XmlConvert::to_u64` 後に `usize::try_from` | 構文不正・負値・`u64` 範囲外は `InvalidValue`、`usize` 範囲外は `ValueOutOfRange` |
| 14 | `f32` | [`XmlConvert::to_f32`](../XmlConvert.md#to_f32)`(&element.value())` | XSD `float` 字句不正時に `InvalidValue` |
| 15 | `f64` | [`XmlConvert::to_f64`](../XmlConvert.md#to_f64)`(&element.value())` | XSD `double` 字句不正時に `InvalidValue` |
| 16 | [`UtcDateTime`](../../System/UtcDateTime.md) | [`XmlConvert::to_utc_date_time`](../XmlConvert.md#to_utc_date_time) | ISO 8601 不正時に `InvalidValue` |
| 17 | [`OffsetDateTime`](../../System/OffsetDateTime.md) | [`XmlConvert::to_offset_date_time`](../XmlConvert.md#to_offset_date_time) | ISO 8601 / オフセット不正時に `InvalidValue` |
| 18 | [`JstDateTime`](../../System/JstDateTime.md) | [`XmlConvert::to_jst_date_time`](../XmlConvert.md#to_jst_date_time) | ISO 8601 / 日本ローカル表記不正時に `InvalidValue` |
| 19 | [`DateOnly`](../../System/DateOnly.md) | [`XmlConvert::to_date_only`](../XmlConvert.md#to_date_only) | XSD `date` 不正時に `InvalidValue` |
| 20 | [`TimeOnly`](../../System/TimeOnly.md) | [`XmlConvert::to_time_only`](../XmlConvert.md#to_time_only) | XSD `time` 不正時に `InvalidValue` |
| 21 | [`TimeSpan`](../../System/TimeSpan.md) | [`XmlConvert::to_time_span`](../XmlConvert.md#to_time_span) | ISO 8601 期間不正・オーバーフロー時に `InvalidValue` |
| 22 | `Option<T>`（`T: FromXml`） | `element.nodes().is_empty()` なら `Ok(None)`、それ以外は `T::from_xml_element(element).map(Some)` | ノードありの場合、`T` の変換エラーを伝播 |
| 23 | `Vec<T>`（`T: FromXml`） | 全直下子要素（要素名は不問）を順に `T::from_xml_element` で変換 | 失敗時パス `/{親}/{子}[{1始まり番号}]` を設定 |
| 24 | `Dictionary<String, T>`（`T: FromXml`） | 各直下子要素のローカル名をキー、変換結果を値として格納（重複名は後勝ち） | 失敗時パス `/{親}/{キー}` を設定 |
| 25 | `OrderedDictionary<String, T>`（`T: FromXml`） | 出現順を保持して各直下子要素をキー・値として格納（重複名は後勝ち） | 失敗時パス `/{親}/{キー}` を設定 |
| 26 | `BTreeMap<String, T>`（`T: FromXml`） | 各直下子要素をキー・値として昇順マップに格納（重複名は後勝ち） | 失敗時パス `/{親}/{キー}` を設定 |

---

## ToXml 標準実装型一覧（27 型）

| # | 型 | 出力される `XElement` |
| ---: | :--- | :--- |
| 1 | `XElement` | `self.clone()` に `set_name(name)` を適用した要素（属性・子ノード・接頭辞を保持） |
| 2 | `String` | `XElement::with_value(name, self.clone())` |
| 3 | `&str` | `XElement::with_value(name, *self)` |
| 4 | `bool` | [`XmlConvert::format_boolean`](../XmlConvert.md#format_boolean)（`"true"` / `"false"`） |
| 5 | `i8` | `XmlConvert::format_i64(*self as i64)` のテキスト要素 |
| 6 | `i16` | `XmlConvert::format_i64(*self as i64)` のテキスト要素 |
| 7 | `i32` | `XmlConvert::format_i64(*self as i64)` のテキスト要素 |
| 8 | `i64` | [`XmlConvert::format_i64`](../XmlConvert.md#format_i64) のテキスト要素 |
| 9 | `isize` | `XmlConvert::format_i64(*self as i64)` のテキスト要素 |
| 10 | `u8` | `XmlConvert::format_u64(*self as u64)` のテキスト要素 |
| 11 | `u16` | `XmlConvert::format_u64(*self as u64)` のテキスト要素 |
| 12 | `u32` | `XmlConvert::format_u64(*self as u64)` のテキスト要素 |
| 13 | `u64` | [`XmlConvert::format_u64`](../XmlConvert.md#format_u64) のテキスト要素 |
| 14 | `usize` | `XmlConvert::format_u64(*self as u64)` のテキスト要素 |
| 15 | `f32` | [`XmlConvert::format_f32`](../XmlConvert.md#format_f32) のテキスト要素 |
| 16 | `f64` | [`XmlConvert::format_f64`](../XmlConvert.md#format_f64) のテキスト要素 |
| 17 | [`UtcDateTime`](../../System/UtcDateTime.md) | [`XmlConvert::format_utc_date_time`](../XmlConvert.md#format_utc_date_time) のテキスト要素 |
| 18 | [`OffsetDateTime`](../../System/OffsetDateTime.md) | [`XmlConvert::format_offset_date_time`](../XmlConvert.md#format_offset_date_time) のテキスト要素 |
| 19 | [`JstDateTime`](../../System/JstDateTime.md) | [`XmlConvert::format_jst_date_time`](../XmlConvert.md#format_jst_date_time) のテキスト要素 |
| 20 | [`DateOnly`](../../System/DateOnly.md) | [`XmlConvert::format_date_only`](../XmlConvert.md#format_date_only) のテキスト要素 |
| 21 | [`TimeOnly`](../../System/TimeOnly.md) | [`XmlConvert::format_time_only`](../XmlConvert.md#format_time_only) のテキスト要素 |
| 22 | [`TimeSpan`](../../System/TimeSpan.md) | [`XmlConvert::format_time_span`](../XmlConvert.md#format_time_span) のテキスト要素 |
| 23 | `Option<T>`（`T: ToXml`） | `Some(v)` は `v.to_xml_element(name)`、`None` は空要素 `XElement::new(name)` |
| 24 | `Vec<T>`（`T: ToXml`） | `XElement::new(name)` の子に各要素を `<item>`（`XName::local("item")`）として追加 |
| 25 | `Dictionary<String, T>`（`T: ToXml`） | `XElement::new(name)` の子に各エントリを `XName::local(key)` で追加（反復順不定） |
| 26 | `OrderedDictionary<String, T>`（`T: ToXml`） | `XElement::new(name)` の子に各エントリを `XName::local(key)` で挿入順に追加 |
| 27 | `BTreeMap<String, T>`（`T: ToXml`） | `XElement::new(name)` の子に各エントリを `XName::local(key)` でキー昇順に追加 |

---

## メソッド詳細

### fromxml_from_xml_element

```rust
fn from_xml_element(element: &XElement) -> XmlResult<Self>;
```

`FromXml` トレイトの必須メソッドです。渡された `XElement` から `Self` 型の値を復元します。

* **引数：** `element` — 復元元の `XElement` 参照。
* **戻り値：** 復元された値 `Ok(Self)`。
* **エラー条件・境界挙動：** 必須子要素・属性の欠落時は `XmlErrorKind::PathNotFound`、書式不正や未知子要素は `XmlErrorKind::InvalidValue`、型表現範囲外は `XmlErrorKind::ValueOutOfRange` を返すのが標準慣習です。

[コード例を見る](../../../examples/System.Xml/types/XmlTraits.md#fromxml_from_xml_element)

### toxml_to_xml_element

```rust
fn to_xml_element(&self, name: XName) -> XElement;
```

`ToXml` トレイトの必須メソッドです。現在の値を、指定された要素名 `name` を持つ `XElement` として構築します。

* **引数：** `name` — 生成する要素の `XName`（名前空間付きまたはローカル名）。
* **戻り値：** 変換結果の `XElement`。失敗を返さないシグネチャです。

[コード例を見る](../../../examples/System.Xml/types/XmlTraits.md#toxml_to_xml_element)

### xmlelementdecoder_from_element

```rust
pub fn from_element(element: &'a XElement) -> Self
```

`element` のローカル名を初期パス（`/{local_name}`）として `XmlElementDecoder<'a>` を生成します。

* **引数：** `element` — デコード対象の `XElement` 参照。
* **戻り値：** 既読記録が空の新しい `XmlElementDecoder<'a>`。

[コード例を見る](../../../examples/System.Xml/types/XmlTraits.md#xmlelementdecoder_from_element)

### xmlelementdecoder_with_path

```rust
pub fn with_path(element: &'a XElement, path: impl Into<String>) -> Self
```

任意のルートパスプレフィックスを指定して `XmlElementDecoder<'a>` を生成します。

* **引数：**
  * `element` — デコード対象の `XElement` 参照。
  * `path` — エラー時に付与するパスプレフィックス（`&str` または `String` など `Into<String>` 実装型）。末尾の `'/'` は子パス連結時に自動除去されます。
* **戻り値：** 指定パスを持つ新しい `XmlElementDecoder<'a>`。

[コード例を見る](../../../examples/System.Xml/types/XmlTraits.md#xmlelementdecoder_with_path)

### xmlelementdecoder_require_child

```rust
pub fn require_child<T: FromXml>(&mut self, local_name: &str) -> XmlResult<T>
```

指定したローカル名を持つ必須子要素を取得し、`T: FromXml` へ変換します。

* **引数：** `local_name` — 検索する直下子要素のローカル名（名前空間 URI は無視）。
* **戻り値：** 変換された `Ok(T)`。
* **エラー条件・境界挙動：**
  * 子要素が存在しない場合は、`path = "{path_prefix}/{local_name}"` を付与した `Err(XmlErrorKind::PathNotFound)` を返します。
  * 要素が見つかると `visited_children` にローカル名を記録してから `T::from_xml_element(child)` を呼び出します。
  * 変換失敗時は `e.with_path("{path_prefix}/{local_name}")` によりエラーパスを上書きして返します。

[コード例を見る](../../../examples/System.Xml/types/XmlTraits.md#xmlelementdecoder_require_child)

### xmlelementdecoder_optional_child

```rust
pub fn optional_child<T: FromXml>(&mut self, local_name: &str) -> XmlResult<Option<T>>
```

指定したローカル名を持つ任意子要素を取得し、存在すれば `T: FromXml` へ変換します。

* **引数：** `local_name` — 検索する直下子要素のローカル名（名前空間 URI は無視）。
* **戻り値：** 子要素が存在しない場合は `Ok(None)`、存在すれば `Ok(Some(T))`。
* **エラー条件・境界挙動：**
  * 要素が見つかると `visited_children` にローカル名を記録します。
  * 変換失敗時は `e.with_path("{path_prefix}/{local_name}")` によりエラーパスを上書きして返します。

[コード例を見る](../../../examples/System.Xml/types/XmlTraits.md#xmlelementdecoder_optional_child)

### xmlelementdecoder_children_named

```rust
pub fn children_named<T: FromXml>(&mut self, local_name: &str) -> XmlResult<Vec<T>>
```

指定したローカル名を持つすべての直下子要素を出現順に `T: FromXml` へ変換して `Vec<T>` で返します。

* **引数：** `local_name` — 収集する直下子要素のローカル名（名前空間 URI は無視）。
* **戻り値：** 変換済み要素の `Ok(Vec<T>)`。該当子要素が 0 件なら `Ok(Vec::new())`。
* **エラー条件・境界挙動：**
  * 該当した各要素のローカル名を `visited_children` に記録します。
  * 変換失敗時は 1 始まりインデックスを添えた `"{path_prefix}/{local_name}[{idx+1}]"` でエラーパスを上書きして返します。

[コード例を見る](../../../examples/System.Xml/types/XmlTraits.md#xmlelementdecoder_children_named)

### xmlelementdecoder_require_attr

```rust
pub fn require_attr<T>(
    &mut self,
    local_name: &str,
    parse_fn: fn(&str) -> XmlResult<T>,
) -> XmlResult<T>
```

指定したローカル名の必須属性を取得し、関数ポインタ `parse_fn` で `T` へ変換します。

* **引数：**
  * `local_name` — 検索する属性のローカル名（名前空間 URI は無視）。
  * `parse_fn` — 属性文字列を変換する関数ポインタ（例：`XmlConvert::to_i32` や非キャプチャクロージャ `|s| Ok(String::from(s))`）。
* **戻り値：** 変換された `Ok(T)`。
* **エラー条件・境界挙動：**
  * 属性が存在しない場合は、`path = "{path_prefix}/@{local_name}"` を付与した `Err(XmlErrorKind::PathNotFound)` を返します。
  * 属性が見つかると `visited_attrs` に記録し、`parse_fn` のエラー時は `"{path_prefix}/@{local_name}"` でパスを上書きして返します。
  * `parse_fn` は環境をキャプチャしない `fn` 型です。

[コード例を見る](../../../examples/System.Xml/types/XmlTraits.md#xmlelementdecoder_require_attr)

### xmlelementdecoder_optional_attr

```rust
pub fn optional_attr<T>(
    &mut self,
    local_name: &str,
    parse_fn: fn(&str) -> XmlResult<T>,
) -> XmlResult<Option<T>>
```

指定したローカル名の任意属性を取得し、存在すれば関数ポインタ `parse_fn` で `T` へ変換します。

* **引数：**
  * `local_name` — 検索する属性のローカル名（名前空間 URI は無視）。
  * `parse_fn` — 属性文字列を変換する関数ポインタ。
* **戻り値：** 属性が存在しない場合は `Ok(None)`、存在すれば `Ok(Some(T))`。
* **エラー条件・境界挙動：** 属性が見つかると `visited_attrs` に記録し、`parse_fn` のエラー時は `"{path_prefix}/@{local_name}"` でパスを上書きして返します。

[コード例を見る](../../../examples/System.Xml/types/XmlTraits.md#xmlelementdecoder_optional_attr)

### xmlelementdecoder_subelement

```rust
pub fn subelement(&mut self, local_name: &str) -> XmlResult<XmlElementDecoder<'a>>
```

指定したローカル名の必須子要素に対する新しい `XmlElementDecoder<'a>` を、パス `{path_prefix}/{local_name}` を継承した状態で返します。ネストした構造体の子フィールドエラーパス（例：`/config/database/port`）を正確に保持したい場合に使用します。

* **引数：** `local_name` — 検索する必須子要素のローカル名（名前空間 URI は無視）。
* **戻り値：** パス継承済みの `Ok(XmlElementDecoder<'a>)`。
* **エラー条件・境界挙動：** 子要素が存在しない場合は `path = "{path_prefix}/{local_name}"` を付与した `Err(XmlErrorKind::PathNotFound)` を返します。要素が見つかると親デコーダの `visited_children` に記録されます。

[コード例を見る](../../../examples/System.Xml/types/XmlTraits.md#xmlelementdecoder_subelement)

### xmlelementdecoder_finish_strict

```rust
pub fn finish_strict(self) -> XmlResult<()>
```

デコーダが保持する `visited_children` を検査し、未読の未知子要素が残っていないことを確認します。所有権 `self` を消費します。

* **引数：** `self`（検証後に破棄）
* **戻り値：** すべての直下子要素が既読であれば `Ok(())`。
* **エラー条件・境界挙動：**
  * `visited_children` に記録されていないローカル名を持つ直下子要素を検出した場合、`path = "{path_prefix}/{loc}"` を付与した `Err(XmlErrorKind::InvalidValue)`（メッセージ：`未知の子要素 '<{loc}>' が含まれています`）を返します。
  * 未知の **属性** は検査対象外です。また同じローカル名の子要素が複数ある場合、1 件でも `require_child` や `optional_child` で読むと該当ローカル名全体が既読扱いになります。

[コード例を見る](../../../examples/System.Xml/types/XmlTraits.md#xmlelementdecoder_finish_strict)
