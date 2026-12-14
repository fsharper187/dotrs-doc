[仕様トップ](../../index.md) > [System.Net.Http](../index.md) > HttpProxy ｜ [この型のコード例一覧へ](../../../examples/System.Net.Http/types/HttpProxy.md)

# HttpProxy

HTTP リクエストの中継および HTTPS 通信向けの `CONNECT` トンネリングを行うプロキシ設定型です。[`HttpClient`](../HttpClient.md) の `HttpClientBuilder::proxy` へ渡して明示設定できるほか、`resolve_from_env` / `resolve_from_env_with` により環境変数からのプロキシ解決も行えます。

* **名前空間：** `dotrs::System::Net::Http`（`dotrs::prelude::*` でも再公開）
* **対応する .NET 11 型：** `System.Net.WebProxy` / `System.Net.Http.HttpClient.DefaultProxy`
* **必要な Cargo Feature：** `net`（HTTPS 宛先の `CONNECT` トンネリング時はさらに `tls` が必要）
* **導出・実装トレイト：** `Clone`, `PartialEq`, `Eq`, `core::fmt::Debug`

```rust
#[derive(Clone, PartialEq, Eq)]
pub struct HttpProxy { /* 内部フィールド非公開 */ }
```

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点**
> * **プロキシ自身のスキームは `http://` のみ対応：** [`parse`](#parse) / [`from_uri`](#from_uri) はプロキシ接続先 URI として `http://` スキームのみを受け付けます（`https://` 等の別スキームには `Err(HttpError::UnsupportedScheme)` を返します）。HTTPS ターゲットへの通信時は平文プロキシへ `CONNECT host:port HTTP/1.1` トンネルを確立した上で、トンネル内部で TLS ハンドシェイクを実行します。
> * **URI ユーザー情報の自動 Basic 認証化：** `"http://user:pass@proxy.local:8080"` のようにプロキシ URI に資格情報が含まれる場合、`Uri::decode_component` でパーセントデコードした上で `Proxy-Authorization: Basic ...` 値を自動生成します。
> * **構造化された `NO_PROXY` バイパスルール：** `*`（全バイパス）、CIDR 記法（IPv4/IPv6 の [`IPNetwork`](../../System.Net/IPNetwork.md)）、IP リテラル（`[IPv6]:port` / `IP:port` 含む）、ドメインおよびサブドメイン一致（先頭 `.` 除去の上でドット境界一致、ポート指定可）をサポートします。不正なルール文字列は無視されます。
> * **環境変数解決の優先順位とテスト用フック：** [`resolve_from_env`](#resolve_from_env) は `NO_PROXY` / `no_proxy` を先に判定し、対象が `https` なら `HTTPS_PROXY` → `https_proxy` → `ALL_PROXY` → `all_proxy`、`http` なら `HTTP_PROXY` → `http_proxy` → `ALL_PROXY` → `all_proxy` の順に非空（空白のみを除外）の値を解決します。[`resolve_from_env_with`](#resolve_from_env_with) を使えば環境変数を汚染せず決定論的なテストが可能です。
> * **資格情報マスク付き `Debug` 実装：** `Debug` 出力では、URI 内のユーザー情報および内部 `basic_auth` 文字列が `"<REDACTED>"` に置換され、平文の資格情報漏洩を防ぎます。

## 実装トレイト

| トレイト | 挙動の概要 |
| :--- | :--- |
| `Clone`, `PartialEq`, `Eq` | プロキシ URI・認証情報・`no_proxy` ルール一式を複製および等値比較します。 |
| `core::fmt::Debug` | `uri` 内のユーザー情報および `basic_auth` を `"<REDACTED>"` にマスクし、`no_proxy_rules_count` とともに構造体形式で出力します。 |

## メソッド一覧

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `parse` | `WebProxy(string)` | `HttpResult<Self>` | 文字列 URI からプロキシ設定を生成します | [例](../../../examples/System.Net.Http/types/HttpProxy.md#parse) |
| `from_uri` | `WebProxy(Uri)` | `HttpResult<Self>` | 解析済み [`Uri`](../../System/Uri.md) からプロキシ設定を生成します | [例](../../../examples/System.Net.Http/types/HttpProxy.md#from_uri) |
| `with_basic_auth` | `Credentials` | `HttpResult<Self>` | プロキシ Basic 認証資格情報を設定します | [例](../../../examples/System.Net.Http/types/HttpProxy.md#with_basic_auth) |
| `with_no_proxy` | `BypassList` | `Self` | バイパスルール一覧をまとめて追加します | [例](../../../examples/System.Net.Http/types/HttpProxy.md#with_no_proxy) |
| `add_no_proxy_rule` | `BypassArrayList.Add` | `()` | カンマ区切り可能なバイパスルールを追加します | [例](../../../examples/System.Net.Http/types/HttpProxy.md#add_no_proxy_rule) |
| `uri` | `Address` | `&Uri` | プロキシ接続先 URI への参照を取得します | [例](../../../examples/System.Net.Http/types/HttpProxy.md#uri) |
| `should_bypass` | `IsBypassed(Uri)` | `bool` | 指定 URI に対してプロキシをバイパスすべきかを判定します | [例](../../../examples/System.Net.Http/types/HttpProxy.md#should_bypass) |
| `resolve_from_env` | `HttpClient.DefaultProxy` 相当 | `HttpResult<Option<Self>>` | プロセス環境変数から対象 URI 向けプロキシを解決します | [例](../../../examples/System.Net.Http/types/HttpProxy.md#resolve_from_env) |
| `resolve_from_env_with` | 独自拡張 | `HttpResult<Option<Self>>` | 任意の環境変数取得関数を用いて対象 URI 向けプロキシを解決します | [例](../../../examples/System.Net.Http/types/HttpProxy.md#resolve_from_env_with) |

## メソッド詳細

### parse
[コード例を見る](../../../examples/System.Net.Http/types/HttpProxy.md#parse)

```rust
pub fn parse(proxy_uri: &str) -> HttpResult<Self>
```

プロキシ URI 文字列（例: `"http://proxy.local:8080"`, `"http://user:pass@127.0.0.1:8888"`）を解析して `HttpProxy` を生成します。

* **引数：**
  * `proxy_uri: &str` — 解析対象のプロキシ URI 文字列
* **戻り値：** [`HttpResult<HttpProxy>`](./HttpError.md#httpresult)
* **エラー条件：** URI 構文不正時は `HttpError::InvalidUri`、`http://` 以外のスキームには `HttpError::UnsupportedScheme`、資格情報の不正文字（ユーザー名中の `:` や制御文字）には `HttpError::InvalidHeader` を返します。

### from_uri
[コード例を見る](../../../examples/System.Net.Http/types/HttpProxy.md#from_uri)

```rust
pub fn from_uri(uri: Uri) -> HttpResult<Self>
```

解析済みの [`Uri`](../../System/Uri.md) から `HttpProxy` を生成します。`uri.user_info()` に空でないユーザー情報が含まれる場合は自動的にパーセントデコードし、`Proxy-Authorization: Basic ...` ヘッダー値を構築します（`:` を含まない場合はパスワード空文字列として扱います）。

* **引数：**
  * `uri: Uri` — `http://` スキームのプロキシ URI
* **戻り値：** [`HttpResult<HttpProxy>`](./HttpError.md#httpresult)
* **エラー条件：** `!uri.is_http()` の場合は `Err(HttpError::UnsupportedScheme)`、資格情報のデコードまたは検証に失敗した場合は `InvalidUri` / `InvalidHeader` を返します。

### with_basic_auth
[コード例を見る](../../../examples/System.Net.Http/types/HttpProxy.md#with_basic_auth)

```rust
pub fn with_basic_auth(mut self, username: &str, password: &str) -> HttpResult<Self>
```

プロキシ認証用の `Proxy-Authorization: Basic <base64(username:password)>` 資格情報を明示的に設定（または上書き）して自身を返します。

* **引数：**
  * `username: &str` — ユーザー名（`:` や制御文字は使用不可）
  * `password: &str` — パスワード（制御文字は使用不可）
* **戻り値：** [`HttpResult<Self>`](./HttpError.md#httpresult)
* **エラー条件：** `username` に `:` が含まれる場合、または `username` / `password` に制御文字（`0x00..=0x1F`, `0x7F`）が含まれる場合は `Err(HttpError::InvalidHeader)` を返します。

### with_no_proxy
[コード例を見る](../../../examples/System.Net.Http/types/HttpProxy.md#with_no_proxy)

```rust
pub fn with_no_proxy(mut self, rules: &[&str]) -> Self
```

プロキシを経由しないバイパスルール配列（`localhost`, `127.0.0.0/8`, `.internal.example`, `*.example` ではなく `.example` 形式、あるいは全バイパスの `*` 等）を追加して自身を返します。

* **引数：**
  * `rules: &[&str]` — 追加するルール文字列のスライス（各要素内のカンマ区切りにも対応）
* **戻り値：** ルール追加後の `Self`

### add_no_proxy_rule
[コード例を見る](../../../examples/System.Net.Http/types/HttpProxy.md#add_no_proxy_rule)

```rust
pub fn add_no_proxy_rule(&mut self, rule: &str)
```

既存の `HttpProxy` にプロキシバイパスルールを追加します。`rule` はカンマ区切りで複数ルールを一度に渡すことができます。空要素や不正なトークンは無視されます。

* **引数：**
  * `rule: &str` — 単一またはカンマ区切りのバイパスルール（例: `"localhost,127.0.0.1,10.0.0.0/8,.corp.local"`）
* **戻り値：** `()`

### uri
[コード例を見る](../../../examples/System.Net.Http/types/HttpProxy.md#uri)

```rust
pub const fn uri(&self) -> &Uri
```

保持しているプロキシ接続先の [`Uri`](../../System/Uri.md) への不変参照を返します。

* **引数：** なし
* **戻り値：** `&Uri`

### should_bypass
[コード例を見る](../../../examples/System.Net.Http/types/HttpProxy.md#should_bypass)

```rust
pub fn should_bypass(&self, target: &Uri) -> bool
```

接続先のターゲット URI に対して登録済みのバイパスルール（`no_proxy`）が一致し、プロキシを経由せず直接接続すべきかを判定します。

* **引数：**
  * `target: &Uri` — 接続先のターゲット URI
* **戻り値：** いずれかのルールに一致すれば `true`、それ以外は `false`

### resolve_from_env
[コード例を見る](../../../examples/System.Net.Http/types/HttpProxy.md#resolve_from_env)

```rust
pub fn resolve_from_env(target: &Uri) -> HttpResult<Option<Self>>
```

現在のプロセス環境変数（`NO_PROXY` / `no_proxy` および `HTTPS_PROXY` / `https_proxy` / `HTTP_PROXY` / `http_proxy` / `ALL_PROXY` / `all_proxy`）を参照して、対象 URI 向けの `HttpProxy` を解決します。内部で [`resolve_from_env_with`](#resolve_from_env_with) へ `Environment::get_var` を渡して処理します。

* **引数：**
  * `target: &Uri` — リクエスト先のターゲット URI（`http` または `https`）
* **戻り値：** [`HttpResult<Option<HttpProxy>>`](./HttpError.md#httpresult)（未設定または `NO_PROXY` 一致時は `Ok(None)`）
* **エラー条件：** `target` が `http` / `https` 以外の場合は `Err(HttpError::UnsupportedScheme)`、環境変数のプロキシ URI 値が不正な場合は `InvalidUri` / `UnsupportedScheme` / `InvalidHeader` を返します。

### resolve_from_env_with
[コード例を見る](../../../examples/System.Net.Http/types/HttpProxy.md#resolve_from_env_with)

```rust
pub fn resolve_from_env_with<F>(target: &Uri, get_var: F) -> HttpResult<Option<Self>>
where
    F: Fn(&str) -> Option<String>,
```

環境変数取得関数 `get_var` を任意に差し替えて、対象 URI 向けの `HttpProxy` を解決します。`NO_PROXY` / `no_proxy` ルールに一致した場合はプロキシ変数より優先して `Ok(None)` を返します。

* **引数：**
  * `target: &Uri` — リクエスト先のターゲット URI（`http` または `https`）
  * `get_var: F` — 環境変数名（`&str`）を受け取り値（`Option<String>`）を返すクロージャまたは関数
* **戻り値：** [`HttpResult<Option<HttpProxy>>`](./HttpError.md#httpresult)（プロキシ未使用・バイパス時は `Ok(None)`）
* **エラー条件：** `target` が `http` / `https` 以外の場合は `Err(HttpError::UnsupportedScheme)`、解決されたプロキシ文字列の解析に失敗した場合は該当する `HttpError` を返します。
