[仕様トップ](../index.md) > [System.Collections](./index.md) > Dictionary ｜ [このクラスのコード例一覧へ](../../examples/System.Collections/Dictionary.md)

# Dictionary

オープンアドレス法（SwissTable 風の 1 バイト制御メタデータ＋三角数プロービング）とインスタンス固有シードの SipHash-1-3 を用いた汎用ハッシュ連想配列 `Dictionary<K, V>` です。`#![no_std]` + `alloc` 環境で外部クレート依存なしに動作し、HashDoS 攻撃への耐性と高速な検索性能を両立します。

* **名前空間：** `dotrs::System::Collections`（`dotrs::prelude::Dictionary` でも再公開）
* **対応する .NET 11 型：** `System.Collections.Generic.Dictionary<TKey, TValue>`
* **必要な Cargo Feature：** なし（常時有効）
* **関連型：**
  * エントリビュー：[`Entry` / `OccupiedEntry` / `VacantEntry`](./types/Entry.md)
  * イテレータ：[`Iter` / `IterMut` / `IntoIter` / `Keys` / `Values`](./types/DictionaryIterators.md)
  * 大文字小文字非区別ラッパー：[`AsciiIgnoreCase`](./AsciiIgnoreCase.md)
  * 順序保持辞書：[`OrderedDictionary`](./OrderedDictionary.md)
  * エラー型：[`IoResult` / `IoErrorKind`](../System.IO/types/IoError.md)

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点**
> * **`Index`（`dict["key"]`）の廃止と 3 種の安全参照 API：** `panic = "abort"` 下でのパニックを排除するため、`core::ops::Index` は実装していません。用途に応じて [`get`](#get)（`Option<&V>`）、[`try_get`](#try_get)（`IoResult<&V>`、不在時 `IoErrorKind::NotFound`）、[`get_or`](#get_or)（既定値参照返却）を使い分けます。
> * **Rust 所有権モデルに基づく `Borrow<Q>` 検索：** `get` / `try_get` / `get_or` / `get_mut` / `contains_key` / `remove` は `K: Borrow<Q>` を満たすため、`Dictionary<String, V>` に対して `&str` を渡してヒープ確保なしで検索・削除できます。
> * **遅延ヒープ確保と最大負荷率 7/8：** `Dictionary::new()` は最初の挿入までヒープを確保しません。確保時の内部テーブルサイズは最小 8 スロットの 2 の冪乗で管理され、負荷率上限は `7/8`（87.5%）です。
> * **Rust 標準慣習メソッドの併設：** .NET 互換の `count` / `try_add` に加え、Rust 標準的な `len` / `insert` / `entry` / `retain` / `reserve` / `shrink_to_fit` を提供しています。
> * **`Dictionary<AsciiIgnoreCase<String>, V>` 専用 `*_str` ゼロ確保 API：** `&str` キーから直接挿入・検索・変更・削除できる `insert_str` / `try_add_str` / `get_str` / `try_get_str` / `get_or_str` / `get_mut_str` / `contains_key_str` / `remove_str` を備えています。

## 実装トレイト一覧

| トレイト | 型制約 | 動作概要 |
| :--- | :--- | :--- |
| `Default` | なし | `Dictionary::new()` と等価な空辞書を生成 |
| `Clone` | `K: Clone, V: Clone` | 保持要素およびハッシュシードを含めて複製（未フラッシュの `entry` 状態も整合） |
| `PartialEq` | `K: Eq + Hash, V: PartialEq` | 要素数が一致し、すべてのキーと値が等しい場合に `true`（順序非依存） |
| `Eq` | `K: Eq + Hash, V: Eq` | 同値関係のマーカー実装 |
| `fmt::Debug` | `K: fmt::Debug, V: fmt::Debug` | `{k: v, ...}` 形式のマップ出力 |
| `FromIterator<(K, V)>` | `K: Eq + Hash` | `.collect()` による辞書構築（`size_hint` 下限で事前確保、重複キーは後勝ち上書き） |
| `Extend<(K, V)>` | `K: Eq + Hash` | イテレータからの一括挿入・上書き |
| `IntoIterator` | `&'a Self` / `&'a mut Self` / `Self` | それぞれ `Iter` / `IterMut` / `IntoIter` による巡回 |

## メソッド一覧

### 生成・容量・基本情報

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `new` | `new Dictionary<TKey, TValue>()` | `Self` | 空の辞書を生成します（初期ヒープ確保なし） | [例](../../examples/System.Collections/Dictionary.md#new) |
| `with_capacity` | `new Dictionary<TKey, TValue>(int)` | `Self` | 指定要素数を再確保なしで格納できる容量で生成します | [例](../../examples/System.Collections/Dictionary.md#with_capacity) |
| `count` | `Count` | `usize` | 格納されている要素数を返します | [例](../../examples/System.Collections/Dictionary.md#count) |
| `len` | `Count`（Rust 慣習名） | `usize` | 格納されている要素数を返します | [例](../../examples/System.Collections/Dictionary.md#len) |
| `is_empty` | 独自拡張 | `bool` | 要素数が `0` かどうかを判定します | [例](../../examples/System.Collections/Dictionary.md#is_empty) |
| `capacity` | `Capacity` | `usize` | 再ハッシュなしで保持可能な最大要素数を返します | [例](../../examples/System.Collections/Dictionary.md#capacity) |
| `reserve` | `EnsureCapacity(int)` | `()` | 追加で `additional` 要素を格納できる容量を事前確保します | [例](../../examples/System.Collections/Dictionary.md#reserve) |
| `shrink_to_fit` | `TrimExcess()` | `()` | 現在の要素数に合わせて内部バッファを最小容量へ縮小します | [例](../../examples/System.Collections/Dictionary.md#shrink_to_fit) |
| `clear` | `Clear()` | `()` | 確保済みメモリを維持したまま全要素を削除します | [例](../../examples/System.Collections/Dictionary.md#clear) |
| `retain` | 独自拡張 | `()` | 述語 `f` が `true` を返す要素のみを残します | [例](../../examples/System.Collections/Dictionary.md#retain) |

### イテレータ取得

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `iter` | `GetEnumerator()` | [`Iter<'_, K, V>`](./types/DictionaryIterators.md) | `(&K, &V)` を巡回するイテレータを返します | [例](../../examples/System.Collections/Dictionary.md#iter) |
| `iter_mut` | 独自拡張 | [`IterMut<'_, K, V>`](./types/DictionaryIterators.md) | `(&K, &mut V)` を巡回するイテレータを返します | [例](../../examples/System.Collections/Dictionary.md#iter_mut) |
| `keys` | `Keys` | [`Keys<'_, K, V>`](./types/DictionaryIterators.md) | すべてのキー `&K` を巡回するイテレータを返します | [例](../../examples/System.Collections/Dictionary.md#keys) |
| `values` | `Values` | [`Values<'_, K, V>`](./types/DictionaryIterators.md) | すべての値 `&V` を巡回するイテレータを返します | [例](../../examples/System.Collections/Dictionary.md#values) |

### 要素の挿入・参照・更新・削除 (`K: Eq + Hash`)

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `insert` | `this[key] = value` | `Option<V>` | キーと値を挿入または上書きし、既存の値を返します | [例](../../examples/System.Collections/Dictionary.md#insert) |
| `try_add` | `TryAdd(key, value)` | `bool` | 未登録時のみ追加して `true` を返し、既存時は上書きせず `false` を返します | [例](../../examples/System.Collections/Dictionary.md#try_add) |
| `get_or_add` | `CollectionsMarshal.GetValueRefOrAddDefault` 相当 | `&mut V` | 既存ならその可変参照、不在なら `value_factory` で登録して可変参照を返します | [例](../../examples/System.Collections/Dictionary.md#get_or_add) |
| `get` | `TryGetValue(key, out value)` | `Option<&V>` | キーに対応する値の参照を `Option` で返します | [例](../../examples/System.Collections/Dictionary.md#get) |
| `try_get` | `this[key]`（例外の代替） | [`IoResult<&V>`](../System.IO/types/IoError.md) | 値の参照を返し、不在時は `IoErrorKind::NotFound` を返します | [例](../../examples/System.Collections/Dictionary.md#try_get) |
| `get_or` | `CollectionExtensions.GetValueOrDefault` 相当 | `&'a V` | キーが存在すればその参照、不在なら `default` 参照を返します | [例](../../examples/System.Collections/Dictionary.md#get_or) |
| `get_mut` | `CollectionsMarshal.GetValueRefOrNullRef` 相当 | `Option<&mut V>` | キーに対応する値の可変参照を返します | [例](../../examples/System.Collections/Dictionary.md#get_mut) |
| `contains_key` | `ContainsKey(key)` | `bool` | 指定したキーが含まれているかを判定します | [例](../../examples/System.Collections/Dictionary.md#contains_key) |
| `remove` | `Remove(key)` | `Option<V>` | キーを削除し、存在していた値を返します | [例](../../examples/System.Collections/Dictionary.md#remove) |
| `entry` | 独自拡張（Rust Entry API） | [`Entry<'_, K, V>`](./types/Entry.md) | キー有無に応じたインプレース更新や遅延挿入のビューを返します | [例](../../examples/System.Collections/Dictionary.md#entry) |

### `Dictionary<AsciiIgnoreCase<String>, V>` 専用ゼロ確保 `&str` 操作

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `insert_str` | `OrdinalIgnoreCase` 辞書代入 | `Option<V>` | `&str` で挿入または上書きします（既存一致時は `String` 再確保なし） | [例](../../examples/System.Collections/Dictionary.md#insert_str) |
| `try_add_str` | `OrdinalIgnoreCase` `TryAdd` | `bool` | `&str` キーが未登録時のみ追加します（既存時はヒープ確保なし） | [例](../../examples/System.Collections/Dictionary.md#try_add_str) |
| `get_str` | `OrdinalIgnoreCase` `TryGetValue` | `Option<&V>` | `&str` で大文字・小文字を区別せず、ヒープ確保なしで値参照を取得します | [例](../../examples/System.Collections/Dictionary.md#get_str) |
| `try_get_str` | `OrdinalIgnoreCase` `this[key]` | [`IoResult<&V>`](../System.IO/types/IoError.md) | `&str` で検索し、不在時は `IoErrorKind::NotFound` を返します | [例](../../examples/System.Collections/Dictionary.md#try_get_str) |
| `get_or_str` | `OrdinalIgnoreCase` `GetValueOrDefault` | `&'a V` | `&str` で検索し、不在時は `default` 参照を返します | [例](../../examples/System.Collections/Dictionary.md#get_or_str) |
| `get_mut_str` | 独自拡張 | `Option<&mut V>` | `&str` で大文字・小文字を区別せず、ヒープ確保なしで可変参照を取得します | [例](../../examples/System.Collections/Dictionary.md#get_mut_str) |
| `contains_key_str` | `OrdinalIgnoreCase` `ContainsKey` | `bool` | `&str` でキーが存在するかをヒープ確保なしで判定します | [例](../../examples/System.Collections/Dictionary.md#contains_key_str) |
| `remove_str` | `OrdinalIgnoreCase` `Remove` | `Option<V>` | `&str` でキーを検索・削除し、ヒープ確保なしで古い値を返します | [例](../../examples/System.Collections/Dictionary.md#remove_str) |

## メソッド詳細

### new
[コード例を見る](../../examples/System.Collections/Dictionary.md#new)

```rust
pub fn new() -> Self
```

空の `Dictionary<K, V>` を生成します。最初の要素が追加されるまでヒープメモリの割り当てを行いません。

* **引数：** なし
* **戻り値：** 空の `Dictionary<K, V>`（`capacity() == 0`）

### with_capacity
[コード例を見る](../../examples/System.Collections/Dictionary.md#with_capacity)

```rust
pub fn with_capacity(capacity: usize) -> Self
```

少なくとも `capacity` 個の要素を再ハッシュなしで格納できるよう内部テーブルを事前確保して生成します。負荷率上限 `7/8` を考慮し、最小 8 スロット以上の 2 の冪乗スロット数を割り当てます。

* **引数：**
  * `capacity: usize` — 事前確保したい要素数
* **戻り値：** 指定要素数を保持可能な `Dictionary<K, V>`
* **境界挙動：** `capacity == 0` の場合は `Dictionary::new()` と同じくヒープ確保を行いません

### count
[コード例を見る](../../examples/System.Collections/Dictionary.md#count)

```rust
pub fn count(&self) -> usize
```

現在格納されているキーと値のペア数（.NET の `Count` プロパティ相当）を返します。

* **引数：** なし
* **戻り値：** 格納要素数

### len
[コード例を見る](../../examples/System.Collections/Dictionary.md#len)

```rust
pub fn len(&self) -> usize
```

現在格納されているキーと値のペア数を返します（Rust 標準慣習名、`count()` と同一値）。

* **引数：** なし
* **戻り値：** 格納要素数

### is_empty
[コード例を見る](../../examples/System.Collections/Dictionary.md#is_empty)

```rust
pub fn is_empty(&self) -> bool
```

辞書に要素が 1 つも格納されていないかどうかを判定します。

* **引数：** なし
* **戻り値：** `len() == 0` なら `true`、それ以外は `false`

### capacity
[コード例を見る](../../examples/System.Collections/Dictionary.md#capacity)

```rust
pub fn capacity(&self) -> usize
```

現在の内部スロット数から、再ハッシュを発生させずに保持可能な最大要素数（`ctrl.len() * 7 / 8` 相当）を返します。

* **引数：** なし
* **戻り値：** 保持可能な最大要素数（未確保時は `0`）

### reserve
[コード例を見る](../../examples/System.Collections/Dictionary.md#reserve)

```rust
pub fn reserve(&mut self, additional: usize)
```

現在の要素数に加えてさらに `additional` 個の要素を再ハッシュなしで挿入できるよう、必要に応じて内部テーブルを拡張または再配置します。

* **引数：**
  * `additional: usize` — 追加予定の要素数
* **戻り値：** なし
* **境界挙動：** `additional == 0` の場合は何も行いません。オーバーフローするほど巨大な値が指定された場合はパニックせずそのまま処理を終了します

### shrink_to_fit
[コード例を見る](../../examples/System.Collections/Dictionary.md#shrink_to_fit)

```rust
pub fn shrink_to_fit(&mut self)
```

現在の要素数に合わせて内部スロット配列を最小限の容量へ縮小します。要素数が `0` の場合は内部バッファを完全に解放します（`capacity() == 0`）。

* **引数：** なし
* **戻り値：** なし

### clear
[コード例を見る](../../examples/System.Collections/Dictionary.md#clear)

```rust
pub fn clear(&mut self)
```

確保済みの内部バッファを解放せずに維持したまま、格納されている全要素を削除します。

* **引数：** なし
* **戻り値：** なし

### retain
[コード例を見る](../../examples/System.Collections/Dictionary.md#retain)

```rust
pub fn retain<F>(&mut self, f: F)
where
    F: FnMut(&K, &mut V) -> bool
```

全要素を走査し、クロージャ `f(&key, &mut value)` が `true` を返した要素だけを残し、`false` を返した要素を削除します。走査中に値をインプレースで変更することもできます。

* **引数：**
  * `f: F` — 各要素を残すかどうかを判定するクロージャ
* **戻り値：** なし

### iter
[コード例を見る](../../examples/System.Collections/Dictionary.md#iter)

```rust
pub fn iter(&self) -> Iter<'_, K, V>
```

辞書内の全要素を `(&K, &V)` として巡回するイテレータを返します。巡回順序は内部ハッシュテーブルの配置順であり、挿入順序は保証されません（順序が必要な場合は [`OrderedDictionary`](./OrderedDictionary.md) を使用してください）。

* **引数：** なし
* **戻り値：** [`Iter<'_, K, V>`](./types/DictionaryIterators.md)（`ExactSizeIterator` 実装済み）

### iter_mut
[コード例を見る](../../examples/System.Collections/Dictionary.md#iter_mut)

```rust
pub fn iter_mut(&mut self) -> IterMut<'_, K, V>
```

辞書内の全要素を `(&K, &mut V)` として巡回し、値をインプレース変更できるイテレータを返します。

* **引数：** なし
* **戻り値：** [`IterMut<'_, K, V>`](./types/DictionaryIterators.md)（`ExactSizeIterator` 実装済み）

### keys
[コード例を見る](../../examples/System.Collections/Dictionary.md#keys)

```rust
pub fn keys(&self) -> Keys<'_, K, V>
```

辞書内のすべてのキー `&K` を巡回するイテレータを返します。

* **引数：** なし
* **戻り値：** [`Keys<'_, K, V>`](./types/DictionaryIterators.md)（`ExactSizeIterator` 実装済み）

### values
[コード例を見る](../../examples/System.Collections/Dictionary.md#values)

```rust
pub fn values(&self) -> Values<'_, K, V>
```

辞書内のすべての値 `&V` を巡回するイテレータを返します。

* **引数：** なし
* **戻り値：** [`Values<'_, K, V>`](./types/DictionaryIterators.md)（`ExactSizeIterator` 実装済み）

### insert
[コード例を見る](../../examples/System.Collections/Dictionary.md#insert)

```rust
pub fn insert(&mut self, key: K, value: V) -> Option<V>
where
    K: Eq + Hash
```

指定したキーと値を挿入します。既に同じキーが存在していた場合は値を上書きして古い値を `Some(old_value)` として返します（キー自体は置換しません）。

* **引数：**
  * `key: K` — 登録するキー
  * `value: V` — 登録または上書きする値
* **戻り値：** 既存キーがあった場合は `Some(古い値)`、新規挿入の場合は `None`

### try_add
[コード例を見る](../../examples/System.Collections/Dictionary.md#try_add)

```rust
pub fn try_add(&mut self, key: K, value: V) -> bool
where
    K: Eq + Hash
```

指定したキーがまだ登録されていない場合のみ要素を追加します。既に存在する場合は既存の値を維持したまま `false` を返します。

* **引数：**
  * `key: K` — 登録するキー
  * `value: V` — 登録する値
* **戻り値：** 新規追加された場合は `true`、既にキーが存在していた場合は `false`

### get_or_add
[コード例を見る](../../examples/System.Collections/Dictionary.md#get_or_add)

```rust
pub fn get_or_add<F>(&mut self, key: K, value_factory: F) -> &mut V
where
    K: Eq + Hash,
    F: FnOnce() -> V
```

指定したキーが既に存在すればその値への可変参照を返し、存在しない場合のみ `value_factory()` を呼び出して新しい要素を登録し、その可変参照を返します。

* **引数：**
  * `key: K` — 検索または追加するキー
  * `value_factory: F` — キー不在時に初期値を生成するクロージャ（既存時は呼ばれません）
* **戻り値：** 対象キーに対応する値への可変参照 `&mut V`

### get
[コード例を見る](../../examples/System.Collections/Dictionary.md#get)

```rust
pub fn get<Q>(&self, key: &Q) -> Option<&V>
where
    K: Eq + Hash + Borrow<Q>,
    Q: Hash + Eq + ?Sized
```

指定したキーに対応する値への不変参照を取得します。`K: Borrow<Q>` により、`Dictionary<String, V>` に対して `&str` を渡してヒープ確保なしで検索できます。

* **引数：**
  * `key: &Q` — 検索するキー参照
* **戻り値：** 存在する場合は `Some(&V)`、存在しない場合は `None`

### try_get
[コード例を見る](../../examples/System.Collections/Dictionary.md#try_get)

```rust
pub fn try_get<Q>(&self, key: &Q) -> IoResult<&V>
where
    K: Eq + Hash + Borrow<Q>,
    Q: Hash + Eq + ?Sized
```

指定したキーに対応する値への不変参照を `IoResult` で取得します。`?` 演算子で呼び出し元へ不在エラーを伝播したい場合に便利です。

* **引数：**
  * `key: &Q` — 検索するキー参照
* **戻り値：** 存在する場合は `Ok(&V)`、存在しない場合は `Err(IoError)`
* **エラー条件：** キーが存在しない場合、[`IoErrorKind::NotFound`](../System.IO/types/IoError.md) を返します

### get_or
[コード例を見る](../../examples/System.Collections/Dictionary.md#get_or)

```rust
pub fn get_or<'a, Q>(&'a self, key: &Q, default: &'a V) -> &'a V
where
    K: Eq + Hash + Borrow<Q>,
    Q: Hash + Eq + ?Sized
```

指定したキーが存在すればその値への参照を返し、存在しなければ `default` 参照を返します。

* **引数：**
  * `key: &Q` — 検索するキー参照
  * `default: &'a V` — キー不在時に返す既定値への参照
* **戻り値：** 辞書内の値参照または `default`

### get_mut
[コード例を見る](../../examples/System.Collections/Dictionary.md#get_mut)

```rust
pub fn get_mut<Q>(&mut self, key: &Q) -> Option<&mut V>
where
    K: Eq + Hash + Borrow<Q>,
    Q: Hash + Eq + ?Sized
```

指定したキーに対応する値への可変参照を取得します。

* **引数：**
  * `key: &Q` — 検索するキー参照
* **戻り値：** 存在する場合は `Some(&mut V)`、存在しない場合は `None`

### contains_key
[コード例を見る](../../examples/System.Collections/Dictionary.md#contains_key)

```rust
pub fn contains_key<Q>(&self, key: &Q) -> bool
where
    K: Eq + Hash + Borrow<Q>,
    Q: Hash + Eq + ?Sized
```

指定したキーが辞書内に含まれているかを判定します。

* **引数：**
  * `key: &Q` — 判定対象のキー参照
* **戻り値：** 含まれていれば `true`、含まれていなければ `false`

### remove
[コード例を見る](../../examples/System.Collections/Dictionary.md#remove)

```rust
pub fn remove<Q>(&mut self, key: &Q) -> Option<V>
where
    K: Eq + Hash + Borrow<Q>,
    Q: Hash + Eq + ?Sized
```

指定したキーのエントリを辞書から削除し、格納されていた値の所有権を返します。

* **引数：**
  * `key: &Q` — 削除するキー参照
* **戻り値：** キーが存在していた場合は `Some(値)`、存在しなかった場合は `None`

### entry
[コード例を見る](../../examples/System.Collections/Dictionary.md#entry)

```rust
pub fn entry(&mut self, key: K) -> Entry<'_, K, V>
where
    K: Eq + Hash
```

指定したキーの有無に応じた [`Entry<'_, K, V>`](./types/Entry.md)（`Entry::Occupied` または `Entry::Vacant`）を返します。既存値のインプレース更新（`and_modify`）と不在時の遅延挿入（`or_insert` / `or_insert_with` / `or_insert_with_key` / `or_default`）を 1 回のキー検索で実行できます。

* **引数：**
  * `key: K` — 操作対象のキー
* **戻り値：** [`Entry<'_, K, V>`](./types/Entry.md)
* **境界挙動：** `Entry::Occupied` を取得して `and_modify` だけを呼び、末端メソッド（`or_insert` 等）を呼ばずにそのまま `Entry` をドロップした場合でも、内部ステージング領域によって変更後の値が辞書・イテレータ・`clone()` に即座に反映されます

### insert_str
[コード例を見る](../../examples/System.Collections/Dictionary.md#insert_str)

```rust
impl<V> Dictionary<AsciiIgnoreCase<String>, V> {
    pub fn insert_str(&mut self, key: &str, value: V) -> Option<V>
}
```

`Dictionary<AsciiIgnoreCase<String>, V>` 向けの専用メソッドです。ASCII 大文字・小文字を区別せずに既存キーを検索し、一致したキーが存在すれば `String` のヒープ再確保を行わずに値のみを上書きして古い値を返します。未登録の場合のみ `String::from(key)` で新規挿入します。

* **引数：**
  * `key: &str` — 検索・登録するキー文字列スライス
  * `value: V` — 設定する値
* **戻り値：** 既存キーがあった場合は `Some(古い値)`、新規挿入の場合は `None`

### try_add_str
[コード例を見る](../../examples/System.Collections/Dictionary.md#try_add_str)

```rust
impl<V> Dictionary<AsciiIgnoreCase<String>, V> {
    pub fn try_add_str(&mut self, key: &str, value: V) -> bool
}
```

`Dictionary<AsciiIgnoreCase<String>, V>` 向けの専用メソッドです。ASCII 大文字・小文字を区別せずに `&str` で検索し、未登録の場合のみ `String::from(key)` で追加して `true` を返します。既に存在する場合はヒープ確保を行わず `false` を返します。

* **引数：**
  * `key: &str` — 追加するキー文字列スライス
  * `value: V` — 登録する値
* **戻り値：** 新規追加された場合は `true`、既存キーがあった場合は `false`

### get_str
[コード例を見る](../../examples/System.Collections/Dictionary.md#get_str)

```rust
impl<V> Dictionary<AsciiIgnoreCase<String>, V> {
    pub fn get_str(&self, key: &str) -> Option<&V>
}
```

`Dictionary<AsciiIgnoreCase<String>, V>` 向けの専用メソッドです。`&str` を用いて ASCII 大文字・小文字を区別せず、ヒープ確保ゼロで値の参照を取得します。

* **引数：**
  * `key: &str` — 検索するキー文字列スライス
* **戻り値：** 存在する場合は `Some(&V)`、存在しない場合は `None`

### try_get_str
[コード例を見る](../../examples/System.Collections/Dictionary.md#try_get_str)

```rust
impl<V> Dictionary<AsciiIgnoreCase<String>, V> {
    pub fn try_get_str(&self, key: &str) -> IoResult<&V>
}
```

`Dictionary<AsciiIgnoreCase<String>, V>` 向けの専用メソッドです。`&str` で ASCII 大文字・小文字を区別せず検索し、結果を `IoResult<&V>` で返します。

* **引数：**
  * `key: &str` — 検索するキー文字列スライス
* **戻り値：** 存在する場合は `Ok(&V)`、存在しない場合は `Err(IoError)`
* **エラー条件：** キーが存在しない場合、[`IoErrorKind::NotFound`](../System.IO/types/IoError.md) を返します

### get_or_str
[コード例を見る](../../examples/System.Collections/Dictionary.md#get_or_str)

```rust
impl<V> Dictionary<AsciiIgnoreCase<String>, V> {
    pub fn get_or_str<'a>(&'a self, key: &str, default: &'a V) -> &'a V
}
```

`Dictionary<AsciiIgnoreCase<String>, V>` 向けの専用メソッドです。`&str` で ASCII 大文字・小文字を区別せず検索し、存在すればその参照、存在しなければ `default` を返します。

* **引数：**
  * `key: &str` — 検索するキー文字列スライス
  * `default: &'a V` — 不在時の既定値参照
* **戻り値：** 辞書内の値参照または `default`

### get_mut_str
[コード例を見る](../../examples/System.Collections/Dictionary.md#get_mut_str)

```rust
impl<V> Dictionary<AsciiIgnoreCase<String>, V> {
    pub fn get_mut_str(&mut self, key: &str) -> Option<&mut V>
}
```

`Dictionary<AsciiIgnoreCase<String>, V>` 向けの専用メソッドです。`&str` で ASCII 大文字・小文字を区別せず、ヒープ確保なしで値への可変参照を取得します。

* **引数：**
  * `key: &str` — 検索するキー文字列スライス
* **戻り値：** 存在する場合は `Some(&mut V)`、存在しない場合は `None`

### contains_key_str
[コード例を見る](../../examples/System.Collections/Dictionary.md#contains_key_str)

```rust
impl<V> Dictionary<AsciiIgnoreCase<String>, V> {
    pub fn contains_key_str(&self, key: &str) -> bool
}
```

`Dictionary<AsciiIgnoreCase<String>, V>` 向けの専用メソッドです。`&str` を用いて ASCII 大文字・小文字を区別せず、ヒープ確保なしでキーの存在を判定します。

* **引数：**
  * `key: &str` — 判定するキー文字列スライス
* **戻り値：** 含まれていれば `true`、含まれていなければ `false`

### remove_str
[コード例を見る](../../examples/System.Collections/Dictionary.md#remove_str)

```rust
impl<V> Dictionary<AsciiIgnoreCase<String>, V> {
    pub fn remove_str(&mut self, key: &str) -> Option<V>
}
```

`Dictionary<AsciiIgnoreCase<String>, V>` 向けの専用メソッドです。`&str` を用いて ASCII 大文字・小文字を区別せずヒープ確保なしでキーを検索・削除し、存在していた値を返します。

* **引数：**
  * `key: &str` — 削除するキー文字列スライス
* **戻り値：** キーが存在していた場合は `Some(値)`、存在しなかった場合は `None`
