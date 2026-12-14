[仕様トップ](../../index.md) > [System.Net.Http](../index.md) > HttpVersion ｜ [この型のコード例一覧へ](../../../examples/System.Net.Http/types/HttpVersion.md)

# HttpVersion

HTTP プロトコルのバージョン（`major.minor`）を表す値型構造体です。[`HttpRequestMessage`](../HttpRequestMessage.md)、[`HttpResponseMessage`](../HttpResponseMessage.md)、[`HttpResponseStream`](./HttpResponseStream.md)、[`HttpRequestHead`](./Http1Framing.md#httprequesthead)、および [`HttpResponseHead`](./Http1Framing.md#httpresponsehead) で使用されます。

* **名前空間：** `dotrs::System::Net::Http`（`dotrs::prelude::*` でも再公開）
* **対応する .NET 11 型：** `System.Net.HttpVersion`
* **必要な Cargo Feature：** `net`
* **導出・実装トレイト：** `Clone`, `Copy`, `Debug`, `PartialEq`, `Eq`, `PartialOrd`, `Ord`, `Hash`, `Default`, `core::fmt::Display`

```rust
#[derive(Clone, Copy, Debug, PartialEq, Eq, PartialOrd, Ord, Hash)]
pub struct HttpVersion {
    pub major: u8,
    pub minor: u8,
}
```

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点**
> * **静的クラスではなく `u8` 2 フィールドの値型構造体：** .NET の `System.Net.HttpVersion` は `System.Version` 型の静的プロパティ群を提供する静的クラスですが、`dotrs` では `major: u8` と `minor: u8` を直接公開する軽量な `Copy` 構造体として設計しています。
> * **HTTP/1.0・HTTP/1.1 向け定数と `Default`：** 現行の HTTP トランスポートは HTTP/1.x に対応しており、定数として `HttpVersion::HTTP_10` と `HttpVersion::HTTP_11` を提供しています。`Default::default()` は `HttpVersion::HTTP_11` を返します。
> * **`Display` フォーマット：** `HTTP/{major}.{minor}`（例: `"HTTP/1.1"`, `"HTTP/1.0"`）の形式で HTTP リクエスト行・ステータス行にそのまま出力可能な文字列を生成します。

## フィールド一覧

| フィールド | 型 | 説明 |
| :--- | :--- | :--- |
| `major` | `u8` | メジャーバージョン番号（例: HTTP/1.1 の場合は `1`） |
| `minor` | `u8` | マイナーバージョン番号（例: HTTP/1.1 の場合は `1`） |

## 定数一覧

| 定数 | 型 | 値 / 説明 |
| :--- | :--- | :--- |
| `HttpVersion::HTTP_10` | `HttpVersion` | `HttpVersion { major: 1, minor: 0 }`（HTTP/1.0） |
| `HttpVersion::HTTP_11` | `HttpVersion` | `HttpVersion { major: 1, minor: 1 }`（HTTP/1.1、`Default` の既定値） |

## 実装トレイト

| トレイト | 挙動の概要 |
| :--- | :--- |
| `Clone`, `Copy`, `PartialEq`, `Eq`, `PartialOrd`, `Ord`, `Hash`, `Debug` | `(major, minor)` の辞書順での比較・コピー・ハッシュ化・デバッグ出力を行います。 |
| `Default` | `HttpVersion::HTTP_11` を返します。 |
| `core::fmt::Display` | `"HTTP/{major}.{minor}"` 形式で出力します。 |

## メソッド一覧

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `new` | `Version(int, int)` 相当 | `Self` | メジャー・マイナー番号を指定して `HttpVersion` を生成します | [例](../../../examples/System.Net.Http/types/HttpVersion.md#new) |

## メソッド詳細

### new
[コード例を見る](../../../examples/System.Net.Http/types/HttpVersion.md#new)

```rust
pub const fn new(major: u8, minor: u8) -> Self
```

任意のメジャー番号およびマイナー番号を指定して `HttpVersion` を構築します。

* **引数：**
  * `major: u8` — メジャーバージョン番号
  * `minor: u8` — マイナーバージョン番号
* **戻り値：** `HttpVersion { major, minor }`
