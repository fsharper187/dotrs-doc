[仕様トップ](../../index.md) > [System.Net.Http](../index.md) > StreamContent ｜ [この型のコード例一覧へ](../../../examples/System.Net.Http/types/StreamContent.md)

# StreamContent

大容量のリクエストボディをメモリ上へ一括展開せずに、`Read` トレイト実装から逐次読み出して送信するためのストリーミング HTTP ボディ型です。[`HttpRequestMessage`](../HttpRequestMessage.md) の `with_stream_content` へ渡して送信します。

* **名前空間：** `dotrs::System::Net::Http`（`dotrs::prelude::*` でも再公開）
* **対応する .NET 11 型：** `System.Net.Http.StreamContent`
* **必要な Cargo Feature：** `net`
* **導出・実装トレイト：** `Clone`, `core::fmt::Debug`

```rust
#[derive(Clone)]
pub struct StreamContent { /* 内部フィールド非公開 */ }
```

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点**
> * **3 種類の専用コンストラクタによるフレーミング・再送性分離：** .NET の `StreamContent` は単一クラスの `Stream` ラッパーですが、`dotrs` では長さ不明（`Transfer-Encoding: chunked` 自動送信）の [`from_reader`](#from_reader)、固定長（`Content-Length` 自動送信）の [`from_sized_reader`](#from_sized_reader)、および再生成可能な [`from_factory`](#from_factory) の 3 つに明確に分離しています。
> * **1 回限りストリームの消費保護とリダイレクト・リトライ制御：** `from_reader` / `from_sized_reader` で構築したストリームは内部で `Arc<Mutex<Option<Box<dyn Read + Send>>>>` により保持され、1 度の送信で消費されると再オープン時は `HttpError::Io`（`IoErrorKind::InvalidInput`）を返します。ボディを維持する 307 / 308 リダイレクト時には `HttpError::InvalidProtocol` で即座に失敗し、リトライも抑止されます（302 / 303 の `GET` 変換時はボディが破棄されるため追従可能です）。再送が必要な場合は [`from_factory`](#from_factory) を使用してください。
> * **送信時の厳密なバイト数検証：** 固定長指定時に実際の読み取りバイト数が `content_length` より少なく EOF に達した場合は `IoErrorKind::UnexpectedEof`、超過した場合は `IoErrorKind::InvalidData` のエラーを返します。また、手動ヘッダーの `Content-Length` との不一致や、固定長での `Transfer-Encoding: chunked` 併用、長さ不明での `Content-Length` 指定も `HttpError::InvalidHeader` で拒否されます。
> * **ヘッダーインジェクション検証付き `Content-Type`：** [`with_content_type`](#with_content_type) は CRLF や制御文字を検査し、不正な値に対して `HttpError::InvalidHeader` を返します。

## 実装トレイト

| トレイト | 挙動の概要 |
| :--- | :--- |
| `Clone` | 内部の `Arc` ハンドルを軽量に複製します（1 回限りソースの場合は送信権も共有されます）。 |
| `core::fmt::Debug` | `replayable`・`content_type`・`content_length` の 3 項目を構造体形式で出力します。 |

## メソッド一覧

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `from_reader` | `StreamContent(Stream)` | `Self` | 長さ不明のリーダーからチャンク転送用コンテンツを生成します | [例](../../../examples/System.Net.Http/types/StreamContent.md#from_reader) |
| `from_sized_reader` | `StreamContent(Stream)` | `Self` | 固定長（`Content-Length`）のリーダーからコンテンツを生成します | [例](../../../examples/System.Net.Http/types/StreamContent.md#from_sized_reader) |
| `from_factory` | 独自拡張 | `Self` | リダイレクト・リトライ時にも再送可能なファクトリ関数から生成します | [例](../../../examples/System.Net.Http/types/StreamContent.md#from_factory) |
| `with_content_type` | `Headers.ContentType` | `HttpResult<Self>` | 検証付きで `Content-Type` ヘッダー値を設定します | [例](../../../examples/System.Net.Http/types/StreamContent.md#with_content_type) |
| `content_type` | `Headers.ContentType` | `Option<&str>` | 設定されている `Content-Type` ヘッダー値を取得します | [例](../../../examples/System.Net.Http/types/StreamContent.md#content_type) |
| `content_length` | `Headers.ContentLength` | `Option<u64>` | 既知のコンテンツ長（固定長時のみ `Some`）を取得します | [例](../../../examples/System.Net.Http/types/StreamContent.md#content_length) |
| `is_replayable` | 独自拡張 | `bool` | リダイレクトやリトライで複数回読み出し可能かを判定します | [例](../../../examples/System.Net.Http/types/StreamContent.md#is_replayable) |

## メソッド詳細

### from_reader
[コード例を見る](../../../examples/System.Net.Http/types/StreamContent.md#from_reader)

```rust
pub fn from_reader<R: Read + Send + 'static>(reader: R) -> Self
```

長さが事前に確定していない `Read` 実装から `StreamContent` を生成します。HTTP/1.1 送信時には自動的に `Transfer-Encoding: chunked` ヘッダーが付与され、16 KiB バッファ単位でチャンク送信されます。

* **引数：**
  * `reader: R` — ボディデータを逐次読み出す `Read + Send + 'static` 実装
* **戻り値：** `content_length == None` かつ `is_replayable() == false` の `StreamContent`
* **境界挙動：** リクエストヘッダーに `Content-Length` が手動設定されている場合、送信時に `HttpError::InvalidHeader` となります。また、1 回送信すると内部リーダーが消費されるため、ボディを維持するリダイレクトやリトライには対応できません。

### from_sized_reader
[コード例を見る](../../../examples/System.Net.Http/types/StreamContent.md#from_sized_reader)

```rust
pub fn from_sized_reader<R: Read + Send + 'static>(reader: R, content_length: u64) -> Self
```

送信バイト数が確定している `Read` 実装から固定長 `StreamContent` を生成します。HTTP/1.1 送信時には `Content-Length: <content_length>` が付与されます。

* **引数：**
  * `reader: R` — ボディデータを読み出す `Read + Send + 'static` 実装
  * `content_length: u64` — 送信する正確なバイト長
* **戻り値：** `content_length == Some(content_length)` かつ `is_replayable() == false` の `StreamContent`
* **境界挙動：** 送信時に実際の読み取りバイト数が `content_length` 未満で EOF になった場合は `IoErrorKind::UnexpectedEof`、`content_length` を超えて読み出された場合は `IoErrorKind::InvalidData` を返します。手動設定の `Content-Length` と値が異なる場合や `Transfer-Encoding: chunked` が併用された場合は `HttpError::InvalidHeader` となります。

### from_factory
[コード例を見る](../../../examples/System.Net.Http/types/StreamContent.md#from_factory)

```rust
pub fn from_factory<F>(factory: F, content_length: Option<u64>) -> Self
where
    F: Fn() -> IoResult<Box<dyn Read + Send>> + Send + Sync + 'static,
```

送信開始のたびに新しいリーダーを生成するファクトリ関数から、再送可能な `StreamContent` を生成します。

* **引数：**
  * `factory: F` — 呼び出しごとに先頭位置の新しい `Box<dyn Read + Send>` を返すスレッド安全なファクトリ関数
  * `content_length: Option<u64>` — 固定長送信時のバイト長（チャンク転送にする場合は `None`）
* **戻り値：** `is_replayable() == true` の `StreamContent`
* **エラー条件：** 送信開始時に `factory()` が `Err(IoError)` を返した場合は [`HttpError::Io`](./HttpError.md) として伝播します。

### with_content_type
[コード例を見る](../../../examples/System.Net.Http/types/StreamContent.md#with_content_type)

```rust
pub fn with_content_type(mut self, content_type: &str) -> HttpResult<Self>
```

`StreamContent` に `Content-Type` ヘッダー値を設定して自身を返します（ビルダーチェーン対応）。なお、[`HttpRequestMessage`](../HttpRequestMessage.md) に明示的な `Content-Type` ヘッダーが既に設定されている場合はリクエスト側のヘッダーが優先されます。

* **引数：**
  * `content_type: &str` — 設定するメディアタイプ文字列（例: `"application/octet-stream"`）
* **戻り値：** [`HttpResult<Self>`](./HttpError.md#httpresult)
* **エラー条件：** `content_type` に `\r`・`\n`・NUL・その他の制御文字（水平タブ `\t` を除く `0x00..=0x1F` および `0x7F`）が含まれる場合は `Err(HttpError::InvalidHeader(...))` を返します。

### content_type
[コード例を見る](../../../examples/System.Net.Http/types/StreamContent.md#content_type)

```rust
pub fn content_type(&self) -> Option<&str>
```

設定されている `Content-Type` ヘッダー値への参照を返します。

* **引数：** なし
* **戻り値：** 設定済みなら `Some(&str)`、未設定なら `None`

### content_length
[コード例を見る](../../../examples/System.Net.Http/types/StreamContent.md#content_length)

```rust
pub const fn content_length(&self) -> Option<u64>
```

コンストラクタで指定されたコンテンツ長を返します。`Some(len)` の場合は `Content-Length` 送信、`None` の場合はチャンク転送送信となります。

* **引数：** なし
* **戻り値：** 固定長なら `Some(u64)`、長さ不明なら `None`

### is_replayable
[コード例を見る](../../../examples/System.Net.Http/types/StreamContent.md#is_replayable)

```rust
pub const fn is_replayable(&self) -> bool
```

この `StreamContent` が [`from_factory`](#from_factory) によって生成された再送可能なインスタンスであるかを判定します。

* **引数：** なし
* **戻り値：** `from_factory` 生成時は `true`、`from_reader` / `from_sized_reader` 生成時は `false`
