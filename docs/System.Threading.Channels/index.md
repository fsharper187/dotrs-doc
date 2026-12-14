[仕様トップ](../index.md) > System.Threading.Channels ｜ [この名前空間のコード例一覧へ](../../examples/System.Threading.Channels/index.md)

# System.Threading.Channels

`dotrs::System::Threading::Channels` は、非同期タスク間で安全にデータを受け渡すための MPMC（Multiple-Producer Multiple-Consumer：複数送信者・複数受信者）非同期チャネルを提供する名前空間です。.NET の `System.Threading.Channels` 名前空間に対応し、外部クレート依存ゼロ・`#![no_std]` 環境で無界チャネルおよび 4 種の満杯ポリシーを持つ有界チャネルを利用できます。

* **必要な Cargo Feature：** なし（常時有効）
* **再公開パス：** `dotrs::System::Threading::Channels::*` に加え、`dotrs::System::Threading::*` にもフラットに再公開されています。
* **prelude 再公開：** `use dotrs::prelude::*;` により `Channel` がインポートされます。

## 収録型一覧

| 主役型 / 機能 | Rust パス | 対応する .NET 11 型 | 必要な Feature | 概要 |
| :--- | :--- | :--- | :--- | :--- |
| [Channel](./Channel.md) | `dotrs::System::Threading::Channels::Channel` | `System.Threading.Channels.Channel` | なし（常時有効） | 無界および有界の MPMC 非同期チャネルペアを生成するファクトリ型 |
