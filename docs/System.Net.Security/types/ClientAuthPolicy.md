[仕様トップ](../../index.md) > [System.Net.Security](../index.md) > ClientAuthPolicy ｜ [この型のコード例一覧へ](../../../examples/System.Net.Security/types/ClientAuthPolicy.md)

# ClientAuthPolicy

TLS サーバー待受（[`TlsServerConfig::with_client_auth`](./TlsServerConfig.md#with_client_auth)）において、接続元クライアントに対してクライアント証明書を要求・検証するかどうかを制御するポリシー列挙型です。

* **名前空間：** `dotrs::System::Net::Security`（`dotrs::prelude::ClientAuthPolicy` でも再公開）
* **対応する .NET 11 型：** `SslServerAuthenticationOptions.ClientCertificateRequired`（2 値 `bool` を 3 段階列挙型へ拡張）
* **必要な Cargo Feature：** `tls`（`net` を含む）
* **導出トレイト：** `Clone`, `Copy`, `Debug`, `Default`, `PartialEq`, `Eq`

```rust
#[derive(Clone, Copy, Debug, Default, PartialEq, Eq)]
pub enum ClientAuthPolicy {
    #[default]
    None,
    Optional,
    Required,
}
```

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点**
> * **3 段階ポリシーの明示：** .NET の `SslServerAuthenticationOptions.ClientCertificateRequired` は `bool` のため「提示しないクライアントは許可しつつ、提示された証明書は検証する」というモードをコールバック内で分岐する必要がありますが、`dotrs` では `None`・`Optional`・`Required` の 3 バリアントで直接表現します。
> * **信頼 CA の指定：** `Optional` または `Required` を使用する際は、[`TlsServerConfig::add_client_ca_pem`](./TlsServerConfig.md#add_client_ca_pem) で検証対象のクライアントルート CA 証明書を登録できます。

## バリアント一覧

| バリアント | ペイロード | 意味 / 振る舞い |
| :--- | :--- | :--- |
| `None` | なし | クライアント証明書を要求しません（`Default::default()` の既定値） |
| `Optional` | なし | クライアント証明書を任意で受け入れます。証明書が提示された場合は検証を行い、未提示でもハンドシェイクを許可します（[`TlsStream::peer_certificate_present`](../TlsStream.md#peer_certificate_present) は `false` になります） |
| `Required` | なし | 有効なクライアント証明書の提示を必須とします（mTLS）。未提示または検証失敗時はハンドシェイクが [`IoErrorKind::AuthenticationFailed`](../../System.IO/types/IoError.md) 等で拒否されます |
