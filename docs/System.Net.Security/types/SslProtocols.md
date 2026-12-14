[仕様トップ](../../index.md) > [System.Net.Security](../index.md) > SslProtocols ｜ [この型のコード例一覧へ](../../../examples/System.Net.Security/types/SslProtocols.md)

# SslProtocols

TLS 接続でネゴシエート対象として許可するプロトコルバージョン、または [`TlsStream::negotiated_protocol`](../TlsStream.md#negotiated_protocol) によって確立済みと判定された TLS プロトコルバージョンを表す列挙型です。

* **名前空間：** `dotrs::System::Net::Security`（`dotrs::prelude::SslProtocols` でも再公開）
* **対応する .NET 11 型：** `System.Security.Authentication.SslProtocols`
* **必要な Cargo Feature：** `tls`（`net` を含む）
* **導出トレイト：** `Clone`, `Copy`, `Debug`, `PartialEq`, `Eq`

```rust
#[derive(Clone, Copy, Debug, PartialEq, Eq)]
pub enum SslProtocols {
    SystemDefault,
    Tls12,
    Tls13,
    Tls12Or13,
}
```

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点**
> * **レガシー暗号化プロトコルの排除：** .NET の `SslProtocols` はビットフラグ型であり、旧来互換のため `Ssl2`, `Ssl3`, `Tls`, `Tls11` 等のメンバーを持ちますが、`dotrs` では安全な現行プロトコル（TLS 1.2 / TLS 1.3）および OS 既定委任（`SystemDefault`）のみを型安全な列挙型バリアントとして提供しています。
> * **交渉結果との共通利用：** [`TlsClientConfig::with_protocols`](./TlsClientConfig.md#with_protocols) や [`TlsServerConfig::with_protocols`](./TlsServerConfig.md#with_protocols) では設定値として、`TlsStream::negotiated_protocol()` では確立されたプロトコル（`Tls12` または `Tls13`）の戻り値として使用されます。

## バリアント一覧

| バリアント | ペイロード | 意味 / 用途 |
| :--- | :--- | :--- |
| `SystemDefault` | なし | OS 既定の強力な TLS バージョン選択へ自動委任します（推奨の初期値） |
| `Tls12` | なし | TLS 1.2 のみを有効にします（設定時）、または TLS 1.2 で確立されたことを表します（取得時） |
| `Tls13` | なし | TLS 1.3 のみを有効にします（設定時）、または TLS 1.3 で確立されたことを表します（取得時） |
| `Tls12Or13` | なし | TLS 1.2 および TLS 1.3 の双方を明示的に許可します |
