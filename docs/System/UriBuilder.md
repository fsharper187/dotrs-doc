[仕様トップ](../index.md) > [System](./index.md) > UriBuilder ｜ [このクラスのコード例一覧へ](../../examples/System/UriBuilder.md)

# UriBuilder

既存の [`Uri`](./Uri.md) の部分変更や、安全なパスセグメント結合・クエリパラメータ組み立てを行うビルダー構造体です。メソッドチェーンによる設定変更の後、[`build`](#build) によって検証・正規化済みの `Uri` を生成します。

* **名前空間：** `dotrs::System`（`dotrs::prelude` にも再公開）
* **対応する .NET 11 型：** `System.UriBuilder`
* **必要な Cargo Feature：** `net`

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点**
> * **Fluent ビルダーと最終検証：** 各セッタメソッドは `&mut Self` を返すチェーン構文を採用し、最終的な構文検証・正規化（および IPv6 リテラルの `[` `]` 自動補完）を [`build`](#build) で一括実施して `Result<Uri, UriError>` を返します。
> * **既定値（`new` / `Default`）：** スキーム `"http"`、ホスト `"localhost"`、パス `"/"`、ユーザー情報・ポート・クエリ・フラグメントは `None` で初期化されます。
> * **安全なパス・クエリ組み立て：** [`append_path_segment`](#append_path_segment) はスラッシュ重複を防ぎつつセグメントを自動パーセントエンコードします。[`add_query_param`](#add_query_param) / [`set_query_param`](#set_query_param) / [`query_params`](#query_params) は [`QueryParams`](./types/QueryParams.md) と連携して安全なパーセントエンコード済みクエリを構築します。

## 実装トレイト

| トレイト | 挙動の概要 |
| :--- | :--- |
| `Default` | `http://localhost/`（`port = None`, `user_info = None`, `query = None`, `fragment = None`）で初期化します。 |
| `Clone`, `Debug` | 複製およびデバッグ出力に対応します。 |
| `PartialEq`, `Eq` | 保持する全コンポーネントの一致で比較します。 |

## メソッド一覧

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `new` | `UriBuilder()` | `UriBuilder` | 既定値（`http://localhost/`）でビルダーを生成 | [例](../../examples/System/UriBuilder.md#new) |
| `from_uri` | `UriBuilder(Uri)` | `UriBuilder` | 既存 `Uri` の各要素を複製してビルダーを生成 | [例](../../examples/System/UriBuilder.md#from_uri) |
| `parse` | `UriBuilder(string)` | `Result<UriBuilder, UriError>` | 文字列 URI を解析してビルダーを生成 | [例](../../examples/System/UriBuilder.md#parse) |
| `scheme` | `Scheme` (set) | `&mut UriBuilder` | スキームを設定 | [例](../../examples/System/UriBuilder.md#scheme) |
| `user_info` | `UserName` / `Password` (set) | `&mut UriBuilder` | ユーザー情報（`user:pass` 等）を設定または解除 | [例](../../examples/System/UriBuilder.md#user_info) |
| `host` | `Host` (set) | `&mut UriBuilder` | ホスト名または IP アドレスを設定 | [例](../../examples/System/UriBuilder.md#host) |
| `port` | `Port` (set) | `&mut UriBuilder` | ポート番号を設定または解除 | [例](../../examples/System/UriBuilder.md#port) |
| `path` | `Path` (set) | `&mut UriBuilder` | パス文字列全体を設定（先頭 `'/'` を自動補完） | [例](../../examples/System/UriBuilder.md#path) |
| `clear_path_segments` | なし（dotrs 独自拡張） | `&mut UriBuilder` | パスをルート `"/"` にリセット | [例](../../examples/System/UriBuilder.md#clear_path_segments) |
| `append_path_segment` | なし（dotrs 独自拡張） | `&mut UriBuilder` | パス末尾へ 1 セグメントを自動エンコードして追加 | [例](../../examples/System/UriBuilder.md#append_path_segment) |
| `raw_query` | `Query` (set) | `&mut UriBuilder` | 生のクエリ文字列を設定または解除（先頭 `'?'` は任意） | [例](../../examples/System/UriBuilder.md#raw_query) |
| `query_params` | なし（dotrs 独自拡張） | `&mut UriBuilder` | `QueryParams` の内容でクエリ全体を設定 | [例](../../examples/System/UriBuilder.md#query_params) |
| `add_query_param` | なし（dotrs 独自拡張） | `&mut UriBuilder` | クエリ末尾へ `(key, value)` をエンコードして追記 | [例](../../examples/System/UriBuilder.md#add_query_param) |
| `set_query_param` | なし（dotrs 独自拡張） | `&mut UriBuilder` | 指定キーのクエリパラメータを上書き（不在時は追加） | [例](../../examples/System/UriBuilder.md#set_query_param) |
| `clear_query` | なし（dotrs 独自拡張） | `&mut UriBuilder` | クエリを解除（`None` 化） | [例](../../examples/System/UriBuilder.md#clear_query) |
| `fragment` | `Fragment` (set) | `&mut UriBuilder` | フラグメントを設定または解除（先頭 `'#'` は任意） | [例](../../examples/System/UriBuilder.md#fragment) |
| `build` | `Uri` (get) | `Result<Uri, UriError>` | 現在の設定から検証・正規化済み `Uri` を構築 | [例](../../examples/System/UriBuilder.md#build) |

## メソッド詳細

### new
[コード例を見る](../../examples/System/UriBuilder.md#new)

```rust
pub fn new() -> Self
```

既定値（`scheme = "http"`, `host = "localhost"`, `path = "/"`、その他は `None`）で新しい `UriBuilder` を生成します。

* **引数：** なし
* **戻り値：** 新しい `UriBuilder`

### from_uri
[コード例を見る](../../examples/System/UriBuilder.md#from_uri)

```rust
pub fn from_uri(uri: &Uri) -> Self
```

既存の [`Uri`](./Uri.md) の全コンポーネント（`scheme`, `user_info`, `host`, `port`, `path`, `query`, `fragment`）を複製して `UriBuilder` を生成します。

* **引数：** `uri`（元となる [`Uri`](./Uri.md) の参照）
* **戻り値：** 複製された設定を持つ `UriBuilder`

### parse
[コード例を見る](../../examples/System/UriBuilder.md#parse)

```rust
pub fn parse(uri: &str) -> Result<Self, UriError>
```

絶対 URI 文字列を [`Uri::parse`](./Uri.md#parse) で解析し、その結果から `UriBuilder` を生成します。

* **引数：** `uri`（絶対 URI 文字列）
* **戻り値：** 解析成功時は `Ok(UriBuilder)`、失敗時は `Err(UriError)`
* **エラー条件：** [`Uri::parse`](./Uri.md#parse) と同一の [`UriError`](./types/UriError.md) を返します。

### scheme
[コード例を見る](../../examples/System/UriBuilder.md#scheme)

```rust
pub fn scheme(&mut self, scheme: &str) -> &mut Self
```

スキーム名（例：`"https"`, `"wss"`, `"file"`）を設定します。大文字小文字の正規化および妥当性検証は [`build`](#build) 時に実施されます。

* **引数：** `scheme`（スキーム名スライス）
* **戻り値：** メソッドチェーン用の `&mut Self`

### user_info
[コード例を見る](../../examples/System/UriBuilder.md#user_info)

```rust
pub fn user_info(&mut self, user_info: Option<&str>) -> &mut Self
```

ユーザー情報（`user` や `user:pass`）を設定または解除（`None`）します。

* **引数：** `user_info`（設定時は `Some(&str)`、削除時は `None`）
* **戻り値：** メソッドチェーン用の `&mut Self`

### host
[コード例を見る](../../examples/System/UriBuilder.md#host)

```rust
pub fn host(&mut self, host: &str) -> &mut Self
```

ホスト名、IPv4 アドレス、または IPv6 アドレスを設定します。ブラケットなしの IPv6 文字列（例：`"2001:db8::1"`）を渡した場合でも、[`build`](#build) 時に自動的に `[` `]` が補完されます。

* **引数：** `host`（ホスト名または IP アドレス文字列）
* **戻り値：** メソッドチェーン用の `&mut Self`

### port
[コード例を見る](../../examples/System/UriBuilder.md#port)

```rust
pub fn port(&mut self, port: Option<u16>) -> &mut Self
```

ポート番号を設定または解除（`None`）します。

* **引数：** `port`（明示ポート時は `Some(u16)`、スキーム既定値へ戻す場合は `None`）
* **戻り値：** メソッドチェーン用の `&mut Self`

### path
[コード例を見る](../../examples/System/UriBuilder.md#path)

```rust
pub fn path(&mut self, path: &str) -> &mut Self
```

パス文字列全体を上書き設定します。空文字列の場合は `"/"` が設定され、先頭に `'/'` がない場合は自動的に先頭へ `'/'` が補完されます。

* **引数：** `path`（新しいパス文字列）
* **戻り値：** メソッドチェーン用の `&mut Self`

### clear_path_segments
[コード例を見る](../../examples/System/UriBuilder.md#clear_path_segments)

```rust
pub fn clear_path_segments(&mut self) -> &mut Self
```

現在のパスをルート `"/"` にリセットします。

* **引数：** なし（`&mut self`）
* **戻り値：** メソッドチェーン用の `&mut Self`

### append_path_segment
[コード例を見る](../../examples/System/UriBuilder.md#append_path_segment)

```rust
pub fn append_path_segment(&mut self, segment: &str) -> &mut Self
```

パスの末尾へ 1 セグメントを追加します。現在のパス末尾に `'/'` がない場合は `'/'` を挟んでスラッシュ重複を防ぎ、`segment` 自体は [`Uri::encode_component`](./Uri.md#encode_component) で安全にパーセントエンコードされます（`segment` 内の `'/'` も `%2F` になります）。

* **引数：** `segment`（追加する未エンコードのパスセグメント）
* **戻り値：** メソッドチェーン用の `&mut Self`
* **境界挙動：** `segment` が空文字列の場合は何も追加せず `&mut self` を返します。

### raw_query
[コード例を見る](../../examples/System/UriBuilder.md#raw_query)

```rust
pub fn raw_query(&mut self, query: Option<&str>) -> &mut Self
```

エンコード済みの生クエリ文字列を設定または解除します。先頭に `'?'` が付いている場合は自動的に除去されます。

* **引数：** `query`（設定時は `Some(&str)`、解除時は `None`）
* **戻り値：** メソッドチェーン用の `&mut Self`

### query_params
[コード例を見る](../../examples/System/UriBuilder.md#query_params)

```rust
pub fn query_params(&mut self, params: &QueryParams) -> &mut Self
```

[`QueryParams`](./types/QueryParams.md) の全エントリをエンコードしてクエリ文字列として設定します。`params.is_empty()` が `true` の場合はクエリを `None` に設定します。

* **引数：** `params`（[`QueryParams`](./types/QueryParams.md) への参照）
* **戻り値：** メソッドチェーン用の `&mut Self`

### add_query_param
[コード例を見る](../../examples/System/UriBuilder.md#add_query_param)

```rust
pub fn add_query_param(&mut self, key: &str, value: &str) -> &mut Self
```

既存クエリの末尾へ `(key, value)` ペアを [`Uri::encode_component`](./Uri.md#encode_component) でパーセントエンコードして追加します。同名の既存キーは維持されます。

* **引数：** `key`（パラメータキー）、`value`（パラメータ値）
* **戻り値：** メソッドチェーン用の `&mut Self`

### set_query_param
[コード例を見る](../../examples/System/UriBuilder.md#set_query_param)

```rust
pub fn set_query_param(&mut self, key: &str, value: &str) -> &mut Self
```

指定キーに一致するクエリパラメータの値を上書きし、同名の重複キーが存在する場合は取り除きます。指定キーが存在しない場合は末尾へ新規追加します。

* **引数：** `key`（パラメータキー）、`value`（新しいパラメータ値）
* **戻り値：** メソッドチェーン用の `&mut Self`

### clear_query
[コード例を見る](../../examples/System/UriBuilder.md#clear_query)

```rust
pub fn clear_query(&mut self) -> &mut Self
```

クエリを解除（`None` に設定）します。

* **引数：** なし（`&mut self`）
* **戻り値：** メソッドチェーン用の `&mut Self`

### fragment
[コード例を見る](../../examples/System/UriBuilder.md#fragment)

```rust
pub fn fragment(&mut self, fragment: Option<&str>) -> &mut Self
```

フラグメントを設定または解除（`None`）します。先頭に `'#'` が付いている場合は自動的に除去されます。

* **引数：** `fragment`（設定時は `Some(&str)`、解除時は `None`）
* **戻り値：** メソッドチェーン用の `&mut Self`

### build
[コード例を見る](../../examples/System/UriBuilder.md#build)

```rust
pub fn build(&self) -> Result<Uri, UriError>
```

現在のビルダー設定を検証・正規化し、[`Uri`](./Uri.md) インスタンスを構築します。

* **引数：** なし（`&self`）
* **戻り値：** 構築された `Ok(Uri)`、または `Err(UriError)`
* **エラー条件：**
  * スキームが空の場合：`UriError::MissingScheme`
  * スキーム形式が不正な場合：`UriError::InvalidScheme`
  * `user_info` に制御文字・空白・`'/'`・`'?'`・`'#'` が含まれる場合：`UriError::InvalidCharacter`
  * `host` に `'/'`・`'?'`・`'#'`・`'@'` が含まれる場合、または IPv6 構文が不正な場合：`UriError::InvalidHost`
  * `path` に `'?'`・`'#'` が含まれる場合、または `query` に `'#'` が含まれる場合：`UriError::InvalidCharacter`
  * その他、`Uri::parse` 相当の検査で不備が検出された場合：該当する [`UriError`](./types/UriError.md)
