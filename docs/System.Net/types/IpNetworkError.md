[仕様トップ](../../index.md) > [System.Net](../index.md) > IpNetworkError ｜ [この型のコード例一覧へ](../../../examples/System.Net/types/IpNetworkError.md)

# IpNetworkError

[`IPNetwork`](../IPNetwork.md) の CIDR 文字列解析（`parse` / `FromStr`）およびネットワーク生成（`create` / `create_v4` / `create_v6`）で発生するエラーの原因分類を表す列挙型です。

* **名前空間：** `dotrs::System::Net`（`dotrs::prelude::IpNetworkError` でも再公開）
* **対応する .NET 11 型：** なし（dotrs 独自拡張；.NET の `FormatException` / `ArgumentException` / `ArgumentOutOfRangeException` 相当）
* **必要な Cargo Feature：** `net`

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点**
> * **例外廃止と原因別 `enum`：** .NET の `IPNetwork.Parse` は構文エラー時に `FormatException`、範囲外プレフィックス長時に `ArgumentOutOfRangeException` を送出しますが、`dotrs` では失敗要因を 4 バリアントの `Copy` 値型列挙型 `IpNetworkError` に集約し、`Result<IPNetwork, IpNetworkError>` で返却します。
> * **`Display` と `core::error::Error` の実装：** 各バリアントに対応する日本語エラーメッセージを出力し、`?` 演算子で汎用エラーへ変換できます。

---

## 型定義

```rust
#[derive(Clone, Copy, Debug, PartialEq, Eq)]
pub enum IpNetworkError {
    Empty,
    MissingPrefixLength,
    InvalidAddress,
    InvalidPrefixLength,
}
```

* **導出トレイト：** `Clone`, `Copy`, `Debug`, `PartialEq`, `Eq`
* **トレイト実装：**
  * `impl core::fmt::Display for IpNetworkError`
  * `impl core::error::Error for IpNetworkError`

### バリアント一覧

| バリアント | ペイロード | `Display` 出力メッセージ | 発生条件 |
| :--- | :--- | :--- | :--- |
| `Empty` | なし | `"CIDR 文字列が空です"` | `IPNetwork::parse("")` 等で空文字列が渡された場合 |
| `MissingPrefixLength` | なし | `"CIDR のプレフィックス長 ('/N') が含まれていません"` | CIDR 文字列に `'/'` が含まれない場合 |
| `InvalidAddress` | なし | `"CIDR の IP アドレス形式が不正です"` | `'/'` の前部が有効な IPv4 / IPv6 アドレスとして解析できない場合 |
| `InvalidPrefixLength` | なし | `"CIDR のプレフィックス長が不正または範囲外です"` | `'/'` の後部が空・非 ASCII 数字・`u8` 範囲外、または `create*` でプレフィックス長が上限（IPv4: `32`, IPv6: `128`）を超えた場合 |
