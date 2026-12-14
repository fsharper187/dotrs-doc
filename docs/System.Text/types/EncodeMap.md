[仕様トップ](../../index.md) > [System.Text](../index.md) > EncodeMap ｜ [この型のコード例一覧へ](../../../examples/System.Text/types/EncodeMap.md)

# EncodeMap

[`Encoding::encode_with_map`](../Encoding.md#encode_with_map) で使用する、`char` から代替 UTF-8 文字列への $O(\log K)$ 置換マップ `EncodeMap<'a>` です。対象エンコーディングで表現できない文字（旧字体・環境依存文字・絵文字等）や外字（PUA）を、代替文字（例：`'髙'` → `"高"`）や説明タグへ自動置換しながらエンコードする際に使用します。

* **名前空間：** `dotrs::System::Text`
* **対応する .NET 11 型：** なし（dotrs 独自拡張；`EncoderFallback` による静的置換テーブル相当）
* **必要な Cargo Feature：** `encoding`（既定で有効）
* **導出トレイト：** `Clone`, `Debug`

```rust
#[derive(Clone, Debug)]
pub struct EncodeMap<'a> { /* 内部フィールド非公開 */ }
```

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点**
> * **ゼロヒープ構築オプション（`from_sorted_slice`）：** `char`（Unicode スカラー値）昇順にソート済みの静的スライスから `const fn` によりヒープ確保なしで構築できます。
> * **外字（PUA）優先上書きと厳密検証：** `ShiftJis`（`U+E000..=U+E757`）や `Cp930`/`Cp939`（`U+E000..=U+F8FF`）の外字文字は既定の PUA エンコードより先に `EncodeMap::lookup` が確認されます。また、置換先の文字列はターゲットエンコーディングで厳密エンコードされるため（シフト状態も維持）、不正文字が混入しないことが保証されます。

## メソッド一覧

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `from_sorted_slice` | 独自拡張 | `Self` | `char` 昇順にソート済みの静的スライスからヒープ確保なしで構築します（`const fn`） | [例](../../../examples/System.Text/types/EncodeMap.md#from_sorted_slice) |
| `from_entries` | 独自拡張 | `Self` | 任意順序のスライスから探索用インデックスを構築してマップを生成します | [例](../../../examples/System.Text/types/EncodeMap.md#from_entries) |
| `lookup` | 独自拡張 | `Option<&'a str>` | 指定文字に対応する代替文字列を $O(\log K)$ 二分探索で検索します | [例](../../../examples/System.Text/types/EncodeMap.md#lookup) |

## メソッド詳細

### from_sorted_slice
[コード例を見る](../../../examples/System.Text/types/EncodeMap.md#from_sorted_slice)

```rust
pub const fn from_sorted_slice(entries: &'a [(char, &'a str)]) -> Self
```

文字コード（`char` の昇順）でソート済みの静的スライスから、追加のヒープ確保なしで `EncodeMap` を構築します。

* **引数：**
  * `entries: &'a [(char, &'a str)]` — 文字昇順に並んだ `(文字, 代替文字列)` ペアのスライス
* **戻り値：** 新しい `EncodeMap<'a>`
* **境界挙動：** 未ソートのスライスを渡した場合でもパニックしませんが、検索結果が不定になるため未ソートデータには [`from_entries`](#from_entries) を使用してください。

### from_entries
[コード例を見る](../../../examples/System.Text/types/EncodeMap.md#from_entries)

```rust
pub fn from_entries(entries: &'a [(char, &'a str)]) -> Self
```

任意順序の `(文字, 代替文字列)` スライスから内部探索インデックス（`Vec<usize>`）を生成して `EncodeMap` を構築します。

* **引数：**
  * `entries: &'a [(char, &'a str)]` — 任意順序の `(文字, 代替文字列)` ペアのスライス
* **戻り値：** インデックス構築済みの `EncodeMap<'a>`

### lookup
[コード例を見る](../../../examples/System.Text/types/EncodeMap.md#lookup)

```rust
pub fn lookup(&self, ch: char) -> Option<&'a str>
```

指定文字 `ch` に対応する代替文字列を二分探索（$O(\log K)$）で検索します。

* **引数：**
  * `ch: char` — 検索する Unicode スカラー値
* **戻り値：** 登録されている場合は `Some(&'a str)`、未登録の場合は `None`
