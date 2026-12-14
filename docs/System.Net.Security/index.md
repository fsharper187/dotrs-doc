[仕様トップ](../index.md) > System.Net.Security ｜ [この名前空間のコード例一覧へ](../../examples/System.Net.Security/index.md)

# System.Net.Security

`dotrs::System::Net::Security` は、OS 標準 TLS 実装（Windows は Schannel、Linux は OpenSSL）をラップして暗号化ストリーム通信を行う [`TlsStream`](./TlsStream.md) と、証明書・秘密鍵の生成や PEM / PFX (PKCS#12) 形式の入出力を担う [`TlsCertificate`](./TlsCertificate.md)、およびクライアント／サーバーの接続ポリシー設定型群を提供する名前空間です。

* **必要な Cargo Feature：** `tls`（`net` Feature を自動的に有効化します）
* **prelude 再公開：** `use dotrs::prelude::*;` により `feature = "tls"` 有効時に `ClientAuthPolicy`, `SslProtocols`, `TlsCertificate`, `TlsClientConfig`, `TlsServerConfig`, `TlsStream` のすべてがインポートされます。

> [!NOTE]
> クライアント認証設定（`TlsClientConfig`）、サーバー認証設定（`TlsServerConfig`）、プロトコルバージョン（`SslProtocols`）、および mTLS ポリシー（`ClientAuthPolicy`）の補助型は、[`TlsStream`](./TlsStream.md) および [`TlsCertificate`](./TlsCertificate.md) の各ページ内リンクから参照できます。

## 収録型一覧

| 主役型 / 機能 | Rust パス | 対応する .NET 11 型 | 必要な Feature | 概要 |
| :--- | :--- | :--- | :--- | :--- |
| [TlsStream](./TlsStream.md) | `dotrs::System::Net::Security::TlsStream` | `System.Net.Security.SslStream` | `tls` | 同期・非同期の TLS クライアント／サーバー暗号化ストリーム（mTLS・ALPN・`Read`/`Write`/`AsyncRead`/`AsyncWrite` 対応） |
| [TlsCertificate](./TlsCertificate.md) | `dotrs::System::Net::Security::TlsCertificate` | `System.Security.Cryptography.X509Certificates.X509Certificate2`（認証用途相当） | `tls` | 自己署名証明書の生成、PEM・PFX (PKCS#12) 形式の証明書＋秘密鍵バンドルの読込・エクスポート |
