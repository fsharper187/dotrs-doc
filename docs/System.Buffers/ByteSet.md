[仕様トップ](../index.md) > [System.Buffers](./index.md) > ByteSet ｜ [このクラスのコード例一覧へ](../../examples/System.Buffers/ByteSet.md)

# ByteSet

256 種類すべての `u8` 値（`0..=255`）の有無を `[u64; 4]`（256 bit = 32 バイト）のビットセットで表現する高速バイト集合検索テーブルです。任意の 1 バイトに対する所属判定を $O(1)$ のビット演算で行い、バイトスライスや UTF-8 文字列に対する検索を高速に実行します。

* **名前空間：** `dotrs::System::Buffers`（`dotrs::prelude::ByteSet` でも再公開）
* **対応する .NET 11 型：** `System.Buffers.SearchValues<byte>`
* **必要な Cargo Feature：** なし（常時有効）
* **導出トレイト：** `Clone`, `Copy`, `Debug`, `Default`, `PartialEq`, `Eq`, `Hash`

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点**
> * **ヒープ確保なしの `Copy` 値型かつ完全 `const fn` 構築：** .NET の `SearchValues<byte>` は `SearchValues.Create(...)` で生成するヒープ上の参照型クラスですが、`dotrs` の `ByteSet` は 32 バイト固定長の値型（`Copy`）であり、`from_bytes`・`from_ascii_str`・`from_range`・`insert`・`remove`・`union`・`intersection`・`complement` のすべてを `const` コンテキストで評価できます。
> * **例外・`-1` ではなく `Option<usize>` を返却：** 検索メソッド（`index_of_any`・`index_of_any_except`・`last_index_of_any`・`index_of_any_str`）は見つからない場合に `-1` ではなく `None` を返します。
> * **Panic-Free な範囲構築：** `from_range(start_inclusive, end_inclusive)` は `start_inclusive > end_inclusive` の場合でもパニックせず `ByteSet::EMPTY` を返します。
> * **イミュータブルな集合操作：** `insert` および `remove` は `self` を値で受け取り、新しい `ByteSet` を返すビルダー形式です。
> * **UTF-8 文字列向けヘルパーの追加：** `&str` を直接走査する `index_of_any_str` と `contains_any_str` を備えています。

## 定数一覧

| 定数 | 型 | 値 / 説明 |
| :--- | :--- | :--- |
| `EMPTY` | `ByteSet` | どのバイトも含まない空のバイト集合（全ビット `0`） |
| `ASCII_WHITESPACE` | `ByteSet` | ASCII 空白文字（`b' '` [0x20], `b'\t'` [0x09], `b'\r'` [0x0D], `b'\n'` [0x0A]）の集合 |
| `ASCII_DIGITS` | `ByteSet` | ASCII 数字（`b'0'..=b'9'`）の集合 |
| `ASCII_HEX_DIGITS` | `ByteSet` | ASCII 16 進数字（`0`〜`9`, `a`〜`f`, `A`〜`F`）の集合 |
| `ASCII_ALPHANUMERIC` | `ByteSet` | ASCII 英数字（`0`〜`9`, `A`〜`Z`, `a`〜`z`）の集合 |

