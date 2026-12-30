[サンプル集トップ](../index.md) > runtime ｜ [仕様リファレンスへ戻る](../../docs/runtime/index.md)

# runtime コード例一覧

`dotrs::runtime` モジュールおよびルートエントリマクロ群（`dotrs::entry!`, `dotrs::async_entry!`）の実践コード例です（全 18 公開シンボル対応）。

| 主役型 / 機能 | コード例 | 仕様リファレンス | 主な収録内容 |
| :--- | :--- | :--- | :--- |
| Runtime | [Runtime](./Runtime.md) | [仕様](../../docs/runtime/Runtime.md) | `entry!`、`async_entry!`、`SystemAllocator`、`exit_process`、`now_micros`、`uefi_context`、`try_init_bare_metal`、`try_enter_bare_metal_mode`、`try_register_fs_driver`、`try_register_net_driver` |
| BareMetalFsDriver | [BareMetalFsDriver](./BareMetalFsDriver.md) | [仕様](../../docs/runtime/BareMetalFsDriver.md) | ベアメタル向けファイルシステムドライバ全 14 メソッド実装例 |
| BareMetalNetDriver | [BareMetalNetDriver](./BareMetalNetDriver.md) | [仕様](../../docs/runtime/BareMetalNetDriver.md) | ベアメタル向け TCP/UDP/DNS ドライバ全 29 メソッド実装例 |
| BareMetalConfig（補助型） | [BareMetalConfig](./types/BareMetalConfig.md) | [仕様](../../docs/runtime/types/BareMetalConfig.md) | ヒープ領域およびコンソール・時刻・乱数・終了フック構成ビルダー |
| BareMetalFileStat（補助型） | [BareMetalFileStat](./types/BareMetalFileStat.md) | [仕様](../../docs/runtime/types/BareMetalFileStat.md) | ファイル／ディレクトリ属性、`OPEN_*`・`SEEK_*` 定数 |
| IntoExitCode（補助トレイト） | [IntoExitCode](./types/IntoExitCode.md) | [仕様](../../docs/runtime/types/IntoExitCode.md) | `()`, `u32`, `i32`, `Result<T, E>` からの終了コード変換 |
| RuntimeError（補助型） | [RuntimeError](./types/RuntimeError.md) | [仕様](../../docs/runtime/types/RuntimeError.md) | `RuntimeError` および `RuntimeErrorKind` 全 13 バリアント判定 |
| UefiContext（補助型） | [UefiContext](./types/UefiContext.md) | [仕様](../../docs/runtime/types/UefiContext.md) | UEFI `ImageHandle` / `SystemTable` アドレス・ポインタ保持構造体 |
