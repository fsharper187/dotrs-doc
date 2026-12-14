[仕様トップ](../index.md) > System.Collections ｜ [この名前空間のコード例一覧へ](../../examples/System.Collections/index.md)

# System.Collections

`dotrs::System::Collections` は、外部クレート依存ゼロ・`#![no_std]` + `alloc` 環境で動作する汎用コレクション群を提供する名前空間です。ハッシュベース連想配列・順序保持辞書・集合・二分ヒープ優先度キュー・ASCII 大文字小文字非区別ラッパーを備えており、すべての型が `panic = "abort"` 下でも安全に動作する Panic-Free API で設計されています。

* **必要な Cargo Feature：** なし（常時有効）
* **prelude 再公開：** `use dotrs::prelude::*;` により `Dictionary`, `OrderedDictionary`, `HashSet`, `PriorityQueue`, `AsciiIgnoreCase`, `List`, `Queue`, `SortedDictionary` がインポートされます（`SortedSet` は `dotrs::System::Collections::SortedSet` から参照できます）。

## 収録型一覧

| 主役型 / 機能 | Rust パス | 対応する .NET 11 型 | 必要な Feature | 概要 |
| :--- | :--- | :--- | :--- | :--- |
| [Dictionary](./Dictionary.md) | `dotrs::System::Collections::Dictionary<K, V>` | `System.Collections.Generic.Dictionary<TKey, TValue>` | なし（常時有効） | オープンアドレス法＋SipHash-1-3 による高速ハッシュ連想配列 |
| [OrderedDictionary](./OrderedDictionary.md) | `dotrs::System::Collections::OrderedDictionary<K, V>` | `System.Collections.Generic.OrderedDictionary<TKey, TValue>` | なし（常時有効） | 挿入順序の保持と $O(1)$ キー検索・$O(1)$ インデックス参照を両立する辞書 |
| [HashSet](./HashSet.md) | `dotrs::System::Collections::HashSet<T>` | `System.Collections.Generic.HashSet<T>` | なし（常時有効） | 重複のない要素管理と各種集合演算を提供するハッシュセット |
| [PriorityQueue](./PriorityQueue.md) | `dotrs::System::Collections::PriorityQueue<TElement, TPriority>` | `System.Collections.Generic.PriorityQueue<TElement, TPriority>` | なし（常時有効） | 最小優先度を先頭に取り出す二分ヒープ優先度付きキュー |
| [AsciiIgnoreCase](./AsciiIgnoreCase.md) | `dotrs::System::Collections::AsciiIgnoreCase<S>` | `System.StringComparer.OrdinalIgnoreCase` | なし（常時有効） | ASCII 大文字・小文字を区別せず比較・ハッシュ化するキーラッパー |

> [!NOTE]
> **補助型・エイリアス型について**
> * `List<T>`（`Vec<T>`）、`Queue<T>`（`VecDeque<T>`）、`SortedDictionary<K, V>`（`BTreeMap<K, V>`）、`SortedSet<T>`（`BTreeSet<T>`）は Rust `alloc` コレクションの型エイリアスとして同名前空間に定義されています。
> * `Entry` / `OccupiedEntry` / `VacantEntry` および各コレクションのイテレータ型（`Iter`, `OrderedIter`, `SetIter`, `PriorityQueueIter` 群）は、それぞれの主役型ページ（[Dictionary](./Dictionary.md)・[OrderedDictionary](./OrderedDictionary.md)・[HashSet](./HashSet.md)・[PriorityQueue](./PriorityQueue.md)）から詳細仕様へリンクされています。
