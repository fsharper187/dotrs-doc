[仕様トップ](../../index.md) > [System.Text](../index.md) > DecodeMap ｜ [この型のコード例一覧へ](../../../examples/System.Text/types/DecodeMap.md)

# DecodeMap

[`Encoding::decode_with_map`](../Encoding.md#decode_with_map) で使用する、バイト列から代替 UTF-8 文字列への $O(\log K)$ 置換マップ `DecodeMap<'a>` です。主に外字（PUA）コードの独自文字展開や、レガシー電文内の未定義・独自拡張バイト列の安全な文字列置換に使用します。

* **名前空間：** `dotrs::System::Text`
* **対応する .NET 11 型：** なし（dotrs 独自拡張；`DecoderFallback` による静的置換テーブル相当）
* **必要な Cargo Feature：** `encoding`（既定で有効）
* **導出トレイト：** `Clone`, `Debug`

```rust
#[derive(Clone, Debug)]
pub struct DecodeMap<'a> { /* 内部フィールド非公開 */ }
```

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点**
> * **ゼロヒープ構築オプション（`from_sorted_slice`）：** バイト列（`&[u8]` 辞書順）で昇順ソート済みの静的スライスから `const fn` によりヒープ確保なしで構築できます。
> * **外字（PUA）優先上書き：** `ShiftJis` の外字領域（ポインタ `8836..=10715`）および `Cp930`/`Cp939` の DBCS 外字領域（`U+E000..=U+F8FF`）では、通常の PUA デコードより先に `DecodeMap::lookup` が参照されるため、外字バイト列を任意の文字列へ置換できます。

## メソッド一覧

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `from_sorted_slice` | 独自拡張 | `Self` | バイト列昇順にソート済みの静的スライスからヒープ確保なしで構築します（`const fn`） | [例](../../../examples/System.Text/types/DecodeMap.md#from_sorted_slice) |
| `from_entries` | 独自拡張 | `Self` | 任意順序のスライスから探索用インデックスを構築してマップを生成します | [例](../../../examples/System.Text/types/DecodeMap.md#from_entries) |
| `lookup` | 独自拡張 | `Option<&'a str>` | 指定バイト列に対応する代替文字列を $O(\log K)$ 二分探索で検索します | [例](../../../examples/System.Text/types/DecodeMap.md#lookup) |

## メソッド詳細

### from_sorted_slice
[コード例を見る](../../../examples/System.Text/types/DecodeMap.md#from_sorted_slice)

```rust
pub const fn from_sorted_slice(entries: &'a [(&'a [u8], &'a str)]) -> Self
```

キーとなるバイト列（`&[u8]`）の辞書順で昇順ソート済みの静的スライスから、`order` インデックスを割り当てず（ヒープ確保ゼロで）`DecodeMap` を構築します。

* **引数：**
  * `entries: &'a [(&'a [u8], &'a str)]` — キー昇順に並んだ `(バイト列, 代替文字列)` ペアのスライス
* **戻り値：** 新しい `DecodeMap<'a>`
* **境界挙動：** ソートされていないスライスを渡した場合でもパニックは発生しませんが、二分探索が正しく一致しない場合があります（未ソートの場合は [`from_entries`](#from_entries) を使用してください）。

### from_entries
[コード例を見る](../../../examples/System.Text/types/DecodeMap.md#from_entries)

```rust
pub fn from_entries(entries: &'a [(&'a [u8], &'a str)]) -> Self
```

任意の順序で並んだ `(バイト列, 代替文字列)` スライスに対し、内部にソート済みインデックス配列（`Vec<usize>`）を構築して `DecodeMap` を生成します。元のスライスを変更する必要はありません。

* **引数：**
  * `entries: &'a [(&'a [u8], &'a str)]` — 任意順序の `(バイト列, 代替文字列)` ペアのスライス
* **戻り値：** インデックス構築済みの `DecodeMap<'a>`

### lookup
[コード例を見る](../../../examples/System.Text/types/DecodeMap.md#lookup)

```rust
pub fn lookup(&self, bytes: &[u8]) -> Option<&'a str>
```

指定されたバイト列 `bytes` に対応する代替文字列を二分探索（$O(\log K)$）で検索します。

* **引数：**
  * `bytes: &[u8]` — 検索するバイト列
* **戻り値：** 登録されている場合は `Some(&'a str)`、未登録の場合は `None`
