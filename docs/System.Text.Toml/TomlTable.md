[仕様トップ](../index.md) > [System.Text.Toml](./index.md) > TomlTable ｜ [このクラスのコード例一覧へ](../../examples/System.Text.Toml/TomlTable.md)

# TomlTable

キーの定義順（挿入順）を厳密に保持する TOML テーブルです。内部表現に [`OrderedDictionary<String, TomlValue>`](../System.Collections/OrderedDictionary.md) を採用し、$O(1)$ キー検索・定義順イテレーション・インデックス参照・クォート対応ドットパス操作を Panic-Free で提供します。

* **名前空間：** `dotrs::System::Text::Toml`（`dotrs::prelude` 非収録のため、明示的な `use dotrs::System::Text::Toml::TomlTable;` が必要）
* **対応する .NET 11 型：** なし（`dotrs` 独自型。参考：キー挿入順保持の特性は `System.Collections.Generic.OrderedDictionary<string, TValue>` 相当）
* **必要な Cargo Feature：** `toml`（デフォルト有効。`dotrs` では `toml` 有効時に `fs` および `dotrs-toml/fs` も自動的に有効化）
* **導出トレイト：** `Clone`, `Default`（加えて `PartialEq`, `fmt::Debug`, `IntoIterator` 3 種, `FromIterator` を手動実装）

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点**
> * **`.NET 11` 非標準の独自型：** `.NET 11` の標準ライブラリには TOML テーブル型が存在しないため、`dotrs` 独自の第 1 層テーブルモデルとして提供しています。
> * **挿入順保持と $O(1)$ 検索の両立：** 内部フィールド `inner: OrderedDictionary<String, TomlValue>` によって定義順を厳密に保持しつつ高速検索を実現します。既存キーへ [`insert`](#insert) で上書きしても元の定義位置が維持され、[`remove`](#remove) 時も残りのキー順序が保たれます。
> * **`Index` / `IndexMut` 非実装（Panic-Free）：** パニック要因を排除するため `core::ops::Index` および `IndexMut` は実装していません。キー参照には [`get`](#get) / [`try_get`](#try_get) / [`get_mut`](#get_mut)、位置指定参照には [`get_at`](#get_at) / [`get_at_mut`](#get_at_mut)、ネスト参照には [`get_path`](#get_path) / [`get_path_mut`](#get_path_mut) を使用します。
> * **等価比較の 3 段階使い分け：** `PartialEq`（`==`）はキー順序非依存＋値の `PartialEq`（`Float(NaN) != Float(NaN)`）、[`structural_eq`](#structural_eq) はキー順序非依存＋値の [`structural_eq`](./TomlValue.md#structural_eq)（`NaN == NaN`, `+0.0 == -0.0`, `Integer(1) != Float(1.0)`）、[`exact_order_eq`](#exact_order_eq) はキー定義順序一致＋値の `structural_eq` で比較します。
> * **ドットパス API のエラー粒度の違い：** [`get_path`](#get_path) / [`get_path_mut`](#get_path_mut) は不正パス構文を含め失敗時をすべて `None` に丸めます。一方 [`set_path`](#set_path) / [`remove_path`](#remove_path) は `TomlResult` を返し、`InvalidPath` / `InvalidEscape` / `InvalidControlChar` / `KeyConflict` 等の詳細エラーを報告します。
> * **`Eq`・`Hash` は非実装：** 値型 [`TomlValue`](./TomlValue.md) が `Float(f64)` を保持するため、`Eq` および `Hash` は実装していません。

## 内部表現

```rust
#[derive(Clone, Default)]
pub struct TomlTable {
    inner: OrderedDictionary<String, TomlValue>,
}
```

| フィールド | 可視性 | 型 | 説明 |
| :--- | :--- | :--- | :--- |
| `inner` | 非公開 | [`OrderedDictionary<String, TomlValue>`](../System.Collections/OrderedDictionary.md) | 定義順保持と $O(1)$ ハッシュ検索を担う内部コンテナ |

## 実装トレイト一覧

[トレイト利用例を見る](../../examples/System.Text.Toml/TomlTable.md#trait_usage)

| トレイト | 対象型 / 実装種別 | 関連型 / 動作概要 |
| :--- | :--- | :--- |
| `Clone` | 導出（`#[derive]`） | 内部の `OrderedDictionary` と全要素を複製 |
| `Default` | 導出（`#[derive]`） | [`TomlTable::new()`](#new) と一致する空テーブルを生成 |
| `PartialEq` | 手動実装 | 要素数が一致し、かつキー順序非依存で全キーの値について `v == ov` が成り立つ場合に `true`（`Float(NaN)` 同士は `false`） |
| `fmt::Debug` | 手動実装 | `f.debug_map().entries(self.iter()).finish()` による定義順マップ形式出力 |
| `IntoIterator` | `&'a TomlTable` | `Item = (&'a String, &'a TomlValue)`, `IntoIter = OrderedIter<'a, String, TomlValue>`（[`iter`](#iter) と同じ定義順巡回） |
| `IntoIterator` | `&'a mut TomlTable` | `Item = (&'a String, &'a mut TomlValue)`, `IntoIter = OrderedIterMut<'a, String, TomlValue>`（[`iter_mut`](#iter_mut) と同じ定義順可変巡回） |
| `IntoIterator` | `TomlTable` | `Item = (String, TomlValue)`, `IntoIter = OrderedIntoIter<String, TomlValue>`（所有権消費型の定義順巡回） |
| `FromIterator<(String, TomlValue)>` | `TomlTable` | イテレータの走査順序を保持したまま `.collect()` でテーブルを構築 |

※ イテレータ型 `OrderedIter` / `OrderedIterMut` / `OrderedIntoIter` / `OrderedKeys` / `OrderedValues` の詳細は [`OrderedDictionaryIterators`](../System.Collections/types/OrderedDictionaryIterators.md) を参照してください。なお `core::ops::Index` / `IndexMut` / `Eq` / `Hash` は非実装です。

## メソッド一覧

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `new` | 独自拡張 | `Self` | 空の `TomlTable` を生成します | [例](../../examples/System.Text.Toml/TomlTable.md#new) |
| `with_capacity` | 独自拡張 | `Self` | 初期容量を指定して空の `TomlTable` を生成します | [例](../../examples/System.Text.Toml/TomlTable.md#with_capacity) |
| `len` | 独自拡張 | `usize` | 格納されているキー・値ペア数を返します | [例](../../examples/System.Text.Toml/TomlTable.md#len) |
| `is_empty` | 独自拡張 | `bool` | テーブルが空かどうかを判定します | [例](../../examples/System.Text.Toml/TomlTable.md#is_empty) |
| `clear` | 独自拡張 | `()` | 全要素を削除します | [例](../../examples/System.Text.Toml/TomlTable.md#clear) |
| `contains_key` | 独自拡張 | `bool` | 指定キーが存在するかを判定します | [例](../../examples/System.Text.Toml/TomlTable.md#contains_key) |
| `get` | 独自拡張 | `Option<&TomlValue>` | 指定キーの値を不変参照で取得します | [例](../../examples/System.Text.Toml/TomlTable.md#get) |
| `try_get` | 独自拡張 | `TomlResult<&TomlValue>` | 指定キーの値を取得します（不在時は `KeyNotFound`） | [例](../../examples/System.Text.Toml/TomlTable.md#try_get) |
| `get_mut` | 独自拡張 | `Option<&mut TomlValue>` | 指定キーの値を可変参照で取得します | [例](../../examples/System.Text.Toml/TomlTable.md#get_mut) |
| `get_at` | 独自拡張 | `Option<(&str, &TomlValue)>` | 定義順インデックスからキーと値の参照を取得します | [例](../../examples/System.Text.Toml/TomlTable.md#get_at) |
| `get_at_mut` | 独自拡張 | `Option<(&str, &mut TomlValue)>` | 定義順インデックスからキー参照と値の可変参照を取得します | [例](../../examples/System.Text.Toml/TomlTable.md#get_at_mut) |
| `insert` | 独自拡張 | `Option<TomlValue>` | キーを挿入または上書きします（既存位置維持） | [例](../../examples/System.Text.Toml/TomlTable.md#insert) |
| `try_insert` | 独自拡張 | `TomlResult<()>` | 未定義キーのみ挿入します（重複時は `DuplicateKey`） | [例](../../examples/System.Text.Toml/TomlTable.md#try_insert) |
| `remove` | 独自拡張 | `Option<TomlValue>` | 指定キーを定義順維持のまま削除し元の値を返します | [例](../../examples/System.Text.Toml/TomlTable.md#remove) |
| `iter` | 独自拡張 | [`OrderedIter<'_, String, TomlValue>`](../System.Collections/types/OrderedDictionaryIterators.md) | 定義順にキー・値ペアを巡回するイテレータを返します | [例](../../examples/System.Text.Toml/TomlTable.md#iter) |
| `iter_mut` | 独自拡張 | [`OrderedIterMut<'_, String, TomlValue>`](../System.Collections/types/OrderedDictionaryIterators.md) | 定義順にキー参照と値可変参照を巡回するイテレータを返します | [例](../../examples/System.Text.Toml/TomlTable.md#iter_mut) |
| `keys` | 独自拡張 | [`OrderedKeys<'_, String, TomlValue>`](../System.Collections/types/OrderedDictionaryIterators.md) | 定義順にキーを巡回するイテレータを返します | [例](../../examples/System.Text.Toml/TomlTable.md#keys) |
| `values` | 独自拡張 | [`OrderedValues<'_, String, TomlValue>`](../System.Collections/types/OrderedDictionaryIterators.md) | 定義順に値を巡回するイテレータを返します | [例](../../examples/System.Text.Toml/TomlTable.md#values) |
| `get_path` | 独自拡張 | `Option<&TomlValue>` | クォート対応ドットパスで値を取得します | [例](../../examples/System.Text.Toml/TomlTable.md#get_path) |
| `get_path_mut` | 独自拡張 | `Option<&mut TomlValue>` | クォート対応ドットパスで値の可変参照を取得します | [例](../../examples/System.Text.Toml/TomlTable.md#get_path_mut) |
| `set_path` | 独自拡張 | `TomlResult<()>` | クォート対応ドットパスへ値を設定します（中間テーブル自動生成） | [例](../../examples/System.Text.Toml/TomlTable.md#set_path) |
| `remove_path` | 独自拡張 | `TomlResult<Option<TomlValue>>` | クォート対応ドットパスのキーを削除し元の値を返します | [例](../../examples/System.Text.Toml/TomlTable.md#remove_path) |
| `structural_eq` | 独自拡張 | `bool` | キー順序非依存の構造的等価比較を行います | [例](../../examples/System.Text.Toml/TomlTable.md#structural_eq) |
| `exact_order_eq` | 独自拡張 | `bool` | キー定義順を含めた完全一致比較を行います | [例](../../examples/System.Text.Toml/TomlTable.md#exact_order_eq) |

## メソッド詳細

### new
[コード例を見る](../../examples/System.Text.Toml/TomlTable.md#new)

```rust
pub fn new() -> Self
```

空の `TomlTable` を生成します。最初の要素挿入までヒープ確保を行いません。

* **引数：** なし
* **戻り値：** 要素数 `0` の `TomlTable`
* **エラー・境界挙動：** エラー・パニックは発生しません。

### with_capacity
[コード例を見る](../../examples/System.Text.Toml/TomlTable.md#with_capacity)

```rust
pub fn with_capacity(capacity: usize) -> Self
```

指定した要素数分の初期容量を持つ空の `TomlTable` を生成します。

* **引数：**
  * `capacity: usize` — 事前確保するキー・値ペア数
* **戻り値：** 指定容量を持つ空の `TomlTable`
* **エラー・境界挙動：** 内部の `OrderedDictionary::with_capacity(capacity)` に委譲します。

### len
[コード例を見る](../../examples/System.Text.Toml/TomlTable.md#len)

```rust
pub fn len(&self) -> usize
```

テーブルに格納されているキー・値ペアの総数を返します。

* **引数：** なし
* **戻り値：** 要素数（ネストした子テーブルの要素は含みません）
* **エラー・境界挙動：** エラー・パニックは発生しません。

### is_empty
[コード例を見る](../../examples/System.Text.Toml/TomlTable.md#is_empty)

```rust
pub fn is_empty(&self) -> bool
```

テーブルにキー・値ペアが 1 件も含まれていないかを判定します。

* **引数：** なし
* **戻り値：** 空であれば `true`、1 件以上存在すれば `false`
* **エラー・境界挙動：** エラー・パニックは発生しません。

### clear
[コード例を見る](../../examples/System.Text.Toml/TomlTable.md#clear)

```rust
pub fn clear(&mut self)
```

テーブル内の全キー・値ペアを削除します。内部バッファの確保容量は維持されます。

* **引数：** なし
* **戻り値：** なし
* **エラー・境界挙動：** 削除後の `len()` は `0`、`is_empty()` は `true` になります。

### contains_key
[コード例を見る](../../examples/System.Text.Toml/TomlTable.md#contains_key)

```rust
pub fn contains_key(&self, key: &str) -> bool
```

指定した直接キー `key` がテーブル内に存在するかを判定します。

* **引数：**
  * `key: &str` — 確認するキー名（ヒープ確保なしで検索）
* **戻り値：** 存在すれば `true`、存在しなければ `false`
* **エラー・境界挙動：** ドット区切りパスとしては解釈しません。大文字小文字は区別されます。

### get
[コード例を見る](../../examples/System.Text.Toml/TomlTable.md#get)

```rust
pub fn get(&self, key: &str) -> Option<&TomlValue>
```

指定した直接キー `key` に対応する [`TomlValue`](./TomlValue.md) の不変参照を返します。

* **引数：**
  * `key: &str` — 検索するキー名
* **戻り値：** キーが存在すれば `Some(&TomlValue)`、存在しなければ `None`
* **エラー・境界挙動：** キー不在時はパニックせず `None` を返します。ドット区切りパスとして解釈したい場合は [`get_path`](#get_path) を使用します。

### try_get
[コード例を見る](../../examples/System.Text.Toml/TomlTable.md#try_get)

```rust
pub fn try_get(&self, key: &str) -> TomlResult<&TomlValue>
```

指定した直接キー `key` に対応する [`TomlValue`](./TomlValue.md) の不変参照を `TomlResult` で取得します。設定検証など不在をエラーとして扱いたい場面に適しています。

* **引数：**
  * `key: &str` — 検索するキー名
* **戻り値：** キーが存在すれば `Ok(&TomlValue)`
* **エラー・境界挙動：** キー不在時は `TomlErrorKind::KeyNotFound` を持つ `Err(TomlError)` を返します。このとき `key_path()` には必要に応じてクォート整形されたキーセグメント（例：裸キー以外は `"..."` 形式）が設定されます。

### get_mut
[コード例を見る](../../examples/System.Text.Toml/TomlTable.md#get_mut)

```rust
pub fn get_mut(&mut self, key: &str) -> Option<&mut TomlValue>
```

指定した直接キー `key` に対応する [`TomlValue`](./TomlValue.md) の可変参照を返します。

* **引数：**
  * `key: &str` — 検索するキー名
* **戻り値：** キーが存在すれば `Some(&mut TomlValue)`、存在しなければ `None`
* **エラー・境界挙動：** キー不在時はパニックせず `None` を返します。

### get_at
[コード例を見る](../../examples/System.Text.Toml/TomlTable.md#get_at)

```rust
pub fn get_at(&self, index: usize) -> Option<(&str, &TomlValue)>
```

0 始まりの定義順インデックスから、キー文字列スライスと値の不変参照の組を取得します。

* **引数：**
  * `index: usize` — 0 始まりの定義順位置
* **戻り値：** `index < self.len()` であれば `Some((&str, &TomlValue))`、範囲外であれば `None`
* **エラー・境界挙動：** 範囲外インデックスでもパニックせず `None` を返します。キーは `&String` ではなく `&str` として返ります。

### get_at_mut
[コード例を見る](../../examples/System.Text.Toml/TomlTable.md#get_at_mut)

```rust
pub fn get_at_mut(&mut self, index: usize) -> Option<(&str, &mut TomlValue)>
```

0 始まりの定義順インデックスから、キー文字列スライスと値の可変参照の組を取得します。

* **引数：**
  * `index: usize` — 0 始まりの定義順位置
* **戻り値：** `index < self.len()` であれば `Some((&str, &mut TomlValue))`、範囲外であれば `None`
* **エラー・境界挙動：** 範囲外インデックスでもパニックせず `None` を返します。キーは不変の `&str` として返り、値のみ書き換え可能です。

### insert
[コード例を見る](../../examples/System.Text.Toml/TomlTable.md#insert)

```rust
pub fn insert(
    &mut self,
    key: impl Into<String>,
    value: impl Into<TomlValue>,
) -> Option<TomlValue>
```

キーと値のペアを挿入、または既存キーの値を上書きします。`value` には `Into<TomlValue>` を実装する 20 種の型（[`TomlValue` の `From` 一覧](./TomlValue.md#from-変換トレイト全-20-実装)参照）および `TomlValue` 本体を直接渡せます。

* **引数：**
  * `key: impl Into<String>` — 挿入または上書きするキー
  * `value: impl Into<TomlValue>` — 設定する値
* **戻り値：** 既存キーを上書きした場合は古い値の `Some(old_value)`、新規追加の場合は `None`
* **エラー・境界挙動：** 既存キーを上書きしても定義位置は末尾へ移動せず元の位置を維持します。重複をエラーにしたい場合は [`try_insert`](#try_insert) を使用します。

### try_insert
[コード例を見る](../../examples/System.Text.Toml/TomlTable.md#try_insert)

```rust
pub fn try_insert(
    &mut self,
    key: impl Into<String>,
    value: impl Into<TomlValue>,
) -> TomlResult<()>
```

キーが未定義の場合のみ末尾へ挿入します。既存キーが存在する場合はテーブルを変更せずに重複エラーを返します。

* **引数：**
  * `key: impl Into<String>` — 挿入するキー
  * `value: impl Into<TomlValue>` — 設定する値
* **戻り値：** 新規挿入できた場合は `Ok(())`
* **エラー・境界挙動：** 同一キーが既に存在する場合は `TomlErrorKind::DuplicateKey` を持つ `Err(TomlError)` を返します（`key_path()` に整形済みキーセグメントを設定し、既存の値は保持されます）。

### remove
[コード例を見る](../../examples/System.Text.Toml/TomlTable.md#remove)

```rust
pub fn remove(&mut self, key: &str) -> Option<TomlValue>
```

指定したキーのエントリを定義順を維持したまま削除し、取り出した元の値を返します。

* **引数：**
  * `key: &str` — 削除するキー名
* **戻り値：** 削除できた場合は `Some(TomlValue)`、キー不在の場合は `None`
* **エラー・境界挙動：** 削除したキーより後ろにあったキーは相対順序を保ったまま前方へ詰まります。

### iter
[コード例を見る](../../examples/System.Text.Toml/TomlTable.md#iter)

```rust
pub fn iter(&self) -> OrderedIter<'_, String, TomlValue>
```

定義順に `(&String, &TomlValue)` ペアを巡回する不変イテレータを返します。

* **引数：** なし
* **戻り値：** `Iterator` および `ExactSizeIterator` を実装する [`OrderedIter<'_, String, TomlValue>`](../System.Collections/types/OrderedDictionaryIterators.md)
* **エラー・境界挙動：** 常に現在の定義順（`0..self.len()`）で巡回します。

### iter_mut
[コード例を見る](../../examples/System.Text.Toml/TomlTable.md#iter_mut)

```rust
pub fn iter_mut(&mut self) -> OrderedIterMut<'_, String, TomlValue>
```

定義順に `(&String, &mut TomlValue)` ペアを巡回する可変イテレータを返します。

* **引数：** なし
* **戻り値：** `Iterator` および `ExactSizeIterator` を実装する [`OrderedIterMut<'_, String, TomlValue>`](../System.Collections/types/OrderedDictionaryIterators.md)
* **エラー・境界挙動：** キーは不変参照のまま、値のみを定義順で更新できます。

### keys
[コード例を見る](../../examples/System.Text.Toml/TomlTable.md#keys)

```rust
pub fn keys(&self) -> OrderedKeys<'_, String, TomlValue>
```

定義順に全キー `&String` を巡回するイテレータを返します。

* **引数：** なし
* **戻り値：** `Iterator` および `ExactSizeIterator` を実装する [`OrderedKeys<'_, String, TomlValue>`](../System.Collections/types/OrderedDictionaryIterators.md)
* **エラー・境界挙動：** 常に現在の定義順でキーを返します。

### values
[コード例を見る](../../examples/System.Text.Toml/TomlTable.md#values)

```rust
pub fn values(&self) -> OrderedValues<'_, String, TomlValue>
```

定義順に全値 `&TomlValue` を巡回するイテレータを返します。

* **引数：** なし
* **戻り値：** `Iterator` および `ExactSizeIterator` を実装する [`OrderedValues<'_, String, TomlValue>`](../System.Collections/types/OrderedDictionaryIterators.md)
* **エラー・境界挙動：** 常に現在の定義順で値を返します。

### get_path
[コード例を見る](../../examples/System.Text.Toml/TomlTable.md#get_path)

```rust
pub fn get_path(&self, dotted_path: &str) -> Option<&TomlValue>
```

クォート対応ドットパスを解析し、非再帰走査で子孫の値への不変参照を取得します。裸キー（ASCII `A-Za-z0-9_-`）、基本文字列クォート（`"..."`、`\b`/`\t`/`\n`/`\f`/`\r`/`\"`/`\\`/`\uXXXX`/`\UXXXXXXXX` 対応）、生文字列クォート（`'...'`）および空クォートキー（`""` / `''`）を扱えます。

* **引数：**
  * `dotted_path: &str` — ドット区切りのキーパス（セグメント前後の半角スペース・タブは許容）
* **戻り値：** 該当値が存在すれば `Some(&TomlValue)`、存在しなければ `None`
* **エラー・境界挙動：** 空パス・連続ドット・未閉じクォート・不正エスケープ・禁止制御文字などの構文エラー、途中に非テーブル値が存在する場合、およびキー不在の場合はすべて `None` を返します。

### get_path_mut
[コード例を見る](../../examples/System.Text.Toml/TomlTable.md#get_path_mut)

```rust
pub fn get_path_mut(&mut self, dotted_path: &str) -> Option<&mut TomlValue>
```

クォート対応ドットパスを解析し、非再帰走査で子孫の値への可変参照を取得します。

* **引数：**
  * `dotted_path: &str` — ドット区切りのキーパス
* **戻り値：** 該当値が存在すれば `Some(&mut TomlValue)`、存在しなければ `None`
* **エラー・境界挙動：** [`get_path`](#get_path) と同じ構文規則に従い、不正パス・途中の非テーブル値・不在キーでは `None` を返します。

### set_path
[コード例を見る](../../examples/System.Text.Toml/TomlTable.md#set_path)

```rust
pub fn set_path(&mut self, dotted_path: &str, value: impl Into<TomlValue>) -> TomlResult<()>
```

クォート対応ドットパスへ値を設定します。途中の未定義セグメントには空の `TomlValue::Table(TomlTable::new())` を自動生成し、末尾キーを挿入または上書きします。

* **引数：**
  * `dotted_path: &str` — ドット区切りの設定先パス
  * `value: impl Into<TomlValue>` — 設定する値
* **戻り値：** 設定に成功した場合は `Ok(())`
* **エラー・境界挙動：**
  * ドットパス構文が不正な場合は `TomlErrorKind::InvalidPath`、クォート内エスケープ不正時は `InvalidEscape`、禁止制御文字混入時は `InvalidControlChar` を返します。
  * 途中セグメントに既にテーブル以外の値（スカラー値や配列）が存在する場合は `TomlErrorKind::KeyConflict`（`key_path()` に衝突箇所までのパスを設定）を返します。なお、深いパスで後半セグメントが `KeyConflict` になった場合、手前で自動生成された空の中間テーブルは残ります。
  * 末尾キーが既に存在する場合は定義位置を維持したまま値を上書きします。

### remove_path
[コード例を見る](../../examples/System.Text.Toml/TomlTable.md#remove_path)

```rust
pub fn remove_path(&mut self, dotted_path: &str) -> TomlResult<Option<TomlValue>>
```

クォート対応ドットパスで指定した末尾キーを削除し、元の値を返します。

* **引数：**
  * `dotted_path: &str` — 削除対象のドット区切りパス
* **戻り値：**
  * パス構文が有効かつ対象キーが存在して削除できた場合は `Ok(Some(old_value))`
  * パス構文が有効だが途中テーブルまたは対象キーが不在、あるいは途中値がテーブル以外の場合は `Ok(None)`
* **エラー・境界挙動：** パス構文が不正な場合のみ `Err(TomlError)`（`InvalidPath` / `InvalidEscape` / `InvalidControlChar`）を返します。空になった親テーブル自体は自動削除されません。

### structural_eq
[コード例を見る](../../examples/System.Text.Toml/TomlTable.md#structural_eq)

```rust
pub fn structural_eq(&self, other: &Self) -> bool
```

キーの定義順序に依存しない構造的等価比較を行います。各値の比較には [`TomlValue::structural_eq`](./TomlValue.md#structural_eq) を使用します。

* **引数：**
  * `other: &Self` — 比較対象の `TomlTable` 参照
* **戻り値：** 要素数が一致し、かつ全キーについて同じキーが存在し値が `structural_eq` を満たす場合に `true`
* **エラー・境界挙動：** `Float(NaN)` 同士および `+0.0` と `-0.0` は `true`、`Integer(1)` と `Float(1.0)` は `false` として扱います。キー順序が異なる同一内容のテーブル同士は `true` を返します。

### exact_order_eq
[コード例を見る](../../examples/System.Text.Toml/TomlTable.md#exact_order_eq)

```rust
pub fn exact_order_eq(&self, other: &Self) -> bool
```

キーの定義順序も含めて 2 つのテーブルが完全に一致するかを比較します。各値の比較には [`TomlValue::structural_eq`](./TomlValue.md#structural_eq) を使用します。

* **引数：**
  * `other: &Self` — 比較対象の `TomlTable` 参照
* **戻り値：** 要素数が一致し、先頭からの全 `(key, value)` ペアが `lk == rk && lv.structural_eq(rv)` を満たす場合に `true`
* **エラー・境界挙動：** キー集合が同じでも定義順序が異なる場合は `false` を返します。値の浮動小数点比較では `NaN` 同士を `true`、`Integer(1)` と `Float(1.0)` を `false` として扱います。
