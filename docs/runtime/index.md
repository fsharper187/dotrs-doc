[仕様トップ](../index.md) > runtime ｜ [この名前空間のコード例一覧へ](../../examples/runtime/index.md)

# runtime

`dotrs::runtime` モジュールおよびクレートルートマクロ（`dotrs::entry!`, `dotrs::async_entry!`）は、`#![no_std]` + `#![no_main]` 環境で実行可能バイナリやライブラリを動作させるためのランタイム基盤を提供します。

`entry!`・`async_entry!` およびデフォルトの `#[global_allocator]` 自動登録は `standalone-runtime` Cargo Feature（既定で有効）によって制御されます。ホストプロセスとアロケータや C ABI シンボルが衝突しやすい `cdylib`（`.dll` / `.so`）をビルドする場合は、`default-features = false` で `standalone-runtime` を無効化し、必要に応じて `SystemAllocator`・`exit_process`・`now_micros` のみを単独利用できます。

## 主役機能一覧

| 主役型 / 機能 | Rust パス | 対応する .NET 11 型 | 必要な Feature | 概要 |
| :--- | :--- | :--- | :--- | :--- |
| [Runtime](./Runtime.md) | `dotrs::runtime` / `dotrs::{entry!, async_entry!}` | なし（ランタイム基盤拡張） | `standalone-runtime`（一部常時有効） | `entry!` / `async_entry!` エントリポイント生成マクロ、`SystemAllocator`、`exit_process`、`now_micros` |
