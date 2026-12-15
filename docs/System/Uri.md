[仕様トップ](../index.md) > [System](./index.md) > Uri ｜ [このクラスのコード例一覧へ](../../examples/System/Uri.md)

# Uri

RFC 3986 に基づく正規化済みの絶対 URI（`scheme://[userinfo@]host[:port]/path[?query][#fragment]`）を表す構造体です。HTTP/HTTPS・WebSocket 通信先の表現、相対 URI 解決、パーセントエンコード変換、および `file://` URI と OS ファイルパスの相互変換を行います。

* **名前空間：** `dotrs::System`（`dotrs::prelude` にも再公開）
* **対応する .NET 11 型：** `System.Uri`
* **必要な Cargo Feature：** `net`

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点**
> * **絶対 URI 専用と相対解決：** `dotrs` の `Uri` は常に `scheme://` を持つ絶対 URI のみを保持します（`.NET` の `UriKind.Relative` に相当する単体インスタンスはありません）。相対参照を解決するには基準となる `Uri` に対して [`resolve`](#resolve) を呼び出します。
> * **例外廃止とインジェクション対策：** `UriFormatException` の代わりに [`UriError`](./types/UriError.md) を返します。入力に制御文字や空白（`0x00..=0x20`, `0x7F`、CRLF を含む）が含まれる場合は入口で `UriError::InvalidCharacter` として遮断します。
> * **正規化とホスト取得の使い分け：** スキーム名およびホスト名（IPv6 の 16 進数を含む）は ASCII 小文字へ正規化され、空のパスは `"/"` になります。また RFC 3986 §3.2.3（`port = *DIGIT`）および `.NET 11` に準拠し、コロン直後の空ポート（例：`"http://example.com:/"` や `"http://[::1]:/"`）はエラーにせずポート省略と同等に正規化（`:` 除去・`port() == None`）します。[`host`](#host) は IPv6 の `[` `]` を除いた文字列（DNS・TCP・TLS SNI 用）を返し、[`host_header`](#host_header) は `[` `]` を保持したままスキーム既定ポート（`http`/`ws` = 80, `https`/`wss` = 443, `ftp` = 21）を除去した HTTP/1.1 `Host` ヘッダ用スライスをゼロコピーで返します。
> * **ローカルファイルパス変換：** [`from_file_path`](#from_file_path) および [`to_file_path`](#to_file_path) により、Windows ドライブパス・UNC パス・POSIX 絶対パスと `file://` URI を相互変換できます。

## 実装トレイト

| トレイト | 挙動の概要 |
| :--- | :--- |
| `Clone`, `Debug` | 複製およびデバッグ出力に対応します。 |
| `PartialEq`, `Eq`, `Hash` | 正規化済み内部文字列表現に基づいて比較・ハッシュ化します。 |
| `core::fmt::Display` | 正規化された URI 全体の文字列（`as_str()` と同一）を出力します。 |
| `core::str::FromStr` | `Err = UriError` として `Uri::parse(s)` に委譲します。 |

## メソッド一覧

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `parse` | `Uri(string)` / `TryCreate` | `Result<Uri, UriError>` | 文字列から絶対 URI を解析・正規化 | [例](../../examples/System/Uri.md#parse) |
| `from_file_path` | `Uri(string)`（ローカルパス変換） | `Result<Uri, UriError>` | 絶対ファイルパスから `file://` URI を構築 | [例](../../examples/System/Uri.md#from_file_path) |
| `to_file_path` | `LocalPath` | `Result<PathBuf, UriError>` | `file://` URI を現在の OS 形式の絶対パスへ変換 | [例](../../examples/System/Uri.md#to_file_path) |
| `resolve` | `Uri(Uri, string)` | `Result<Uri, UriError>` | この URI を基準に相対または絶対 URI を解決 | [例](../../examples/System/Uri.md#resolve) |
| `as_str` | `OriginalString` / `AbsoluteUri` | `&str` | 正規化された URI 全体の文字列スライスを取得 | [例](../../examples/System/Uri.md#as_str) |
| `scheme` | `Scheme` | `&str` | 小文字に正規化されたスキーム名を取得 | [例](../../examples/System/Uri.md#scheme) |
| `is_http` | なし（dotrs 独自拡張） | `bool` | スキームが `"http"` であるかを判定 | [例](../../examples/System/Uri.md#is_http) |
| `is_https` | なし（dotrs 独自拡張） | `bool` | スキームが `"https"` であるかを判定 | [例](../../examples/System/Uri.md#is_https) |
| `is_file` | `IsFile` | `bool` | スキームが `"file"` であるかを判定 | [例](../../examples/System/Uri.md#is_file) |
| `is_ws` | なし（dotrs 独自拡張） | `bool` | スキームが `"ws"` であるかを判定 | [例](../../examples/System/Uri.md#is_ws) |
| `is_wss` | なし（dotrs 独自拡張） | `bool` | スキームが `"wss"` であるかを判定 | [例](../../examples/System/Uri.md#is_wss) |
| `user_info` | `UserInfo` | `Option<&str>` | ユーザー情報（`user:pass` 部分）を取得 | [例](../../examples/System/Uri.md#user_info) |
| `authority` | `Authority` | `&str` | オーソリティ全体（`[userinfo@]host[:port]`）を取得 | [例](../../examples/System/Uri.md#authority) |
| `host` | `DnsSafeHost` | `&str` | IPv6 の `[` `]` を除いたホスト名を取得 | [例](../../examples/System/Uri.md#host) |
| `port` | `Port` | `Option<u16>` | 明示的に指定されたポート番号を取得 | [例](../../examples/System/Uri.md#port) |
| `port_or_default` | `Port`（既定ポート補完） | `Option<u16>` | 明示ポートまたはスキーム既定ポートを取得 | [例](../../examples/System/Uri.md#port_or_default) |
| `host_header` | `Authority`（既定ポート除去） | `&str` | HTTP/1.1 `Host` ヘッダ用の値をゼロコピーで取得 | [例](../../examples/System/Uri.md#host_header) |
| `path` | `AbsolutePath` | `&str` | パス部分（最低でも `"/"`）を取得 | [例](../../examples/System/Uri.md#path) |
| `query` | `Query`（先頭 `'?'` なし） | `Option<&str>` | 先頭の `'?'` を除いたクエリ文字列を取得 | [例](../../examples/System/Uri.md#query) |
| `query_params` | `HttpUtility.ParseQueryString` 相当 | `Result<QueryParams, UriError>` | クエリ文字列をデコード済み `QueryParams` へ変換 | [例](../../examples/System/Uri.md#query_params) |
| `path_and_query` | `PathAndQuery` | `&str` | `path[?query]` をゼロコピーで取得 | [例](../../examples/System/Uri.md#path_and_query) |
| `fragment` | `Fragment`（先頭 `'#'` なし） | `Option<&str>` | 先頭の `'#'` を除いたフラグメント文字列を取得 | [例](../../examples/System/Uri.md#fragment) |
| `encode_component` | `Uri.EscapeDataString` | `String` | RFC 3986 非予約文字以外を `%XX` へエンコード | [例](../../examples/System/Uri.md#encode_component) |
| `decode_component` | `Uri.UnescapeDataString` | `Result<String, UriError>` | `%XX` エンコード文字列を UTF-8 へデコード | [例](../../examples/System/Uri.md#decode_component) |

## メソッド詳細

### parse
[コード例を見る](../../examples/System/Uri.md#parse)

```rust
pub fn parse(input: &str) -> Result<Self, UriError>
```

文字列から絶対 URI を解析・正規化して `Uri` を構築します。スキーム名とホスト名は ASCII 小文字へ正規化され、パスが空の場合は `"/"` が補完され、RFC 3986 §3.2.3 に基づきコロン直後の空ポート（例：`"http://example.com:/"`）はポート省略と同等に正規化されます。

* **引数：** `input`（解析対象の絶対 URI 文字列）
* **戻り値：** 正規化済みの `Ok(Uri)`、または `Err(UriError)`
* **エラー条件：**
  * 空文字列の場合：`UriError::Empty`
  * 制御文字・空白（`0x00..=0x20` または `0x7F`）を含む場合：`UriError::InvalidCharacter`
  * `"://"` を含まない場合：`UriError::MissingScheme`
  * スキーム先頭が ASCII 英字でない、または残りに英数字・`+`・`-`・`.` 以外を含む場合：`UriError::InvalidScheme`
  * `"file"` 以外のスキームでホスト部が空の場合：`UriError::EmptyHost`
  * ブラケットなしの IPv6 表記、不正な IPv6 構文、または不正な `[` `]` が含まれる場合：`UriError::InvalidHost`
  * `:` の後の空でないポート文字列が `u16`（`0..=65535`）として解釈できない場合：`UriError::InvalidPort`

### from_file_path
[コード例を見る](../../examples/System/Uri.md#from_file_path)

```rust
pub fn from_file_path(path: impl AsPath) -> Result<Self, UriError>
```

絶対ファイルパス（Windows のドライブパス・UNC パス、または POSIX の `/` 始まりパス）を `file://` URI へ変換します。パス中の各セグメントの空白・日本語・`%` 等は [`encode_component`](#encode_component) で安全にパーセントエンコードされます。

* **引数：** `path`（[`AsPath`](../System.IO/types/AsPath.md) を実装した [`Path`](../System.IO/Path.md)・[`PathBuf`](../System.IO/types/PathBuf.md)・`&str` 等）
* **戻り値：** `file://` スキームの `Ok(Uri)`、または `Err(UriError::InvalidFilePath)`
* **エラー条件：** 空文字列、制御文字を含むパス、相対パス、または Windows UNC 形式でホスト名・共有名が欠落しているパス（例：`\\server` や `\\server\`）の場合は `UriError::InvalidFilePath` を返します。

### to_file_path
[コード例を見る](../../examples/System/Uri.md#to_file_path)

```rust
pub fn to_file_path(&self) -> Result<PathBuf, UriError>
```

`file://` URI を現在の OS 形式の絶対ファイルパス（[`PathBuf`](../System.IO/types/PathBuf.md)）へ変換します。Windows 環境ではドライブパスおよび UNC パス（`file://server/share/...`）を復元し、POSIX 環境ではホストが空または `"localhost"` のローカルパスを復元します。

* **引数：** なし（`&self`）
* **戻り値：** 変換された `Ok(PathBuf)`、または `Err(UriError)`
* **エラー条件：**
  * スキームが `"file"` でない場合、または `port`・`user_info` が設定されている場合：`UriError::InvalidFilePath`
  * POSIX 環境で空・`"localhost"` 以外のリモートホストが指定されている場合：`UriError::InvalidFilePath`
  * Windows 環境でドライブ文字形式にも有効な UNC 形式にも一致しない場合：`UriError::InvalidFilePath`
  * デコード後のセグメントに制御文字（NUL を含む）・`/`（Windows では `\` も対象）が含まれる場合：`UriError::InvalidFilePath`
  * パーセントデコード自体に失敗した場合：`UriError::InvalidPercentEncoding` または `UriError::InvalidUtf8`

### resolve
[コード例を見る](../../examples/System/Uri.md#resolve)

```rust
pub fn resolve(&self, reference: &str) -> Result<Self, UriError>
```

この URI を基準 URI として、相対参照または絶対 URI（`reference`）を RFC 3986 規則に従って解決します。`.`・`..` セグメントの正規化、`"//host/path"` のスキーム継承、`"?query"` / `"#fragment"` のみの参照にも対応します。

* **引数：** `reference`（相対参照または絶対 URI 文字列）
* **戻り値：** 解決済みの新しい `Ok(Uri)`、または `Err(UriError)`
* **エラー条件：** `reference` に制御文字や空白が含まれる場合は `UriError::InvalidCharacter`、解決後の URI 構文が不正な場合は該当する [`UriError`](./types/UriError.md) を返します。
* **境界挙動：** `reference` が空文字列 `""` の場合は、基準 URI からフラグメントを除いた URI を再解析して返します。

### as_str
[コード例を見る](../../examples/System/Uri.md#as_str)

```rust
pub fn as_str(&self) -> &str
```

正規化された URI 全体の文字列スライスを返します。

* **引数：** なし（`&self`）
* **戻り値：** URI 全体の文字列スライス（`&str`）

### scheme
[コード例を見る](../../examples/System/Uri.md#scheme)

```rust
pub fn scheme(&self) -> &str
```

小文字へ正規化されたスキーム名（例：`"http"`, `"https"`, `"file"`, `"ws"`, `"wss"`）を返します。

* **引数：** なし（`&self`）
* **戻り値：** スキーム名スライス（`&str`）

### is_http
[コード例を見る](../../examples/System/Uri.md#is_http)

```rust
pub fn is_http(&self) -> bool
```

スキームが `"http"` であるかを判定します。

* **引数：** なし（`&self`）
* **戻り値：** `"http"` であれば `true`、それ以外は `false`

### is_https
[コード例を見る](../../examples/System/Uri.md#is_https)

```rust
pub fn is_https(&self) -> bool
```

スキームが `"https"` であるかを判定します。

* **引数：** なし（`&self`）
* **戻り値：** `"https"` であれば `true`、それ以外は `false`

### is_file
[コード例を見る](../../examples/System/Uri.md#is_file)

```rust
pub fn is_file(&self) -> bool
```

スキームが `"file"` であるかを判定します。

* **引数：** なし（`&self`）
* **戻り値：** `"file"` であれば `true`、それ以外は `false`

### is_ws
[コード例を見る](../../examples/System/Uri.md#is_ws)

```rust
pub fn is_ws(&self) -> bool
```

スキームが `"ws"` であるかを判定します。

* **引数：** なし（`&self`）
* **戻り値：** `"ws"` であれば `true`、それ以外は `false`

### is_wss
[コード例を見る](../../examples/System/Uri.md#is_wss)

```rust
pub fn is_wss(&self) -> bool
```

スキームが `"wss"` であるかを判定します。

* **引数：** なし（`&self`）
* **戻り値：** `"wss"` であれば `true`、それ以外は `false`

### user_info
[コード例を見る](../../examples/System/Uri.md#user_info)

```rust
pub fn user_info(&self) -> Option<&str>
```

オーソリティにユーザー情報（`user:pass@` の `@` より前の部分）が含まれる場合にそのスライスを返します。

* **引数：** なし（`&self`）
* **戻り値：** 存在する場合は `Some(&str)`、存在しない場合は `None`

### authority
[コード例を見る](../../examples/System/Uri.md#authority)

```rust
pub fn authority(&self) -> &str
```

オーソリティ部全体（`[userinfo@]host[:port]`）を返します。空ホストの `file:///...` では空文字列 `""` を返します。

* **引数：** なし（`&self`）
* **戻り値：** オーソリティ文字列スライス（`&str`）

### host
[コード例を見る](../../examples/System/Uri.md#host)

```rust
pub fn host(&self) -> &str
```

DNS 解決・TCP 接続・TLS SNI にそのまま渡せるホスト名を返します。IPv6 アドレスの場合も外側の `[` と `]` を取り除いた値（例：`"::1"`）を返します。

* **引数：** なし（`&self`）
* **戻り値：** 小文字正規化済みホスト名（`&str`、空ホスト `file:///...` では `""`）

### port
[コード例を見る](../../examples/System/Uri.md#port)

```rust
pub const fn port(&self) -> Option<u16>
```

URI 文字列に明示的に指定されていたポート番号を返します。既定ポートであっても元 URI に記載がなければ `None` を返し、RFC 3986 §3.2.3 に準拠して空ポート指定（`"http://example.com:/"`）もポート未指定として `None` へ正規化されます。

* **引数：** なし（`&self`）
* **戻り値：** 明示指定ポートがある場合は `Some(u16)`、未指定時は `None`

### port_or_default
[コード例を見る](../../examples/System/Uri.md#port_or_default)

```rust
pub fn port_or_default(&self) -> Option<u16>
```

明示指定されたポート番号、またはスキームの既定ポート（`"http"`・`"ws"` = `80`、`"https"`・`"wss"` = `443`、`"ftp"` = `21`）を返します。

* **引数：** なし（`&self`）
* **戻り値：** 明示ポートまたは既定ポートがある場合は `Some(u16)`、未知のスキームかつ明示ポート未指定時は `None`

### host_header
[コード例を見る](../../examples/System/Uri.md#host_header)

```rust
pub fn host_header(&self) -> &str
```

HTTP/1.1 の `Host` ヘッダに設定すべき値をゼロコピーで返します。IPv6 アドレスの `[` `]` は保持し、明示ポートがスキームの既定ポートと一致する場合はポート番号を除去します。

* **引数：** なし（`&self`）
* **戻り値：** `Host` ヘッダ用文字列スライス（例：`"example.com"`, `"example.com:8443"`, `"[::1]:8080"`）

### path
[コード例を見る](../../examples/System/Uri.md#path)

```rust
pub fn path(&self) -> &str
```

パス部分の文字列スライスを返します。解析時に空パスは `"/"` へ正規化されるため、最低でも `"/"` が返されます。

* **引数：** なし（`&self`）
* **戻り値：** パス文字列スライス（`&str`）

### query
[コード例を見る](../../examples/System/Uri.md#query)

```rust
pub fn query(&self) -> Option<&str>
```

先頭の `'?'` を除いた生のクエリ文字列スライスを返します。

* **引数：** なし（`&self`）
* **戻り値：** `'?'` が存在する場合は `Some(&str)`、存在しない場合は `None`

### query_params
[コード例を見る](../../examples/System/Uri.md#query_params)

```rust
pub fn query_params(&self) -> Result<QueryParams, UriError>
```

クエリ文字列を [`QueryParams::parse`](./types/QueryParams.md#parse) によってパーセントデコードし、順序保持の [`QueryParams`](./types/QueryParams.md) コレクションとして返します。クエリが存在しない場合は空の `QueryParams` を返します。

* **引数：** なし（`&self`）
* **戻り値：** デコード済み `Ok(QueryParams)`、または `Err(UriError)`
* **エラー条件：** クエリ内に不正なパーセントエンコーディングまたは不正な UTF-8 バイト列が含まれる場合、`UriError::InvalidPercentEncoding` または `UriError::InvalidUtf8` を返します。

### path_and_query
[コード例を見る](../../examples/System/Uri.md#path_and_query)

```rust
pub fn path_and_query(&self) -> &str
```

HTTP リクエストラインのターゲットとしてそのまま利用できる `path[?query]` 部分をゼロコピーで返します（フラグメントは含まれません）。

* **引数：** なし（`&self`）
* **戻り値：** `path[?query]` 文字列スライス（`&str`）

### fragment
[コード例を見る](../../examples/System/Uri.md#fragment)

```rust
pub fn fragment(&self) -> Option<&str>
```

先頭の `'#'` を除いたフラグメント文字列スライスを返します。

* **引数：** なし（`&self`）
* **戻り値：** `'#'` が存在する場合は `Some(&str)`、存在しない場合は `None`

### encode_component
[コード例を見る](../../examples/System/Uri.md#encode_component)

```rust
pub fn encode_component(input: &str) -> String
```

RFC 3986 の非予約文字（`A-Z`, `a-z`, `0-9`, `'-'`, `'.'`, `'_'`, `'~'`）以外のすべての UTF-8 バイトを大文字 16 進数の `%XX` 形式へパーセントエンコードします（半角スペースは `'%20'` になります）。

* **引数：** `input`（エンコード対象の文字列スライス）
* **戻り値：** パーセントエンコード済み `String`

### decode_component
[コード例を見る](../../examples/System/Uri.md#decode_component)

```rust
pub fn decode_component(input: &str) -> Result<String, UriError>
```

`%XX` 形式でパーセントエンコードされた文字列を UTF-8 文字列へデコードします（`'+'` はスペースへ変換せずリテラル `'+'` のまま保持します。フォーム用デコードには [`QueryParams::parse_form_urlencoded`](./types/QueryParams.md#parse_form_urlencoded) を使用してください）。

* **引数：** `input`（デコード対象の文字列スライス）
* **戻り値：** デコード済み `Ok(String)`、または `Err(UriError)`
* **エラー条件：**
  * `'%'` の後ろに 2 桁の 16 進数文字が続かない場合：`UriError::InvalidPercentEncoding`
  * デコード結果のバイト列が有効な UTF-8 でない場合：`UriError::InvalidUtf8`
