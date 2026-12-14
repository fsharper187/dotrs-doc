[仕様トップ](../index.md) > [System.Net.Http](./index.md) > MultipartFormDataContent ｜ [このクラスのコード例一覧へ](../../examples/System.Net.Http/MultipartFormDataContent.md)

# MultipartFormDataContent

`multipart/form-data`（RFC 7578 / RFC 2046）形式のリクエストボディを構築するコンテナ型です。テキストフィールド・バイト配列・ストリーミングパート（[`StreamContent`](./types/StreamContent.md)）を混在させて追加でき、用途に応じて一括の [`HttpContent`](./HttpContent.md) または逐次送出用の [`StreamContent`](./types/StreamContent.md) へ変換できます。

* **名前空間：** `dotrs::System::Net::Http`（`dotrs::prelude::MultipartFormDataContent` でも再公開）
* **対応する .NET 11 型：** `System.Net.Http.MultipartFormDataContent`
* **必要な Cargo Feature：** `net`

```rust
#[derive(Clone, Debug)]
pub struct MultipartFormDataContent { /* 内部フィールド非公開 */ }
```

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点**
> * **CSPRNG ベースのランダムバウンダリ生成：** [`create`](#create) は OS の暗号論的疑似乱数生成器から 16 バイトを取得して `----dotrsBoundary<32桁HEX>` を生成するため、返り値は [`IoResult<Self>`](../System.IO/types/IoError.md) になります。明示的バウンダリを指定する場合は [`with_boundary`](#with_boundary) を使用します。
> * **ヘッダー／パラメータインジェクションの厳格遮断：** バウンダリ文字列（RFC 2046 `bchars`、1〜70 バイト、末尾空白禁止）、パートの `name`（空文字不可・制御文字禁止）、`filename`（制御文字禁止）、および `Content-Type`（制御文字・空白のみ不可）を追加時に即座に検証し、`"` と `\` は自動的にエスケープします。
> * **インメモリ一括変換とストリーミング変換の使い分け：** 全パートがメモリ上のテキスト／バイト列であれば [`to_http_content`](#to_http_content) / [`into_http_content`](#into_http_content) で [`HttpContent`](./HttpContent.md) 化でき、[`StreamContent`](./types/StreamContent.md) を含む場合でも [`into_stream_content`](#into_stream_content) または [`HttpRequestMessage::with_multipart`](./HttpRequestMessage.md#with_multipart) により大容量ストリームのまま逐次送信できます。

---

## 実装トレイト一覧

| トレイト | 挙動・仕様 |
| :--- | :--- |
| `Clone` | バウンダリおよび登録済みパート群（`StreamContent` の共有状態含む）を複製します |
| `Debug` | バウンダリと登録パート情報をデバッグ出力します |

---

## メソッド一覧

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `create` | `new MultipartFormDataContent()` | [`IoResult<Self>`](../System.IO/types/IoError.md) | OS CSPRNG によるランダムバウンダリで生成します | [例](../../examples/System.Net.Http/MultipartFormDataContent.md#create) |
| `with_boundary` | `new MultipartFormDataContent(boundary)` | [`HttpResult<Self>`](./types/HttpError.md) | RFC 2046 検証付きで明示的バウンダリを指定して生成します | [例](../../examples/System.Net.Http/MultipartFormDataContent.md#with_boundary) |
| `boundary` | `Headers.ContentType.Parameters` 相当 | `&str` | 設定されているバウンダリ文字列を取得します | [例](../../examples/System.Net.Http/MultipartFormDataContent.md#boundary) |
| `content_type_header` | `Headers.ContentType` 相当 | `String` | `multipart/form-data; boundary=...` 形式のヘッダー値を生成します | [例](../../examples/System.Net.Http/MultipartFormDataContent.md#content_type_header) |
| `len` | `Count` 相当 | `usize` | 追加されているパート数を返します | [例](../../examples/System.Net.Http/MultipartFormDataContent.md#len) |
| `is_empty` | 独自拡張 | `bool` | パートが 1 件も追加されていない場合に `true` を返します | [例](../../examples/System.Net.Http/MultipartFormDataContent.md#is_empty) |
| `add_text` | `Add(new StringContent(...), name)` | [`HttpResult<&mut Self>`](./types/HttpError.md) | `text/plain; charset=utf-8` のテキストパートを追加します | [例](../../examples/System.Net.Http/MultipartFormDataContent.md#add_text) |
| `add_bytes` | `Add(new ByteArrayContent(...), name, fileName)` | [`HttpResult<&mut Self>`](./types/HttpError.md) | バイト配列／ファイルパートを追加します | [例](../../examples/System.Net.Http/MultipartFormDataContent.md#add_bytes) |
| `add_stream` | `Add(new StreamContent(...), name, fileName)` | [`HttpResult<&mut Self>`](./types/HttpError.md) | ストリーミングパート（[`StreamContent`](./types/StreamContent.md)）を追加します | [例](../../examples/System.Net.Http/MultipartFormDataContent.md#add_stream) |
| `to_http_content` | `ReadAsByteArrayAsync` 相当 | [`HttpResult<HttpContent>`](./types/HttpError.md) | 非破壊で一括 [`HttpContent`](./HttpContent.md) へ変換します（ストリーム含有時はエラー） | [例](../../examples/System.Net.Http/MultipartFormDataContent.md#to_http_content) |
| `into_http_content` | 独自拡張（所有権移動） | [`HttpResult<HttpContent>`](./types/HttpError.md) | 所有権を移動して一括 [`HttpContent`](./HttpContent.md) へ変換します | [例](../../examples/System.Net.Http/MultipartFormDataContent.md#into_http_content) |
| `into_stream_content` | 独自拡張 | [`StreamContent`](./types/StreamContent.md) | 全パートを順次連結して送出する [`StreamContent`](./types/StreamContent.md) へ変換します | [例](../../examples/System.Net.Http/MultipartFormDataContent.md#into_stream_content) |

---

## メソッド詳細

### create
[コード例を見る](../../examples/System.Net.Http/MultipartFormDataContent.md#create)

```rust
pub fn create() -> IoResult<Self>
```

OS の暗号論的疑似乱数生成器（CSPRNG）から 16 バイトの乱数を取得し、`----dotrsBoundary<32桁HEX>` 形式のバウンダリ文字列を持つ空の `MultipartFormDataContent` を生成します。

* **引数：** なし
* **戻り値：** [`IoResult<MultipartFormDataContent>`](../System.IO/types/IoError.md)
* **エラー条件：** OS からの乱数取得に失敗した場合、[`IoErrorKind::Other`](../System.IO/types/IoError.md) の [`IoError`](../System.IO/types/IoError.md) を返します。

### with_boundary
[コード例を見る](../../examples/System.Net.Http/MultipartFormDataContent.md#with_boundary)

```rust
pub fn with_boundary(boundary: &str) -> HttpResult<Self>
```

指定されたバウンダリ文字列を RFC 2046 の規定に従って検証し、空の `MultipartFormDataContent` を生成します。

* **引数：**
  * `boundary: &str` — バウンダリ文字列（1〜70 バイト、末尾の半角スペース不可、ASCII 英数字または `'()+_,-./:=? ` のみ許可）
* **戻り値：** [`HttpResult<MultipartFormDataContent>`](./types/HttpError.md)
* **エラー条件：** 空文字列・71 バイト以上・末尾空白・許可されていない文字（`"`、`;`、`\r`、`\n` 等）を含む場合は [`HttpError::InvalidHeader`](./types/HttpError.md) を返します。

### boundary
[コード例を見る](../../examples/System.Net.Http/MultipartFormDataContent.md#boundary)

```rust
pub fn boundary(&self) -> &str
```

このコンテナに設定されているバウンダリ文字列（前後の `--` は含まない値）を返します。

* **引数：** なし
* **戻り値：** バウンダリ文字列スライス（`&str`）

### content_type_header
[コード例を見る](../../examples/System.Net.Http/MultipartFormDataContent.md#content_type_header)

```rust
pub fn content_type_header(&self) -> String
```

このマルチパートボディに対応する完全な `Content-Type` ヘッダー値を生成します。

* **引数：** なし
* **戻り値：** `"multipart/form-data; boundary=..."` 形式の `String`
* **境界挙動：** バウンダリが HTTP ヘッダートークン文字のみで構成されている場合は非クォート形式（`boundary=...`）を返し、空白や `(`・`)`・`/`・`:`・`=`・`?`・`,` 等のトークン外文字を含む場合はクォート形式（`boundary="..."`）で出力します。

### len
[コード例を見る](../../examples/System.Net.Http/MultipartFormDataContent.md#len)

```rust
pub fn len(&self) -> usize
```

現在登録されているパートの個数を返します。

* **引数：** なし
* **戻り値：** パート数（`usize`）

### is_empty
[コード例を見る](../../examples/System.Net.Http/MultipartFormDataContent.md#is_empty)

```rust
pub fn is_empty(&self) -> bool
```

パートが 1 件も登録されていないかを判定します。

* **引数：** なし
* **戻り値：** パート数が `0` であれば `true`、1 件以上あれば `false`

### add_text
[コード例を見る](../../examples/System.Net.Http/MultipartFormDataContent.md#add_text)

```rust
pub fn add_text(&mut self, name: &str, value: &str) -> HttpResult<&mut Self>
```

`Content-Disposition: form-data; name="..."` と `Content-Type: text/plain; charset=utf-8` を持つテキストフィールドパートを末尾へ追加し、メソッドチェーン用に `&mut Self` を返します。

* **引数：**
  * `name: &str` — フィールド名（空文字列不可、`\t` 以外の制御文字 `< 0x20` および `0x7F` 不可）
  * `value: &str` — フィールドの UTF-8 テキスト値
* **戻り値：** [`HttpResult<&mut Self>`](./types/HttpError.md)
* **境界挙動・エラー条件：**
  * `name` 内の `\` と `"` はヘッダー構築時に `\\`・`\"` へエスケープされます。
  * `name` が空または制御文字を含む場合は [`HttpError::InvalidHeader`](./types/HttpError.md) を返します。

### add_bytes
[コード例を見る](../../examples/System.Net.Http/MultipartFormDataContent.md#add_bytes)

```rust
pub fn add_bytes(
    &mut self,
    name: &str,
    file_name: Option<&str>,
    content_type: Option<&str>,
    data: impl Into<Vec<u8>>,
) -> HttpResult<&mut Self>
```

バイト配列またはファイルデータのパートを末尾へ追加します。

* **引数：**
  * `name: &str` — フィールド名（空文字列・制御文字不可）
  * `file_name: Option<&str>` — `filename="..."` として付与するファイル名（`None` 時は `filename` パラメータ自体を出力せず、`Some(fname)` 時は `\` と `"` をエスケープして出力）
  * `content_type: Option<&str>` — パートの `Content-Type`（`None` の場合は `"application/octet-stream"` を自動設定）
  * `data: impl Into<Vec<u8>>` — パート本体のバイト列
* **戻り値：** [`HttpResult<&mut Self>`](./types/HttpError.md)
* **エラー条件：** `name`・`file_name`・`content_type` のいずれかに制御文字が含まれる場合、または `content_type` が空白のみの場合は [`HttpError::InvalidHeader`](./types/HttpError.md) を返します。

### add_stream
[コード例を見る](../../examples/System.Net.Http/MultipartFormDataContent.md#add_stream)

```rust
pub fn add_stream(
    &mut self,
    name: &str,
    file_name: Option<&str>,
    content_type: Option<&str>,
    stream: StreamContent,
) -> HttpResult<&mut Self>
```

[`StreamContent`](./types/StreamContent.md) をボディとするストリーミングパートを末尾へ追加します。

* **引数：**
  * `name: &str` — フィールド名
  * `file_name: Option<&str>` — 任意のファイル名
  * `content_type: Option<&str>` — パートの `Content-Type`
  * `stream: StreamContent` — ストリーミングボディ
* **戻り値：** [`HttpResult<&mut Self>`](./types/HttpError.md)
* **境界挙動：**
  * 実効 `Content-Type` は `content_type` → `stream.content_type()` → `file_name` 指定時は `"application/octet-stream"` の優先順位で決定されます（`file_name` が `None` かつ双方未指定の場合はパートの `Content-Type` 行を出力しません）。
  * エラー条件は [`add_bytes`](#add_bytes) と同一です。

### to_http_content
[コード例を見る](../../examples/System.Net.Http/MultipartFormDataContent.md#to_http_content)

```rust
pub fn to_http_content(&self) -> HttpResult<HttpContent>
```

全パートがインメモリデータ（[`add_text`](#add_text) / [`add_bytes`](#add_bytes)）で構成されている場合に、マルチパート境界と終端 `--<boundary>--\r\n` を連結した一括 [`HttpContent`](./HttpContent.md) を生成します。

* **引数：** なし
* **戻り値：** [`HttpResult<HttpContent>`](./types/HttpError.md)（`Content-Type` には [`content_type_header`](#content_type_header) が設定されます）
* **エラー条件：**
  * [`add_stream`](#add_stream) で追加されたパートが含まれている場合：[`HttpError::Io`](./types/HttpError.md)（[`IoErrorKind::InvalidInput`](../System.IO/types/IoError.md)）
  * 合計バイト長が `usize::MAX` を超える場合：[`HttpError::Io`](./types/HttpError.md)（[`IoErrorKind::InvalidInput`](../System.IO/types/IoError.md)）

### into_http_content
[コード例を見る](../../examples/System.Net.Http/MultipartFormDataContent.md#into_http_content)

```rust
pub fn into_http_content(self) -> HttpResult<HttpContent>
```

`self` を消費し、内部で [`to_http_content`](#to_http_content) を呼び出して一括 [`HttpContent`](./HttpContent.md) へ変換します。エラー条件は [`to_http_content`](#to_http_content) と同一です。

* **引数：** なし
* **戻り値：** [`HttpResult<HttpContent>`](./types/HttpError.md)

### into_stream_content
[コード例を見る](../../examples/System.Net.Http/MultipartFormDataContent.md#into_stream_content)

```rust
pub fn into_stream_content(self) -> StreamContent
```

テキスト・バイト配列・[`StreamContent`](./types/StreamContent.md) パートが混在したコンテナを、送信時に各パートのヘッダー・本体・`\r\n`・終端バウンダリをメモリコピー最小で逐次連結して読み出す単一の [`StreamContent`](./types/StreamContent.md) へ変換します。

* **引数：** なし
* **戻り値：** [`StreamContent`](./types/StreamContent.md)（`content_type` に [`content_type_header`](#content_type_header) を設定済み）
* **境界挙動：**
  * すべてのパートが固定長（`PartBody::Bytes` または `stream.content_length().is_some()`）で合計サイズが `u64` に収まる場合、生成される [`StreamContent`](./types/StreamContent.md) も確定長 `Some(total_len)`（`Content-Length` 送信）になります。長さ不明のストリームパートを 1 つでも含む場合は `None`（`Transfer-Encoding: chunked` 送信）になります。
  * すべての `StreamContent` パートが再送可能（`is_replayable() == true`）である場合、生成される `StreamContent` も `from_factory` ベースとなり、リダイレクトやリトライ時の再送に対応します。
  * 各 `StreamContent` パートの固定長が設定されている場合、実際の読み出しバイト数が不足または超過すると読み取り時に `UnexpectedEof` / `InvalidData` を返します。
