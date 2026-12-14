[仕様トップ](../../index.md) > [System.Text.Csv](../index.md) > CsvRecord ｜ [この型のコード例一覧へ](../../../examples/System.Text.Csv/types/CsvRecord.md)

# CsvRecord

CSV / TSV の 1 レコード（1 行分のフィールド列）を保持する構造体です。[`CsvReader`](../CsvReader.md) の読み取り結果として返されるほか、[`CsvReader::read_record_into`](../CsvReader.md#read_record_into) に渡して内部バッファを再利用したり、[`CsvWriter::write_record`](../CsvWriter.md#write_record) へそのまま書き込んだりできます。

* **名前空間：** `dotrs::System::Text::Csv`
* **対応する .NET 11 型：** なし（dotrs 独自拡張）
* **必要な Cargo Feature：** なし（常時有効）
* **導出トレイト：** `Clone`, `Debug`, `Default`, `PartialEq`, `Eq`

```rust
#[derive(Clone, Debug, Default, PartialEq, Eq)]
pub struct CsvRecord { /* 内部フィールド非公開 */ }
```

> [!NOTE]
> **`.NET 11` および一般的な配列アクセスとの仕様・設計ポイント**
> * **Panic-Free 列アクセス：** `Index<usize>` 演算子（`record[i]`）は実装せず、範囲外でもパニックしない `get(index) -> Option<&str>`、[`IoResult<&str>`](../../System.IO/types/IoError.md) を返す `try_get(index)`、およびヘッダ名検索 `get_by_header(&headers, name)` を提供しています。
> * **バッファ再利用設計：** [`CsvReader::read_record_into`](../CsvReader.md#read_record_into) と組み合わせて使用すると、既存の文字列領域と要素ベクタ容量を維持したまま次行を上書き読み取りでき、ヒープ割り当て回数を削減できます。
> * **`IntoIterator` 実装：** `&CsvRecord`（要素型 `&String`）と値 `CsvRecord`（要素型 `String`）の双方で `IntoIterator` を実装しているため、`for field in &record` による反復や [`CsvWriter::write_record`](../CsvWriter.md#write_record) への直接受け渡しが可能です。

## 実装トレイト一覧

| トレイト | 対象型 | 関連型 / 動作 |
| :--- | :--- | :--- |
| `IntoIterator` | `&'a CsvRecord` | `Item = &'a String`, `IntoIter = core::slice::Iter<'a, String>` |
| `IntoIterator` | `CsvRecord` | `Item = String`, `IntoIter = alloc::vec::IntoIter<String>` |

## メソッド一覧

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `new` | 独自拡張 | `Self` | 空の `CsvRecord` を生成します（`const fn`） | [例](../../../examples/System.Text.Csv/types/CsvRecord.md#new) |
| `len` | 独自拡張 | `usize` | レコード内の列数（フィールド数）を返します | [例](../../../examples/System.Text.Csv/types/CsvRecord.md#len) |
| `is_empty` | 独自拡張 | `bool` | 列数が `0` であるかを返します | [例](../../../examples/System.Text.Csv/types/CsvRecord.md#is_empty) |
| `get` | 独自拡張 | `Option<&str>` | 指定インデックスのフィールド参照を返します | [例](../../../examples/System.Text.Csv/types/CsvRecord.md#get) |
| `try_get` | 独自拡張 | [`IoResult<&str>`](../../System.IO/types/IoError.md) | 指定インデックスのフィールド参照を返し、範囲外時は `NotFound` エラーを返します | [例](../../../examples/System.Text.Csv/types/CsvRecord.md#try_get) |
| `get_by_header` | 独自拡張 | `Option<&str>` | ヘッダレコードから列名を検索し、対応する列の値を返します | [例](../../../examples/System.Text.Csv/types/CsvRecord.md#get_by_header) |
| `as_slice` | 独自拡張 | `&[String]` | 全フィールドのスライスを返します | [例](../../../examples/System.Text.Csv/types/CsvRecord.md#as_slice) |
| `iter` | 独自拡張 | `core::slice::Iter<'_, String>` | 各フィールドへの参照イテレータを返します | [例](../../../examples/System.Text.Csv/types/CsvRecord.md#iter) |
| `into_vec` | 独自拡張 | `Vec<String>` | `CsvRecord` を消費して内部の `Vec<String>` を取り出します | [例](../../../examples/System.Text.Csv/types/CsvRecord.md#into_vec) |
| `clear` | 独自拡張 | `()` | 確保済み容量を保持したまま全フィールドを削除します | [例](../../../examples/System.Text.Csv/types/CsvRecord.md#clear) |

## メソッド詳細

### new
[コード例を見る](../../../examples/System.Text.Csv/types/CsvRecord.md#new)

```rust
pub const fn new() -> Self
```

列数 0 の空の `CsvRecord` を生成します。`Default::default()` と同等の空状態であり、ヒープ割り当てを行いません。

* **引数：** なし
* **戻り値：** 新しい空の `CsvRecord`

### len
[コード例を見る](../../../examples/System.Text.Csv/types/CsvRecord.md#len)

```rust
pub fn len(&self) -> usize
```

このレコードに含まれるフィールド（列）の数を返します。

* **引数：** なし
* **戻り値：** 列数（0 以上の整数）

### is_empty
[コード例を見る](../../../examples/System.Text.Csv/types/CsvRecord.md#is_empty)

```rust
pub fn is_empty(&self) -> bool
```

レコードがフィールドを 1 つも持たない（`len() == 0`）場合に `true` を返します。

* **引数：** なし
* **戻り値：** 空であれば `true`

### get
[コード例を見る](../../../examples/System.Text.Csv/types/CsvRecord.md#get)

```rust
pub fn get(&self, index: usize) -> Option<&str>
```

0 始まりの列インデックス `index` にあるフィールド文字列スライスを取得します。

* **引数：**
  * `index: usize` — 取得する列の 0 始まりインデックス
* **戻り値：**
  * `Some(&str)` — 範囲内である場合
  * `None` — `index >= self.len()` の場合（パニックしません）

### try_get
[コード例を見る](../../../examples/System.Text.Csv/types/CsvRecord.md#try_get)

```rust
pub fn try_get(&self, index: usize) -> IoResult<&str>
```

`get(index)` を [`IoResult<&str>`](../../System.IO/types/IoError.md) として返します。`?` 演算子によるエラー伝播と組み合わせて安全に必須列を取得する際に利用できます。

* **引数：**
  * `index: usize` — 取得する列の 0 始まりインデックス
* **戻り値：** 範囲内であれば `Ok(&str)`
* **エラー条件：**
  * `index >= self.len()` の場合、`IoErrorKind::NotFound`（メッセージ：`"指定された列インデックスが範囲外です"`）を返します。

### get_by_header
[コード例を見る](../../../examples/System.Text.Csv/types/CsvRecord.md#get_by_header)

```rust
pub fn get_by_header(&self, headers: &CsvRecord, name: &str) -> Option<&str>
```

`headers` レコード内から `name` と完全一致する先頭の列インデックスを線形探索し、そのインデックスに対応する `self` のフィールド値を返します。

* **引数：**
  * `headers: &CsvRecord` — [`CsvReader::headers`](../CsvReader.md#headers) 等で取得したヘッダレコード
  * `name: &str` — 検索する列名
* **戻り値：**
  * `Some(&str)` — `headers` 内に一致する列名が見つかり、かつ `self` にその列が存在する場合
  * `None` — `headers` 内に `name` が存在しない場合、または `self.len()` がその列インデックス未満の場合
* **境界挙動：** `headers` に重複する列名がある場合は最初に一致した列インデックスが使用されます。

### as_slice
[コード例を見る](../../../examples/System.Text.Csv/types/CsvRecord.md#as_slice)

```rust
pub fn as_slice(&self) -> &[String]
```

内部のフィールド列を `&[String]` スライスとして返します。スライス比較やインデックス探索に利用できます。

* **引数：** なし
* **戻り値：** 全フィールドのスライス

### iter
[コード例を見る](../../../examples/System.Text.Csv/types/CsvRecord.md#iter)

```rust
pub fn iter(&self) -> core::slice::Iter<'_, String>
```

レコード内の各フィールド `&String` を先頭から順に辿るイテレータを返します。

* **引数：** なし
* **戻り値：** `core::slice::Iter<'_, String>`

### into_vec
[コード例を見る](../../../examples/System.Text.Csv/types/CsvRecord.md#into_vec)

```rust
pub fn into_vec(self) -> Vec<String>
```

`CsvRecord` を消費し、内部に所有していた `Vec<String>` をゼロコピーで取り出します。

* **引数：** なし
* **戻り値：** 全フィールドを格納した `Vec<String>`

### clear
[コード例を見る](../../../examples/System.Text.Csv/types/CsvRecord.md#clear)

```rust
pub fn clear(&mut self)
```

保持しているフィールドをすべて削除し、`len()` を `0` にリセットします。内部 `Vec<String>` の確保済み容量は維持されます。

* **引数：** なし
* **戻り値：** `()`