## メソッド一覧

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `empty` | `SearchValues<byte>` 空集合（独自拡張） | `Self` | 空の `ByteSet` を返します（`const fn`） | [例](../../examples/System.Buffers/ByteSet.md#empty) |
| `is_empty` | 独自拡張 | `bool` | 集合に 1 バイトも含まれていないかを判定します（`const fn`） | [例](../../examples/System.Buffers/ByteSet.md#is_empty) |
| `from_bytes` | `SearchValues.Create(ReadOnlySpan<byte>)` | `Self` | バイトスライス内の全バイトを登録した集合を生成します（`const fn`） | [例](../../examples/System.Buffers/ByteSet.md#from_bytes) |
| `from_ascii_str` | 独自拡張 | `Self` | 文字列の UTF-8 バイト列を登録した集合を生成します（`const fn`） | [例](../../examples/System.Buffers/ByteSet.md#from_ascii_str) |
| `from_range` | 独自拡張 | `Self` | 閉区間 `[start_inclusive, end_inclusive]` を登録した集合を生成します（`const fn`） | [例](../../examples/System.Buffers/ByteSet.md#from_range) |
| `insert` | 独自拡張 | `Self` | 指定した 1 バイトを追加した新しい集合を返します（`const fn`） | [例](../../examples/System.Buffers/ByteSet.md#insert) |
| `remove` | 独自拡張 | `Self` | 指定した 1 バイトを除外した新しい集合を返します（`const fn`） | [例](../../examples/System.Buffers/ByteSet.md#remove) |
| `union` | 独自拡張 | `Self` | 2 つの集合の和集合を返します（`const fn`） | [例](../../examples/System.Buffers/ByteSet.md#union) |
| `intersection` | 独自拡張 | `Self` | 2 つの集合の積集合を返します（`const fn`） | [例](../../examples/System.Buffers/ByteSet.md#intersection) |
| `complement` | 独自拡張 | `Self` | 全 256 バイトに対する補集合を返します（`const fn`） | [例](../../examples/System.Buffers/ByteSet.md#complement) |
| `contains` | `SearchValues<byte>.Contains(byte)` | `bool` | 指定した 1 バイトが集合に含まれるかを判定します（`const fn`） | [例](../../examples/System.Buffers/ByteSet.md#contains) |
| `index_of_any` | `MemoryExtensions.IndexOfAny(SearchValues<byte>)` | `Option<usize>` | 先頭から走査し、最初に集合へ含まれるバイト位置を返します | [例](../../examples/System.Buffers/ByteSet.md#index_of_any) |
| `index_of_any_except` | `MemoryExtensions.IndexOfAnyExcept(SearchValues<byte>)` | `Option<usize>` | 先頭から走査し、最初に集合へ含まれないバイト位置を返します | [例](../../examples/System.Buffers/ByteSet.md#index_of_any_except) |
| `last_index_of_any` | `MemoryExtensions.LastIndexOfAny(SearchValues<byte>)` | `Option<usize>` | 末尾から走査し、最後に集合へ含まれるバイト位置を返します | [例](../../examples/System.Buffers/ByteSet.md#last_index_of_any) |
| `contains_any` | `MemoryExtensions.ContainsAny(SearchValues<byte>)` | `bool` | 集合に含まれるバイトが 1 つ以上存在するかを判定します | [例](../../examples/System.Buffers/ByteSet.md#contains_any) |
| `index_of_any_str` | 独自拡張 | `Option<usize>` | UTF-8 文字列を先頭から走査し、最初に一致するバイト位置を返します | [例](../../examples/System.Buffers/ByteSet.md#index_of_any_str) |
| `contains_any_str` | 独自拡張 | `bool` | UTF-8 文字列内に集合へ含まれるバイトが存在するかを判定します | [例](../../examples/System.Buffers/ByteSet.md#contains_any_str) |

## メソッド詳細

### empty
[コード例を見る](../../examples/System.Buffers/ByteSet.md#empty)

```rust
pub const fn empty() -> Self
```

空の `ByteSet`（`ByteSet::EMPTY` と等価）を生成して返します。`const` コンテキストで呼び出せます。

* **引数：** なし
* **戻り値：** 全ビットが `0` の空の `ByteSet`

### is_empty
[コード例を見る](../../examples/System.Buffers/ByteSet.md#is_empty)

```rust
pub const fn is_empty(&self) -> bool
```

集合内に 1 つもバイトが登録されていないかを判定します。内部の 4 つの `u64` ワードのビット和が `0` かどうかを調べます。

* **引数：** なし
* **戻り値：** 集合が空であれば `true`、1 バイトでも含まれていれば `false`

### from_bytes
[コード例を見る](../../examples/System.Buffers/ByteSet.md#from_bytes)

```rust
pub const fn from_bytes(bytes: &[u8]) -> Self
```

バイトスライス `bytes` に含まれるすべてのバイトを登録した `ByteSet` を生成します。重複するバイトが含まれていても問題ありません。

* **引数：**
  * `bytes: &[u8]` — 登録したいバイト列
* **戻り値：** `bytes` 内の全バイトを含む `ByteSet`（空スライスの場合は `ByteSet::EMPTY`）

### from_ascii_str
[コード例を見る](../../examples/System.Buffers/ByteSet.md#from_ascii_str)

```rust
pub const fn from_ascii_str(s: &str) -> Self
```

文字列 `s` の UTF-8 バイト表現（`s.as_bytes()`）に含まれるすべてのバイトを登録した `ByteSet` を生成します。主に ASCII 文字集合を簡潔に定数定義する用途に適しています。

* **引数：**
  * `s: &str` — 登録対象の文字を含む文字列スライス
* **戻り値：** `s.as_bytes()` の各バイトを含む `ByteSet`
* **境界挙動：** 非 ASCII 文字を含む文字列を渡した場合でもパニックせず、UTF-8 符号化後の各バイト（`0x80..=0xFF`）をビットセットへ登録します

### from_range
[コード例を見る](../../examples/System.Buffers/ByteSet.md#from_range)

```rust
pub const fn from_range(start_inclusive: u8, end_inclusive: u8) -> Self
```

閉区間 `[start_inclusive, end_inclusive]` に含まれるすべてのバイト値を登録した `ByteSet` を生成します。`end_inclusive == 255` を含む全範囲でオーバーフローせずに構築できます。

* **引数：**
  * `start_inclusive: u8` — 範囲の開始バイト（含む）
  * `end_inclusive: u8` — 範囲の終了バイト（含む）
* **戻り値：** 指定範囲のバイトをすべて含む `ByteSet`
* **境界挙動：** `start_inclusive > end_inclusive` の場合はパニックせず `ByteSet::EMPTY` を返します

### insert
[コード例を見る](../../examples/System.Buffers/ByteSet.md#insert)

```rust
pub const fn insert(self, byte: u8) -> Self
```

現在の集合に指定した 1 バイト `byte` を追加した新しい `ByteSet` を返します。メソッドチェーンによる `const` 構築が可能です。

* **引数：**
  * `byte: u8` — 追加するバイト値（`0..=255`）
* **戻り値：** `byte` を追加した新しい `ByteSet`

### remove
[コード例を見る](../../examples/System.Buffers/ByteSet.md#remove)

```rust
pub const fn remove(self, byte: u8) -> Self
```

現在の集合から指定した 1 バイト `byte` を除外した新しい `ByteSet` を返します。元々含まれていなかった場合もエラーにならず同じ集合を返します。

* **引数：**
  * `byte: u8` — 除外するバイト値（`0..=255`）
* **戻り値：** `byte` を除外した新しい `ByteSet`

### union
[コード例を見る](../../examples/System.Buffers/ByteSet.md#union)

```rust
pub const fn union(self, other: Self) -> Self
```

2 つの `ByteSet` の和集合（`self` または `other` の少なくとも一方に含まれるバイト集合）を返します。

* **引数：**
  * `other: Self` — 結合するもう一方の集合
* **戻り値：** 和集合を表す `ByteSet`

### intersection
[コード例を見る](../../examples/System.Buffers/ByteSet.md#intersection)

```rust
pub const fn intersection(self, other: Self) -> Self
```

2 つの `ByteSet` の積集合（`self` と `other` の双方に含まれるバイト集合）を返します。

* **引数：**
  * `other: Self` — 共通部分を抽出するもう一方の集合
* **戻り値：** 積集合を表す `ByteSet`

### complement
[コード例を見る](../../examples/System.Buffers/ByteSet.md#complement)

```rust
pub const fn complement(self) -> Self
```

`0..=255` の全 256 バイトに対する補集合（`self` に含まれないすべてのバイトの集合）を返します。

* **引数：** なし
* **戻り値：** 全ビットを反転した補集合の `ByteSet`

### contains
[コード例を見る](../../examples/System.Buffers/ByteSet.md#contains)

```rust
pub const fn contains(&self, byte: u8) -> bool
```

指定した 1 バイト `byte` が集合に含まれているかを $O(1)$ で判定します。

* **引数：**
  * `byte: u8` — 判定対象のバイト値
* **戻り値：** 集合に含まれていれば `true`、含まれていなければ `false`

### index_of_any
[コード例を見る](../../examples/System.Buffers/ByteSet.md#index_of_any)

```rust
pub fn index_of_any(&self, haystack: &[u8]) -> Option<usize>
```

`haystack` を先頭から走査し、集合に含まれるバイトが最初に出現する 0 始まりのインデックスを返します。

* **引数：**
  * `haystack: &[u8]` — 検索対象のバイトスライス
* **戻り値：** 最初に一致した位置の `Some(index)`。1 つも一致しない場合や `haystack` が空の場合は `None`

### index_of_any_except
[コード例を見る](../../examples/System.Buffers/ByteSet.md#index_of_any_except)

```rust
pub fn index_of_any_except(&self, haystack: &[u8]) -> Option<usize>
```

`haystack` を先頭から走査し、集合に**含まれない**バイトが最初に出現する 0 始まりのインデックスを返します。先頭の空白読み飛ばしや検証用途に有用です。

* **引数：**
  * `haystack: &[u8]` — 検索対象のバイトスライス
* **戻り値：** 最初に集合外バイトが見つかった位置の `Some(index)`。すべてのバイトが集合に含まれる場合や `haystack` が空の場合は `None`

### last_index_of_any
[コード例を見る](../../examples/System.Buffers/ByteSet.md#last_index_of_any)

```rust
pub fn last_index_of_any(&self, haystack: &[u8]) -> Option<usize>
```

`haystack` を末尾から逆順に走査し、集合に含まれるバイトが最後に出現する 0 始まりのインデックスを返します。

* **引数：**
  * `haystack: &[u8]` — 検索対象のバイトスライス
* **戻り値：** 最後に一致した位置の `Some(index)`。1 つも一致しない場合や `haystack` が空の場合は `None`

### contains_any
[コード例を見る](../../examples/System.Buffers/ByteSet.md#contains_any)

```rust
pub fn contains_any(&self, haystack: &[u8]) -> bool
```

`haystack` 内に集合へ含まれるバイトが 1 つ以上存在するかを判定します。

* **引数：**
  * `haystack: &[u8]` — 検索対象のバイトスライス
* **戻り値：** 1 つでも含まれていれば `true`、それ以外は `false`

### index_of_any_str
[コード例を見る](../../examples/System.Buffers/ByteSet.md#index_of_any_str)

```rust
pub fn index_of_any_str(&self, haystack: &str) -> Option<usize>
```

UTF-8 文字列 `haystack` のバイト列を先頭から走査し、最初に集合へ含まれるバイトのバイトオフセットを返します。

* **引数：**
  * `haystack: &str` — 検索対象の UTF-8 文字列スライス
* **戻り値：** 最初に一致したバイト位置の `Some(byte_index)`。一致しない場合は `None`
* **境界挙動：** 集合が ASCII 文字（`0x00..=0x7F`）のみで構成されている場合、返されるバイトオフセットは常に有効な UTF-8 文字境界となります。非 ASCII バイトを集合に含めた場合はマルチバイト文字の途中位置が返ることがあるため、文字列スライス分割時は `haystack.is_char_boundary(idx)` または `haystack.get(..idx)` で確認してください

### contains_any_str
[コード例を見る](../../examples/System.Buffers/ByteSet.md#contains_any_str)

```rust
pub fn contains_any_str(&self, haystack: &str) -> bool
```

UTF-8 文字列 `haystack` 内に集合へ含まれるバイトが 1 つ以上存在するかを判定します。

* **引数：**
  * `haystack: &str` — 検索対象の UTF-8 文字列スライス
* **戻り値：** 1 つでも含まれていれば `true`、それ以外は `false`
