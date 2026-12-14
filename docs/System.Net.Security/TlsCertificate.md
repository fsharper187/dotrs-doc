[仕様トップ](../index.md) > [System.Net.Security](./index.md) > TlsCertificate ｜ [このクラスのコード例一覧へ](../../examples/System.Net.Security/TlsCertificate.md)

# TlsCertificate

TLS サーバー待受（[`TlsServerConfig`](./types/TlsServerConfig.md)）や mTLS クライアント認証（[`TlsClientConfig`](./types/TlsClientConfig.md)）で使用する、公開証明書チェーンと秘密鍵のバンドルを表す型です。内部は `Arc` で共有されており、軽量に `Clone` できます。

* **名前空間：** `dotrs::System::Net::Security`（`dotrs::prelude::TlsCertificate` でも再公開）
* **対応する .NET 11 型：** `System.Security.Cryptography.X509Certificates.X509Certificate2`（TLS サーバー／クライアント認証用証明書＋秘密鍵コンテナ相当）
* **必要な Cargo Feature：** `tls`（`net` を含む）
* **実装トレイト：** `Clone`, `core::fmt::Debug`

```rust
#[derive(Clone)]
pub struct TlsCertificate { /* 内部フィールド非公開 */ }
```

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点**
> * **OS 証明書ストア非依存のエフェメラル管理：** Windows Schannel / Linux OpenSSL の双方で共通の抽象として動作し、PEM（証明書チェーン＋PKCS#8 / SEC1 / PKCS#1 秘密鍵）および PFX (PKCS#12) から直接読み込めます。
> * **ログ出力時の秘密鍵マスク：** `Debug` 実装は秘密鍵の内容を出力せず、`TlsCertificate { private_key: "[REDACTED]" }` の形式でマスク表示します。
> * **暗号化済み PEM 秘密鍵の拒否：** パスワード保護された PEM 秘密鍵（`BEGIN ENCRYPTED PRIVATE KEY` 等）や証明書と一致しない別鍵ペアの組み合わせは、読み込み時にエラーを返して拒否します。パスワード保護されたコンテナを読み込む場合は [`from_pfx`](#from_pfx) を使用してください。

## メソッド一覧

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `create_self_signed` | `CertificateRequest.CreateSelfSigned` 相当 | [`IoResult<Self>`](../System.IO/types/IoError.md) | 指定した X.500 サブジェクト名でエフェメラル自己署名証明書を生成します | [例](../../examples/System.Net.Security/TlsCertificate.md#create_self_signed) |
| `from_pem` | `X509Certificate2.CreateFromPem` | [`IoResult<Self>`](../System.IO/types/IoError.md) | PEM 形式の証明書チェーンと秘密鍵から読み込みます | [例](../../examples/System.Net.Security/TlsCertificate.md#from_pem) |
| `from_pfx` | `X509CertificateLoader.LoadPkcs12` | [`IoResult<Self>`](../System.IO/types/IoError.md) | PFX (PKCS#12) バイト列とパスワードから読み込みます | [例](../../examples/System.Net.Security/TlsCertificate.md#from_pfx) |
| `to_cert_pem` | `X509Certificate2.ExportCertificatePem` | [`IoResult<String>`](../System.IO/types/IoError.md) | リーフ証明書の公開証明書のみを PEM 文字列としてエクスポートします | [例](../../examples/System.Net.Security/TlsCertificate.md#to_cert_pem) |
| `export_pem` | `ExportCertificatePem` + `ExportPkcs8PrivateKeyPem` | [`IoResult<(String, String)>`](../System.IO/types/IoError.md) | リーフ証明書と PKCS#8 秘密鍵を PEM 文字列ペアとしてエクスポートします | [例](../../examples/System.Net.Security/TlsCertificate.md#export_pem) |
| `export_pfx` | `X509Certificate2.Export(X509ContentType.Pkcs12, ...)` | [`IoResult<Vec<u8>>`](../System.IO/types/IoError.md) | 証明書と秘密鍵を PFX (PKCS#12) バイト列としてエクスポートします | [例](../../examples/System.Net.Security/TlsCertificate.md#export_pfx) |

## メソッド詳細

### create_self_signed
[コード例を見る](../../examples/System.Net.Security/TlsCertificate.md#create_self_signed)

```rust
pub fn create_self_signed(subject_x500: &str) -> IoResult<Self>
```

指定した X.500 サブジェクト識別名（例：`"CN=localhost"`）を持つエフェメラルな自己署名証明書と秘密鍵のペアを生成します。ローカルテストや開発用サーバー証明書の構築に利用できます。

* **引数：**
  * `subject_x500: &str` — X.500 形式のサブジェクト名（例：`"CN=localhost"`）
* **戻り値：** [`IoResult<TlsCertificate>`](../System.IO/types/IoError.md)
* **エラー条件：** サブジェクト名が不正な場合や OS 証明書生成 API が失敗した場合に [`IoError`](../System.IO/types/IoError.md) を返します

### from_pem
[コード例を見る](../../examples/System.Net.Security/TlsCertificate.md#from_pem)

```rust
pub fn from_pem(cert_chain_pem: &str, private_key_pem: &str) -> IoResult<Self>
```

PEM 形式の証明書チェーン（リーフ証明書と中間 CA 証明書の連結可）と、非暗号化の秘密鍵（PKCS#8 `PRIVATE KEY` / SEC1 `EC PRIVATE KEY` / PKCS#1 `RSA PRIVATE KEY`）を読み込んで `TlsCertificate` を構築します。

* **引数：**
  * `cert_chain_pem: &str` — 1 件以上の `-----BEGIN CERTIFICATE-----` ブロックを含む PEM 文字列
  * `private_key_pem: &str` — リーフ証明書に対応する非暗号化秘密鍵の PEM 文字列
* **戻り値：** [`IoResult<TlsCertificate>`](../System.IO/types/IoError.md)
* **エラー条件：** 空文字列、破損した PEM / Base64、2 番目以降のチェーン証明書破損、暗号化済み秘密鍵、またはリーフ証明書の公開鍵と秘密鍵が一致しない場合に [`IoError`](../System.IO/types/IoError.md) を返します

### from_pfx
[コード例を見る](../../examples/System.Net.Security/TlsCertificate.md#from_pfx)

```rust
pub fn from_pfx(pfx_bytes: &[u8], password: &str) -> IoResult<Self>
```

PFX (PKCS#12) 形式のバイト列と復号パスワードから証明書と秘密鍵を読み込みます。

* **引数：**
  * `pfx_bytes: &[u8]` — PKCS#12 形式のバイト列
  * `password: &str` — PFX コンテナの保護パスワード
* **戻り値：** [`IoResult<TlsCertificate>`](../System.IO/types/IoError.md)
* **エラー条件：** 空データ、破損した PKCS#12 データ、パスワード不一致、または秘密鍵が含まれない場合に [`IoError`](../System.IO/types/IoError.md) を返します

### to_cert_pem
[コード例を見る](../../examples/System.Net.Security/TlsCertificate.md#to_cert_pem)

```rust
pub fn to_cert_pem(&self) -> IoResult<String>
```

保持しているリーフ証明書の公開証明書のみ（秘密鍵を含まない）を `-----BEGIN CERTIFICATE-----` 形式の PEM 文字列としてエクスポートします。クライアント側の [`TlsClientConfig::add_root_certificate_pem`](./types/TlsClientConfig.md#add_root_certificate_pem) やサーバー側の [`TlsServerConfig::add_client_ca_pem`](./types/TlsServerConfig.md#add_client_ca_pem) へ渡す信頼証明書として利用できます。

* **引数：** なし（`&self`）
* **戻り値：** [`IoResult<String>`](../System.IO/types/IoError.md)
* **エラー条件：** OS 側でのエンコードに失敗した場合に [`IoError`](../System.IO/types/IoError.md) を返します

### export_pem
[コード例を見る](../../examples/System.Net.Security/TlsCertificate.md#export_pem)

```rust
pub fn export_pem(&self) -> IoResult<(String, String)>
```

保持しているリーフ証明書と PKCS#8 秘密鍵を `(cert_pem, private_key_pem)` のタプルとしてエクスポートします。

* **引数：** なし（`&self`）
* **戻り値：** [`IoResult<(String, String)>`](../System.IO/types/IoError.md)（第 1 要素が証明書 PEM、第 2 要素が PKCS#8 秘密鍵 PEM）
* **エラー条件：** 証明書または秘密鍵のエンコード／エクスポートに失敗した場合に [`IoError`](../System.IO/types/IoError.md) を返します

### export_pfx
[コード例を見る](../../examples/System.Net.Security/TlsCertificate.md#export_pfx)

```rust
pub fn export_pfx(&self, password: &str) -> IoResult<Vec<u8>>
```

証明書と秘密鍵を指定したパスワードで保護された PFX (PKCS#12) バイト列としてエクスポートします。

* **引数：**
  * `password: &str` — 生成する PFX コンテナに設定するパスワード
* **戻り値：** [`IoResult<Vec<u8>>`](../System.IO/types/IoError.md)
* **エラー条件：** OS 側での PKCS#12 生成に失敗した場合に [`IoError`](../System.IO/types/IoError.md) を返します
