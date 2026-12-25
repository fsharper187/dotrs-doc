[仕様トップ](../../index.md) > [System.Security.Cryptography](../index.md) > KeyAlgorithm ｜ [この型のコード例一覧へ](../../../examples/System.Security.Cryptography/types/KeyAlgorithm.md)

# KeyAlgorithm

PEM / ASN.1 DER 鍵パーサー（[`PrivateKey`](../PrivateKey.md)・[`PublicKey`](../PublicKey.md)）が対応する楕円曲線暗号アルゴリズム種別を表す列挙型です。

* **名前空間：** `dotrs::System::Security::Cryptography`（`dotrs::prelude` には含まれないため `dotrs::System::Security::Cryptography::KeyAlgorithm` からインポートします）
* **対応する .NET 11 型：** なし（`dotrs` 独自列挙型。`Oid` / アルゴリズム識別子による鍵種別判定に相当）
* **必要な Cargo Feature：** `crypto`

```rust
#[derive(Clone, Copy, Debug, PartialEq, Eq, Hash)]
pub enum KeyAlgorithm {
    P256,
    Secp256k1,
    Ed25519,
    X25519,
}
```

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点**
> * **固定列挙型による網羅的ディスパッチ：** .NET では `Oid` の文字列比較や型キャスト（`is ECDsa` 等）で鍵アルゴリズムを判別しますが、`dotrs` では対応する 4 つの楕円曲線アルゴリズムを `KeyAlgorithm` 列挙型に整理しており、`PrivateKey::algorithm()` / `PublicKey::algorithm()` からコストゼロ（`const fn`）で取得して `match` による分岐を行えます。
> * **対応外アルゴリズムの分離：** `KeyAlgorithm` は楕円曲線 4 種専用です。RSA や耐量子暗号の鍵入出力は [`Rsa`](../Rsa.md)（`rsa` Feature）および [`MLKem`](../MLKem.md) / [`MLDsa`](../MLDsa.md) / [`SlhDsa`](../SlhDsa.md)（`pqc` Feature）の専用 API を使用し、NIST P-384 等の非対応アルゴリズム OID は `CryptoErrorKind::UnsupportedAlgorithm` として拒否されます。

---

## バリアント一覧

| バリアント | ペイロード | 対応曲線・仕様 | 対応する OID |
| :--- | :--- | :--- | :--- |
| `P256` | なし | NIST P-256（`secp256r1` / `prime256v1`） | `id-ecPublicKey` (`1.2.840.10045.2.1`) + `1.2.840.10045.3.1.7` |
| `Secp256k1` | なし | `secp256k1` | `id-ecPublicKey` (`1.2.840.10045.2.1`) + `1.3.132.0.10` |
| `Ed25519` | なし | Ed25519（RFC 8032 / RFC 8410） | `1.3.101.112`（パラメータなし） |
| `X25519` | なし | X25519（RFC 7748 / RFC 8410） | `1.3.101.110`（パラメータなし） |

---

## 実装トレイト一覧

`KeyAlgorithm` は以下のトレイトを実装しています。

* `Clone`, `Copy` — 値コピー可能です。
* `core::fmt::Debug` — バリアント名をデバッグ出力します。
* `PartialEq`, `Eq` — 2 つのアルゴリズム種別が一致するかを比較します。
* `core::hash::Hash` — [`Dictionary`](../../System.Collections/Dictionary.md) や [`HashSet`](../../System.Collections/HashSet.md) のキーとして利用できます。
