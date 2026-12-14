[サンプル集トップ](../index.md) > System.Collections ｜ [仕様リファレンスへ戻る](../../docs/System.Collections/index.md)

# System.Collections コード例一覧

`dotrs::System::Collections` 名前空間の主役 5 型に対応するコンパイル可能なコード例ページ一覧です。

| 主役型 / 機能 | コード例 | 仕様リファレンス | 主な収録内容 |
| :--- | :--- | :--- | :--- |
| `Dictionary<K, V>` | [Dictionary](./Dictionary.md) | [仕様](../../docs/System.Collections/Dictionary.md) | 挿入・安全検索（`get`/`try_get`/`get_or`）・`entry` API・容量管理・`*_str` ゼロ確保操作 |
| `OrderedDictionary<K, V>` | [OrderedDictionary](./OrderedDictionary.md) | [仕様](../../docs/System.Collections/OrderedDictionary.md) | 挿入順序保持・位置指定操作（`get_at`/`try_insert_at`/`remove_at`）・`swap_remove`・イテレータ |
| `HashSet<T>` | [HashSet](./HashSet.md) | [仕様](../../docs/System.Collections/HashSet.md) | 要素追加/削除・和積差対称差・部分集合/真部分集合判定・`*_str` 操作 |
| `PriorityQueue<TElement, TPriority>` | [PriorityQueue](./PriorityQueue.md) | [仕様](../../docs/System.Collections/PriorityQueue.md) | 非 `Ord` 要素のキュー操作・`enqueue_dequeue`・一括ヒープ構築・`into_sorted_vec` |
| `AsciiIgnoreCase<S>` | [AsciiIgnoreCase](./AsciiIgnoreCase.md) | [仕様](../../docs/System.Collections/AsciiIgnoreCase.md) | 大文字小文字非区別比較・順序付け・`Dictionary`/`HashSet` でのゼロ確保利用 |
