[仕様トップ](../index.md) > [System.Text.Json](./index.md) > JsonObject ｜ [このクラスのコード例一覧へ](../../examples/System.Text.Json/JsonObject.md)

# JsonObject

挿入順序を保持する JSON オブジェクト（プロパティ名と [`JsonValue`](./JsonValue.md) の順序付きマップ）を表す構造体です。シリアライズ時およびイテレーション時にプロパティの追加順序が維持され、既存キーへの再挿入でも元の挿入位置を保ったまま値のみを更新します。

* **名前空間：** `dotrs::System::Text::Json`（`dotrs::prelude::JsonObject` でも再公開）
* **対応する .NET 11 型：** `System.Text.Json.Nodes.JsonObject`
* **必要な Cargo Feature：** `json`（デフォルト有効）
* **導出トレイト：** `Clone`, `Debug`, `Default`

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点**
> * **挿入順序の厳格な保持と更新位置の固定：** 内部では `Vec<(String, JsonValue)>` としてエントリを保持します。既存キーへ `insert` で上書きしても末尾へ移動せず元の位置を維持し、`remove` 時も残りのプロパティ順序を保ちます。
> * **パニックしない `Index<&str>` と `get` 系メソッド：** `obj["missing"]` は .NET のように `null` 参照や例外を返さず、静的参照 **`&JsonValue::Null`** を返すため安全にチェーンアクセスできます。存在有無を区別したい場合は `Option` を返す `get` / `contains_key` を使用します。
> * **ASCII 大文字小文字を区別しない検索（`get_ignore_case`）：** ロケール非依存の `eq_ignore_ascii_case` による検索メソッドを標準搭載しています。
> * **順序非依存の等価比較（`PartialEq`）：** `==` 演算子はプロパティ数および各キーと値の一致を検証するため、挿入順序が異なっていてもキー・値ペアの集合が同一であれば `true` となります。
> * **親ノード参照・所有権モデルの簡素化：** .NET の `JsonNode.Parent` に相当する循環参照はなく、`From<JsonObject> for JsonValue` や `JsonValue::as_object` / `as_object_mut` 経由で値型として扱います。

## メソッド・演算子一覧

