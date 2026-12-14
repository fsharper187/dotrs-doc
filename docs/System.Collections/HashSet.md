[仕様トップ](../index.md) > [System.Collections](./index.md) > HashSet ｜ [このクラスのコード例一覧へ](../../examples/System.Collections/HashSet.md)

# HashSet

`HashSet<T>` は、重複のない要素集合を O(1)（平均）で管理するハッシュセットです。内部実装として [`Dictionary<T, ()>`](./Dictionary.md)（オープンアドレス法＋制御バイト＋三角数プロービング）を利用しています。

* **名前空間：** `dotrs::System::Collections`（`dotrs::prelude::HashSet` でも再公開）
* **対応する .NET 11 型：** `System.Collections.Generic.HashSet<T>`
* **必要な Cargo Feature：** なし（常時有効）

```rust
#[derive(Clone)]
pub struct HashSet<T> { /* 内部フィールド非公開 */ }
```

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点**
> * **Rust トレイト準拠の追加メソッド名：** .NET 互換の `add` / `count` / `union_with` / `intersect_with` / `except_with` / `is_subset` / `is_superset` / `overlaps` / `is_proper_subset` / `is_proper_superset` / `symmetric_difference_with` に加え、Rust 慣習の `insert` / `len` / `retain` / `reserve` / `shrink_to_fit` / `iter` / `is_disjoint` を提供します。
> * **`Borrow<Q>` によるゼロアロケーション検索：** `contains` と `remove` は `T: Borrow<Q>` 境界を持つため、`HashSet<String>` に対して `&str` を渡してヒープ確保なしで検索・削除できます。
> * **ASCII 大文字・小文字無視セットのゼロ確保拡張：** [`HashSet<AsciiIgnoreCase<String>>`](./AsciiIgnoreCase.md) 向けに専用の `insert_str` / `contains_str` / `remove_str` を提供しており、一時的な `String` 確保を行わずに操作できます。
> * **重複入力耐性のある `symmetric_difference_with`：** 引数の反復子 `other` に重複要素が含まれていても、数学的な対称差集合 $A \triangle B$ と一致するように重複除去した上で処理します（空セットに対する呼び出し時は重複除去しながら追加します）。
> * **Panic-Free 設計：** 例外をスローする代わりに `bool` や安全な再確保処理で完結します。ハッシュ関数には実行ごとのランダムシード（`RandomState`）を使用するため、巡回順序は非決定です。

---

## トレイト実装一覧

| トレイト | 型パラメータ境界 | 説明 |
| :--- | :--- | :--- |
| `Default` | なし | `HashSet::new()` と等価な空セットを生成 |
| `Clone` | `T: Clone` | 内部テーブルを含めて複製 |
| `PartialEq` / `Eq` | `T: Eq + Hash` | 要素数が等しく、かつ全要素が一致する場合に等価 |
| `fmt::Debug` | `T: fmt::Debug` | セット記法（`{elem1, elem2, ...}`）で整形出力 |
| `FromIterator<T>` | `T: Eq + Hash` | イテレータの `size_hint` 下限で事前確保して収集 |
| `Extend<T>` | `T: Eq + Hash` | イテレータの全要素を `insert` で追加 |
| `IntoIterator` (`&'a HashSet<T>`) | なし | `Item = &'a T`、[`SetIter<'a, T>`](./types/HashSetIterators.md) を返却 |
| `IntoIterator` (`HashSet<T>`) | なし | `Item = T`、[`SetIntoIter<T>`](./types/HashSetIterators.md) を返却 |

---

## メソッド一覧

