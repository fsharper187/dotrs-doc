[仕様トップ](../index.md) > runtime ｜ [この名前空間のコード例一覧へ](../../examples/runtime/index.md)

# runtime

`dotrs::runtime` モジュールおよびクレートルートマクロ（`dotrs::entry!`, `dotrs::async_entry!`）は、`#![no_std]` + `#![no_main]` 環境で実行可能バイナリやライブラリを動作させるためのランタイム基盤、および UEFI（`x86_64-unknown-uefi`）／純ベアメタル（`x86_64-unknown-none`）向けの VTable・ドライバ登録インターフェースを提供します（全 18 公開シンボル・全 5 ターゲット対応）。

`entry!`・`async_entry!` およびデフォルトの `#[global_allocator]` 自動登録は `standalone-runtime` Cargo Feature（既定で有効）によって制御されます。一方、`SystemAllocator`・`exit_process`・`now_micros`・[`IntoExitCode`](./types/IntoExitCode.md) および v1.4 で追加された 12 シンボル（[`uefi_context`](./Runtime.md#uefi_context), [`try_init_bare_metal`](./Runtime.md#try_init_bare_metal), [`try_enter_bare_metal_mode`](./Runtime.md#try_enter_bare_metal_mode), [`try_register_fs_driver`](./Runtime.md#try_register_fs_driver), [`try_register_net_driver`](./Runtime.md#try_register_net_driver), [`BareMetalConfig`](./types/BareMetalConfig.md), [`BareMetalFileStat`](./types/BareMetalFileStat.md), [`BareMetalFsDriver`](./BareMetalFsDriver.md), [`BareMetalNetDriver`](./BareMetalNetDriver.md), [`RuntimeError` / `RuntimeErrorKind`](./types/RuntimeError.md), [`UefiContext`](./types/UefiContext.md)）は `standalone-runtime` の有効／無効を問わず全 5 ターゲットで常時公開されています。

## 主役機能一覧

| 主役型 / 機能 | Rust パス | 対応する .NET 11 型 | 必要な Feature | 概要 |
| :--- | :--- | :--- | :--- | :--- |
| [Runtime](./Runtime.md) | `dotrs::runtime` / `dotrs::{entry!, async_entry!}` | なし（ランタイム基盤拡張） | `standalone-runtime`（一部常時有効） | `entry!` / `async_entry!`、`SystemAllocator`、`exit_process`、`now_micros`、`uefi_context`、ベアメタル初期化・遷移・ドライバ登録関数群 |
| [BareMetalFsDriver](./BareMetalFsDriver.md) | `dotrs::runtime::BareMetalFsDriver` | なし（`dotrs` 独自拡張） | なし（常時有効） | ベアメタル／独自 OS 向けファイルシステムドライバ（オブジェクト安全トレイト） |
| [BareMetalNetDriver](./BareMetalNetDriver.md) | `dotrs::runtime::BareMetalNetDriver` | なし（`dotrs` 独自拡張） | なし（常時有効） | ベアメタル／独自 OS 向け TCP・UDP・DNS・ローカル IP ドライバ（オブジェクト安全トレイト） |
