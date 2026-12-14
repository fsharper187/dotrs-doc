[仕様トップ](../index.md) > System.Buffers ｜ [この名前空間のコード例一覧へ](../../examples/System.Buffers/index.md)

# System.Buffers

`dotrs::System::Buffers` は、メモリバッファ操作や高速バイト走査向けのユーティリティ型を提供する名前空間です。.NET の `System.Buffers` 名前空間に対応し、外部クレート依存ゼロ・`#![no_std]` 環境でゼロアロケーションかつ定数構築可能な検索テーブルを提供します。

* **必要な Cargo Feature：** なし（常時有効）
* **prelude 再公開：** `use dotrs::prelude::*;` により `ByteSet` がインポートされます。

## 収録型一覧

| 主役型 / 機能 | Rust パス | 対応する .NET 11 型 | 必要な Feature | 概要 |
| :--- | :--- | :--- | :--- | :--- |
| [ByteSet](./ByteSet.md) | `dotrs::System::Buffers::ByteSet` | `System.Buffers.SearchValues<byte>` | なし（常時有効） | 256 bit（32 バイト）のビットセットによる高速バイト集合検索テーブル |
