[仕様トップ](../index.md) > [System.Net.Http](./index.md) > HttpHeaders ｜ [このクラスのコード例一覧へ](../../examples/System.Net.Http/HttpHeaders.md)

# HttpHeaders

挿入順序と同一ヘッダー名の複数値を保持し、ASCII 大文字・小文字を区別しない検索および CRLF インジェクション検証付きの変更操作を提供する HTTP ヘッダーコレクションです。

* **名前空間：** `dotrs::System::Net::Http`（`dotrs::prelude::HttpHeaders` でも再公開）
* **対応する .NET 11 型：** `System.Net.Http.Headers.HttpHeaders` / `HttpRequestHeaders` / `HttpResponseHeaders` / `HttpContentHeaders`
* **必要な Cargo Feature：** `net`

```rust
#[derive(Clone, Debug, Default, PartialEq, Eq)]
pub struct HttpHeaders { /* 内部フィールド非公開 */ }
```

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点**
> * **単一コレクションへの統合：** .NET ではリクエストヘッダー・レスポンスヘッダー・コンテンツヘッダーが別々の型に分かれていますが、`dotrs` では単一の `HttpHeaders` に統合されています。
> * **例外廃止とトークン／制御文字の即時検証：** [`try_add`](#try_add) や [`set`](#set) 等はヘッダー名（RFC 9110 `token` 文字のみ許可・空文字拒否）とヘッダー値（`\t`・`0x20..=0x7E`・`0x80..=0xFF` のみ許可、`\r`・`\n`・NUL 等の制御文字と DEL を拒否）を即座に検証し、不正入力時は [`HttpError::InvalidHeader`](./types/HttpError.md) を返します。
> * **プロトコル解析ヘルパーの内蔵：** `Content-Type` 取得（[`content_type`](#content_type)）、重複矛盾検査付き `Content-Length` 解析（[`content_length`](#content_length)）、`chunked` 判定（[`is_chunked`](#is_chunked)）、RFC 9112 準拠の Keep-Alive 判定（[`keep_alive`](#keep_alive)）、および Basic / Proxy-Basic / Bearer 認証ヘッダー生成メソッドを直接備えています。

---

## 実装トレイト一覧

| トレイト | 挙動・仕様 |
| :--- | :--- |
| `Clone` | 内部のヘッダー名・値ペア列を複製します |
| `Debug` | 格納されている全ヘッダーエントリをデバッグ書式で出力します |
| `Default` | [`HttpHeaders::new()`](#new) と同じ空のコレクションを生成します |
| `PartialEq`, `Eq` | 保持しているエントリ列（順序および元の文字種を含む）が完全一致するか比較します |

---

## メソッド一覧

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `new` | `new HttpHeaders()` | `Self` | 空のヘッダーコレクションを生成します（`const fn`） | [例](../../examples/System.Net.Http/HttpHeaders.md#new) |
| `with_capacity` | 独自拡張 | `Self` | 指定容量を事前確保した空のコレクションを生成します | [例](../../examples/System.Net.Http/HttpHeaders.md#with_capacity) |
| `len` | `Count` 相当 | `usize` | 格納されているヘッダーエントリ総数を返します | [例](../../examples/System.Net.Http/HttpHeaders.md#len) |
| `is_empty` | 独自拡張 | `bool` | エントリが 1 件も存在しない場合に `true` を返します | [例](../../examples/System.Net.Http/HttpHeaders.md#is_empty) |
| `clear` | `Clear` | `()` | すべてのヘッダーエントリを削除します | [例](../../examples/System.Net.Http/HttpHeaders.md#clear) |
| `try_add` | `TryAddWithoutValidation` / `Add` | [`HttpResult<()>`](./types/HttpError.md) | 既存エントリを残したまま末尾へヘッダーを追加します | [例](../../examples/System.Net.Http/HttpHeaders.md#try_add) |
| `set` | 独自拡張（置換設定） | [`HttpResult<()>`](./types/HttpError.md) | 同名ヘッダーを上書き（重複は除去）し、未登録時は新規追加します | [例](../../examples/System.Net.Http/HttpHeaders.md#set) |
| `get` | `TryGetValues`（先頭値） | `Option<&str>` | 名前が一致する最初のヘッダー値を取得します | [例](../../examples/System.Net.Http/HttpHeaders.md#get) |
| `get_all` | `GetValues` / `TryGetValues` | [`HeaderValues<'a>`](./types/HeaderValues.md) | 名前が一致するすべてのヘッダー値を反復するイテレータを返します | [例](../../examples/System.Net.Http/HttpHeaders.md#get_all) |
| `contains` | `Contains` | `bool` | 指定したヘッダー名が含まれているかを判定します | [例](../../examples/System.Net.Http/HttpHeaders.md#contains) |
| `remove` | `Remove` | `bool` | 指定したヘッダー名に一致する全エントリを削除します | [例](../../examples/System.Net.Http/HttpHeaders.md#remove) |
| `iter` | `GetEnumerator` | `core::slice::Iter<'_, (String, String)>` | 挿入順ですべての `(name, value)` ペアを走査します | [例](../../examples/System.Net.Http/HttpHeaders.md#iter) |
| `content_type` | `HttpContentHeaders.ContentType` | `Option<&str>` | `Content-Type` ヘッダーの最初の値を取得します | [例](../../examples/System.Net.Http/HttpHeaders.md#content_type) |
| `content_length` | `HttpContentHeaders.ContentLength` | [`HttpResult<Option<u64>>`](./types/HttpError.md) | `Content-Length` を複数行・カンマ区切り矛盾検査付きで解析します | [例](../../examples/System.Net.Http/HttpHeaders.md#content_length) |
| `is_chunked` | `TransferEncodingChunked` | `bool` | `Transfer-Encoding` に `chunked` トークンが含まれるか判定します | [例](../../examples/System.Net.Http/HttpHeaders.md#is_chunked) |
| `keep_alive` | `ConnectionClose` 判定相当 | `bool` | RFC 9112 に従いメッセージ完了後に接続再利用可能か判定します | [例](../../examples/System.Net.Http/HttpHeaders.md#keep_alive) |
| `set_basic_auth` | `AuthenticationHeaderValue("Basic", ...)` 相当 | [`HttpResult<()>`](./types/HttpError.md) | `Authorization: Basic ...` ヘッダーを設定します | [例](../../examples/System.Net.Http/HttpHeaders.md#set_basic_auth) |
| `set_proxy_basic_auth` | `ProxyAuthorization` 設定相当 | [`HttpResult<()>`](./types/HttpError.md) | `Proxy-Authorization: Basic ...` ヘッダーを設定します | [例](../../examples/System.Net.Http/HttpHeaders.md#set_proxy_basic_auth) |
| `set_bearer_auth` | `AuthenticationHeaderValue("Bearer", ...)` 相当 | [`HttpResult<()>`](./types/HttpError.md) | `Authorization: Bearer ...` ヘッダーを設定します | [例](../../examples/System.Net.Http/HttpHeaders.md#set_bearer_auth) |

---

## メソッド詳細

### new
[コード例を見る](../../examples/System.Net.Http/HttpHeaders.md#new)

```rust
pub const fn new() -> Self
```

空の `HttpHeaders` インスタンスを生成します。`const` コンテキストでも利用でき、初回追加までヒープ割り当てを行いません。

* **引数：** なし
* **戻り値：** 空の `HttpHeaders`

### with_capacity
[コード例を見る](../../examples/System.Net.Http/HttpHeaders.md#with_capacity)

```rust
pub fn with_capacity(capacity: usize) -> Self
```

指定されたエントリ数 `capacity` 分の領域を事前に確保した空の `HttpHeaders` を生成します。

* **引数：**
  * `capacity: usize` — 事前確保する `(String, String)` ペア数
* **戻り値：** 指定容量を確保した空の `HttpHeaders`

### len
[コード例を見る](../../examples/System.Net.Http/HttpHeaders.md#len)

```rust
pub fn len(&self) -> usize
```

格納されているヘッダーエントリ数を返します。同名ヘッダーを [`try_add`](#try_add) で複数回追加した場合は、その回数分だけカウントされます。

* **引数：** なし
* **戻り値：** エントリ数（`usize`）

### is_empty
[コード例を見る](../../examples/System.Net.Http/HttpHeaders.md#is_empty)

```rust
pub fn is_empty(&self) -> bool
```

ヘッダーエントリが 1 件も登録されていないかを判定します。

* **引数：** なし
* **戻り値：** 空であれば `true`、1 件以上存在すれば `false`

### clear
[コード例を見る](../../examples/System.Net.Http/HttpHeaders.md#clear)

```rust
pub fn clear(&mut self)
```

保持しているすべてのヘッダーエントリを削除し、空の状態に戻します。

* **引数：** なし
* **戻り値：** なし

### try_add
[コード例を見る](../../examples/System.Net.Http/HttpHeaders.md#try_add)

```rust
pub fn try_add(&mut self, name: &str, value: &str) -> HttpResult<()>
```

既存の同名ヘッダーを残したまま、コレクションの末尾へ `(name, value)` を追加します。`Set-Cookie` や `Accept` のように複数行で送信されるヘッダーに適しています。

* **引数：**
  * `name: &str` — ヘッダー名（空文字列不可、ASCII 英数字または RFC 9110 トークン記号 `!#$%&'*+-.^_`|~` のみ許可）
  * `value: &str` — ヘッダー値（`\r`・`\n`・NUL 等の制御文字および `0x7F` は不可。`\t` および `0x20` 以上の文字・非 ASCII UTF-8 バイト列を許可）
* **戻り値：** [`HttpResult<()>`](./types/HttpError.md)
* **エラー条件：** `name` または `value` が検証に失敗した場合、[`HttpError::InvalidHeader`](./types/HttpError.md) を返します。

### set
[コード例を見る](../../examples/System.Net.Http/HttpHeaders.md#set)

```rust
pub fn set(&mut self, name: &str, value: &str) -> HttpResult<()>
```

`name` と ASCII 大文字・小文字を区別せず一致する最初のエントリの値を `value` で上書きし、同一名の 2 つ目以降の重複エントリを削除します。一致するエントリが存在しない場合は末尾へ新規追加します。

* **引数：**
  * `name: &str` — ヘッダー名（[`try_add`](#try_add) と同じ規則で検証）
  * `value: &str` — 設定するヘッダー値（[`try_add`](#try_add) と同じ規則で検証）
* **戻り値：** [`HttpResult<()>`](./types/HttpError.md)
* **境界挙動：** 既存エントリを上書きする場合、最初に見つかったエントリが保持していたヘッダー名の表記（大文字・小文字）と挿入位置は維持されます。
* **エラー条件：** `name` または `value` が不正な場合、[`HttpError::InvalidHeader`](./types/HttpError.md) を返します（エラー時は既存エントリを変更しません）。

### get
[コード例を見る](../../examples/System.Net.Http/HttpHeaders.md#get)

```rust
pub fn get(&self, name: &str) -> Option<&str>
```

`name` に ASCII 大文字・小文字非区別で一致する最初のヘッダー値を返します。

* **引数：**
  * `name: &str` — 検索するヘッダー名
* **戻り値：** 一致する最初の値がある場合は `Some(&str)`、存在しない場合は `None`

### get_all
[コード例を見る](../../examples/System.Net.Http/HttpHeaders.md#get_all)

```rust
pub fn get_all<'a>(&'a self, name: &'a str) -> HeaderValues<'a>
```

`name` に ASCII 大文字・小文字非区別で一致するすべてのヘッダー値を挿入順で列挙する [`HeaderValues<'a>`](./types/HeaderValues.md) イテレータを返します。

* **引数：**
  * `name: &'a str` — 検索するヘッダー名
* **戻り値：** `&'a str` を `Item` とする [`HeaderValues<'a>`](./types/HeaderValues.md) イテレータ

### contains
[コード例を見る](../../examples/System.Net.Http/HttpHeaders.md#contains)

```rust
pub fn contains(&self, name: &str) -> bool
```

`name` に ASCII 大文字・小文字非区別で一致するヘッダーが 1 件以上存在するかを判定します。

* **引数：**
  * `name: &str` — 確認するヘッダー名
* **戻り値：** 存在すれば `true`、存在しなければ `false`

### remove
[コード例を見る](../../examples/System.Net.Http/HttpHeaders.md#remove)

```rust
pub fn remove(&mut self, name: &str) -> bool
```

`name` に ASCII 大文字・小文字非区別で一致するすべてのエントリを削除します。

* **引数：**
  * `name: &str` — 削除対象のヘッダー名
* **戻り値：** 1 件以上削除された場合は `true`、該当エントリがなかった場合は `false`

### iter
[コード例を見る](../../examples/System.Net.Http/HttpHeaders.md#iter)

```rust
pub fn iter(&self) -> core::slice::Iter<'_, (String, String)>
```

保持されているすべての `(ヘッダー名, ヘッダー値)` ペアを挿入順で走査するスライスイテレータを返します。

* **引数：** なし
* **戻り値：** `&'a (String, String)` を返す `core::slice::Iter`

### content_type
[コード例を見る](../../examples/System.Net.Http/HttpHeaders.md#content_type)

```rust
pub fn content_type(&self) -> Option<&str>
```

`Content-Type` ヘッダーの最初の値を取得します（`self.get("Content-Type")` のショートカットです）。

* **引数：** なし
* **戻り値：** `Content-Type` が存在する場合は `Some(&str)`、存在しない場合は `None`

### content_length
[コード例を見る](../../examples/System.Net.Http/HttpHeaders.md#content_length)

```rust
pub fn content_length(&self) -> HttpResult<Option<u64>>
```

`Content-Length` ヘッダー（複数行およびカンマ区切りリストを含む）を RFC 9112 に従って検証・解析します。

* **引数：** なし
* **戻り値：**
  * `Ok(None)` — `Content-Length` ヘッダーが存在しない場合
  * `Ok(Some(len))` — 有効な `u64` 値として解析できた場合
* **境界挙動・エラー条件：**
  * 同一値の重複（例：`"128, 128"` や同名ヘッダー 2 行に同じ数値 `128`）は同一長として `Ok(Some(128))` を返します。
  * 空の要素（`""`）、数値として解釈できない文字列、または互いに矛盾する数値（例：`"10, 20"`）が含まれる場合は [`HttpError::InvalidHeader`](./types/HttpError.md) を返します（リクエストスマグリング対策）。

### is_chunked
[コード例を見る](../../examples/System.Net.Http/HttpHeaders.md#is_chunked)

```rust
pub fn is_chunked(&self) -> bool
```

すべての `Transfer-Encoding` ヘッダー値をカンマ区切り・OWS（半角スペースおよび `\t`）トリム付きで検査し、`chunked` トークン（ASCII 大文字・小文字非区別）が含まれているかを判定します。

* **引数：** なし
* **戻り値：** `chunked` が含まれていれば `true`、そうでなければ `false`

### keep_alive
[コード例を見る](../../examples/System.Net.Http/HttpHeaders.md#keep_alive)

```rust
pub fn keep_alive(&self, version: HttpVersion) -> bool
```

指定された [`HttpVersion`](./types/HttpVersion.md) と `Connection` ヘッダーの内容に基づき、RFC 9112 に従ってこのメッセージ送受信後に TCP 接続を Keep-Alive 再利用できるかを判定します。

* **引数：**
  * `version: HttpVersion` — メッセージのプロトコルバージョン
* **戻り値：** 接続再利用可能であれば `true`、切断すべきであれば `false`
* **境界挙動：**
  * `Connection` ヘッダー（複数行・カンマ区切り）のいずれかに `close`（大文字・小文字非区別）が含まれている場合は、`version` に関わらず即座に `false` を返します。
  * `close` がなく `version >= HttpVersion::HTTP_11` の場合は `true` を返します。
  * `HTTP/1.0` 等の `HTTP/1.1` 未満の場合は、`Connection` ヘッダーに明示的に `keep-alive` が含まれる場合のみ `true` を返します。

### set_basic_auth
[コード例を見る](../../examples/System.Net.Http/HttpHeaders.md#set_basic_auth)

```rust
pub fn set_basic_auth(&mut self, username: &str, password: &str) -> HttpResult<()>
```

`username:password` を UTF-8 バイト列として Base64 エンコードし、`Authorization: Basic <encoded>` ヘッダーを [`set`](#set) で設定します。

* **引数：**
  * `username: &str` — ユーザー名（`:` や制御文字を含めないこと）
  * `password: &str` — パスワード（制御文字を含めないこと）
* **戻り値：** [`HttpResult<()>`](./types/HttpError.md)
* **エラー条件：** `username` に `:` が含まれる場合、または `username` / `password` に制御文字（`< 0x20` または `== 0x7F`、`\t` 含む）が含まれる場合は [`HttpError::InvalidHeader`](./types/HttpError.md) を返します。

### set_proxy_basic_auth
[コード例を見る](../../examples/System.Net.Http/HttpHeaders.md#set_proxy_basic_auth)

```rust
pub fn set_proxy_basic_auth(&mut self, username: &str, password: &str) -> HttpResult<()>
```

`username:password` を Base64 エンコードし、`Proxy-Authorization: Basic <encoded>` ヘッダーを [`set`](#set) で設定します。検証規則は [`set_basic_auth`](#set_basic_auth) と同一です。

* **引数：**
  * `username: &str` — プロキシ認証のユーザー名
  * `password: &str` — プロキシ認証のパスワード
* **戻り値：** [`HttpResult<()>`](./types/HttpError.md)
* **エラー条件：** `username` に `:` が含まれる場合、または `username` / `password` に制御文字（`< 0x20` または `== 0x7F`）が含まれる場合は [`HttpError::InvalidHeader`](./types/HttpError.md) を返します。

### set_bearer_auth
[コード例を見る](../../examples/System.Net.Http/HttpHeaders.md#set_bearer_auth)

```rust
pub fn set_bearer_auth(&mut self, token: &str) -> HttpResult<()>
```

`Authorization: Bearer <token>` ヘッダーを [`set`](#set) で設定します。

* **引数：**
  * `token: &str` — Bearer トークン文字列
* **戻り値：** [`HttpResult<()>`](./types/HttpError.md)
* **エラー条件：** `token` が空文字列の場合、または空白・制御文字（`<= 0x20` または `== 0x7F`）を含む場合は [`HttpError::InvalidHeader`](./types/HttpError.md) を返します。
