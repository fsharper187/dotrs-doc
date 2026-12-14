[仕様トップ](../../index.md) > [System.Net.Security](../index.md) > TlsClientConfig ｜ [この型のコード例一覧へ](../../../examples/System.Net.Security/types/TlsClientConfig.md)

# TlsClientConfig

TLS クライアント接続時の検証ポリシー・プロトコルバージョン・クライアント証明書（mTLS）・カスタムルート CA・ALPN プロトコル一覧を構築するための設定ビルダー型です。

* **名前空間：** `dotrs::System::Net::Security`（`dotrs::prelude::TlsClientConfig` でも再公開）
* **対応する .NET 11 型：** `System.Net.Security.SslClientAuthenticationOptions`
* **必要な Cargo Feature：** `tls`（`net` を含む）
* **導出・実装トレイト：** `Clone`, `Debug`, `Default`（[`TlsClientConfig::new()`](#new) を呼び出します）

```rust
#[derive(Clone, Debug)]
pub struct TlsClientConfig { /* 内部フィールド非公開 */ }
```

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点**
> * **値チェーンビルダー API：** .NET の `SslClientAuthenticationOptions` はミュータブルなプロパティを設定しますが、`dotrs` の `TlsClientConfig` は `self` を受け取り更新後の `Self` を返すメソッドチェーン方式を採用しています。[`new`](#new)・[`danger_accept_invalid_certs`](#danger_accept_invalid_certs)・[`with_protocols`](#with_protocols) は `const fn` として利用できます。
> * **既定で安全な証明書検証を有効化：** `new()` / `default()` は OS 標準ルート証明書ストア検証と SNI ホスト名検証を有効にし、`SslProtocols::SystemDefault` を使用します。
> * **カスタムルート CA の Copy-on-Write 共有：** [`add_root_certificate_pem`](#add_root_certificate_pem) は内部で共有ルートストアを保持しており、`Clone` 後のインスタンスへ別ルートを追加しても元の設定を破壊しません。
> * **ALPN ワイヤ形式の事前検証：** [`with_alpn_protocols`](#with_alpn_protocols) は設定時点で RFC 7301 形式のバイト長検証（各識別子 `1..=255` バイト、合計 `u16::MAX` バイト以内）を行い、不正な入力に対して即座に [`IoErrorKind::InvalidInput`](../../System.IO/types/IoError.md) を返します。

## メソッド一覧

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `new` | `new SslClientAuthenticationOptions()` | `Self` | 標準の安全な既定設定を生成します（`const fn`） | [例](../../../examples/System.Net.Security/types/TlsClientConfig.md#new) |
| `danger_accept_invalid_certs` | `RemoteCertificateValidationCallback` で許可相当 | `Self` | サーバー証明書検証の無効化／有効化を切り替えます（`const fn`） | [例](../../../examples/System.Net.Security/types/TlsClientConfig.md#danger_accept_invalid_certs) |
| `with_protocols` | `EnabledSslProtocols` | `Self` | 許可する TLS プロトコルバージョンを指定します（`const fn`） | [例](../../../examples/System.Net.Security/types/TlsClientConfig.md#with_protocols) |
| `with_client_certificate` | `ClientCertificates` | `Self` | mTLS 接続時にサーバーへ提示するクライアント証明書を設定します | [例](../../../examples/System.Net.Security/types/TlsClientConfig.md#with_client_certificate) |
| `add_root_certificate_pem` | `CertificateChainPolicy.CustomTrustStore` 相当 | [`IoResult<Self>`](../../System.IO/types/IoError.md) | PEM 形式のカスタム信頼ルート CA 証明書を追加します | [例](../../../examples/System.Net.Security/types/TlsClientConfig.md#add_root_certificate_pem) |
| `with_alpn_protocols` | `ApplicationProtocols` | [`IoResult<Self>`](../../System.IO/types/IoError.md) | ALPN で提示するアプリケーションプロトコル一覧を設定します | [例](../../../examples/System.Net.Security/types/TlsClientConfig.md#with_alpn_protocols) |

## メソッド詳細

### new
[コード例を見る](../../../examples/System.Net.Security/types/TlsClientConfig.md#new)

```rust
pub const fn new() -> Self
```

標準の安全な設定（サーバー証明書・SNI ホスト名検証有効、プロトコル [`SslProtocols::SystemDefault`](./SslProtocols.md)、クライアント証明書なし、カスタムルート CA なし、ALPN なし）で `TlsClientConfig` を生成します。

* **引数：** なし
* **戻り値：** `TlsClientConfig`

### danger_accept_invalid_certs
[コード例を見る](../../../examples/System.Net.Security/types/TlsClientConfig.md#danger_accept_invalid_certs)

```rust
pub const fn danger_accept_invalid_certs(mut self, accept: bool) -> Self
```

サーバー証明書の信頼性およびホスト名検証をスキップするかどうかを設定します。`accept` に `true` を渡すと検証を無効化します（ローカルテストや一時的な自己署名証明書検証スキップ用途向けであり、本番通信では [`add_root_certificate_pem`](#add_root_certificate_pem) の使用を推奨します）。

* **引数：**
  * `accept: bool` — `true` で不正・未信頼証明書を許可、`false` で検証を再有効化
* **戻り値：** 更新された `TlsClientConfig`

### with_protocols
[コード例を見る](../../../examples/System.Net.Security/types/TlsClientConfig.md#with_protocols)

```rust
pub const fn with_protocols(mut self, protocols: SslProtocols) -> Self
```

クライアントハンドシェイクで使用を許可する TLS プロトコルバージョン（[`SslProtocols`](./SslProtocols.md)）を指定します。

* **引数：**
  * `protocols: SslProtocols` — 許可する TLS バージョン
* **戻り値：** 更新された `TlsClientConfig`

### with_client_certificate
[コード例を見る](../../../examples/System.Net.Security/types/TlsClientConfig.md#with_client_certificate)

```rust
pub fn with_client_certificate(mut self, cert: TlsCertificate) -> Self
```

相互 TLS（mTLS）接続において、サーバーからクライアント証明書を要求された際に提示する [`TlsCertificate`](../TlsCertificate.md) を設定します。

* **引数：**
  * `cert: TlsCertificate` — クライアント証明書＋秘密鍵バンドル
* **戻り値：** 更新された `TlsClientConfig`

### add_root_certificate_pem
[コード例を見る](../../../examples/System.Net.Security/types/TlsClientConfig.md#add_root_certificate_pem)

```rust
pub fn add_root_certificate_pem(mut self, cert_pem: &str) -> IoResult<Self>
```

OS 標準のルート証明書ストアに加えて信頼対象とするカスタムルート CA 証明書（または自己署名サーバー証明書）を PEM 文字列から追加します。複数回呼び出して複数の CA 証明書を蓄積できます。

* **引数：**
  * `cert_pem: &str` — `-----BEGIN CERTIFICATE-----` ブロックを含む PEM 文字列
* **戻り値：** [`IoResult<TlsClientConfig>`](../../System.IO/types/IoError.md)
* **エラー条件：** PEM の構文が不正、空、または OS ルートストアへの登録に失敗した場合に [`IoError`](../../System.IO/types/IoError.md) を返します

### with_alpn_protocols
[コード例を見る](../../../examples/System.Net.Security/types/TlsClientConfig.md#with_alpn_protocols)

```rust
pub fn with_alpn_protocols(mut self, protocols: &[&str]) -> IoResult<Self>
```

TLS ClientHello の ALPN 拡張でサーバーへ提示するアプリケーションプロトコル一覧（例：`&["h2", "http/1.1"]`）を設定します。上書き呼び出し時は直前の ALPN 設定を置き換えます。

* **引数：**
  * `protocols: &[&str]` — 提示する ALPN プロトコル識別子スライス（各要素は 1〜255 バイト）
* **戻り値：** [`IoResult<TlsClientConfig>`](../../System.IO/types/IoError.md)
* **エラー条件：**
  * 空文字列 `""` または 256 バイト以上のプロトコル名を含む場合：[`IoErrorKind::InvalidInput`](../../System.IO/types/IoError.md)
  * ワイヤ表現（各要素 `1 + len` バイト）の合計長が `u16::MAX`（65535 バイト）を超える場合：[`IoErrorKind::InvalidInput`](../../System.IO/types/IoError.md)
