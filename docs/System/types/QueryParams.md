[仕様トップ](../../index.md) > [System](../index.md) > QueryParams ｜ [この型のコード例一覧へ](../../../examples/System/types/QueryParams.md)

# QueryParams

URL クエリパラメータおよび `application/x-www-form-urlencoded` データのキー・値ペアを挿入順序付きで保持・操作・直列化するコレクション構造体です。同一キーの複数値（例：`?tag=a&tag=b`）もそのまま保持します。

* **名前空間：** `dotrs::System`（`dotrs::prelude` にも再公開）
* **対応する .NET 11 型：** `System.Web.HttpUtility.ParseQueryString` / `System.Collections.Specialized.NameValueCollection` 相当（`dotrs` 独自順序保持コレクション）
* **必要な Cargo Feature：** `net`

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点**
> * **URL クエリとフォームの厳密分離：** [`parse`](#parse) は RFC 3986 クエリ規則に従って `'+'` を文字通り `'+'` としてデコードし、[`parse_form_urlencoded`](#parse_form_urlencoded) は `application/x-www-form-urlencoded` 規則に従って `'+'` を半角スペース `' '` としてデコードします。
> * **重複キーと順序の保持：** 内部表現として挿入順序を保持し、[`append`](#append) は既存キーを残したまま末尾へ追記し、[`set`](#set) は先頭の一致要素を上書きして以降の同名キーを取り除きます。
> * **エンコード出力：** [`to_encoded_string`](#to_encoded_string) および `Display` は [`Uri::encode_component`](../Uri.md#encode_component) で全キー・値をエンコードし、`'&'` で結合します（先頭 `'?'` は付与しません）。

## 実装トレイト

| トレイト | 挙動の概要 |
| :--- | :--- |
| `Default` | 空の `QueryParams` を生成します。 |
| `Clone`, `Debug` | 複製およびデバッグ出力に対応します。 |
| `PartialEq`, `Eq` | 保持する `(String, String)` ペア列の順序と内容が完全に一致する場合に等価とします。 |
| `core::fmt::Display` | `to_encoded_string()` と同一のエンコード済みクエリ文字列を出力します。 |
| `IntoIterator` (`&'a QueryParams`) | `Item = &'a (String, String)` として挿入順の参照イテレータを提供します。 |

## メソッド一覧

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `new` | なし（dotrs 独自拡張） | `QueryParams` | 空のコレクションを生成 | [例](../../../examples/System/types/QueryParams.md#new) |
| `with_capacity` | なし（dotrs 独自拡張） | `QueryParams` | 初期容量を指定して生成 | [例](../../../examples/System/types/QueryParams.md#with_capacity) |
| `parse` | `HttpUtility.ParseQueryString` 相当 | `Result<QueryParams, UriError>` | URL クエリ文字列を解析（`'+'` はリテラル扱い） | [例](../../../examples/System/types/QueryParams.md#parse) |
| `parse_form_urlencoded` | `FormUrlEncodedContent` 逆変換相当 | `Result<QueryParams, UriError>` | フォーム文字列を解析（`'+'` は空白扱い） | [例](../../../examples/System/types/QueryParams.md#parse_form_urlencoded) |
| `append` | `NameValueCollection.Add` | `&mut QueryParams` | 同名キーを残したまま末尾へペアを追加 | [例](../../../examples/System/types/QueryParams.md#append) |
| `set` | `NameValueCollection.Set` | `&mut QueryParams` | 同名キーを上書きし重複を削除（不在時は追加） | [例](../../../examples/System/types/QueryParams.md#set) |
| `remove` | `NameValueCollection.Remove` | `bool` | 指定キーの全エントリを削除 | [例](../../../examples/System/types/QueryParams.md#remove) |
| `get` | `NameValueCollection.Get` | `Option<&str>` | 指定キーに一致する最初の値を取得 | [例](../../../examples/System/types/QueryParams.md#get) |
| `get_all` | `NameValueCollection.GetValues` | `Vec<&str>` | 指定キーに一致するすべての値を出現順で取得 | [例](../../../examples/System/types/QueryParams.md#get_all) |
| `contains` | なし（dotrs 独自拡張） | `bool` | 指定キーが含まれるかを判定 | [例](../../../examples/System/types/QueryParams.md#contains) |
| `len` | `Count` | `usize` | 保持しているペア数を取得 | [例](../../../examples/System/types/QueryParams.md#len) |
| `is_empty` | なし（dotrs 独自拡張） | `bool` | 保持しているペア数が 0 であるかを判定 | [例](../../../examples/System/types/QueryParams.md#is_empty) |
| `clear` | `Clear` | `()` | 全ペアを削除 | [例](../../../examples/System/types/QueryParams.md#clear) |
| `iter` | `GetEnumerator` | `core::slice::Iter<'_, (String, String)>` | 挿入順の `(キー, 値)` イテレータを取得 | [例](../../../examples/System/types/QueryParams.md#iter) |
| `to_encoded_string` | `ToString` | `String` | パーセントエンコード済みクエリ文字列を生成 | [例](../../../examples/System/types/QueryParams.md#to_encoded_string) |

## メソッド詳細

### new
[コード例を見る](../../../examples/System/types/QueryParams.md#new)

```rust
pub const fn new() -> Self
```

空の `QueryParams` を生成します。`const fn` であるため定数コンテキストでも利用できます。

* **引数：** なし
* **戻り値：** 空の `QueryParams`

### with_capacity
[コード例を見る](../../../examples/System/types/QueryParams.md#with_capacity)

```rust
pub fn with_capacity(capacity: usize) -> Self
```

指定したペア数分の初期容量を確保した空の `QueryParams` を生成します。

* **引数：** `capacity`（事前確保するペア容量）
* **戻り値：** 確保済みの空 `QueryParams`

### parse
[コード例を見る](../../../examples/System/types/QueryParams.md#parse)

```rust
pub fn parse(raw_query: &str) -> Result<Self, UriError>
```

URL クエリ文字列を解析・パーセントデコードします。先頭の `'?'` は存在すれば自動的に除去され、`'+'` は空白へ変換せず文字通り `'+'` として扱います。`'='` を含まないフラグ項目（例：`?flag`）は値 `""` として登録され、空の `'&'` セグメント（例：`a=1&&b=2`）はスキップされます。

* **引数：** `raw_query`（クエリ文字列、先頭 `'?'` は任意）
* **戻り値：** 解析済み `Ok(QueryParams)`、または `Err(UriError)`
* **エラー条件：** 不正な `%XX` 表記や無効な UTF-8 バイト列が含まれる場合、[`UriError::InvalidPercentEncoding`](./UriError.md) または [`UriError::InvalidUtf8`](./UriError.md) を返します。

### parse_form_urlencoded
[コード例を見る](../../../examples/System/types/QueryParams.md#parse_form_urlencoded)

```rust
pub fn parse_form_urlencoded(raw_form: &str) -> Result<Self, UriError>
```

`application/x-www-form-urlencoded` 形式の文字列を解析・デコードします。[`parse`](#parse) と異なり、各キーおよび値の中の `'+'` は半角スペース `' '` として変換されたうえで `%XX` デコードされます（`%2B` は `'+'` に復元されます）。

* **引数：** `raw_form`（フォームエンコード文字列）
* **戻り値：** 解析済み `Ok(QueryParams)`、または `Err(UriError)`
* **エラー条件：** 不正な `%XX` 表記や無効な UTF-8 バイト列が含まれる場合、[`UriError::InvalidPercentEncoding`](./UriError.md) または [`UriError::InvalidUtf8`](./UriError.md) を返します。

### append
[コード例を見る](../../../examples/System/types/QueryParams.md#append)

```rust
pub fn append(&mut self, key: &str, value: &str) -> &mut Self
```

同名の既存キーを残したまま、コレクションの末尾へ `(key, value)` ペアを追加します。

* **引数：** `key`（パラメータキー）、`value`（パラメータ値）
* **戻り値：** メソッドチェーン用の `&mut Self`

### set
[コード例を見る](../../../examples/System/types/QueryParams.md#set)

```rust
pub fn set(&mut self, key: &str, value: &str) -> &mut Self
```

指定キーが既に存在する場合は最初に見つかったエントリの値を上書きし、2 件目以降の重複エントリを削除します。存在しない場合は末尾へ新規追加します。

* **引数：** `key`（パラメータキー）、`value`（設定する値）
* **戻り値：** メソッドチェーン用の `&mut Self`

### remove
[コード例を見る](../../../examples/System/types/QueryParams.md#remove)

```rust
pub fn remove(&mut self, key: &str) -> bool
```

指定キーに一致するすべてのエントリを削除します。

* **引数：** `key`（削除対象のパラメータキー）
* **戻り値：** 1 件以上削除された場合は `true`、該当キーが存在しなかった場合は `false`

### get
[コード例を見る](../../../examples/System/types/QueryParams.md#get)

```rust
pub fn get(&self, key: &str) -> Option<&str>
```

指定キーに一致する最初のエントリの値スライスを返します。

* **引数：** `key`（検索対象のパラメータキー）
* **戻り値：** 存在する場合は `Some(&str)`、存在しない場合は `None`

### get_all
[コード例を見る](../../../examples/System/types/QueryParams.md#get_all)

```rust
pub fn get_all(&self, key: &str) -> Vec<&str>
```

指定キーに一致するすべてのエントリの値スライスを出現順で返します。

* **引数：** `key`（検索対象のパラメータキー）
* **戻り値：** 一致する値スライスの `Vec<&str>`（不在時は空 `Vec`）

### contains
[コード例を見る](../../../examples/System/types/QueryParams.md#contains)

```rust
pub fn contains(&self, key: &str) -> bool
```

指定キーが 1 件以上含まれているかを判定します。

* **引数：** `key`（確認対象のパラメータキー）
* **戻り値：** 含まれる場合は `true`、含まれない場合は `false`

### len
[コード例を見る](../../../examples/System/types/QueryParams.md#len)

```rust
pub fn len(&self) -> usize
```

保持しているキー・値ペアの総数（重複キーも個別に計上）を返します。

* **引数：** なし（`&self`）
* **戻り値：** ペア数（`usize`）

### is_empty
[コード例を見る](../../../examples/System/types/QueryParams.md#is_empty)

```rust
pub fn is_empty(&self) -> bool
```

コレクションが空であるかを返します。

* **引数：** なし（`&self`）
* **戻り値：** ペア数が `0` であれば `true`、それ以外は `false`

### clear
[コード例を見る](../../../examples/System/types/QueryParams.md#clear)

```rust
pub fn clear(&mut self)
```

保持している全ペアを削除し、空にします。

* **引数：** なし（`&mut self`）
* **戻り値：** `()`

### iter
[コード例を見る](../../../examples/System/types/QueryParams.md#iter)

```rust
pub fn iter(&self) -> core::slice::Iter<'_, (String, String)>
```

保持している `(String, String)` ペアを挿入順で走査するイテレータを返します。

* **引数：** なし（`&self`）
* **戻り値：** `core::slice::Iter<'_, (String, String)>`

### to_encoded_string
[コード例を見る](../../../examples/System/types/QueryParams.md#to_encoded_string)

```rust
pub fn to_encoded_string(&self) -> String
```

保持している全ペアを [`Uri::encode_component`](../Uri.md#encode_component) でエンコードし、`key1=val1&key2=val2` 形式の文字列（先頭 `'?'` なし）へ変換します。

* **引数：** なし（`&self`）
* **戻り値：** エンコード済みクエリ文字列（空の場合は空 `String`）
