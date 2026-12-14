[仕様トップ](../index.md) > System.IO.Hashing ｜ [この名前空間のコード例一覧へ](../../examples/System.IO.Hashing/index.md)

# System.IO.Hashing

`dotrs::System::IO::Hashing` 名前空間は、外部クレート依存ゼロ・Pure Safe Rust（`#![no_std]`）で実装された高速な非暗号チェックサム・ハッシュ計算機を提供します。ストリーミング更新・一括計算・エンディアン明示バイト列出力に対応しており、データ破損検出やハッシュテーブル・キャッシュキーの計算に利用できます。

* **Rust パス：** `dotrs::System::IO::Hashing`（`dotrs::prelude` には含まれないため、`dotrs::System::IO::Hashing::{Crc32, XxHash64}` のように明示インポートします）
* **必要な Cargo Feature：** なし（常時有効。`fs` Feature を無効化した最小構成でも利用可能です）

## 主役型 / 機能一覧

| 主役型 / 機能 | Rust パス | 対応する .NET 11 型 | 必要な Feature | 概要 |
| :--- | :--- | :--- | :--- | :--- |
| [Crc32](./Crc32.md) | `dotrs::System::IO::Hashing::Crc32` | `System.IO.Hashing.Crc32` | なし（常時有効） | IEEE 802.3 多項式（`0xEDB8_8320`）に基づく Pure Safe Rust の CRC-32 計算機 |
| [XxHash64](./XxHash64.md) | `dotrs::System::IO::Hashing::XxHash64` | `System.IO.Hashing.XxHash64` | なし（常時有効） | 公式 xxHash64 仕様に準拠した Pure Safe Rust の非暗号 64 bit ハッシュ計算機 |
