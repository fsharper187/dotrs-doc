[仕様トップ](../index.md) > [System.Collections](./index.md) > OrderedDictionary ｜ [このクラスのコード例一覧へ](../../examples/System.Collections/OrderedDictionary.md)

# OrderedDictionary

挿入順序を密配列（`Vec`）で保持しつつ、オープンアドレス法のハッシュ索引（制御バイト＋三角数プロービング＋SipHash-1-3）によって $O(1)$ キー検索と $O(1)$ インデックス参照を両立する順序付き辞書 `OrderedDictionary<K, V>` です。

* **名前空間：** `dotrs::System::Collections`（`dotrs::prelude::OrderedDictionary` でも再公開）
* **対応する .NET 11 型：** `System.Collections.Generic.OrderedDictionary<TKey, TValue>`
* **必要な Cargo Feature：** なし（常時有効）
* **関連型：**
  * イテレータ：[`OrderedIter` / `OrderedIterMut` / `OrderedIntoIter` / `OrderedKeys` / `OrderedValues`](./types/OrderedDictionaryIterators.md)
  * 順序不要の高速辞書：[`Dictionary`](./Dictionary.md)
  * エラー型：[`IoResult` / `IoErrorKind`](../System.IO/types/IoError.md)

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点**
> * **`Index`（`dict["key"]` / `dict[index]`）の廃止：** パニック要因排除のため `core::ops::Index` は実装していません。キー検索には [`get`](#get) / [`try_get`](#try_get) / [`get_or`](#get_or)、位置指定参照には [`get_at`](#get_at) / [`get_at_mut`](#get_at_mut) を使用します。
> * **挿入位置指定・エラー分類の型安全化：** .NET の `Insert(int index, TKey key, TValue value)` に相当する [`try_insert_at`](#try_insert_at) は、`index` 範囲外で `IoErrorKind::InvalidInput`、別位置でのキー重複で `IoErrorKind::AlreadyExists` を返します（同一位置に既存キーがある場合は値を置換して `Ok(Some(古い値))` を返します）。
> * **$O(1)$ 高速削除 `swap_remove` の追加：** 順序を維持して削除する [`remove`](#remove) / [`remove_at`](#remove_at) に加え、順序維持不要時に末尾要素と入れ替えて $O(1)$ で削除できる [`swap_remove`](#swap_remove) を提供しています。
> * **同値比較（`PartialEq`）の順序感度：** [`Dictionary`](./Dictionary.md) と異なり、`OrderedDictionary` の `==` 比較は要素数だけでなく**挿入順序の一致**も判定します。
> * **`Borrow<Q>` によるゼロ確保検索：** `get` / `try_get` / `get_or` / `get_mut` / `get_full` / `index_of` / `contains_key` / `remove` / `swap_remove` は、`OrderedDictionary<String, V>` に対して `&str` でヒープ確保なしに検索・削除できます。

## 実装トレイト一覧

| トレイト | 型制約 | 動作概要 |
| :--- | :--- | :--- |
| `Default` | なし | `OrderedDictionary::new()` と等価な空辞書を生成 |
| `Clone` | `K: Clone, V: Clone` | 要素配列・ハッシュ索引・シードを含めて複製 |
| `PartialEq` | `K: Eq + Hash, V: PartialEq` | 要素数および先頭からの全 `(K, V)` ペア列が順序を含めて等しい場合に `true` |
| `Eq` | `K: Eq + Hash, V: Eq` | 同値関係のマーカー実装 |
| `fmt::Debug` | `K: fmt::Debug, V: fmt::Debug` | 挿入順の `{k: v, ...}` 形式マップ出力 |
| `FromIterator<(K, V)>` | `K: Eq + Hash` | `.collect()` による順序保持辞書の構築 |
| `Extend<(K, V)>` | `K: Eq + Hash` | イテレータからの一括挿入・上書き |
| `IntoIterator` | `&'a Self` / `&'a mut Self` / `Self` | それぞれ `OrderedIter` / `OrderedIterMut` / `OrderedIntoIter` による挿入順巡回 |

## メソッド一覧

### 生成・容量・基本情報

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `new` | `new OrderedDictionary<TKey, TValue>()` | `Self` | 空の順序付き辞書を生成します（初期ヒープ確保なし） | [例](../../examples/System.Collections/OrderedDictionary.md#new) |
| `with_capacity` | `new OrderedDictionary<TKey, TValue>(int)` | `Self` | 指定要素数を再確保なしで格納できる容量で生成します | [例](../../examples/System.Collections/OrderedDictionary.md#with_capacity) |
| `count` | `Count` | `usize` | 格納されている要素数を返します | [例](../../examples/System.Collections/OrderedDictionary.md#count) |
| `len` | `Count`（Rust 慣習名） | `usize` | 格納されている要素数を返します | [例](../../examples/System.Collections/OrderedDictionary.md#len) |
| `is_empty` | 独自拡張 | `bool` | 要素数が `0` かどうかを判定します | [例](../../examples/System.Collections/OrderedDictionary.md#is_empty) |
| `capacity` | `Capacity` | `usize` | 再確保なしで保持可能な要素数の目安を返します | [例](../../examples/System.Collections/OrderedDictionary.md#capacity) |
| `clear` | `Clear()` | `()` | 確保済みバッファを維持したまま全要素を削除します | [例](../../examples/System.Collections/OrderedDictionary.md#clear) |
| `reserve` | `EnsureCapacity(int)` | `()` | 追加で `additional` 要素を格納できる容量を事前確保します | [例](../../examples/System.Collections/OrderedDictionary.md#reserve) |
| `shrink_to_fit` | `TrimExcess()` | `()` | 現在の要素数に合わせて内部バッファを最小容量へ縮小します | [例](../../examples/System.Collections/OrderedDictionary.md#shrink_to_fit) |
| `retain` | 独自拡張 | `()` | 挿入順序を維持したまま述語 `f` が `true` の要素を残します | [例](../../examples/System.Collections/OrderedDictionary.md#retain) |

### イテレータ取得・インデックス参照

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `get_at` | `GetAt(int)` | `Option<(&K, &V)>` | 指定インデックス位置のキーと値の参照を返します | [例](../../examples/System.Collections/OrderedDictionary.md#get_at) |
| `get_at_mut` | `SetAt(int, TValue)` 相当 | `Option<(&K, &mut V)>` | 指定インデックス位置のキー参照と値の可変参照を返します | [例](../../examples/System.Collections/OrderedDictionary.md#get_at_mut) |
| `iter` | `GetEnumerator()` | [`OrderedIter<'_, K, V>`](./types/OrderedDictionaryIterators.md) | 挿入順序で `(&K, &V)` を巡回するイテレータを返します | [例](../../examples/System.Collections/OrderedDictionary.md#iter) |
| `iter_mut` | 独自拡張 | [`OrderedIterMut<'_, K, V>`](./types/OrderedDictionaryIterators.md) | 挿入順序で `(&K, &mut V)` を巡回するイテレータを返します | [例](../../examples/System.Collections/OrderedDictionary.md#iter_mut) |
| `keys` | `Keys` | [`OrderedKeys<'_, K, V>`](./types/OrderedDictionaryIterators.md) | 挿入順序ですべてのキー `&K` を巡回するイテレータを返します | [例](../../examples/System.Collections/OrderedDictionary.md#keys) |
| `values` | `Values` | [`OrderedValues<'_, K, V>`](./types/OrderedDictionaryIterators.md) | 挿入順序ですべての値 `&V` を巡回するイテレータを返します | [例](../../examples/System.Collections/OrderedDictionary.md#values) |

### 要素の挿入・検索・更新・削除 (`K: Eq + Hash`)

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `insert` | `this[key] = value` | `Option<V>` | 既存時は順序を維持して値を上書き、新規時は末尾へ追加します | [例](../../examples/System.Collections/OrderedDictionary.md#insert) |
| `try_add` | `TryAdd(key, value)` | `bool` | 未登録時のみ末尾へ追加して `true` を返します | [例](../../examples/System.Collections/OrderedDictionary.md#try_add) |
| `get_or_add` | 独自拡張 | `&mut V` | 既存時はその可変参照、不在時は末尾へ追加して可変参照を返します | [例](../../examples/System.Collections/OrderedDictionary.md#get_or_add) |
| `get` | `TryGetValue(key, out value)` | `Option<&V>` | キーに対応する値の参照を `Option` で返します | [例](../../examples/System.Collections/OrderedDictionary.md#get) |
| `try_get` | `this[key]`（例外の代替） | [`IoResult<&V>`](../System.IO/types/IoError.md) | 値の参照を返し、不在時は `IoErrorKind::NotFound` を返します | [例](../../examples/System.Collections/OrderedDictionary.md#try_get) |
| `get_or` | `GetValueOrDefault` 相当 | `&'a V` | キーが存在すればその参照、不在なら `default` 参照を返します | [例](../../examples/System.Collections/OrderedDictionary.md#get_or) |
| `get_mut` | 独自拡張 | `Option<&mut V>` | キーに対応する値の可変参照を返します | [例](../../examples/System.Collections/OrderedDictionary.md#get_mut) |
| `get_full` | 独自拡張 | `Option<(usize, &K, &V)>` | キーに対応する `(インデックス, キー参照, 値参照)` を返します | [例](../../examples/System.Collections/OrderedDictionary.md#get_full) |
| `index_of` | `IndexOf(key)` | `Option<usize>` | 指定キーの現在の 0 始まりインデックスを返します | [例](../../examples/System.Collections/OrderedDictionary.md#index_of) |
| `contains_key` | `ContainsKey(key)` | `bool` | 指定キーが含まれているかを判定します | [例](../../examples/System.Collections/OrderedDictionary.md#contains_key) |
| `try_insert_at` | `Insert(int, key, value)` | [`IoResult<Option<V>>`](../System.IO/types/IoError.md) | 指定インデックス位置へ挿入、または同一位置の既存キー値を置換します | [例](../../examples/System.Collections/OrderedDictionary.md#try_insert_at) |
| `remove` | `Remove(key)` | `Option<V>` | 挿入順序を維持したままキーを削除し、値を返します | [例](../../examples/System.Collections/OrderedDictionary.md#remove) |
| `swap_remove` | 独自拡張 | `Option<V>` | 末尾要素と入れ替えて $O(1)$ で削除し、値を返します | [例](../../examples/System.Collections/OrderedDictionary.md#swap_remove) |
| `remove_at` | `RemoveAt(int)` | `Option<(K, V)>` | 指定インデックスの要素を挿入順序を維持して削除し返します | [例](../../examples/System.Collections/OrderedDictionary.md#remove_at) |

## メソッド詳細

### new
[コード例を見る](../../examples/System.Collections/OrderedDictionary.md#new)

```rust
pub fn new() -> Self
```

空の `OrderedDictionary<K, V>` を生成します。最初の要素追加までヒープメモリを確保しません。

* **引数：** なし
* **戻り値：** 空の `OrderedDictionary<K, V>`（`capacity() == 0`）

### with_capacity
[コード例を見る](../../examples/System.Collections/OrderedDictionary.md#with_capacity)

```rust
pub fn with_capacity(capacity: usize) -> Self
```

指定した要素数 `capacity` を再確保なしで格納できるよう、エントリ配列とハッシュ索引テーブルを事前確保して生成します。

* **引数：**
  * `capacity: usize` — 事前確保する要素数
* **戻り値：** 指定容量を持つ `OrderedDictionary<K, V>`
* **境界挙動：** `capacity == 0` の場合は `OrderedDictionary::new()` と同じくヒープ確保を行いません

### count
[コード例を見る](../../examples/System.Collections/OrderedDictionary.md#count)

```rust
pub fn count(&self) -> usize
```

現在格納されている要素数（.NET の `Count` プロパティ相当）を返します。

* **引数：** なし
* **戻り値：** 格納要素数

### len
[コード例を見る](../../examples/System.Collections/OrderedDictionary.md#len)

```rust
pub fn len(&self) -> usize
```

現在格納されている要素数を返します（`count()` と同一値）。

* **引数：** なし
* **戻り値：** 格納要素数

### is_empty
[コード例を見る](../../examples/System.Collections/OrderedDictionary.md#is_empty)

```rust
pub fn is_empty(&self) -> bool
```

辞書が空かどうかを判定します。

* **引数：** なし
* **戻り値：** 要素数が `0` なら `true`、それ以外は `false`

### capacity
[コード例を見る](../../examples/System.Collections/OrderedDictionary.md#capacity)

```rust
pub fn capacity(&self) -> usize
```

現在の内部エントリ配列とハッシュ索引テーブルの双方から算出される、再確保なしで保持可能な要素数の目安（`max_load(ctrl.len()).min(entries.capacity())`）を返します。

* **引数：** なし
* **戻り値：** 保持可能な要素数の目安（未確保時は `0`）

### clear
[コード例を見る](../../examples/System.Collections/OrderedDictionary.md#clear)

```rust
pub fn clear(&mut self)
```

確保済みのバッファを維持したまま、全要素とハッシュ索引をクリアします。

* **引数：** なし
* **戻り値：** なし

### get_at
[コード例を見る](../../examples/System.Collections/OrderedDictionary.md#get_at)

```rust
pub fn get_at(&self, index: usize) -> Option<(&K, &V)>
```

現在の挿入順における 0 始まりのインデックス `index` の要素を $O(1)$ で参照します。

* **引数：**
  * `index: usize` — 取得したい位置のインデックス
* **戻り値：** 範囲内であれば `Some((&K, &V))`、範囲外（`index >= self.len()`）の場合は `None`

### get_at_mut
[コード例を見る](../../examples/System.Collections/OrderedDictionary.md#get_at_mut)

```rust
pub fn get_at_mut(&mut self, index: usize) -> Option<(&K, &mut V)>
```

現在の挿入順におけるインデックス `index` のキー参照と値の可変参照を $O(1)$ で返します。キーのハッシュ不変性を保つため、キーは不変参照 `&K` として返されます。

* **引数：**
  * `index: usize` — 変更したい位置のインデックス
* **戻り値：** 範囲内であれば `Some((&K, &mut V))`、範囲外の場合は `None`

### iter
[コード例を見る](../../examples/System.Collections/OrderedDictionary.md#iter)

```rust
pub fn iter(&self) -> OrderedIter<'_, K, V>
```

挿入順序どおりに `(&K, &V)` を巡回するイテレータを返します。

* **引数：** なし
* **戻り値：** [`OrderedIter<'_, K, V>`](./types/OrderedDictionaryIterators.md)（`ExactSizeIterator` 実装済み）

### iter_mut
[コード例を見る](../../examples/System.Collections/OrderedDictionary.md#iter_mut)

```rust
pub fn iter_mut(&mut self) -> OrderedIterMut<'_, K, V>
```

挿入順序どおりに `(&K, &mut V)` を巡回し、値をインプレース変更できるイテレータを返します。

* **引数：** なし
* **戻り値：** [`OrderedIterMut<'_, K, V>`](./types/OrderedDictionaryIterators.md)（`ExactSizeIterator` 実装済み）

### keys
[コード例を見る](../../examples/System.Collections/OrderedDictionary.md#keys)

```rust
pub fn keys(&self) -> OrderedKeys<'_, K, V>
```

挿入順序どおりにすべてのキー `&K` を巡回するイテレータを返します。

* **引数：** なし
* **戻り値：** [`OrderedKeys<'_, K, V>`](./types/OrderedDictionaryIterators.md)（`ExactSizeIterator` 実装済み）

### values
[コード例を見る](../../examples/System.Collections/OrderedDictionary.md#values)

```rust
pub fn values(&self) -> OrderedValues<'_, K, V>
```

挿入順序どおりにすべての値 `&V` を巡回するイテレータを返します。

* **引数：** なし
* **戻り値：** [`OrderedValues<'_, K, V>`](./types/OrderedDictionaryIterators.md)（`ExactSizeIterator` 実装済み）

### reserve
[コード例を見る](../../examples/System.Collections/OrderedDictionary.md#reserve)

```rust
pub fn reserve(&mut self, additional: usize)
where
    K: Eq + Hash
```

追加の `additional` 要素を再確保・再ハッシュなしで格納できるよう、エントリ配列とハッシュ索引テーブルの容量を事前確保します。

* **引数：**
  * `additional: usize` — 追加予定の要素数
* **戻り値：** なし
* **境界挙動：** `additional == 0` の場合は何も行いません

### shrink_to_fit
[コード例を見る](../../examples/System.Collections/OrderedDictionary.md#shrink_to_fit)

```rust
pub fn shrink_to_fit(&mut self)
where
    K: Eq + Hash
```

現在の要素数に合わせてエントリ配列とハッシュ索引テーブルを最小限の容量へ縮小します。要素数が `0` の場合は内部バッファを完全に解放します。

* **引数：** なし
* **戻り値：** なし

### retain
[コード例を見る](../../examples/System.Collections/OrderedDictionary.md#retain)

```rust
pub fn retain<F: FnMut(&K, &mut V) -> bool>(&mut self, f: F)
where
    K: Eq + Hash
```

挿入順序を維持したまま全要素を巡回し、クロージャ `f(&key, &mut value)` が `true` を返す要素のみを残します。要素が 1 つでも削除された場合はハッシュ索引を自動で再構築し、インデックスの整合性を保ちます。

* **引数：**
  * `f: F` — 要素を保持するかどうかを返す述語クロージャ
* **戻り値：** なし

### insert
[コード例を見る](../../examples/System.Collections/OrderedDictionary.md#insert)

```rust
pub fn insert(&mut self, key: K, value: V) -> Option<V>
where
    K: Eq + Hash
```

指定したキーと値を登録します。既存キーが見つかった場合は**元の挿入位置を維持したまま**値のみを上書きし、古い値を `Some(古い値)` で返します。未登録の場合は末尾へ追加して `None` を返します。

* **引数：**
  * `key: K` — 登録または更新するキー
  * `value: V` — 設定する値
* **戻り値：** 既存キーがあった場合は `Some(古い値)`、新規追加の場合は `None`

### try_add
[コード例を見る](../../examples/System.Collections/OrderedDictionary.md#try_add)

```rust
pub fn try_add(&mut self, key: K, value: V) -> bool
where
    K: Eq + Hash
```

指定したキーが未登録の場合のみ末尾へ追加して `true` を返します。既にキーが存在する場合は値も順序も変更せず `false` を返します。

* **引数：**
  * `key: K` — 登録するキー
  * `value: V` — 登録する値
* **戻り値：** 新規追加された場合は `true`、既存キーがあった場合は `false`

### get_or_add
[コード例を見る](../../examples/System.Collections/OrderedDictionary.md#get_or_add)

```rust
pub fn get_or_add<F: FnOnce() -> V>(&mut self, key: K, value_factory: F) -> &mut V
where
    K: Eq + Hash
```

指定したキーが存在すればその値への可変参照を返し、存在しなければ `value_factory()` を呼び出して末尾へ追加し、追加された値への可変参照を返します。

* **引数：**
  * `key: K` — 検索または追加するキー
  * `value_factory: F` — 不在時に初期値を生成するクロージャ
* **戻り値：** 値への可変参照 `&mut V`

### get
[コード例を見る](../../examples/System.Collections/OrderedDictionary.md#get)

```rust
pub fn get<Q: Hash + Eq + ?Sized>(&self, key: &Q) -> Option<&V>
where
    K: Eq + Hash + Borrow<Q>
```

指定したキーに対応する値への不変参照を $O(1)$ で取得します。`OrderedDictionary<String, V>` に対して `&str` で検索できます。

* **引数：**
  * `key: &Q` — 検索するキー参照
* **戻り値：** 存在する場合は `Some(&V)`、存在しない場合は `None`

### try_get
[コード例を見る](../../examples/System.Collections/OrderedDictionary.md#try_get)

```rust
pub fn try_get<Q: Hash + Eq + ?Sized>(&self, key: &Q) -> IoResult<&V>
where
    K: Eq + Hash + Borrow<Q>
```

指定したキーに対応する値への参照を `IoResult` で取得します。

* **引数：**
  * `key: &Q` — 検索するキー参照
* **戻り値：** 存在する場合は `Ok(&V)`、不在時は `Err(IoError)`
* **エラー条件：** キーが存在しない場合、[`IoErrorKind::NotFound`](../System.IO/types/IoError.md) を返します

### get_or
[コード例を見る](../../examples/System.Collections/OrderedDictionary.md#get_or)

```rust
pub fn get_or<'a, Q: Hash + Eq + ?Sized>(&'a self, key: &Q, default: &'a V) -> &'a V
where
    K: Eq + Hash + Borrow<Q>
```

指定したキーが存在すればその値への参照を返し、存在しなければ `default` 参照を返します。

* **引数：**
  * `key: &Q` — 検索するキー参照
  * `default: &'a V` — 不在時に返す既定値参照
* **戻り値：** 辞書内の値参照または `default`

### get_mut
[コード例を見る](../../examples/System.Collections/OrderedDictionary.md#get_mut)

```rust
pub fn get_mut<Q: Hash + Eq + ?Sized>(&mut self, key: &Q) -> Option<&mut V>
where
    K: Eq + Hash + Borrow<Q>
```

指定したキーに対応する値への可変参照を $O(1)$ で取得します。

* **引数：**
  * `key: &Q` — 検索するキー参照
* **戻り値：** 存在する場合は `Some(&mut V)`、存在しない場合は `None`

### get_full
[コード例を見る](../../examples/System.Collections/OrderedDictionary.md#get_full)

```rust
pub fn get_full<Q: Hash + Eq + ?Sized>(&self, key: &Q) -> Option<(usize, &K, &V)>
where
    K: Eq + Hash + Borrow<Q>
```

指定したキーを検索し、現在の位置インデックス・登録されているキー参照・値参照の 3 つ組 `(index, &key, &value)` を $O(1)$ で取得します。

* **引数：**
  * `key: &Q` — 検索するキー参照
* **戻り値：** 存在する場合は `Some((usize, &K, &V))`、存在しない場合は `None`

### index_of
[コード例を見る](../../examples/System.Collections/OrderedDictionary.md#index_of)

```rust
pub fn index_of<Q: Hash + Eq + ?Sized>(&self, key: &Q) -> Option<usize>
where
    K: Eq + Hash + Borrow<Q>
```

指定したキーが現在格納されている 0 始まりの位置インデックスを $O(1)$ で返します。

* **引数：**
  * `key: &Q` — 位置を調べたいキー参照
* **戻り値：** 存在する場合は `Some(index)`、存在しない場合は `None`

### contains_key
[コード例を見る](../../examples/System.Collections/OrderedDictionary.md#contains_key)

```rust
pub fn contains_key<Q: Hash + Eq + ?Sized>(&self, key: &Q) -> bool
where
    K: Eq + Hash + Borrow<Q>
```

指定したキーが辞書内に含まれているかを $O(1)$ で判定します。

* **引数：**
  * `key: &Q` — 判定するキー参照
* **戻り値：** 含まれていれば `true`、含まれていなければ `false`

### try_insert_at
[コード例を見る](../../examples/System.Collections/OrderedDictionary.md#try_insert_at)

```rust
pub fn try_insert_at(
    &mut self,
    index: usize,
    key: K,
    value: V,
) -> IoResult<Option<V>>
where
    K: Eq + Hash
```

指定したインデックス位置 `index` へ要素を挿入します。既に `key` が同じ位置 `index` に存在する場合は値を置換して `Ok(Some(古い値))` を返し、未登録キーであれば `index` 以降を後ろへずらして挿入し `Ok(None)` を返します。

* **引数：**
  * `index: usize` — 挿入先の位置（`0..=self.len()` が有効）
  * `key: K` — 挿入するキー
  * `value: V` — 挿入する値
* **戻り値：**
  * 新規挿入時：`Ok(None)`
  * 同一インデックスに同じキーが既に存在していた場合：`Ok(Some(古い値))`
* **エラー条件：**
  * `index > self.len()` の場合：[`IoErrorKind::InvalidInput`](../System.IO/types/IoError.md)
  * `key` が `index` 以外の別位置に既に存在する場合：[`IoErrorKind::AlreadyExists`](../System.IO/types/IoError.md)（辞書は変更されません）

### remove
[コード例を見る](../../examples/System.Collections/OrderedDictionary.md#remove)

```rust
pub fn remove<Q>(&mut self, key: &Q) -> Option<V>
where
    K: Eq + Hash + Borrow<Q>,
    Q: Hash + Eq + ?Sized
```

指定したキーの要素を**残りの要素の挿入順序を維持したまま**削除し、値を返します。後続要素を左詰めし索引を更新するため、計算量は $O(N)$ です。順序維持が不要な場合は [`swap_remove`](#swap_remove) で $O(1)$ 削除が可能です。

* **引数：**
  * `key: &Q` — 削除するキー参照
* **戻り値：** 存在していた場合は `Some(値)`、存在しなかった場合は `None`

### swap_remove
[コード例を見る](../../examples/System.Collections/OrderedDictionary.md#swap_remove)

```rust
pub fn swap_remove<Q>(&mut self, key: &Q) -> Option<V>
where
    K: Eq + Hash + Borrow<Q>,
    Q: Hash + Eq + ?Sized
```

指定したキーの要素を削除し、空いた位置へ末尾の要素を移動させることで $O(1)$ 時間で削除を完了します。末尾要素が移動するため後続の相対順序は変化しますが、索引との整合性は常に保たれます。

* **引数：**
  * `key: &Q` — 削除するキー参照
* **戻り値：** 存在していた場合は `Some(値)`、存在しなかった場合は `None`

### remove_at
[コード例を見る](../../examples/System.Collections/OrderedDictionary.md#remove_at)

```rust
pub fn remove_at(&mut self, index: usize) -> Option<(K, V)>
where
    K: Eq + Hash
```

指定したインデックス位置 `index` の要素を**挿入順序を維持したまま**削除し、`(キー, 値)` のペアを返します。

* **引数：**
  * `index: usize` — 削除する位置のインデックス
* **戻り値：** `index < self.len()` の場合は `Some((K, V))`、範囲外の場合は `None`
