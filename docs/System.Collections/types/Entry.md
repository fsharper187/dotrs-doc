[仕様トップ](../../index.md) > [System.Collections](../index.md) > Entry ｜ [この型のコード例一覧へ](../../../examples/System.Collections/types/Entry.md)

# Entry (`Entry`, `OccupiedEntry`, `VacantEntry`)

[`Dictionary::entry`](../Dictionary.md) が返すエントリビュー型群です。キーの検索を 1 回だけ行い、キーが既に存在する場合（`Occupied`）と未登録の場合（`Vacant`）の双方に対して、インプレース更新・遅延挿入・条件付き削除を安全に実行できます。

* **名前空間：** `dotrs::System::Collections`
* **対応する .NET 11 型：** なし（Rust 標準 `Entry` API に準拠した独自設計。一部は .NET の `CollectionsMarshal.GetValueRefOrAddDefault` 相当）
* **必要な Cargo Feature：** なし（常時有効）

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点**
> * **Rust 借用チェッカと両立する安全なエントリ操作：** .NET では `CollectionsMarshal.GetValueRefOrAddDefault` 等で `ref TValue` を扱う際にコレクション変更によるダングリングリスクがありますが、`dotrs` では `&mut self` の排他借用を保った `Entry<'a, K, V>` によりコンパイル時に安全性を保証します。
> * **ステージング保護による整合性維持：** `OccupiedEntry` は内部で一時ステージング領域を保持するため、`and_modify` だけを呼んでそのまま `Entry` を破棄（ドロップ）した場合でも、後続の `get` / `iter` / `clone` / `insert` 等で変更内容が失われず即座に反映されます。

---

## 型定義・バリアント一覧

### `Entry<'a, K, V>`

```rust
pub enum Entry<'a, K, V> {
    Occupied(OccupiedEntry<'a, K, V>),
    Vacant(VacantEntry<'a, K, V>),
}
```

| バリアント | ペイロード | 意味 |
| :--- | :--- | :--- |
| `Occupied` | `OccupiedEntry<'a, K, V>` | 指定したキーが既に `Dictionary` 内に存在している状態 |
| `Vacant` | `VacantEntry<'a, K, V>` | 指定したキーが `Dictionary` 内にまだ存在していない状態 |

* **トレイト実装：** `impl<K: fmt::Debug, V: fmt::Debug> fmt::Debug for Entry<'_, K, V>`

### `OccupiedEntry<'a, K, V>`

```rust
pub struct OccupiedEntry<'a, K, V> { /* 内部フィールド非公開 */ }
```

* **トレイト実装：** `impl<K: fmt::Debug, V: fmt::Debug> fmt::Debug for OccupiedEntry<'_, K, V>`

### `VacantEntry<'a, K, V>`

```rust
pub struct VacantEntry<'a, K, V> { /* 内部フィールド非公開 */ }
```

* **トレイト実装：** `impl<K: fmt::Debug, V> fmt::Debug for VacantEntry<'_, K, V>`

---

## メソッド一覧

### `Entry<'a, K, V>` のメソッド