| メソッド / 演算子 | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `new` | `new JsonObject()` | `Self` | 空の `JsonObject` を生成します（`const fn`） | [例](../../examples/System.Text.Json/JsonObject.md#new) |
| `with_capacity` | 独自拡張 | `Self` | 指定容量で初期確保した空の `JsonObject` を生成します | [例](../../examples/System.Text.Json/JsonObject.md#with_capacity) |
| `len` | `JsonObject.Count` | `usize` | 登録されているプロパティ数を返します | [例](../../examples/System.Text.Json/JsonObject.md#len) |
| `count` | `JsonObject.Count` | `usize` | 登録されているプロパティ数を返します（`len` の別名） | [例](../../examples/System.Text.Json/JsonObject.md#count) |
| `is_empty` | `Count == 0` | `bool` | プロパティが 1 件も存在しないかを判定します | [例](../../examples/System.Text.Json/JsonObject.md#is_empty) |
| `clear` | `JsonObject.Clear()` | `()` | すべてのプロパティを削除します | [例](../../examples/System.Text.Json/JsonObject.md#clear) |
| `insert` | `JsonObject.Add` / インデクサ代入 | `Option<JsonValue>` | プロパティを追加または既存位置で上書きします | [例](../../examples/System.Text.Json/JsonObject.md#insert) |
| `get` | `JsonObject.TryGetPropertyValue` | `Option<&JsonValue>` | キーに一致する値への不変参照を取得します | [例](../../examples/System.Text.Json/JsonObject.md#get) |
| `get_ignore_case` | 独自拡張 | `Option<&JsonValue>` | ASCII 大文字小文字を区別せず値への参照を取得します | [例](../../examples/System.Text.Json/JsonObject.md#get_ignore_case) |
| `get_mut` | `JsonObject[key]`（可変） | `Option<&mut JsonValue>` | キーに一致する値への可変参照を取得します | [例](../../examples/System.Text.Json/JsonObject.md#get_mut) |
| `contains_key` | `JsonObject.ContainsKey` | `bool` | 指定キーのプロパティが存在するかを判定します | [例](../../examples/System.Text.Json/JsonObject.md#contains_key) |
| `remove` | `JsonObject.Remove` | `Option<JsonValue>` | 指定キーのプロパティを削除して元の値を返します | [例](../../examples/System.Text.Json/JsonObject.md#remove) |
| `iter` | `GetEnumerator()` | `slice::Iter<'_, (String, JsonValue)>` | 挿入順でキー・値ペアを走査する不変イテレータを返します | [例](../../examples/System.Text.Json/JsonObject.md#iter) |
| `iter_mut` | 独自拡張 | `slice::IterMut<'_, (String, JsonValue)>` | 挿入順で値を書き換え可能な可変イテレータを返します | [例](../../examples/System.Text.Json/JsonObject.md#iter_mut) |
| `Index<&str>` (`obj["k"]`) | `JsonObject[string]` | `&JsonValue` | キー不在時はパニックせず `&JsonValue::Null` を返します | [例](../../examples/System.Text.Json/JsonObject.md#index_str) |

## メソッド詳細

### new
[コード例を見る](../../examples/System.Text.Json/JsonObject.md#new)

```rust
pub const fn new() -> Self
```

空の `JsonObject` を生成します。`const` コンテキストで呼び出せ、初期状態ではヒープ確保を行いません。

* **引数：** なし
* **戻り値：** プロパティ数 `0` の `JsonObject`

### with_capacity
[コード例を見る](../../examples/System.Text.Json/JsonObject.md#with_capacity)

```rust
pub fn with_capacity(capacity: usize) -> Self
```

あらかじめ `capacity` 件分の領域を確保した空の `JsonObject` を生成します。プロパティ数が事前に分かっている場合の再確保を抑制できます。

* **引数：**
  * `capacity: usize` — 事前確保するプロパティ数
* **戻り値：** 指定容量を持つ空の `JsonObject`

### len
[コード例を見る](../../examples/System.Text.Json/JsonObject.md#len)

```rust
pub fn len(&self) -> usize
```

現在登録されているプロパティの総数を返します。

* **引数：** なし
* **戻り値：** プロパティ数

### count
[コード例を見る](../../examples/System.Text.Json/JsonObject.md#count)

```rust
pub fn count(&self) -> usize
```

現在登録されているプロパティの総数を返します。.NET の `Count` プロパティに親和性のある [`len`](#len) の別名メソッドです。

* **引数：** なし
* **戻り値：** プロパティ数

### is_empty
[コード例を見る](../../examples/System.Text.Json/JsonObject.md#is_empty)

```rust
pub fn is_empty(&self) -> bool
```

オブジェクトにプロパティが 1 件も登録されていないかを判定します。

* **引数：** なし
* **戻り値：** 空であれば `true`、1 件以上含まれていれば `false`

### clear
[コード例を見る](../../examples/System.Text.Json/JsonObject.md#clear)

```rust
pub fn clear(&mut self)
```

登録されているすべてのプロパティを削除して空の状態に戻します。確保済みの内部バッファ容量は維持されます。

* **引数：** なし
* **戻り値：** なし

### insert
[コード例を見る](../../examples/System.Text.Json/JsonObject.md#insert)

```rust
pub fn insert(
    &mut self,
    key: impl Into<String>,
    value: impl Into<JsonValue>,
) -> Option<JsonValue>
```

プロパティを追加または上書きします。`key` および `value` には `Into<String>`・`Into<JsonValue>` を実装する任意の型（`&str`, `i32`, `bool`, `JsonValue` 等）を直接渡せます。

* **引数：**
  * `key: impl Into<String>` — 追加または更新するプロパティ名
  * `value: impl Into<JsonValue>` — 設定する値
* **戻り値：** 既存キーを上書きした場合は古い値を格納した `Some(old_value)`、新規追加の場合は `None`
* **境界挙動：** 既存キーがすでに存在する場合、挿入順序は変更せずその位置の値だけを置換します

### get
[コード例を見る](../../examples/System.Text.Json/JsonObject.md#get)

```rust
pub fn get(&self, key: &str) -> Option<&JsonValue>
```

指定したキー `key` に完全一致（大文字小文字区別あり）するプロパティの値への不変参照を返します。

* **引数：**
  * `key: &str` — 検索するプロパティ名
* **戻り値：** 一致するキーが存在すれば `Some(&JsonValue)`、存在しなければ `None`

### get_ignore_case
[コード例を見る](../../examples/System.Text.Json/JsonObject.md#get_ignore_case)

```rust
pub fn get_ignore_case(&self, key: &str) -> Option<&JsonValue>
```

ASCII 大文字小文字を区別せず（`eq_ignore_ascii_case`）、先頭から順に最初に見つかったキーの値への不変参照を返します。

* **引数：**
  * `key: &str` — 検索するプロパティ名
* **戻り値：** ASCII 大文字小文字無視で一致するキーが存在すれば `Some(&JsonValue)`、存在しなければ `None`

### get_mut
[コード例を見る](../../examples/System.Text.Json/JsonObject.md#get_mut)

```rust
pub fn get_mut(&mut self, key: &str) -> Option<&mut JsonValue>
```

指定したキー `key` に完全一致するプロパティの値への可変参照を返します。既存の値を直接変更したい場合に使用します。

* **引数：**
  * `key: &str` — 検索するプロパティ名
* **戻り値：** 一致するキーが存在すれば `Some(&mut JsonValue)`、存在しなければ `None`

### contains_key
[コード例を見る](../../examples/System.Text.Json/JsonObject.md#contains_key)

```rust
pub fn contains_key(&self, key: &str) -> bool
```

指定したキー `key` がオブジェクトに存在するか（値が `JsonValue::Null` のキーも含む）を判定します。

* **引数：**
  * `key: &str` — 判定対象のプロパティ名
* **戻り値：** キーが存在すれば `true`、存在しなければ `false`

### remove
[コード例を見る](../../examples/System.Text.Json/JsonObject.md#remove)

```rust
pub fn remove(&mut self, key: &str) -> Option<JsonValue>
```

指定したキー `key` のプロパティを削除し、その値を所有権付きで返します。残りのプロパティの挿入順序は維持されます。

* **引数：**
  * `key: &str` — 削除するプロパティ名
* **戻り値：** 削除された値 `Some(JsonValue)`。キーが存在しなかった場合は `None`

### iter
[コード例を見る](../../examples/System.Text.Json/JsonObject.md#iter)

```rust
pub fn iter(&self) -> core::slice::Iter<'_, (String, JsonValue)>
```

プロパティを挿入順に走査する不変イテレータを返します。

* **引数：** なし
* **戻り値：** `&(String, JsonValue)` を順に生成するイテレータ

### iter_mut
[コード例を見る](../../examples/System.Text.Json/JsonObject.md#iter_mut)

```rust
pub fn iter_mut(&mut self) -> core::slice::IterMut<'_, (String, JsonValue)>
```

プロパティを挿入順に走査する可変イテレータを返します。

* **引数：** なし
* **戻り値：** `&mut (String, JsonValue)` を順に生成するイテレータ

### index_str
[コード例を見る](../../examples/System.Text.Json/JsonObject.md#index_str)

```rust
impl Index<&str> for JsonObject {
    type Output = JsonValue;
    fn index(&self, key: &str) -> &Self::Output
}
```

`obj["key"]` 構文でプロパティ値を参照します。指定キーが存在しない場合でもパニックせず、静的参照 `&JsonValue::Null` を返します。

* **引数：**
  * `key: &str` — 参照するプロパティ名
* **戻り値：** 存在する場合はその値への参照、存在しない場合は `&JsonValue::Null`

## トレイト実装

* **`Clone`, `Debug`, `Default`（空の `JsonObject`）**
* **`PartialEq`：** キーの挿入順序にかかわらず、プロパティ数とすべてのキー・値ペアが一致するかを比較します。
* **`core::ops::Index<&str>`：** キー不在時は `&JsonValue::Null` を返します（Panic-Free）。
* **`IntoIterator`（`&JsonObject` および `JsonObject`）：** `for (k, v) in &obj` および所有権移動を伴う `for (k, v) in obj` をサポートします。
* **[`JsonSerialize`](./types/JsonTraits.md) / [`JsonDeserialize`](./types/JsonTraits.md)：** 挿入順序を保った JSON オブジェクトとして直列化・復元します（[`JsonOptions::ignore_null_fields`](./types/JsonOptions.md) が有効な場合、`is_json_null()` な値を持つプロパティは書き出されません）。
* **`From<JsonObject> for JsonValue`：** `JsonValue::Object(obj)` へ変換します。
