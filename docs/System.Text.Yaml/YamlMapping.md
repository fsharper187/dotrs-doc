[仕様トップ](../index.md) > [System.Text.Yaml](./index.md) > YamlMapping ｜ [このクラスのコード例一覧へ](../../examples/System.Text.Yaml/YamlMapping.md)

# YamlMapping

定義順（挿入順）を保持し、文字列キーの $O(1)$ 検索と非文字列・複合 YAML キー（整数・真偽値・シーケンス・マッピング・日時・タグ付き値など）の無損失保持を両立する YAML マッピングです。ドット区切り・クォート・エスケープ・配列インデックスに対応したパス探索・編集 API を Panic-Free で提供します。

* **名前空間：** `dotrs::System::Text::Yaml`（`dotrs::prelude` 非収録のため、明示的な `use dotrs::System::Text::Yaml::YamlMapping;` が必要）
* **対応する .NET 11 型：** なし（`dotrs` 独自型。参考：キー挿入順保持の特性は `System.Collections.Generic.OrderedDictionary<TKey, TValue>` 相当）
* **必要な Cargo Feature：** `yaml`（`default` および `offline` feature に含まれ、有効化時に `fs` および `dotrs-yaml/fs` も自動的に有効化）
* **導出トレイト：** `Clone`, `Default`（加えて `PartialEq`, `fmt::Debug`, `IntoIterator` 2 種, `FromIterator`, `From<YamlMapping> for YamlValue`, `FromYaml`, `ToYaml` を手動実装）

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点・設計方針**
> * **`.NET 11` 非標準の独自型：** `.NET 11` の標準ライブラリには YAML 処理型が存在しないため、`dotrs` 独自の第 1 層 YAML マッピングモデルとして提供しています。
> * **挿入順保持・文字列キー $O(1)$ 検索・非文字列キー無損失対応の二重構造：** 内部では順序付きエントリ配列 `entries: Vec<(YamlValue, YamlValue)>` と文字列キー用ハッシュ索引 `string_index: Dictionary<String, usize>`（[`Dictionary`](../System.Collections/Dictionary.md) のインスタンス固有シード SipHash-1-3 により HashDoS 耐性を確保）を組み合わせます。文字列キーは $O(1)$、非文字列・複合キーは `structural_eq` による $O(n)$ 線形探索で扱えます。
> * **既存位置維持の更新と順序維持の削除：** [`insert`](#insert) / [`insert_key`](#insert_key) で既存キーを上書きしても元の挿入位置を維持し、[`remove`](#remove) / [`remove_by_key`](#remove_by_key) 時も残りエントリの定義順を保持したまま `string_index` を再構築します。
> * **`Index` / `IndexMut` 非実装（Panic-Free）：** パニック要因を排除するため `core::ops::Index` および `IndexMut` は実装していません。キー参照には [`get`](#get) / [`try_get`](#try_get) / [`get_mut`](#get_mut) / [`get_by_key`](#get_by_key) / [`get_by_key_mut`](#get_by_key_mut)、位置指定参照には [`get_at`](#get_at)、ネスト参照には [`get_path`](#get_path) / [`get_path_mut`](#get_path_mut) / [`get_path_segments`](#get_path_segments) を使用します。
> * **等価比較の 3 段階使い分け：** `PartialEq`（`==`）は順序非依存かつ `YamlValue` の `PartialEq`（`NaN != NaN`、`Integer(1) != UnsignedInteger(1)`）、[`structural_eq`](#structural_eq) は順序非依存かつ `YamlValue::structural_eq`（`NaN == NaN`、`+0.0 == -0.0`、非負の `Integer(i) == UnsignedInteger(u)`）、[`exact_order_eq`](#exact_order_eq) は定義順一致かつキー・値双方の `structural_eq` で判定します。
> * **`Eq`・`Hash`・`IntoIterator for &mut YamlMapping` は非実装：** `YamlValue` が `Float(f64)` を含むため `Eq` および `Hash` は非実装です。また可変参照の `for` ループ用 `IntoIterator` は提供していないため、可変走査には [`iter_mut`](#iter_mut) を使用してください。
> * **セキュリティ・境界安全性：** すべての配列・スライス・パス走査を `.get()` / `.get_mut()` / `.split_first()` で実装し、範囲外アクセスによるパニックを完全に排除しています。

## 内部表現

```rust
#[derive(Clone, Default)]
pub struct YamlMapping {
    entries: Vec<(YamlValue, YamlValue)>,
    string_index: Dictionary<String, usize>,
}
```

| フィールド | 可視性 | 型 | 説明 |
| :--- | :--- | :--- | :--- |
| `entries` | 非公開 | `Vec<(YamlValue, YamlValue)>` | 定義順（挿入順）でキー・値ペアを格納する本体配列（非文字列キー・複合キーを無損失保持） |
| `string_index` | 非公開 | [`Dictionary<String, usize>`](../System.Collections/Dictionary.md) | 文字列キー（`YamlValue::String`）から `entries` 内インデックスへの $O(1)$ 検索索引 |

## 実装トレイト一覧

[トレイト利用例を見る](../../examples/System.Text.Yaml/YamlMapping.md#trait_usage)

| トレイト | 対象型 / 実装種別 | 関連型 / 動作概要 |
| :--- | :--- | :--- |
| `Clone` | 導出（`#[derive]`） | `entries` および `string_index` を複製 |
| `Default` | 導出（`#[derive]`） | [`YamlMapping::new()`](#new) と同じ空マッピングを生成 |
| `PartialEq` | 手動実装 | 要素数が一致し、キー順序に依存せず各 `(k, v)` について `other.entries` に `ok == k` かつ `v == ov` が存在する場合に `true`（`YamlValue::eq` 基準のため `NaN` 同士は `false`、`Integer` と `UnsignedInteger` は不一致。最悪計算量 $O(n^2)$） |
| `fmt::Debug` | 手動実装 | `f.debug_map().entries(self.entries.iter().map(\|(k, v)\| (k, v))).finish()` による定義順マップ形式出力 |
| `IntoIterator` | `YamlMapping` | `Item = (YamlValue, YamlValue)`, `IntoIter = alloc::vec::IntoIter<(YamlValue, YamlValue)>`（所有権消費型の定義順巡回） |
| `IntoIterator` | `&'a YamlMapping` | `Item = &'a (YamlValue, YamlValue)`, `IntoIter = core::slice::Iter<'a, (YamlValue, YamlValue)>`（[`iter`](#iter) と同じ定義順参照巡回） |
| `FromIterator<(YamlValue, YamlValue)>` | `YamlMapping` | 各 `(k, v)` を [`insert_key`](#insert_key) で順次挿入し `.collect()` で構築（重複キーは先頭位置を維持し後の値で上書き） |
| `From<YamlMapping>` | `YamlValue` | `YamlValue::Mapping(self)` へ包んで変換 |
| `FromYaml` | `YamlMapping` | `YamlValue::as_mapping()` が `Some` の場合に複製して返し、それ以外は `YamlErrorKind::TypeMismatch` を返す |
| `ToYaml` | `YamlMapping` | `YamlValue::Mapping(self.clone())` を返す |

※ `core::ops::Index` / `IndexMut` / `Eq` / `Hash` / `IntoIterator for &'a mut YamlMapping` は非実装です。

## パス構文仕様

[`get_path`](#get_path)・[`get_path_mut`](#get_path_mut)・[`get_path_str`](#get_path_str) 系・[`set_path`](#set_path)・[`remove_path`](#remove_path) の `path: &str` 引数は以下の規則でセグメント列へ分解されます。

* **ドット区切り：** `.` で階層を区切ります（例：`"servers.0.host"` → `["servers", "0", "host"]`）。
* **バックスラッシュエスケープ：** 非クォートセグメントおよび二重引用符 `"` クォートセグメント内では、`\` の直後の 1 文字をリテラル文字として取り込みます（例：`"a\\.b.c"` → `["a.b", "c"]`）。末尾の単独 `\` は `YamlErrorKind::InvalidPath` です。
* **クォートセグメント：** セグメント全体を `"` または `'` で囲むと、ドットを含むキーを安全に指定できます（例：`"servers.\"api.v1\".'host.name'"`）。`'` クォート内では `\` をエスケープ文字として解釈せずそのまま保持します。クォートセグメントでは空キー（`"\"\""` / `"''"`）も表現できます。
* **不正パスとなる入力（`InvalidPath`）：** 空文字列 `""`、先頭・末尾のドット（`".a"`, `"a."`）、連続ドット `"a..b"`（非クォートの空セグメント）、閉じ引用符欠落、閉じ引用符直後の `.` 以外の文字、末尾の単独 `\`。
* **シーケンスインデックス解釈：** 走査中のノードが `YamlValue::Sequence` の場合、セグメントが非空かつ全文字 ASCII 数字（`'0'..='9'`）で `usize` 範囲に収まれば `str::parse::<usize>()` の結果を添字として扱います（`YamlMapping` 自体の先頭セグメントは常に文字列キーとして検索されます）。

## メソッド一覧

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `new` | 独自拡張 | `Self` | 空の `YamlMapping` を生成します | [例](../../examples/System.Text.Yaml/YamlMapping.md#new) |
| `with_capacity` | 独自拡張 | `Self` | 初期容量を指定して空の `YamlMapping` を生成します | [例](../../examples/System.Text.Yaml/YamlMapping.md#with_capacity) |
| `len` | 独自拡張 | `usize` | 格納エントリ数を返します | [例](../../examples/System.Text.Yaml/YamlMapping.md#len) |
| `is_empty` | 独自拡張 | `bool` | マッピングが空かどうかを判定します | [例](../../examples/System.Text.Yaml/YamlMapping.md#is_empty) |
| `clear` | 独自拡張 | `()` | 全エントリを削除します | [例](../../examples/System.Text.Yaml/YamlMapping.md#clear) |
| `entries` | 独自拡張 | `&[(YamlValue, YamlValue)]` | 定義順のエントリ列スライスを返します | [例](../../examples/System.Text.Yaml/YamlMapping.md#entries) |
| `iter` | 独自拡張 | `core::slice::Iter<'_, (YamlValue, YamlValue)>` | 定義順の `(key, value)` 不変イテレータを返します | [例](../../examples/System.Text.Yaml/YamlMapping.md#iter) |
| `iter_mut` | 独自拡張 | `core::slice::IterMut<'_, (YamlValue, YamlValue)>` | 定義順の `(key, value)` 可変イテレータを返します | [例](../../examples/System.Text.Yaml/YamlMapping.md#iter_mut) |
| `keys` | 独自拡張 | `impl Iterator<Item = &YamlValue>` | 定義順のキーイテレータを返します | [例](../../examples/System.Text.Yaml/YamlMapping.md#keys) |
| `values` | 独自拡張 | `impl Iterator<Item = &YamlValue>` | 定義順の値イテレータを返します | [例](../../examples/System.Text.Yaml/YamlMapping.md#values) |
| `contains_key` | 独自拡張 | `bool` | 文字列キーが存在するかを $O(1)$ で判定します | [例](../../examples/System.Text.Yaml/YamlMapping.md#contains_key) |
| `get` | 独自拡張 | `Option<&YamlValue>` | 文字列キーの値を不変参照で取得します | [例](../../examples/System.Text.Yaml/YamlMapping.md#get) |
| `try_get` | 独自拡張 | `YamlResult<&YamlValue>` | 文字列キーの値を取得します（不在時は `KeyNotFound`） | [例](../../examples/System.Text.Yaml/YamlMapping.md#try_get) |
| `get_mut` | 独自拡張 | `Option<&mut YamlValue>` | 文字列キーの値を可変参照で取得します | [例](../../examples/System.Text.Yaml/YamlMapping.md#get_mut) |
| `get_str` | 独自拡張 | `Option<&str>` | 文字列キーから `&str` 値を取得します | [例](../../examples/System.Text.Yaml/YamlMapping.md#get_str) |
| `get_i64` | 独自拡張 | `Option<i64>` | 文字列キーから `i64` 値を取得します | [例](../../examples/System.Text.Yaml/YamlMapping.md#get_i64) |
| `get_u64` | 独自拡張 | `Option<u64>` | 文字列キーから `u64` 値を取得します | [例](../../examples/System.Text.Yaml/YamlMapping.md#get_u64) |
| `get_f64` | 独自拡張 | `Option<f64>` | 文字列キーから `f64` 値を取得します | [例](../../examples/System.Text.Yaml/YamlMapping.md#get_f64) |
| `get_bool` | 独自拡張 | `Option<bool>` | 文字列キーから `bool` 値を取得します | [例](../../examples/System.Text.Yaml/YamlMapping.md#get_bool) |
| `get_datetime` | 独自拡張 | `Option<&YamlDateTime>` | 文字列キーから `YamlDateTime` 参照を取得します | [例](../../examples/System.Text.Yaml/YamlMapping.md#get_datetime) |
| `get_sequence` | 独自拡張 | `Option<&[YamlValue]>` | 文字列キーからシーケンス参照を取得します | [例](../../examples/System.Text.Yaml/YamlMapping.md#get_sequence) |
| `get_mapping` | 独自拡張 | `Option<&YamlMapping>` | 文字列キーから子マッピング参照を取得します | [例](../../examples/System.Text.Yaml/YamlMapping.md#get_mapping) |
| `insert` | 独自拡張 | `Option<YamlValue>` | 文字列キーを挿入または上書きします（既存位置維持） | [例](../../examples/System.Text.Yaml/YamlMapping.md#insert) |
| `remove` | 独自拡張 | `Option<YamlValue>` | 文字列キーを定義順維持のまま削除し元の値を返します | [例](../../examples/System.Text.Yaml/YamlMapping.md#remove) |
| `contains_yaml_key` | 独自拡張 | `bool` | 任意 `YamlValue` キーの存在を判定します | [例](../../examples/System.Text.Yaml/YamlMapping.md#contains_yaml_key) |
| `get_by_key` | 独自拡張 | `Option<&YamlValue>` | 任意 `YamlValue` キーの値を不変参照で取得します | [例](../../examples/System.Text.Yaml/YamlMapping.md#get_by_key) |
| `get_by_key_mut` | 独自拡張 | `Option<&mut YamlValue>` | 任意 `YamlValue` キーの値を可変参照で取得します | [例](../../examples/System.Text.Yaml/YamlMapping.md#get_by_key_mut) |
| `insert_key` | 独自拡張 | `Option<YamlValue>` | 任意 `YamlValue` キーを挿入または上書きします（既存位置維持） | [例](../../examples/System.Text.Yaml/YamlMapping.md#insert_key) |
| `remove_by_key` | 独自拡張 | `Option<YamlValue>` | 任意 `YamlValue` キーを定義順維持のまま削除します | [例](../../examples/System.Text.Yaml/YamlMapping.md#remove_by_key) |
| `get_at` | 独自拡張 | `Option<(&YamlValue, &YamlValue)>` | 定義順インデックスから `(key, value)` 参照を取得します | [例](../../examples/System.Text.Yaml/YamlMapping.md#get_at) |
| `structural_eq` | 独自拡張 | `bool` | キー順序非依存の構造的等価比較を行います | [例](../../examples/System.Text.Yaml/YamlMapping.md#structural_eq) |
| `exact_order_eq` | 独自拡張 | `bool` | キー定義順を含めた完全一致比較を行います | [例](../../examples/System.Text.Yaml/YamlMapping.md#exact_order_eq) |
| `get_path` | 独自拡張 | `Option<&YamlValue>` | ドット＋配列インデックスパスで値を参照します | [例](../../examples/System.Text.Yaml/YamlMapping.md#get_path) |
| `get_path_mut` | 独自拡張 | `Option<&mut YamlValue>` | ドット＋配列インデックスパスで可変参照を取得します | [例](../../examples/System.Text.Yaml/YamlMapping.md#get_path_mut) |
| `get_path_segments` | 独自拡張 | `Option<&YamlValue>` | 明示セグメント配列で値を参照します | [例](../../examples/System.Text.Yaml/YamlMapping.md#get_path_segments) |
| `get_path_str` | 独自拡張 | `Option<&str>` | パスから `&str` 値を取得します | [例](../../examples/System.Text.Yaml/YamlMapping.md#get_path_str) |
| `get_path_i64` | 独自拡張 | `Option<i64>` | パスから `i64` 値を取得します | [例](../../examples/System.Text.Yaml/YamlMapping.md#get_path_i64) |
| `get_path_u64` | 独自拡張 | `Option<u64>` | パスから `u64` 値を取得します | [例](../../examples/System.Text.Yaml/YamlMapping.md#get_path_u64) |
| `get_path_f64` | 独自拡張 | `Option<f64>` | パスから `f64` 値を取得します | [例](../../examples/System.Text.Yaml/YamlMapping.md#get_path_f64) |
| `get_path_bool` | 独自拡張 | `Option<bool>` | パスから `bool` 値を取得します | [例](../../examples/System.Text.Yaml/YamlMapping.md#get_path_bool) |
| `get_path_datetime` | 独自拡張 | `Option<&YamlDateTime>` | パスから `YamlDateTime` 参照を取得します | [例](../../examples/System.Text.Yaml/YamlMapping.md#get_path_datetime) |
| `get_path_sequence` | 独自拡張 | `Option<&[YamlValue]>` | パスからシーケンス参照を取得します | [例](../../examples/System.Text.Yaml/YamlMapping.md#get_path_sequence) |
| `get_path_mapping` | 独自拡張 | `Option<&YamlMapping>` | パスから子マッピング参照を取得します | [例](../../examples/System.Text.Yaml/YamlMapping.md#get_path_mapping) |
| `set_path` | 独自拡張 | `YamlResult<()>` | パスに値を設定します（途中の未定義マッピングを自動生成） | [例](../../examples/System.Text.Yaml/YamlMapping.md#set_path) |
| `remove_path` | 独自拡張 | `YamlResult<Option<YamlValue>>` | パスのキーまたは配列要素を削除して返します | [例](../../examples/System.Text.Yaml/YamlMapping.md#remove_path) |

## メソッド詳細

### new
[コード例を見る](../../examples/System.Text.Yaml/YamlMapping.md#new)

```rust
pub fn new() -> Self
```

空の `YamlMapping` を生成します。内部の `entries` と `string_index` はどちらも空状態で初期化されます。

* **引数：** なし
* **戻り値：** エントリ数 `0` の `YamlMapping`

### with_capacity
[コード例を見る](../../examples/System.Text.Yaml/YamlMapping.md#with_capacity)

```rust
pub fn with_capacity(capacity: usize) -> Self
```

指定した初期容量で `entries` と `string_index` の領域を事前確保した空の `YamlMapping` を生成します。挿入予定件数が分かっている場合の再確保を抑制できます。

* **引数：**
  * `capacity: usize` — 事前確保するエントリ数
* **戻り値：** 指定容量を持つ空の `YamlMapping`

### len
[コード例を見る](../../examples/System.Text.Yaml/YamlMapping.md#len)

```rust
pub fn len(&self) -> usize
```

マッピングに格納されているエントリ総数（文字列キーと非文字列キーの合計）を返します。

* **引数：** なし
* **戻り値：** 格納エントリ数

### is_empty
[コード例を見る](../../examples/System.Text.Yaml/YamlMapping.md#is_empty)

```rust
pub fn is_empty(&self) -> bool
```

マッピングにエントリが 1 件も格納されていないかを判定します。

* **引数：** なし
* **戻り値：** 空であれば `true`、1 件以上存在すれば `false`

### clear
[コード例を見る](../../examples/System.Text.Yaml/YamlMapping.md#clear)

```rust
pub fn clear(&mut self)
```

内部の `entries` と `string_index` の全要素を削除し、空のマッピングに戻します。

* **引数：** なし
* **戻り値：** なし

### entries
[コード例を見る](../../examples/System.Text.Yaml/YamlMapping.md#entries)

```rust
pub fn entries(&self) -> &[(YamlValue, YamlValue)]
```

定義順（挿入順）に並んだ `(key, value)` ペアのスライス参照を返します。非文字列キー・複合キーを含む全エントリにアクセスできます。

* **引数：** なし
* **戻り値：** 定義順のエントリ列スライス

### iter
[コード例を見る](../../examples/System.Text.Yaml/YamlMapping.md#iter)

```rust
pub fn iter(&self) -> core::slice::Iter<'_, (YamlValue, YamlValue)>
```

定義順で `(key, value)` ペアの参照を巡回するイテレータを返します。`for (k, v) in &map` と同じ挙動です。

* **引数：** なし
* **戻り値：** 定義順の不変イテレータ

### iter_mut
[コード例を見る](../../examples/System.Text.Yaml/YamlMapping.md#iter_mut)

```rust
pub fn iter_mut(&mut self) -> core::slice::IterMut<'_, (YamlValue, YamlValue)>
```

定義順で `(key, value)` ペアの可変参照を巡回するイテレータを返します。`&mut YamlMapping` には `IntoIterator` が実装されていないため、可変ループには本メソッドを使用します。

* **引数：** なし
* **戻り値：** 定義順の可変イテレータ
* **注意：** 通常は値（`v`）のみを更新してください。キー（`k`）を直接書き換えると内部の `string_index` と不整合が生じ、文字列キー検索が正しく動作しなくなります。キー名を変更する場合は [`remove`](#remove) / [`remove_by_key`](#remove_by_key) と [`insert`](#insert) / [`insert_key`](#insert_key) を使用してください。

### keys
[コード例を見る](../../examples/System.Text.Yaml/YamlMapping.md#keys)

```rust
pub fn keys(&self) -> impl Iterator<Item = &YamlValue>
```

定義順で各エントリのキー（`&YamlValue`）を巡回するイテレータを返します。

* **引数：** なし
* **戻り値：** キー参照イテレータ

### values
[コード例を見る](../../examples/System.Text.Yaml/YamlMapping.md#values)

```rust
pub fn values(&self) -> impl Iterator<Item = &YamlValue>
```

定義順で各エントリの値（`&YamlValue`）を巡回するイテレータを返します。

* **引数：** なし
* **戻り値：** 値参照イテレータ

### contains_key
[コード例を見る](../../examples/System.Text.Yaml/YamlMapping.md#contains_key)

```rust
pub fn contains_key(&self, key: &str) -> bool
```

指定した文字列キーが `string_index` に存在するかを $O(1)$ で判定します。非文字列キーの存在確認には [`contains_yaml_key`](#contains_yaml_key) を使用してください。

* **引数：**
  * `key: &str` — 検索する文字列キー
* **戻り値：** 存在すれば `true`、存在しなければ `false`

### get
[コード例を見る](../../examples/System.Text.Yaml/YamlMapping.md#get)

```rust
pub fn get(&self, key: &str) -> Option<&YamlValue>
```

文字列キーに対応する値への不変参照を $O(1)$ で取得します。

* **引数：**
  * `key: &str` — 検索する文字列キー
* **戻り値：** 存在する場合は `Some(&YamlValue)`、存在しない場合は `None`

### try_get
[コード例を見る](../../examples/System.Text.Yaml/YamlMapping.md#try_get)

```rust
pub fn try_get(&self, key: &str) -> YamlResult<&YamlValue>
```

文字列キーに対応する値を `YamlResult` で取得します。`?` 演算子でエラー伝播したい場合に便利です。

* **引数：**
  * `key: &str` — 検索する文字列キー
* **戻り値：** 存在する場合は `Ok(&YamlValue)`
* **エラー：** キー不在時は `YamlErrorKind::KeyNotFound`（`key_path` に指定された `key` を設定、メッセージ：`"指定されたキーがマッピング内に存在しません"`）

### get_mut
[コード例を見る](../../examples/System.Text.Yaml/YamlMapping.md#get_mut)

```rust
pub fn get_mut(&mut self, key: &str) -> Option<&mut YamlValue>
```

文字列キーに対応する値への可変参照を $O(1)$ で取得します。値をインプレースで更新しても挿入位置は変わりません。

* **引数：**
  * `key: &str` — 検索する文字列キー
* **戻り値：** 存在する場合は `Some(&mut YamlValue)`、存在しない場合は `None`

### get_str
[コード例を見る](../../examples/System.Text.Yaml/YamlMapping.md#get_str)

```rust
pub fn get_str(&self, key: &str) -> Option<&str>
```

文字列キーの値を取得し、`YamlValue::String` である場合に `&str` を返します（`self.get(key).and_then(YamlValue::as_str)`）。

* **引数：**
  * `key: &str` — 検索する文字列キー
* **戻り値：** キーが存在し文字列型であれば `Some(&str)`、それ以外は `None`（`Tagged` 値は自動展開されません）

### get_i64
[コード例を見る](../../examples/System.Text.Yaml/YamlMapping.md#get_i64)

```rust
pub fn get_i64(&self, key: &str) -> Option<i64>
```

文字列キーの値を `i64` として取得します（`self.get(key).and_then(YamlValue::as_i64)`）。`YamlValue::Integer(v)` に加え、`i64::MAX` 以下の `YamlValue::UnsignedInteger(v)` も透過変換して返します。

* **引数：**
  * `key: &str` — 検索する文字列キー
* **戻り値：** 変換可能な整数値であれば `Some(i64)`、それ以外（不在・型不一致・`i64::MAX` 超過）は `None`

### get_u64
[コード例を見る](../../examples/System.Text.Yaml/YamlMapping.md#get_u64)

```rust
pub fn get_u64(&self, key: &str) -> Option<u64>
```

文字列キーの値を `u64` として取得します（`self.get(key).and_then(YamlValue::as_u64)`）。`YamlValue::UnsignedInteger(v)` に加え、`0` 以上の `YamlValue::Integer(v)` も透過変換して返します。

* **引数：**
  * `key: &str` — 検索する文字列キー
* **戻り値：** 変換可能な非負整数値であれば `Some(u64)`、それ以外（不在・型不一致・負の整数）は `None`

### get_f64
[コード例を見る](../../examples/System.Text.Yaml/YamlMapping.md#get_f64)

```rust
pub fn get_f64(&self, key: &str) -> Option<f64>
```

文字列キーの値を `f64` として取得します（`self.get(key).and_then(YamlValue::as_f64)`）。`YamlValue::Float` のみを対象とし、整数からの暗黙変換は行いません。

* **引数：**
  * `key: &str` — 検索する文字列キー
* **戻り値：** キーが存在し浮動小数点型であれば `Some(f64)`、それ以外は `None`

### get_bool
[コード例を見る](../../examples/System.Text.Yaml/YamlMapping.md#get_bool)

```rust
pub fn get_bool(&self, key: &str) -> Option<bool>
```

文字列キーの値を `bool` として取得します（`self.get(key).and_then(YamlValue::as_bool)`）。

* **引数：**
  * `key: &str` — 検索する文字列キー
* **戻り値：** キーが存在し真偽値型であれば `Some(bool)`、それ以外は `None`

### get_datetime
[コード例を見る](../../examples/System.Text.Yaml/YamlMapping.md#get_datetime)

```rust
pub fn get_datetime(&self, key: &str) -> Option<&YamlDateTime>
```

文字列キーの値を `YamlDateTime` 参照として取得します（`self.get(key).and_then(YamlValue::as_datetime)`）。日時形式の `String` 値からの自動パースは行いません。

* **引数：**
  * `key: &str` — 検索する文字列キー
* **戻り値：** キーが存在し日時型であれば `Some(&YamlDateTime)`、それ以外は `None`

### get_sequence
[コード例を見る](../../examples/System.Text.Yaml/YamlMapping.md#get_sequence)

```rust
pub fn get_sequence(&self, key: &str) -> Option<&[YamlValue]>
```

文字列キーの値をシーケンスのスライス参照として取得します（`self.get(key).and_then(YamlValue::as_sequence)`）。

* **引数：**
  * `key: &str` — 検索する文字列キー
* **戻り値：** キーが存在しシーケンス型であれば `Some(&[YamlValue])`、それ以外は `None`

### get_mapping
[コード例を見る](../../examples/System.Text.Yaml/YamlMapping.md#get_mapping)

```rust
pub fn get_mapping(&self, key: &str) -> Option<&YamlMapping>
```

文字列キーの値を子 `YamlMapping` の不変参照として取得します（`self.get(key).and_then(YamlValue::as_mapping)`）。

* **引数：**
  * `key: &str` — 検索する文字列キー
* **戻り値：** キーが存在しマッピング型であれば `Some(&YamlMapping)`、それ以外は `None`

### insert
[コード例を見る](../../examples/System.Text.Yaml/YamlMapping.md#insert)

```rust
pub fn insert(
    &mut self,
    key: impl Into<String>,
    value: impl Into<YamlValue>,
) -> Option<YamlValue>
```

文字列キー（`YamlValue::String`）を挿入または上書きします。すでに同一の文字列キーが存在する場合は元の挿入位置を保ったまま値を置き換え、置換前の値を返します。新規キーは末尾へ追加され、`string_index` にも登録されます。

* **引数：**
  * `key: impl Into<String>` — 挿入または更新する文字列キー
  * `value: impl Into<YamlValue>` — 設定する値
* **戻り値：** 既存キーを上書きした場合は `Some(元の値)`、新規挿入の場合は `None`

### remove
[コード例を見る](../../examples/System.Text.Yaml/YamlMapping.md#remove)

```rust
pub fn remove(&mut self, key: &str) -> Option<YamlValue>
```

指定した文字列キーを、残りエントリの定義順を維持したまま削除して元の値を返します。削除位置以降に存在する文字列キーの `string_index` は自動で再計算されます（最悪計算量 $O(n)$）。

* **引数：**
  * `key: &str` — 削除する文字列キー
* **戻り値：** キーが存在した場合は `Some(削除された値)`、存在しない場合は `None`

### contains_yaml_key
[コード例を見る](../../examples/System.Text.Yaml/YamlMapping.md#contains_yaml_key)

```rust
pub fn contains_yaml_key(&self, key: &YamlValue) -> bool
```

任意の `YamlValue` キー（整数・真偽値・シーケンス・マッピング・タグ付き値など）が存在するかを判定します。`YamlValue::String` キーは `string_index` による $O(1)$ 検索、非文字列キーは `structural_eq` による $O(n)$ 探索を行います。

* **引数：**
  * `key: &YamlValue` — 検索する YAML キー
* **戻り値：** 一致するキーが存在すれば `true`、存在しなければ `false`

### get_by_key
[コード例を見る](../../examples/System.Text.Yaml/YamlMapping.md#get_by_key)

```rust
pub fn get_by_key(&self, key: &YamlValue) -> Option<&YamlValue>
```

任意の `YamlValue` キーに対応する値への不変参照を取得します。`String` キーは $O(1)$、非文字列キーは `structural_eq` による $O(n)$ 探索です（例：非負整数では `Integer(1)` と `UnsignedInteger(1)` が一致し、`Float(NaN)` 同士も一致）。

* **引数：**
  * `key: &YamlValue` — 検索する YAML キー
* **戻り値：** 一致するキーが存在する場合は `Some(&YamlValue)`、存在しない場合は `None`

### get_by_key_mut
[コード例を見る](../../examples/System.Text.Yaml/YamlMapping.md#get_by_key_mut)

```rust
pub fn get_by_key_mut(&mut self, key: &YamlValue) -> Option<&mut YamlValue>
```

任意の `YamlValue` キーに対応する値への可変参照を取得します。検索基準は [`get_by_key`](#get_by_key) と同一です。

* **引数：**
  * `key: &YamlValue` — 検索する YAML キー
* **戻り値：** 一致するキーが存在する場合は `Some(&mut YamlValue)`、存在しない場合は `None`

### insert_key
[コード例を見る](../../examples/System.Text.Yaml/YamlMapping.md#insert_key)

```rust
pub fn insert_key(&mut self, key: YamlValue, value: YamlValue) -> Option<YamlValue>
```

任意の `YamlValue` キーを挿入または上書きします。すでに `structural_eq`（`String` キーは `string_index`）で一致するキーが存在する場合は、**元のキーインスタンスおよび挿入位置を維持したまま**値のみを置き換え、古い値を返します。新規キーは末尾へ追加され、`YamlValue::String` であれば `string_index` にも登録されます。

* **引数：**
  * `key: YamlValue` — 挿入または更新する任意 YAML キー
  * `value: YamlValue` — 設定する値
* **戻り値：** 既存キーを上書きした場合は `Some(元の値)`、新規挿入の場合は `None`

### remove_by_key
[コード例を見る](../../examples/System.Text.Yaml/YamlMapping.md#remove_by_key)

```rust
pub fn remove_by_key(&mut self, key: &YamlValue) -> Option<YamlValue>
```

任意の `YamlValue` キーを、残りエントリの定義順を維持したまま削除して元の値を返します。削除されたキーが `YamlValue::String` の場合は `string_index` からも取り除き、削除位置以降のインデックスを再計算します（最悪計算量 $O(n)$）。

* **引数：**
  * `key: &YamlValue` — 削除する任意 YAML キー
* **戻り値：** 一致するキーが存在した場合は `Some(削除された値)`、存在しない場合は `None`

### get_at
[コード例を見る](../../examples/System.Text.Yaml/YamlMapping.md#get_at)

```rust
pub fn get_at(&self, index: usize) -> Option<(&YamlValue, &YamlValue)>
```

定義順の 0 始まりインデックスから `(key, value)` の不変参照ペアを境界安全に取得します。

* **引数：**
  * `index: usize` — 0 始まりの定義順インデックス
* **戻り値：** 範囲内であれば `Some((&YamlValue, &YamlValue))`、範囲外であれば `None`

### structural_eq
[コード例を見る](../../examples/System.Text.Yaml/YamlMapping.md#structural_eq)

```rust
pub fn structural_eq(&self, other: &Self) -> bool
```

キーの定義順に依存しない構造的等価比較を行います。エントリ数が一致し、`self` の各 `(k, v)` に対して `other.get_by_key(k)` が存在し、かつ `v.structural_eq(ov)` が成り立つ場合に `true` を返します。

* **引数：**
  * `other: &Self` — 比較対象のマッピング
* **戻り値：** 構造的に等価であれば `true`、そうでなければ `false`
* **補足：** `PartialEq`（`==`）と異なり、`Float(NaN)` 同士・`+0.0` と `-0.0`・非負の `Integer(i)` と `UnsignedInteger(u)` を等価と判定します。

### exact_order_eq
[コード例を見る](../../examples/System.Text.Yaml/YamlMapping.md#exact_order_eq)

```rust
pub fn exact_order_eq(&self, other: &Self) -> bool
```

キーの定義順序も含めた完全一致比較を行います。エントリ数が一致し、先頭から各位置の `(lk, lv)` と `(rk, rv)` がすべて `lk.structural_eq(rk) && lv.structural_eq(rv)` を満たす場合に `true` を返します。

* **引数：**
  * `other: &Self` — 比較対象のマッピング
* **戻り値：** 定義順を含めて構造的に一致すれば `true`、そうでなければ `false`

### get_path
[コード例を見る](../../examples/System.Text.Yaml/YamlMapping.md#get_path)

```rust
pub fn get_path(&self, path: &str) -> Option<&YamlValue>
```

ドット区切り・クォート・エスケープ・配列インデックスに対応したパスで値を探索し、不変参照を返します。先頭セグメントは文字列キーとして `self` から検索されます。

* **引数：**
  * `path: &str` — 探索パス（詳細は[パス構文仕様](#パス構文仕様)を参照）
* **戻り値：** 対象ノードが存在すれば `Some(&YamlValue)`、パス構文不正・キー不在・添字範囲外・スカラー途中到達時はすべて `None`

### get_path_mut
[コード例を見る](../../examples/System.Text.Yaml/YamlMapping.md#get_path_mut)

```rust
pub fn get_path_mut(&mut self, path: &str) -> Option<&mut YamlValue>
```

ドット＋配列インデックスパスで値を探索し、可変参照を返します。パス構文や失敗時の挙動は [`get_path`](#get_path) と同じです。

* **引数：**
  * `path: &str` — 探索パス
* **戻り値：** 対象ノードが存在すれば `Some(&mut YamlValue)`、パス不正または未到達時は `None`

### get_path_segments
[コード例を見る](../../examples/System.Text.Yaml/YamlMapping.md#get_path_segments)

```rust
pub fn get_path_segments(&self, segments: &[&str]) -> Option<&YamlValue>
```

パース済みの明示セグメントスライスで値を探索します。ドット・引用符・バックスラッシュを含むキーをエスケープなしで安全に指定できます。

* **引数：**
  * `segments: &[&str]` — 各階層を表すセグメント列（空スライス `&[]` の場合は `None`）
* **戻り値：** 対象ノードが存在すれば `Some(&YamlValue)`、空スライス・キー不在・添字範囲外・非コレクション到達時は `None`

### get_path_str
[コード例を見る](../../examples/System.Text.Yaml/YamlMapping.md#get_path_str)

```rust
pub fn get_path_str(&self, path: &str) -> Option<&str>
```

[`get_path`](#get_path) で取得した値を `YamlValue::as_str` で `&str` として返します。

* **引数：**
  * `path: &str` — 探索パス
* **戻り値：** 対象が `YamlValue::String` であれば `Some(&str)`、それ以外は `None`

### get_path_i64
[コード例を見る](../../examples/System.Text.Yaml/YamlMapping.md#get_path_i64)

```rust
pub fn get_path_i64(&self, path: &str) -> Option<i64>
```

[`get_path`](#get_path) で取得した値を `YamlValue::as_i64` で `i64` として返します（`i64::MAX` 以下の `UnsignedInteger` も透過変換）。

* **引数：**
  * `path: &str` — 探索パス
* **戻り値：** 変換可能な整数であれば `Some(i64)`、それ以外は `None`

### get_path_u64
[コード例を見る](../../examples/System.Text.Yaml/YamlMapping.md#get_path_u64)

```rust
pub fn get_path_u64(&self, path: &str) -> Option<u64>
```

[`get_path`](#get_path) で取得した値を `YamlValue::as_u64` で `u64` として返します（非負の `Integer` も透過変換）。

* **引数：**
  * `path: &str` — 探索パス
* **戻り値：** 変換可能な非負整数であれば `Some(u64)`、それ以外は `None`

### get_path_f64
[コード例を見る](../../examples/System.Text.Yaml/YamlMapping.md#get_path_f64)

```rust
pub fn get_path_f64(&self, path: &str) -> Option<f64>
```

[`get_path`](#get_path) で取得した値を `YamlValue::as_f64` で `f64` として返します（整数からの暗黙変換なし）。

* **引数：**
  * `path: &str` — 探索パス
* **戻り値：** 対象が `YamlValue::Float` であれば `Some(f64)`、それ以外は `None`

### get_path_bool
[コード例を見る](../../examples/System.Text.Yaml/YamlMapping.md#get_path_bool)

```rust
pub fn get_path_bool(&self, path: &str) -> Option<bool>
```

[`get_path`](#get_path) で取得した値を `YamlValue::as_bool` で `bool` として返します。

* **引数：**
  * `path: &str` — 探索パス
* **戻り値：** 対象が `YamlValue::Boolean` であれば `Some(bool)`、それ以外は `None`

### get_path_datetime
[コード例を見る](../../examples/System.Text.Yaml/YamlMapping.md#get_path_datetime)

```rust
pub fn get_path_datetime(&self, path: &str) -> Option<&YamlDateTime>
```

[`get_path`](#get_path) で取得した値を `YamlValue::as_datetime` で `&YamlDateTime` として返します。

* **引数：**
  * `path: &str` — 探索パス
* **戻り値：** 対象が `YamlValue::DateTime` であれば `Some(&YamlDateTime)`、それ以外は `None`

### get_path_sequence
[コード例を見る](../../examples/System.Text.Yaml/YamlMapping.md#get_path_sequence)

```rust
pub fn get_path_sequence(&self, path: &str) -> Option<&[YamlValue]>
```

[`get_path`](#get_path) で取得した値を `YamlValue::as_sequence` で `&[YamlValue]` として返します。

* **引数：**
  * `path: &str` — 探索パス
* **戻り値：** 対象が `YamlValue::Sequence` であれば `Some(&[YamlValue])`、それ以外は `None`

### get_path_mapping
[コード例を見る](../../examples/System.Text.Yaml/YamlMapping.md#get_path_mapping)

```rust
pub fn get_path_mapping(&self, path: &str) -> Option<&YamlMapping>
```

[`get_path`](#get_path) で取得した値を `YamlValue::as_mapping` で `&YamlMapping` として返します。

* **引数：**
  * `path: &str` — 探索パス
* **戻り値：** 対象が `YamlValue::Mapping` であれば `Some(&YamlMapping)`、それ以外は `None`

### set_path
[コード例を見る](../../examples/System.Text.Yaml/YamlMapping.md#set_path)

```rust
pub fn set_path(&mut self, path: &str, value: impl Into<YamlValue>) -> YamlResult<()>
```

パスで指定された位置へ値を設定します。単一セグメントの場合は `self` に対して直接 [`insert`](#insert) を行います。複数セグメントの場合は途中に存在しないマッピングキーを空の `YamlMapping` として自動生成して辿ります（シーケンスの自動拡張は行いません）。

* **引数：**
  * `path: &str` — 設定先のパス
  * `value: impl Into<YamlValue>` — 設定する値
* **戻り値：** 成功時は `Ok(())`（上書き前の値は返しません）
* **エラー：**
  * `YamlErrorKind::InvalidPath` — パス構文が不正、またはシーケンス到達時のセグメントが非負整数インデックスでない場合
  * `YamlErrorKind::KeyNotFound` — シーケンスのインデックスが範囲外の場合
  * `YamlErrorKind::TypeMismatch` — 途中または末尾のノードがスカラー値・`Null`・`DateTime`・`Tagged` など非コレクション型の場合
* **注意：** 途中の未定義マッピングを自動生成した後に後段セグメントでエラーが発生した場合、生成済みの空マッピングはロールバックされません。

### remove_path
[コード例を見る](../../examples/System.Text.Yaml/YamlMapping.md#remove_path)

```rust
pub fn remove_path(&mut self, path: &str) -> YamlResult<Option<YamlValue>>
```

パスで指定されたマッピングキーまたはシーケンス要素を削除し、削除した値を返します。マッピング・シーケンスのどちらでも削除後の順序は維持されます。

* **引数：**
  * `path: &str` — 削除対象のパス
* **戻り値：**
  * パスが有効で対象が存在した場合：`Ok(Some(削除された値))`
  * パスが有効で途中・末尾キー不在、シーケンス添字不正/範囲外、または非コレクション到達の場合：`Ok(None)`
* **エラー：**
  * `YamlErrorKind::InvalidPath` — パス構文が不正な場合のみ返します