| メソッド | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- |
| `or_insert` | `&'a mut V` | 既存値または指定値 `default` を挿入して可変参照を返却 | [例](../../../examples/System.Collections/types/Entry.md#entry_or_insert) |
| `or_insert_with` | `&'a mut V` | 不在時のみクロージャ `default()` の結果を挿入して可変参照を返却 | [例](../../../examples/System.Collections/types/Entry.md#entry_or_insert_with) |
| `or_insert_with_key` | `&'a mut V` | 不在時のみキー参照 `&K` から値を生成・挿入して可変参照を返却 | [例](../../../examples/System.Collections/types/Entry.md#entry_or_insert_with_key) |
| `or_default` | `&'a mut V` | 不在時に `V::default()` を挿入して可変参照を返却 | [例](../../../examples/System.Collections/types/Entry.md#entry_or_default) |
| `and_modify` | `Self` | 既存時のみクロージャで値をインプレース変更して `self` を返却 | [例](../../../examples/System.Collections/types/Entry.md#entry_and_modify) |
| `key` | `&K` | このエントリが指すキーへの参照を返却 | [例](../../../examples/System.Collections/types/Entry.md#entry_key) |

### `OccupiedEntry<'a, K, V>` のメソッド

| メソッド | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- |
| `key` | `&K` | 格納されているキーへの参照を返却 | [例](../../../examples/System.Collections/types/Entry.md#occupied_entry_key) |
| `get` | `&V` | 格納されている値への不変参照を返却 | [例](../../../examples/System.Collections/types/Entry.md#occupied_entry_get) |
| `get_mut` | `&mut V` | 格納されている値への可変参照を返却 | [例](../../../examples/System.Collections/types/Entry.md#occupied_entry_get_mut) |
| `into_mut` | `&'a mut V` | エントリを消費し、辞書寿命 `'a` の可変参照へ変換 | [例](../../../examples/System.Collections/types/Entry.md#occupied_entry_into_mut) |
| `insert` | `V` | 値を上書きし、古い値を返却 | [例](../../../examples/System.Collections/types/Entry.md#occupied_entry_insert) |
| `remove` | `V` | エントリを辞書から削除して値を返却 | [例](../../../examples/System.Collections/types/Entry.md#occupied_entry_remove) |
| `remove_entry` | `(K, V)` | エントリを辞書から削除して `(キー, 値)` の組を返却 | [例](../../../examples/System.Collections/types/Entry.md#occupied_entry_remove_entry) |

### `VacantEntry<'a, K, V>` のメソッド

| メソッド | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- |
| `key` | `&K` | 挿入予定のキーへの参照を返却 | [例](../../../examples/System.Collections/types/Entry.md#vacant_entry_key) |
| `into_key` | `K` | 挿入を行わずにキーの所有権を取り出す | [例](../../../examples/System.Collections/types/Entry.md#vacant_entry_into_key) |
| `insert` | `&'a mut V` | キーと値を挿入し、値への可変参照を返却 | [例](../../../examples/System.Collections/types/Entry.md#vacant_entry_insert) |

---

## メソッド詳細

### entry_or_insert

[コード例を見る](../../../examples/System.Collections/types/Entry.md#entry_or_insert)

```rust
// Entry<'a, K, V>
pub fn or_insert(self, default: V) -> &'a mut V
```

キーが存在する場合は既存値への可変参照を返し、存在しない場合は `default` を挿入してその可変参照を返します。

* **引数：** `default` — キー未登録時に挿入する値
* **戻り値：** 登録済み値への可変参照 `&'a mut V`

### entry_or_insert_with

[コード例を見る](../../../examples/System.Collections/types/Entry.md#entry_or_insert_with)

```rust
// Entry<'a, K, V>
pub fn or_insert_with<F: FnOnce() -> V>(self, default: F) -> &'a mut V
```

キーが存在する場合は既存値への可変参照を返し、存在しない場合のみクロージャ `default()` を評価して挿入します。初期値生成のコストが高い場合に不要な計算を回避できます。

* **引数：** `default` — キー未登録時のみ呼ばれる値生成クロージャ
* **戻り値：** 登録済み値への可変参照 `&'a mut V`

### entry_or_insert_with_key

[コード例を見る](../../../examples/System.Collections/types/Entry.md#entry_or_insert_with_key)

```rust
// Entry<'a, K, V>
pub fn or_insert_with_key<F: FnOnce(&K) -> V>(self, default: F) -> &'a mut V
```

キーが存在する場合は既存値への可変参照を返し、存在しない場合のみエントリ内のキー参照 `&K` を引数に `default(&key)` を呼び出して値を生成・挿入します。

* **引数：** `default` — キー参照を受け取って初期値を生成するクロージャ
* **戻り値：** 登録済み値への可変参照 `&'a mut V`

### entry_or_default

[コード例を見る](../../../examples/System.Collections/types/Entry.md#entry_or_default)

```rust
// Entry<'a, K, V>
pub fn or_default(self) -> &'a mut V
where
    V: Default,
```

キーが存在する場合は既存値への可変参照を返し、存在しない場合は `V::default()` を挿入してその可変参照を返します。

* **引数：** なし
* **戻り値：** 登録済み値への可変参照 `&'a mut V`

### entry_and_modify

[コード例を見る](../../../examples/System.Collections/types/Entry.md#entry_and_modify)

```rust
// Entry<'a, K, V>
pub fn and_modify<F: FnOnce(&mut V)>(mut self, f: F) -> Self
```

キーが既に存在する場合（`Entry::Occupied`）のみクロージャ `f(&mut value)` を呼び出して値をインプレースで変更し、`self` を返します。キー未登録（`Entry::Vacant`）の場合は何もせず `self` を返します。

* **引数：** `f` — 既存値を変更するクロージャ
* **戻り値：** 変更後の `Entry<'a, K, V>`（メソッドチェーン可能）

### entry_key

[コード例を見る](../../../examples/System.Collections/types/Entry.md#entry_key)

```rust
// Entry<'a, K, V>
pub fn key(&self) -> &K
```

このエントリが対象としているキーへの参照を返します。`Occupied` の場合は格納済みキー、`Vacant` の場合は挿入予定キーの参照を返します。

* **引数：** なし
* **戻り値：** キーへの不変参照 `&K`

### occupied_entry_key

[コード例を見る](../../../examples/System.Collections/types/Entry.md#occupied_entry_key)

```rust
// OccupiedEntry<'a, K, V>
pub fn key(&self) -> &K
```

既存エントリに格納されているキーへの参照を返します。

* **引数：** なし
* **戻り値：** キーへの不変参照 `&K`

### occupied_entry_get

[コード例を見る](../../../examples/System.Collections/types/Entry.md#occupied_entry_get)

```rust
// OccupiedEntry<'a, K, V>
pub fn get(&self) -> &V
```

既存エントリに格納されている値への不変参照を返します。

* **引数：** なし
* **戻り値：** 値への不変参照 `&V`

### occupied_entry_get_mut

[コード例を見る](../../../examples/System.Collections/types/Entry.md#occupied_entry_get_mut)

```rust
// OccupiedEntry<'a, K, V>
pub fn get_mut(&mut self) -> &mut V
```

既存エントリに格納されている値への可変参照を返します。返される参照の寿命は `&mut self` に紐づきます。

* **引数：** なし
* **戻り値：** 値への可変参照 `&mut V`

### occupied_entry_into_mut

[コード例を見る](../../../examples/System.Collections/types/Entry.md#occupied_entry_into_mut)

```rust
// OccupiedEntry<'a, K, V>
pub fn into_mut(self) -> &'a mut V
```

`OccupiedEntry` の所有権を消費し、元の `Dictionary` 借用寿命 `'a` を持つ値への可変参照へ変換します。

* **引数：** なし
* **戻り値：** 値への可変参照 `&'a mut V`

### occupied_entry_insert

[コード例を見る](../../../examples/System.Collections/types/Entry.md#occupied_entry_insert)

```rust
// OccupiedEntry<'a, K, V>
pub fn insert(&mut self, value: V) -> V
```

既存エントリの値を新しい値 `value` で上書きし、直前に格納されていた古い値を返します。

* **引数：** `value` — 新しく設定する値
* **戻り値：** 上書き前の古い値 `V`

### occupied_entry_remove

[コード例を見る](../../../examples/System.Collections/types/Entry.md#occupied_entry_remove)

```rust
// OccupiedEntry<'a, K, V>
pub fn remove(self) -> V
```

このエントリを `Dictionary` から削除し、格納されていた値を取り出して返します。

* **引数：** なし
* **戻り値：** 削除された値 `V`

### occupied_entry_remove_entry

[コード例を見る](../../../examples/System.Collections/types/Entry.md#occupied_entry_remove_entry)

```rust
// OccupiedEntry<'a, K, V>
pub fn remove_entry(self) -> (K, V)
```

このエントリを `Dictionary` から削除し、格納されていた `(キー, 値)` の組を取り出して返します。

* **引数：** なし
* **戻り値：** 削除された `(K, V)`

### vacant_entry_key

[コード例を見る](../../../examples/System.Collections/types/Entry.md#vacant_entry_key)

```rust
// VacantEntry<'a, K, V>
pub fn key(&self) -> &K
```

まだ辞書に登録されていない挿入予定キーへの参照を返します。

* **引数：** なし
* **戻り値：** キーへの不変参照 `&K`

### vacant_entry_into_key

[コード例を見る](../../../examples/System.Collections/types/Entry.md#vacant_entry_into_key)

```rust
// VacantEntry<'a, K, V>
pub fn into_key(self) -> K
```

辞書への挿入を行わずに `VacantEntry` を消費し、キーの所有権を取り出して返します。

* **引数：** なし
* **戻り値：** キーの所有権 `K`

### vacant_entry_insert

[コード例を見る](../../../examples/System.Collections/types/Entry.md#vacant_entry_insert)

```rust
// VacantEntry<'a, K, V>
pub fn insert(self, value: V) -> &'a mut V
```

保持しているキーと引数 `value` を `Dictionary` へ新規登録し、格納された値への可変参照 `&'a mut V` を返します。

* **引数：** `value` — 登録する値
* **戻り値：** 登録された値への可変参照 `&'a mut V`
