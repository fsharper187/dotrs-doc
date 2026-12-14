[仕様トップ](../../index.md) > [System.Collections](../index.md) > DictionaryIterators ｜ [この型のコード例一覧へ](../../../examples/System.Collections/types/DictionaryIterators.md)

# DictionaryIterators (`Iter`, `IterMut`, `IntoIter`, `Keys`, `Values`)

[`Dictionary<K, V>`](../Dictionary.md) の各種巡回メソッドおよび `IntoIterator` 実装が返すイテレータ型群です。すべて `Iterator` と `ExactSizeIterator` を実装しており、残り要素数 `len()` を $O(1)$ で正確に取得できます。

* **名前空間：** `dotrs::System::Collections`
* **対応する .NET 11 型：** `Dictionary<TKey, TValue>.Enumerator` / `KeyCollection.Enumerator` / `ValueCollection.Enumerator`
* **必要な Cargo Feature：** なし（常時有効）

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点**
> * **型別の独立イテレータと可変参照巡回：** `.NET` の `Enumerator`（`KeyValuePair<TKey, TValue>`）と異なり、不変参照（`Iter`）・可変値参照（`IterMut`）・所有権消費（`IntoIter`）・キー専用（`Keys`）・値専用（`Values`）をそれぞれ独立したゼロコストラッパー型として提供しています。
> * **非決定な巡回順序：** `Dictionary` はランダムシードを用いたオープンアドレスハッシュテーブルであるため、各イテレータの巡回順序は実行ごとに異なり、挿入順序は保持されません。挿入順序を維持した巡回が必要な場合は [`OrderedDictionary`](../OrderedDictionary.md) と [`OrderedDictionaryIterators`](./OrderedDictionaryIterators.md) を使用してください。
> * **実装トレイト範囲：** 5 型すべてが `Iterator`（`next`, `size_hint`）および `ExactSizeIterator` を直接実装しています（`FusedIterator` や `DoubleEndedIterator` は未実装です）。
> * **ステージング領域の可視性：** [`Entry::and_modify`](./Entry.md#entry_and_modify) 後にステージング中のエントリがある場合、`Iter` / `Keys` / `Values` はスロット列の巡回後にステージングエントリも漏れなく出力します（`IterMut` と `IntoIter` は生成時にステージングをテーブルへ書き戻します）。

---

## 型定義・トレイト実装一覧

| イテレータ型 | 生成元メソッド / `IntoIterator` | `Iterator::Item` | 実装トレイト |
| :--- | :--- | :--- | :--- |
| `Iter<'a, K, V>` | `Dictionary::iter(&self)` / `&Dictionary` | `(&'a K, &'a V)` | `Iterator`, `ExactSizeIterator` |
| `IterMut<'a, K, V>` | `Dictionary::iter_mut(&mut self)` / `&mut Dictionary` | `(&'a K, &'a mut V)` | `Iterator`, `ExactSizeIterator` |
| `IntoIter<K, V>` | `Dictionary::into_iter(self)` | `(K, V)` | `Iterator`, `ExactSizeIterator` |
| `Keys<'a, K, V>` | `Dictionary::keys(&self)` | `&'a K` | `Iterator`, `ExactSizeIterator` |
| `Values<'a, K, V>` | `Dictionary::values(&self)` | `&'a V` | `Iterator`, `ExactSizeIterator` |

```rust
pub struct Iter<'a, K, V> { /* 内部フィールド非公開 */ }
pub struct IterMut<'a, K, V> { /* 内部フィールド非公開 */ }
pub struct IntoIter<K, V> { /* 内部フィールド非公開 */ }
pub struct Keys<'a, K, V> { /* 内部フィールド非公開 */ }
pub struct Values<'a, K, V> { /* 内部フィールド非公開 */ }
```

---

## メソッド一覧

| 型 | メソッド | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `Iter<'a, K, V>` | `next` | `Option<(&'a K, &'a V)>` | 次の `(キー参照, 値参照)` ペアを取得 | [例](../../../examples/System.Collections/types/DictionaryIterators.md#iter_next) |
| `Iter<'a, K, V>` | `size_hint` | `(usize, Option<usize>)` | 残り正確な要素数 `(remaining, Some(remaining))` を取得 | [例](../../../examples/System.Collections/types/DictionaryIterators.md#iter_size_hint) |
| `IterMut<'a, K, V>` | `next` | `Option<(&'a K, &'a mut V)>` | 次の `(キー参照, 値の可変参照)` ペアを取得 | [例](../../../examples/System.Collections/types/DictionaryIterators.md#iter_mut_next) |
| `IterMut<'a, K, V>` | `size_hint` | `(usize, Option<usize>)` | 残り正確な要素数 `(remaining, Some(remaining))` を取得 | [例](../../../examples/System.Collections/types/DictionaryIterators.md#iter_mut_size_hint) |
| `IntoIter<K, V>` | `next` | `Option<(K, V)>` | 次の所有権付き `(キー, 値)` ペアを取得 | [例](../../../examples/System.Collections/types/DictionaryIterators.md#into_iter_next) |
| `IntoIter<K, V>` | `size_hint` | `(usize, Option<usize>)` | 残り正確な要素数 `(remaining, Some(remaining))` を取得 | [例](../../../examples/System.Collections/types/DictionaryIterators.md#into_iter_size_hint) |
| `Keys<'a, K, V>` | `next` | `Option<&'a K>` | 次のキー参照を取得 | [例](../../../examples/System.Collections/types/DictionaryIterators.md#keys_next) |
| `Keys<'a, K, V>` | `size_hint` | `(usize, Option<usize>)` | 残り正確な要素数 `(remaining, Some(remaining))` を取得 | [例](../../../examples/System.Collections/types/DictionaryIterators.md#keys_size_hint) |
| `Values<'a, K, V>` | `next` | `Option<&'a V>` | 次の値参照を取得 | [例](../../../examples/System.Collections/types/DictionaryIterators.md#values_next) |
| `Values<'a, K, V>` | `size_hint` | `(usize, Option<usize>)` | 残り正確な要素数 `(remaining, Some(remaining))` を取得 | [例](../../../examples/System.Collections/types/DictionaryIterators.md#values_size_hint) |

---

## メソッド詳細

### iter_next

[コード例を見る](../../../examples/System.Collections/types/DictionaryIterators.md#iter_next)

```rust
// impl<'a, K, V> Iterator for Iter<'a, K, V>
fn next(&mut self) -> Option<(&'a K, &'a V)>
```

内部スロット配列を走査し、次に格納されている `(&'a K, &'a V)` ペアを返します。ステージング中のエントリがある場合はスロット配列走査後に返却し、終端に到達した場合は `None` を返します。

* **引数：** なし
* **戻り値：** 次のキーと値の参照ペア（終端時は `None`）

### iter_size_hint

[コード例を見る](../../../examples/System.Collections/types/DictionaryIterators.md#iter_size_hint)

```rust
// impl<'a, K, V> Iterator for Iter<'a, K, V>
fn size_hint(&self) -> (usize, Option<usize>)
```

残りの正確な要素数 `remaining` に基づいて `(remaining, Some(remaining))` を返します。`ExactSizeIterator::len()` でも同じ正確な残り件数を取得できます。

* **引数：** なし
* **戻り値：** `(remaining, Some(remaining))`

### iter_mut_next

[コード例を見る](../../../examples/System.Collections/types/DictionaryIterators.md#iter_mut_next)

```rust
// impl<'a, K, V> Iterator for IterMut<'a, K, V>
fn next(&mut self) -> Option<(&'a K, &'a mut V)>
```

キーの不変参照と値の可変参照のペア `(&'a K, &'a mut V)` を順次返します。ハッシュテーブルの不変性を保つため、キーの可変参照は返されません。

* **引数：** なし
* **戻り値：** 次のキー参照と値の可変参照（終端時は `None`）

### iter_mut_size_hint

[コード例を見る](../../../examples/System.Collections/types/DictionaryIterators.md#iter_mut_size_hint)

```rust
// impl<'a, K, V> Iterator for IterMut<'a, K, V>
fn size_hint(&self) -> (usize, Option<usize>)
```

残りの正確な要素数 `(remaining, Some(remaining))` を返します。

* **引数：** なし
* **戻り値：** `(remaining, Some(remaining))`

### into_iter_next

[コード例を見る](../../../examples/System.Collections/types/DictionaryIterators.md#into_iter_next)

```rust
// impl<K, V> Iterator for IntoIter<K, V>
fn next(&mut self) -> Option<(K, V)>
```

`Dictionary<K, V>` から所有権をムーブして次の `(K, V)` ペアを取り出します。終端に到達すると `None` を返します。

* **引数：** なし
* **戻り値：** 次の所有権付き `(K, V)` ペア（終端時は `None`）

### into_iter_size_hint

[コード例を見る](../../../examples/System.Collections/types/DictionaryIterators.md#into_iter_size_hint)

```rust
// impl<K, V> Iterator for IntoIter<K, V>
fn size_hint(&self) -> (usize, Option<usize>)
```

残りの正確な要素数 `(remaining, Some(remaining))` を返します。

* **引数：** なし
* **戻り値：** `(remaining, Some(remaining))`

### keys_next

[コード例を見る](../../../examples/System.Collections/types/DictionaryIterators.md#keys_next)

```rust
// impl<'a, K, V> Iterator for Keys<'a, K, V>
fn next(&mut self) -> Option<&'a K>
```

次のキーへの不変参照 `&'a K` を返します。内部で `Iter::next()` を呼び出してキー部分のみを取り出します。

* **引数：** なし
* **戻り値：** 次のキーへの参照（終端時は `None`）

### keys_size_hint

[コード例を見る](../../../examples/System.Collections/types/DictionaryIterators.md#keys_size_hint)

```rust
// impl<'a, K, V> Iterator for Keys<'a, K, V>
fn size_hint(&self) -> (usize, Option<usize>)
```

残りの正確なキー数 `(remaining, Some(remaining))` を返します。

* **引数：** なし
* **戻り値：** `(remaining, Some(remaining))`

### values_next

[コード例を見る](../../../examples/System.Collections/types/DictionaryIterators.md#values_next)

```rust
// impl<'a, K, V> Iterator for Values<'a, K, V>
fn next(&mut self) -> Option<&'a V>
```

次の値への不変参照 `&'a V` を返します。内部で `Iter::next()` を呼び出して値部分のみを取り出します。

* **引数：** なし
* **戻り値：** 次の値への参照（終端時は `None`）

### values_size_hint

[コード例を見る](../../../examples/System.Collections/types/DictionaryIterators.md#values_size_hint)

```rust
// impl<'a, K, V> Iterator for Values<'a, K, V>
fn size_hint(&self) -> (usize, Option<usize>)
```

残りの正確な値数 `(remaining, Some(remaining))` を返します。

* **引数：** なし
* **戻り値：** `(remaining, Some(remaining))`
