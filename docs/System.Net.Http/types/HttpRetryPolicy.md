[仕様トップ](../../index.md) > [System.Net.Http](../index.md) > HttpRetryPolicy ｜ [この型のコード例一覧へ](../../../examples/System.Net.Http/types/HttpRetryPolicy.md)

# HttpRetryPolicy

[`HttpClient`](../HttpClient.md) における一時的なネットワーク障害や再試行可能ステータスコード（408 / 429 / 502 / 503 / 504）に対する自動リトライ制御・指数バックオフ設定を表す値型構造体です。`HttpClientBuilder::retry_policy` へ渡して設定します。

* **名前空間：** `dotrs::System::Net::Http`（`dotrs::prelude::*` でも再公開）
* **対応する .NET 11 型：** なし（`dotrs` 独自拡張 — .NET の `Microsoft.Extensions.Http.Resilience` 最小リトライ設定に相当）
* **必要な Cargo Feature：** `net`
* **導出・実装トレイト：** `Clone`, `Copy`, `Debug`, `PartialEq`, `Eq`, `Default`

```rust
#[derive(Clone, Copy, Debug, PartialEq, Eq)]
pub struct HttpRetryPolicy {
    pub max_retries: usize,
    pub initial_backoff: Duration,
    pub max_backoff: Duration,
    pub retry_non_idempotent: bool,
    pub respect_retry_after: bool,
}
```

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点とリトライ動作仕様**
> * **既定値（`Default`）はリトライ無効：** `Default::default()` は [`none()`](#none)（`max_retries: 0`）を返します。標準的なリトライを有効化する場合は [`standard()`](#standard) を指定してください。
> * **対象ステータスコードとエラー：** `408 Request Timeout`、`429 Too Many Requests`、`502 Bad Gateway`、`503 Service Unavailable`、`504 Gateway Timeout` の応答、および [`HttpError::ConnectionClosed`](./HttpError.md) と一過性 I/O エラー（`ConnectionReset`, `ConnectionAborted`, `ConnectionRefused`, `NotConnected`, `BrokenPipe`, `UnexpectedEof`, `TimedOut`）がリトライ対象になります。キャンセルおよびクライアント全体タイムアウト超過時はリトライしません。
> * **HTTP メソッドの冪等性と `StreamContent` 保護：** `GET` / `HEAD` / `OPTIONS` / `TRACE` / `PUT` / `DELETE` は既定でリトライ可能ですが、`POST` / `PATCH` / `CONNECT` は `retry_non_idempotent == true` の場合のみリトライされます。また [`StreamContent`](./StreamContent.md) を含むリクエストは `is_replayable() == true`（`StreamContent::from_factory` 生成）でない限りリトライされません。
> * **`Retry-After` 優先と指数バックオフ・デッドライン制御：** `respect_retry_after == true` 時は `Retry-After` ヘッダー（非負整数秒または RFC 9110 HTTP-date）を優先し、無い場合は `initial_backoff * 2^attempt`（`attempt` は最大 30 で飽和）で待機時間を算出します。いずれの場合も `max_backoff` で上限クランプされ、待機によりクライアント全体タイムアウト（デッドライン）を超える場合は待機せずリトライを打ち切ります。

## フィールド一覧

| フィールド | 型 | `none()` 既定値 | `standard()` 既定値 | 説明 |
| :--- | :--- | :--- | :--- | :--- |
| `max_retries` | `usize` | `0` | `3` | 初回試行を除いた最大リトライ回数 |
| `initial_backoff` | `core::time::Duration` | `200ms` | `200ms` | 指数バックオフの初期待機時間 |
| `max_backoff` | `core::time::Duration` | `5s` | `5s` | バックオフ待機時間（および `Retry-After` クランプ）の上限 |
| `retry_non_idempotent` | `bool` | `false` | `false` | `POST` / `PATCH` / `CONNECT` をリトライ対象に含めるか |
| `respect_retry_after` | `bool` | `true` | `true` | レスポンスの `Retry-After` ヘッダーを待機時間計算に尊重するか |

## 実装トレイト

| トレイト | 挙動の概要 |
| :--- | :--- |
| `Clone`, `Copy`, `PartialEq`, `Eq`, `Debug` | 全フィールドの値コピー・比較・デバッグ出力に対応します。 |
| `Default` | `HttpRetryPolicy::none()` を返します。 |

## メソッド一覧

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `none` | 独自拡張 | `Self` | リトライ無効（`max_retries = 0`）のポリシーを生成します | [例](../../../examples/System.Net.Http/types/HttpRetryPolicy.md#none) |
| `standard` | 独自拡張 | `Self` | 標準的な最小リトライポリシー（最大 3 回、200ms〜5s）を生成します | [例](../../../examples/System.Net.Http/types/HttpRetryPolicy.md#standard) |
| `with_max_retries` | 独自拡張 | `Self` | 最大リトライ回数を設定します | [例](../../../examples/System.Net.Http/types/HttpRetryPolicy.md#with_max_retries) |
| `with_initial_backoff` | 独自拡張 | `Self` | 初期待機時間を設定します | [例](../../../examples/System.Net.Http/types/HttpRetryPolicy.md#with_initial_backoff) |
| `with_max_backoff` | 独自拡張 | `Self` | 最大待機時間上限を設定します | [例](../../../examples/System.Net.Http/types/HttpRetryPolicy.md#with_max_backoff) |
| `with_retry_non_idempotent` | 独自拡張 | `Self` | 非冪等メソッドのリトライ可否を設定します | [例](../../../examples/System.Net.Http/types/HttpRetryPolicy.md#with_retry_non_idempotent) |
| `with_respect_retry_after` | 独自拡張 | `Self` | `Retry-After` ヘッダーの尊重有無を設定します | [例](../../../examples/System.Net.Http/types/HttpRetryPolicy.md#with_respect_retry_after) |

## メソッド詳細

### none
[コード例を見る](../../../examples/System.Net.Http/types/HttpRetryPolicy.md#none)

```rust
pub const fn none() -> Self
```

リトライを行わない既定ポリシー（`max_retries = 0`、`initial_backoff = 200ms`、`max_backoff = 5s`、`retry_non_idempotent = false`、`respect_retry_after = true`）を返します。`Default::default()` と同一です。

* **引数：** なし
* **戻り値：** リトライ無効の `HttpRetryPolicy`

### standard
[コード例を見る](../../../examples/System.Net.Http/types/HttpRetryPolicy.md#standard)

```rust
pub const fn standard() -> Self
```

標準的な最小リトライポリシー（`max_retries = 3`、`initial_backoff = 200ms`、`max_backoff = 5s`、`retry_non_idempotent = false`、`respect_retry_after = true`）を返します。

* **引数：** なし
* **戻り値：** 標準設定の `HttpRetryPolicy`

### with_max_retries
[コード例を見る](../../../examples/System.Net.Http/types/HttpRetryPolicy.md#with_max_retries)

```rust
pub const fn with_max_retries(mut self, max_retries: usize) -> Self
```

最大リトライ回数（初回送信の後に許可する再試行回数）を設定して自身を返します。`0` を設定するとリトライは無効になります。

* **引数：**
  * `max_retries: usize` — 最大リトライ回数
* **戻り値：** 設定更新後の `Self`

### with_initial_backoff
[コード例を見る](../../../examples/System.Net.Http/types/HttpRetryPolicy.md#with_initial_backoff)

```rust
pub const fn with_initial_backoff(mut self, backoff: Duration) -> Self
```

指数バックオフ計算における 1 回目の待機時間（`initial_backoff`）を設定して自身を返します。`Duration::ZERO` を指定すると即時リトライになります。

* **引数：**
  * `backoff: core::time::Duration` — 初期待機時間
* **戻り値：** 設定更新後の `Self`

### with_max_backoff
[コード例を見る](../../../examples/System.Net.Http/types/HttpRetryPolicy.md#with_max_backoff)

```rust
pub const fn with_max_backoff(mut self, backoff: Duration) -> Self
```

指数バックオフおよび `Retry-After` ヘッダー解釈時の待機時間上限（`max_backoff`）を設定して自身を返します。

* **引数：**
  * `backoff: core::time::Duration` — 最大待機時間
* **戻り値：** 設定更新後の `Self`

### with_retry_non_idempotent
[コード例を見る](../../../examples/System.Net.Http/types/HttpRetryPolicy.md#with_retry_non_idempotent)

```rust
pub const fn with_retry_non_idempotent(mut self, retry: bool) -> Self
```

非冪等メソッド（`POST`, `PATCH`, `CONNECT`）のリクエストに対してリトライを許可するかどうかを設定して自身を返します。

* **引数：**
  * `retry: bool` — 非冪等メソッドもリトライ対象に含める場合は `true`
* **戻り値：** 設定更新後の `Self`

### with_respect_retry_after
[コード例を見る](../../../examples/System.Net.Http/types/HttpRetryPolicy.md#with_respect_retry_after)

```rust
pub const fn with_respect_retry_after(mut self, respect: bool) -> Self
```

サーバーが返した `Retry-After` レスポンスヘッダー（秒数または HTTP-date）を待機時間として採用するかどうかを設定して自身を返します。`false` の場合は常に指数バックオフを使用します。

* **引数：**
  * `respect: bool` — `Retry-After` を尊重する場合は `true`
* **戻り値：** 設定更新後の `Self`
