[仕様トップ](../../index.md) > [System.Net.Security](../index.md) > TlsServerConfig ｜ [この型のコード例一覧へ](../../../examples/System.Net.Security/types/TlsServerConfig.md)

# TlsServerConfig

TLS サーバー待受（[`TlsStream::accept`](../TlsStream.md#accept) / [`TlsStream::accept_async`](../TlsStream.md#accept_async)）時に使用する、サーバー証明書・プロトコルバージョン・クライアント証明書要求ポリシー（mTLS）・クライアント CA ストア・ALPN 優先一覧を構築するための設定型です。

* **名前空間：** `dotrs::System::Net::Security`（`dotrs::prelude::TlsServerConfig` でも再公開）
* **対応する .NET 11 型：** `System.Net.Security.SslServerAuthenticationOptions`
* **必要な Cargo Feature：** `tls`（`net` を含む）
* **導出トレイト：** `Clone`, `Debug`

```rust
#[derive(Clone, Debug)]
pub struct TlsServerConfig { /* 内部フィールド非公開 */ }
```

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点**
> * **サーバー証明書の構築時必須化：** `Default` を実装せず、[`from_certificate`](#from_certificate)・[`from_pem`](#from_pem)・[`from_pfx`](#from_pfx)・[`self_signed`](#self_signed) のいずれかで必ずサーバー証明書を指定して生成する設計です。
> * **シンプルな mTLS 構成：** [`with_client_auth`](#with_client_auth)（[`ClientAuthPolicy`](./ClientAuthPolicy.md)）と [`add_client_ca_pem`](#add_client_ca_pem) の組み合わせだけで、クライアント証明書の要求有無・検証用 CA ストアを簡潔に設定できます。
> * **ALPN サーバー優先交渉：** [`with_alpn_protocols`](#with_alpn_protocols) に渡したリストの順序に従ってサーバー主導でプロトコルを選択します。

## メソッド一覧

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `from_certificate` | `ServerCertificate` 設定済み構築 | `Self` | 既存の [`TlsCertificate`](../TlsCertificate.md) からサーバー設定を生成します | [例](../../../examples/System.Net.Security/types/TlsServerConfig.md#from_certificate) |
| `from_pem` | `CreateFromPem` + オプション構築 | [`IoResult<Self>`](../../System.IO/types/IoError.md) | PEM 形式の証明書チェーンと秘密鍵から生成します | [例](../../../examples/System.Net.Security/types/TlsServerConfig.md#from_pem) |
| `from_pfx` | `LoadPkcs12` + オプション構築 | [`IoResult<Self>`](../../System.IO/types/IoError.md) | PFX (PKCS#12) バイト列とパスワードから生成します | [例](../../../examples/System.Net.Security/types/TlsServerConfig.md#from_pfx) |
| `self_signed` | 自己署名証明書生成＋設定構築 | [`IoResult<Self>`](../../System.IO/types/IoError.md) | X.500 サブジェクト名から自己署名サーバー設定を生成します | [例](../../../examples/System.Net.Security/types/TlsServerConfig.md#self_signed) |
| `with_protocols` | `EnabledSslProtocols` | `Self` | 受け入れる TLS プロトコルバージョンを指定します（`const fn`） | [例](../../../examples/System.Net.Security/types/TlsServerConfig.md#with_protocols) |
| `with_client_auth` | `ClientCertificateRequired` | `Self` | クライアント証明書の要求・検証ポリシーを設定します（`const fn`） | [例](../../../examples/System.Net.Security/types/TlsServerConfig.md#with_client_auth) |
| `add_client_ca_pem` | カスタムクライアント信頼ストア相当 | [`IoResult<Self>`](../../System.IO/types/IoError.md) | mTLS でクライアント証明書を検証する信頼ルート CA を追加します | [例](../../../examples/System.Net.Security/types/TlsServerConfig.md#add_client_ca_pem) |
| `with_alpn_protocols` | `ApplicationProtocols` | [`IoResult<Self>`](../../System.IO/types/IoError.md) | ALPN 交渉で受け入れるプロトコル一覧（優先順）を設定します | [例](../../../examples/System.Net.Security/types/TlsServerConfig.md#with_alpn_protocols) |

## メソッド詳細

### from_certificate
[コード例を見る](../../../examples/System.Net.Security/types/TlsServerConfig.md#from_certificate)

```rust
pub fn from_certificate(certificate: TlsCertificate) -> Self
```

読み込み済みの [`TlsCertificate`](../TlsCertificate.md) を用いて、既定ポリシー（プロトコル [`SslProtocols::SystemDefault`](./SslProtocols.md)、クライアント認証 [`ClientAuthPolicy::None`](./ClientAuthPolicy.md)、クライアント CA なし、ALPN なし）の `TlsServerConfig` を生成します。

* **引数：**
  * `certificate: TlsCertificate` — サーバーの公開証明書チェーン＋秘密鍵バンドル
* **戻り値：** `TlsServerConfig`

### from_pem
[コード例を見る](../../../examples/System.Net.Security/types/TlsServerConfig.md#from_pem)

```rust
pub fn from_pem(cert_chain_pem: &str, private_key_pem: &str) -> IoResult<Self>
```

[`TlsCertificate::from_pem`](../TlsCertificate.md#from_pem) で証明書を読み込み、そのまま `TlsServerConfig` を生成するショートカットです。

* **引数：**
  * `cert_chain_pem: &str` — PEM 形式の証明書チェーン
  * `private_key_pem: &str` — 非暗号化 PEM 形式の秘密鍵（PKCS#8 / SEC1 / PKCS#1）
* **戻り値：** [`IoResult<TlsServerConfig>`](../../System.IO/types/IoError.md)
* **エラー条件：** 証明書または秘密鍵の解析・ペア一致検証に失敗した場合に [`IoError`](../../System.IO/types/IoError.md) を返します

### from_pfx
[コード例を見る](../../../examples/System.Net.Security/types/TlsServerConfig.md#from_pfx)

```rust
pub fn from_pfx(pfx_bytes: &[u8], password: &str) -> IoResult<Self>
```

[`TlsCertificate::from_pfx`](../TlsCertificate.md#from_pfx) で PFX (PKCS#12) バイト列を読み込み、そのまま `TlsServerConfig` を生成するショートカットです。

* **引数：**
  * `pfx_bytes: &[u8]` — PKCS#12 形式のバイト列
  * `password: &str` — 復号パスワード
* **戻り値：** [`IoResult<TlsServerConfig>`](../../System.IO/types/IoError.md)
* **エラー条件：** PFX データの破損やパスワード不一致等で [`IoError`](../../System.IO/types/IoError.md) を返します

### self_signed
[コード例を見る](../../../examples/System.Net.Security/types/TlsServerConfig.md#self_signed)

```rust
pub fn self_signed(subject_x500: &str) -> IoResult<Self>
```

[`TlsCertificate::create_self_signed`](../TlsCertificate.md#create_self_signed) でエフェメラル自己署名証明書を生成し、`TlsServerConfig` を構築するショートカットです。

* **引数：**
  * `subject_x500: &str` — X.500 サブジェクト名（例：`"CN=localhost"`）
* **戻り値：** [`IoResult<TlsServerConfig>`](../../System.IO/types/IoError.md)
* **エラー条件：** サブジェクト名が不正または OS の自己署名証明書生成に失敗した場合に [`IoError`](../../System.IO/types/IoError.md) を返します

### with_protocols
[コード例を見る](../../../examples/System.Net.Security/types/TlsServerConfig.md#with_protocols)

```rust
pub const fn with_protocols(mut self, protocols: SslProtocols) -> Self
```

サーバーが受け入れる TLS プロトコルバージョン（[`SslProtocols`](./SslProtocols.md)）を指定します。

* **引数：**
  * `protocols: SslProtocols` — 許可する TLS バージョン
* **戻り値：** 更新された `TlsServerConfig`

### with_client_auth
[コード例を見る](../../../examples/System.Net.Security/types/TlsServerConfig.md#with_client_auth)

```rust
pub const fn with_client_auth(mut self, policy: ClientAuthPolicy) -> Self
```

mTLS におけるクライアント証明書の要求・検証ポリシー（[`ClientAuthPolicy`](./ClientAuthPolicy.md)）を設定します。

* **引数：**
  * `policy: ClientAuthPolicy` — `None`（要求しない）、`Optional`（任意検証）、または `Required`（必須検証）
* **戻り値：** 更新された `TlsServerConfig`

### add_client_ca_pem
[コード例を見る](../../../examples/System.Net.Security/types/TlsServerConfig.md#add_client_ca_pem)

```rust
pub fn add_client_ca_pem(mut self, ca_cert_pem: &str) -> IoResult<Self>
```

mTLS 時にクライアント証明書を検証するための信頼ルート CA 証明書（または自己署名クライアント証明書）を PEM 文字列から追加します。複数回呼び出して複数の CA を登録できます。

* **引数：**
  * `ca_cert_pem: &str` — `-----BEGIN CERTIFICATE-----` ブロックを含む PEM 文字列
* **戻り値：** [`IoResult<TlsServerConfig>`](../../System.IO/types/IoError.md)
* **エラー条件：** PEM の構文が不正、空、またはルートストアへの追加に失敗した場合に [`IoError`](../../System.IO/types/IoError.md) を返します

### with_alpn_protocols
[コード例を見る](../../../examples/System.Net.Security/types/TlsServerConfig.md#with_alpn_protocols)

```rust
pub fn with_alpn_protocols(mut self, protocols: &[&str]) -> IoResult<Self>
```

サーバーが ALPN 交渉で受け入れるプロトコル一覧を優先順に設定します（例：`&["h2", "http/1.1"]`）。クライアントと共通するプロトコルがある場合、サーバー側のリスト先頭に近いプロトコルが選択されます。

* **引数：**
  * `protocols: &[&str]` — 受け入れる ALPN プロトコル識別子スライス（各要素は 1〜255 バイト）
* **戻り値：** [`IoResult<TlsServerConfig>`](../../System.IO/types/IoError.md)
* **エラー条件：** 空文字列や 256 バイト以上の識別子、またはワイヤ長 `u16::MAX` 超過時は [`IoErrorKind::InvalidInput`](../../System.IO/types/IoError.md) を返します