### 生成・メタ情報・容量管理

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `new` | `HashSet<T>()` | `Self` | 空の `HashSet` を生成 | [例](../../examples/System.Collections/HashSet.md#new) |
| `with_capacity` | `HashSet<T>(Int32)` | `Self` | 指定要素数分の初期容量で生成 | [例](../../examples/System.Collections/HashSet.md#with_capacity) |
| `count` | `Count` | `usize` | 格納されている要素数を取得 | [例](../../examples/System.Collections/HashSet.md#count) |
| `len` | `Count`（Rust 慣習） | `usize` | 格納されている要素数を取得 | [例](../../examples/System.Collections/HashSet.md#len) |
| `is_empty` | `Count == 0` | `bool` | 要素が空かどうかを判定 | [例](../../examples/System.Collections/HashSet.md#is_empty) |
| `capacity` | `Capacity` | `usize` | 再確保なしで保持可能な最大要素数を取得 | [例](../../examples/System.Collections/HashSet.md#capacity) |
| `clear` | `Clear()` | `()` | 確保済みバッファを維持して全要素を削除 | [例](../../examples/System.Collections/HashSet.md#clear) |
| `reserve` | `EnsureCapacity(Int32)` | `()` | 追加要素数分の容量を事前確保 | [例](../../examples/System.Collections/HashSet.md#reserve) |
| `shrink_to_fit` | `TrimExcess()` | `()` | 現在の要素数に合わせて内部バッファを縮小 | [例](../../examples/System.Collections/HashSet.md#shrink_to_fit) |

### 要素操作・巡回

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `insert` | `Add(T)` | `bool` | 要素を追加（新規時 `true`、重複時 `false`） | [例](../../examples/System.Collections/HashSet.md#insert) |
| `add` | `Add(T)` | `bool` | `insert` の .NET 互換エイリアス | [例](../../examples/System.Collections/HashSet.md#add) |
| `contains` | `Contains(T)` | `bool` | 指定要素が含まれるかを判定（`Borrow<Q>` 対応） | [例](../../examples/System.Collections/HashSet.md#contains) |
| `remove` | `Remove(T)` | `bool` | 指定要素を削除（削除時 `true`、不在時 `false`） | [例](../../examples/System.Collections/HashSet.md#remove) |
| `retain` | `RemoveWhere(Predicate<T>)` | `()` | 述語が `true` を返す要素のみ残す | [例](../../examples/System.Collections/HashSet.md#retain) |
| `iter` | `GetEnumerator()` | [`SetIter<'_, T>`](./types/HashSetIterators.md) | 全要素の参照を巡回するイテレータを取得 | [例](../../examples/System.Collections/HashSet.md#iter) |

### 集合関係・集合演算

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `is_subset` | `IsSubsetOf(IEnumerable<T>)` | `bool` | `other` の部分集合かどうかを判定 | [例](../../examples/System.Collections/HashSet.md#is_subset) |
| `is_superset` | `IsSupersetOf(IEnumerable<T>)` | `bool` | `other` の上位集合かどうかを判定 | [例](../../examples/System.Collections/HashSet.md#is_superset) |
| `is_proper_subset` | `IsProperSubsetOf(IEnumerable<T>)` | `bool` | `other` の真部分集合かどうかを判定 | [例](../../examples/System.Collections/HashSet.md#is_proper_subset) |
| `is_proper_superset` | `IsProperSupersetOf(IEnumerable<T>)` | `bool` | `other` の真上位集合かどうかを判定 | [例](../../examples/System.Collections/HashSet.md#is_proper_superset) |
| `overlaps` | `Overlaps(IEnumerable<T>)` | `bool` | `other` と共通要素が 1 つ以上あるかを判定 | [例](../../examples/System.Collections/HashSet.md#overlaps) |
| `is_disjoint` | `!Overlaps(...)`（Rust 慣習） | `bool` | `other` と共通要素が 1 つもないかを判定 | [例](../../examples/System.Collections/HashSet.md#is_disjoint) |
| `union_with` | `UnionWith(IEnumerable<T>)` | `()` | 和集合：他方の要素をすべて追加 | [例](../../examples/System.Collections/HashSet.md#union_with) |
| `intersect_with` | `IntersectWith(IEnumerable<T>)` | `()` | 積集合：`other` にも含まれる要素のみ残す | [例](../../examples/System.Collections/HashSet.md#intersect_with) |
| `except_with` | `ExceptWith(IEnumerable<T>)` | `()` | 差集合：`other` に含まれる要素を除去 | [例](../../examples/System.Collections/HashSet.md#except_with) |
| `symmetric_difference_with` | `SymmetricExceptWith(IEnumerable<T>)` | `()` | 対称差集合：どちらか一方のみにある要素を残す | [例](../../examples/System.Collections/HashSet.md#symmetric_difference_with) |

### `HashSet<AsciiIgnoreCase<String>>` 専用メソッド

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `insert_str` | `Add(String)`（`OrdinalIgnoreCase`） | `bool` | `&str` で ASCII 大小無視追加（既存時は確保なし） | [例](../../examples/System.Collections/HashSet.md#insert_str) |
| `contains_str` | `Contains(String)`（`OrdinalIgnoreCase`） | `bool` | `&str` で ASCII 大小無視含有判定（ヒープ確保なし） | [例](../../examples/System.Collections/HashSet.md#contains_str) |
| `remove_str` | `Remove(String)`（`OrdinalIgnoreCase`） | `bool` | `&str` で ASCII 大小無視削除（ヒープ確保なし） | [例](../../examples/System.Collections/HashSet.md#remove_str) |

---

## メソッド詳細

### new

[コード例を見る](../../examples/System.Collections/HashSet.md#new)

```rust
pub fn new() -> Self
```

空の `HashSet<T>` を生成します。最初の要素が追加されるまでヒープ確保を行いません。

* **引数：** なし
* **戻り値：** 空の `HashSet<T>`

### with_capacity

[コード例を見る](../../examples/System.Collections/HashSet.md#with_capacity)

```rust
pub fn with_capacity(capacity: usize) -> Self
```

指定した要素数 `capacity` を再ハッシュなしで格納できるよう内部テーブルを確保して `HashSet<T>` を生成します。

* **引数：** `capacity` — 事前確保する要素数
* **戻り値：** 指定容量を持つ空の `HashSet<T>`
* **境界挙動：** `capacity == 0` の場合はヒープ確保を行わず `new()` と同等に動作します。

### count

[コード例を見る](../../examples/System.Collections/HashSet.md#count)

```rust
pub fn count(&self) -> usize
```

現在セットに格納されている要素数を返します（.NET の `Count` プロパティ相当）。

* **引数：** なし
* **戻り値：** 要素数

### len

[コード例を見る](../../examples/System.Collections/HashSet.md#len)

```rust
pub fn len(&self) -> usize
```

現在セットに格納されている要素数を返します（Rust 標準慣習名）。`count()` と同一の値を返します。

* **引数：** なし
* **戻り値：** 要素数

### is_empty

[コード例を見る](../../examples/System.Collections/HashSet.md#is_empty)

```rust
pub fn is_empty(&self) -> bool
```

セットに要素が 1 つも格納されていないかどうかを判定します。

* **引数：** なし
* **戻り値：** 空であれば `true`、要素が 1 つ以上あれば `false`

### capacity

[コード例を見る](../../examples/System.Collections/HashSet.md#capacity)

```rust
pub fn capacity(&self) -> usize
```

現在の内部バッファで再ハッシュなしに保持できる最大要素数を返します。

* **引数：** なし
* **戻り値：** 最大格納可能要素数（未確保時は `0`）

### clear

[コード例を見る](../../examples/System.Collections/HashSet.md#clear)

```rust
pub fn clear(&mut self)
```

確保済みの内部メモリ容量を保持したまま、セット内の全要素を削除します。

* **引数：** なし
* **戻り値：** なし

### reserve

[コード例を見る](../../examples/System.Collections/HashSet.md#reserve)

```rust
pub fn reserve(&mut self, additional: usize)
```

現在の要素数に加えて、さらに `additional` 個の要素を再ハッシュなしで追加できるよう内部テーブルの容量を事前確保します。

* **引数：** `additional` — 追加で格納予定の要素数
* **戻り値：** なし
* **境界挙動：** `additional == 0` の場合は何もしません。

### shrink_to_fit

[コード例を見る](../../examples/System.Collections/HashSet.md#shrink_to_fit)

```rust
pub fn shrink_to_fit(&mut self)
```

現在の要素数に合わせて内部テーブルを必要最小限の容量へ縮小します。要素が 0 個の場合は内部バッファを解放して `capacity()` が `0` になります。

* **引数：** なし
* **戻り値：** なし

### retain

[コード例を見る](../../examples/System.Collections/HashSet.md#retain)

```rust
pub fn retain<F>(&mut self, mut f: F)
where
    F: FnMut(&T) -> bool,
```

すべての要素に対してクロージャ `f(&elem)` を呼び出し、`true` を返した要素だけを残して `false` を返した要素を削除します。

* **引数：** `f` — 各要素を保持するかどうかを判定する述語
* **戻り値：** なし

### iter

[コード例を見る](../../examples/System.Collections/HashSet.md#iter)

```rust
pub fn iter(&self) -> SetIter<'_, T>
```

セット内の全要素への不変参照 `&T` を巡回するイテレータ [`SetIter<'_, T>`](./types/HashSetIterators.md) を返します。

* **引数：** なし
* **戻り値：** `SetIter<'_, T>`（巡回順は非決定）

### insert

[コード例を見る](../../examples/System.Collections/HashSet.md#insert)

```rust
pub fn insert(&mut self, value: T) -> bool
where
    T: Eq + Hash,
```

指定した要素 `value` をセットに追加します。

* **引数：** `value` — 追加する要素
* **戻り値：** 新規に追加された場合は `true`、等価な要素が既に存在していた場合は既存要素を変更せず `false`

### add

[コード例を見る](../../examples/System.Collections/HashSet.md#add)

```rust
pub fn add(&mut self, value: T) -> bool
where
    T: Eq + Hash,
```

`insert` の .NET `HashSet<T>.Add` 互換エイリアスです。

* **引数：** `value` — 追加する要素
* **戻り値：** 新規追加時は `true`、既存時は `false`

### contains

[コード例を見る](../../examples/System.Collections/HashSet.md#contains)

```rust
pub fn contains<Q>(&self, value: &Q) -> bool
where
    T: Eq + Hash + Borrow<Q>,
    Q: Hash + Eq + ?Sized,
```

指定した値 `value` がセットに含まれているかを判定します。`T: Borrow<Q>` により、`HashSet<String>` に対して `&str` を直接渡して検索できます。

* **引数：** `value` — 検索する値への参照
* **戻り値：** 含まれていれば `true`、含まれていなければ `false`

### remove

[コード例を見る](../../examples/System.Collections/HashSet.md#remove)

```rust
pub fn remove<Q>(&mut self, value: &Q) -> bool
where
    T: Eq + Hash + Borrow<Q>,
    Q: Hash + Eq + ?Sized,
```

指定した値 `value` をセットから削除します。`T: Borrow<Q>` により `HashSet<String>` から `&str` で検索・削除できます。

* **引数：** `value` — 削除する値への参照
* **戻り値：** 要素が存在して削除された場合は `true`、存在しなかった場合は `false`

### is_subset

[コード例を見る](../../examples/System.Collections/HashSet.md#is_subset)

```rust
pub fn is_subset(&self, other: &Self) -> bool
where
    T: Eq + Hash,
```

このセットのすべての要素が `other` に含まれているか（部分集合 $A \subseteq B$）を判定します。空集合および自身との比較は常に `true` です。

* **引数：** `other` — 比較対象のセット
* **戻り値：** 部分集合であれば `true`

### is_superset

[コード例を見る](../../examples/System.Collections/HashSet.md#is_superset)

```rust
pub fn is_superset(&self, other: &Self) -> bool
where
    T: Eq + Hash,
```

`other` のすべての要素がこのセットに含まれているか（上位集合 $A \supseteq B$）を判定します。

* **引数：** `other` — 比較対象のセット
* **戻り値：** 上位集合であれば `true`

### overlaps

[コード例を見る](../../examples/System.Collections/HashSet.md#overlaps)

```rust
pub fn overlaps(&self, other: &Self) -> bool
where
    T: Eq + Hash,
```

このセットと `other` に共通して含まれる要素が 1 つ以上存在するかを判定します。要素数の少ない方を走査して高速に判定します。

* **引数：** `other` — 比較対象のセット
* **戻り値：** 共通要素が 1 つ以上あれば `true`

### union_with

[コード例を見る](../../examples/System.Collections/HashSet.md#union_with)

```rust
pub fn union_with<I>(&mut self, other: I)
where
    T: Eq + Hash,
    I: IntoIterator<Item = T>,
```

和集合演算（$A \leftarrow A \cup B$）として、`other` が生成するすべての要素をこのセットへ追加します。

* **引数：** `other` — 追加要素を生成するイテレータ（別の `HashSet`、スライス変換、`Vec` 等）
* **戻り値：** なし

### intersect_with

[コード例を見る](../../examples/System.Collections/HashSet.md#intersect_with)

```rust
pub fn intersect_with(&mut self, other: &Self)
where
    T: Eq + Hash,
```

積集合演算（$A \leftarrow A \cap B$）として、このセットから `other` に含まれない要素をすべて削除します。

* **引数：** `other` — 積集合を取る相手セット
* **戻り値：** なし

### except_with

[コード例を見る](../../examples/System.Collections/HashSet.md#except_with)

```rust
pub fn except_with(&mut self, other: &Self)
where
    T: Eq + Hash,
```

差集合演算（$A \leftarrow A \setminus B$）として、このセットから `other` に含まれる要素をすべて取り除きます。

* **引数：** `other` — 取り除く要素を持つセット
* **戻り値：** なし

### is_disjoint

[コード例を見る](../../examples/System.Collections/HashSet.md#is_disjoint)

```rust
pub fn is_disjoint(&self, other: &Self) -> bool
where
    T: Eq + Hash,
```

このセットと `other` に共通する要素が 1 つもないか（互いに素 $A \cap B = \emptyset$）を判定します。`!self.overlaps(other)` と等価です。

* **引数：** `other` — 比較対象のセット
* **戻り値：** 共通要素が 1 つもなければ `true`

### is_proper_subset

[コード例を見る](../../examples/System.Collections/HashSet.md#is_proper_subset)

```rust
pub fn is_proper_subset(&self, other: &Self) -> bool
where
    T: Eq + Hash,
```

このセットが `other` の真部分集合（$A \subsetneq B$、すなわち要素数が厳密に少なく、かつ全要素が `other` に含まれる）であるかを判定します。

* **引数：** `other` — 比較対象のセット
* **戻り値：** 真部分集合であれば `true`（等しいセット同士では `false`）

### is_proper_superset

[コード例を見る](../../examples/System.Collections/HashSet.md#is_proper_superset)

```rust
pub fn is_proper_superset(&self, other: &Self) -> bool
where
    T: Eq + Hash,
```

このセットが `other` の真上位集合（$A \supsetneq B$）であるかを判定します。

* **引数：** `other` — 比較対象のセット
* **戻り値：** 真上位集合であれば `true`（等しいセット同士では `false`）

### symmetric_difference_with

[コード例を見る](../../examples/System.Collections/HashSet.md#symmetric_difference_with)

```rust
pub fn symmetric_difference_with<I>(&mut self, other: I)
where
    T: Eq + Hash,
    I: IntoIterator<Item = T>,
```

対称差集合演算（$A \leftarrow A \triangle B$）として、このセットと `other` のどちらか一方のみに含まれる要素を残します。

* **引数：** `other` — 比較対象の要素列を生成するイテレータ
* **戻り値：** なし
* **境界挙動：** `other` 内に同一要素が複数回現れても事前に一意化されるため、重複回数によって結果が反転することはありません。

### insert_str

[コード例を見る](../../examples/System.Collections/HashSet.md#insert_str)

```rust
impl HashSet<AsciiIgnoreCase<String>> {
    pub fn insert_str(&mut self, value: &str) -> bool
}
```

`HashSet<AsciiIgnoreCase<String>>` 専用のメソッドです。`&str` を用いて ASCII 大文字・小文字を区別せずに追加します。既に等価なキーが存在する場合は `String` のヒープ確保を行わずに `false` を返します。

* **引数：** `value` — 追加する文字列スライス
* **戻り値：** 新規追加時は `true`、既存時は `false`

### contains_str

[コード例を見る](../../examples/System.Collections/HashSet.md#contains_str)

```rust
impl HashSet<AsciiIgnoreCase<String>> {
    pub fn contains_str(&self, value: &str) -> bool
}
```

`HashSet<AsciiIgnoreCase<String>>` 専用のメソッドです。ヒープ確保なしで ASCII 大文字・小文字を区別せずに含有判定を行います。

* **引数：** `value` — 検索する文字列スライス
* **戻り値：** 含まれていれば `true`

### remove_str

[コード例を見る](../../examples/System.Collections/HashSet.md#remove_str)

```rust
impl HashSet<AsciiIgnoreCase<String>> {
    pub fn remove_str(&mut self, value: &str) -> bool
}
```

`HashSet<AsciiIgnoreCase<String>>` 専用のメソッドです。ヒープ確保なしで ASCII 大文字・小文字を区別せずに検索・削除を行います。

* **引数：** `value` — 削除する文字列スライス
* **戻り値：** 削除できた場合は `true`、存在しなかった場合は `false`
