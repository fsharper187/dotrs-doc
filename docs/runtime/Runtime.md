[仕様トップ](../index.md) > [runtime](./index.md) > Runtime ｜ [このクラスのコード例一覧へ](../../examples/runtime/Runtime.md)

# Runtime

`#![no_std]` + `#![no_main]` バイナリ向けのエントリポイント生成マクロ（`entry!`, `async_entry!`）、全 5 ターゲットのヒープと `alloc` クレートを接続するグローバルアロケータ `SystemAllocator`、プロセス即時終了関数 `exit_process`、単調増加マイクロ秒タイマー `now_micros`、および v1.4 で追加された UEFI／純ベアメタル基盤関数群（`uefi_context`, `try_init_bare_metal`, `try_enter_bare_metal_mode`, `try_register_fs_driver`, `try_register_net_driver`）を提供します。

* **名前空間：** `dotrs::runtime`（エントリマクロはクレートルート `dotrs::{entry!, async_entry!}`）
* **対応する .NET 11 型：** なし（.NET CLR のプログラム起動・GC・`Environment.Exit`・パニック終了処理に相当する `#![no_std]` 基盤、および `dotrs` 独自ベアメタル拡張）
* **必要な Cargo Feature：** `standalone-runtime`（`entry!`・`async_entry!`・自動 `#[global_allocator]` 登録のみ必要。`SystemAllocator`・`exit_process`・`now_micros`・および v1.4 追加 5 関数は全 5 ターゲットで常時有効）

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点**
> * **明示的なエントリポイントとパニックハンドラ生成：** `.NET` では CLR が起動と未処理例外を管理しますが、`dotrs` は `#![no_std]` + `#![no_main]` + `panic = "abort"` を前提としているため、`dotrs::entry!` / `dotrs::async_entry!` がターゲット固有エントリポイント（Windows: `mainCRTStartup`、Linux: `main`、UEFI: `efi_main`、純ベアメタル `none`: `_start`）と `#[panic_handler]`（発生時は終了コード `101` で即時終了）を生成します。
> * **戻り値トレイトの拡張：** エントリ関数の戻り値は [`IntoExitCode`](./types/IntoExitCode.md) により `()`, `u32`, `i32`, `Result<T, E>`（`E: core::fmt::Display`）を受け付けます。`Err(err)` の場合は標準エラー出力へ `Error: {err}` を出力したうえで終了コード `1` で終了します。
> * **`cdylib` および独自ブートコードでの切り離し設計：** `standalone-runtime` Feature を無効にすると、自動 `#[global_allocator]` 登録・エントリマクロ・Windows CRT 非リンク用 C ABI スタブが切り離されます。純ベアメタルでも `standalone-runtime` 単体では `_start` を生成しないため、自前ブートアセンブリを持つカーネルとも衝突しません。
> * **ホスト環境での安全縮退：** v1.4 追加のベアメタル系 5 関数は Windows / Linux でも常に公開され、パニックせず `uefi_context()` は `None`、他の 4 関数は `Err(`[`RuntimeErrorKind::UnsupportedPlatform`](./types/RuntimeError.md)`)` を返します。

## API 一覧

| API | 種別 | 対応する .NET 11 要素 | 戻り値 / 型 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `dotrs::entry!` | マクロ (`standalone-runtime`) | `Main` エントリポイント | アイテム生成 | 同期エントリポイントと `#[panic_handler]` を定義（全 5 ターゲット対応） | [例](../../examples/runtime/Runtime.md#entry) |
| `dotrs::async_entry!` | マクロ (`standalone-runtime`) | `async Task Main` エントリポイント | アイテム生成 | 非同期エントリポイント（`block_on` 駆動）を定義（全 5 ターゲット対応） | [例](../../examples/runtime/Runtime.md#async_entry) |
| `SystemAllocator` | 構造体 | CLR ヒープマネージャ | `GlobalAlloc` 実装型 | 全 5 ターゲット対応のヒープ接続アロケータ | [例](../../examples/runtime/Runtime.md#system_allocator) |
| `exit_process` | 関数 | `System.Environment.Exit` | `!` | 指定した `u32` 終了コードでプロセス／システムを即時終了 | [例](../../examples/runtime/Runtime.md#exit_process) |
| `now_micros` | 関数 | 高精度経過時刻取得 | `u64` | 単調増加クロックの経過時間（マイクロ秒）を取得 | [例](../../examples/runtime/Runtime.md#now_micros) |
| `uefi_context` | 関数 | なし（`dotrs` 独自拡張） | `Option<UefiContext>` | UEFI Boot Services 有効時のみ [`UefiContext`](./types/UefiContext.md) を取得 | [例](../../examples/runtime/Runtime.md#uefi_context) |
| `try_init_bare_metal` | 関数 | なし（`dotrs` 独自拡張） | `Result<(), RuntimeError>` | ベアメタル用ヒープおよび低水準フックを VTable へ登録 | [例](../../examples/runtime/Runtime.md#try_init_bare_metal) |
| `try_enter_bare_metal_mode` | 関数 | なし（`dotrs` 独自拡張） | `Result<(), RuntimeError>` | UEFI Boot Services モードからベアメタルモードへ一方向遷移 | [例](../../examples/runtime/Runtime.md#try_enter_bare_metal_mode) |
| `try_register_fs_driver` | 関数 | なし（`dotrs` 独自拡張） | `Result<(), RuntimeError>` | [`BareMetalFsDriver`](./BareMetalFsDriver.md) をアトミック登録 | [例](../../examples/runtime/Runtime.md#try_register_fs_driver) |
| `try_register_net_driver` | 関数 | なし（`dotrs` 独自拡張） | `Result<(), RuntimeError>` | [`BareMetalNetDriver`](./BareMetalNetDriver.md) をアトミック登録 | [例](../../examples/runtime/Runtime.md#try_register_net_driver) |

## API 詳細

### entry

[コード例を見る](../../examples/runtime/Runtime.md#entry)

```rust
#[cfg(feature = "standalone-runtime")]
#[macro_export]
macro_rules! entry {
    ($main_fn:path) => { ... };
}
```

`#![no_std]` + `#![no_main]` バイナリ向けに、`#[panic_handler]` とターゲット固有エントリポイント関数を生成し、指定された同期関数 `$main_fn` を呼び出します。

* **ターゲット別生成シンボル：**
  * `x86_64-pc-windows-msvc`：`pub extern "C" fn mainCRTStartup() -> !`
  * `x86_64-unknown-linux-gnu` / `musl`：`pub extern "C" fn main(_argc: i32, _argv: *const *const u8) -> i32`
  * `x86_64-unknown-uefi`：`pub unsafe extern "efiapi" fn efi_main(image_handle: *mut c_void, system_table: *mut c_void) -> usize`（冒頭で [`UefiContext`](./types/UefiContext.md) を内部登録し、終了コード `0` は `0`［`EFI_SUCCESS`］、非 `0` は `(1usize << (usize::BITS - 1)) | 1` を返却）
  * `x86_64-unknown-none`：`pub unsafe extern "C" fn _start() -> !`（戻り後に `exit_process` を呼び出し）
* **引数：** `$main_fn:path` — 引数を取らず [`IntoExitCode`](./types/IntoExitCode.md) を実装した型を返す同期関数パス。
* **エラー条件 / 境界挙動：**
  * `standalone-runtime` Cargo Feature が有効な場合のみ公開されます。
  * `$main_fn()` が `Result::Err(err)` を返した場合は標準エラー出力へ `Error: {err}` を出力して終了コード `1` で終了し、パニック時は終了コード `101` で即時終了します。

### async_entry

[コード例を見る](../../examples/runtime/Runtime.md#async_entry)

```rust
#[cfg(feature = "standalone-runtime")]
#[macro_export]
macro_rules! async_entry {
    ($async_main_fn:path) => { ... };
}
```

`#![no_std]` + `#![no_main]` バイナリ向けに、`#[panic_handler]` とターゲット固有エントリポイント関数（`entry!` と同じく `mainCRTStartup` / `main` / `efi_main` / `_start`）を生成し、指定された非同期関数 `$async_main_fn` を [`dotrs::System::Threading::block_on`](../System.Threading/index.md) で完了まで駆動します。

* **引数：** `$async_main_fn:path` — 引数を取らず、[`IntoExitCode`](./types/IntoExitCode.md) を実装した型へ解決される `Future` を返す `async fn` パス。
* **境界挙動：** `uefi` / `none` のように OS スレッド生成が非対応の環境では、`block_on` がカレントスレッド単一ポーリングループへ自動的に縮退動作して完走します。

### system_allocator

[コード例を見る](../../examples/runtime/Runtime.md#system_allocator)

```rust
pub struct SystemAllocator;
```

Rust の `alloc` クレート（`Vec`, `String`, `Box`, `Arc` 等）をターゲットごとのメモリ管理基盤へ接続するゼロサイズ構造体であり、`core::alloc::GlobalAlloc` トレイトを実装します。

* **ターゲット別の実体：**
  * **Windows：** `WindowsHeapAllocator`（`GetProcessHeap` / `HeapAlloc` / `HeapFree`）。ポインタ直前に元アドレスを保持するヘッダを配置して任意アライメントの確保・解放を行います。
  * **Linux（glibc / musl）：** `LinuxLibcAllocator`（`malloc` / `posix_memalign` / `free`）。
  * **UEFI（`x86_64-unknown-uefi`）：** `UefiSystemAllocator`。`MODE_UEFI_BOOT` 中は `BootServices->AllocatePool(EfiLoaderData, ...)` / `FreePool`（8 バイト超のアライメントはオーバーアロケーション＋ヘッダ退避で保証）を使用し、[`try_enter_bare_metal_mode`](#try_enter_bare_metal_mode) 遷移後はベアメタル用フリーリストアロケータへ透過切替します。遷移後に Boot Services 由来の範囲外ポインタが `dealloc` された場合も安全に無視（no-op）します。
  * **純ベアメタル（`x86_64-unknown-none`）：** `BareMetalSystemAllocator`。[`try_init_bare_metal`](#try_init_bare_metal) で登録された静的ヒープ領域上のスピンロック保護フリーリストアロケータ（隣接ブロック結合・任意 2 のべき乗整列対応）を使用します。
* **自動登録と手動登録：** `standalone-runtime` が有効な場合は `dotrs-pal` 内で自動的に `#[global_allocator]` として登録されます。無効化時は `#[global_allocator] static ALLOCATOR: dotrs::runtime::SystemAllocator = dotrs::runtime::SystemAllocator;` のように明示登録します。

### exit_process

[コード例を見る](../../examples/runtime/Runtime.md#exit_process)

```rust
pub fn exit_process(code: u32) -> !
```

指定した終了コードで現在のプロセス／システムを即座に終了します。

* **ターゲット別挙動：**
  * **Windows：** `ExitProcess(code)`。
  * **Linux：** `_exit(code as i32)`。
  * **UEFI：** VTable の `exit_handler` が登録されていれば最優先で呼び出し、未登録時は Boot Services 中なら `BootServices->Exit`、終了コード `0` かつ `RuntimeServices` が取得可能なら `ResetSystem(EfiResetShutdown)`、それも戻らない場合は `cli; hlt` 無限ループへ入ります。
  * **純ベアメタル（`none`）：** VTable の `exit_handler` を優先呼び出しし、未登録時は `cli; hlt` 無限ループへ入ります。
* **引数：** `code: u32` — 終了コード（正常終了は `0`）。
* **戻り値：** 呼び出し元へ戻らない発散型（`!`）。
* **境界挙動：** デストラクタ（`Drop`）や出力バッファのフラッシュは自動実行されないため、必要に応じて事前に完了させてください。

### now_micros

[コード例を見る](../../examples/runtime/Runtime.md#now_micros)

```rust
pub fn now_micros() -> u64
```

単調増加クロックから経過時間（マイクロ秒単位）を取得します。

* **ターゲット別挙動：**
  * **Windows：** `QueryPerformanceCounter` / `QueryPerformanceFrequency`（取得不可時は `0`）。
  * **Linux：** `clock_gettime(CLOCK_MONOTONIC)`（失敗・負値時は `0`）。
  * **UEFI：** VTable の `monotonic_micros` フックを最優先で呼び出し、未登録時は `BootServices->Stall(1_000)` で較正した `RDTSC` 経過時間（マイクロ秒）を返します。
  * **純ベアメタル（`none`）：** VTable の `monotonic_micros` フックを最優先で呼び出し、未登録時は `arch::rdtsc() / 1_000` を返します。

### uefi_context

[コード例を見る](../../examples/runtime/Runtime.md#uefi_context)

```rust
pub fn uefi_context() -> Option<UefiContext>
```

UEFI Boot Services 有効時のみ `ImageHandle` と `SystemTable` のアドレスを保持した [`UefiContext`](./types/UefiContext.md) を返します。

* **戻り値：**
  * `x86_64-unknown-uefi` で `efi_main` 経由でコンテキスト登録済み、かつ [`try_enter_bare_metal_mode`](#try_enter_bare_metal_mode) 遷移前の場合のみ `Some(UefiContext)`。
  * Windows / Linux / `none`、および UEFI でベアメタルモードへ遷移した後は `None`。

### try_init_bare_metal

[コード例を見る](../../examples/runtime/Runtime.md#try_init_bare_metal)

```rust
pub fn try_init_bare_metal(config: BareMetalConfig) -> Result<(), RuntimeError>
```

[`BareMetalConfig`](./types/BareMetalConfig.md) で指定された静的ヒープ領域および低水準 I/O・時刻・スリープ・乱数・終了フックを内部のアトミック VTable へ登録します。

* **引数：** `config: BareMetalConfig` — ヒープ領域や各種関数ポインタフックを保持する構成オブジェクト。
* **戻り値：** 登録成功時は `Ok(())`。
* **エラー条件：**
  * Windows / Linux ホスト：常に `Err(`[`RuntimeErrorKind::UnsupportedPlatform`](./types/RuntimeError.md)`)`。
  * `uefi` / `none` で `with_heap` 指定時：サイズが `64` バイト未満（または 16 バイト境界整合後の利用可能領域が最小分割サイズ未満）なら `Err(InvalidInput)`、既にヒープ初期化済みなら `Err(AlreadyInitialized)`。

### try_enter_bare_metal_mode

[コード例を見る](../../examples/runtime/Runtime.md#try_enter_bare_metal_mode)

```rust
pub fn try_enter_bare_metal_mode() -> Result<(), RuntimeError>
```

UEFI Boot Services モードからベアメタルモードへ一方向アトミック遷移させます。遷移完了後は `uefi_context()` が `None` となり、メモリ確保・出力・時刻・乱数・FS がベアメタル経路（フリーリストアロケータおよび登録済み VTable／ドライバ）へ切り替わります。

* **戻り値：** 遷移成功時は `Ok(())`。
* **エラー条件：**
  * Windows / Linux ホスト：常に `Err(UnsupportedPlatform)`。
  * ベアメタル用ヒープが未初期化の場合：`Err(NotInitialized)`。
  * `uefi` で既にベアメタルモードへ遷移済みの場合（2 回目以降）：`Err(AlreadyInitialized)`。
  * `none` ではヒープ初期化済みであれば `Ok(())` を返します。

### try_register_fs_driver

[コード例を見る](../../examples/runtime/Runtime.md#try_register_fs_driver)

```rust
pub fn try_register_fs_driver(driver: &'static dyn BareMetalFsDriver) -> Result<(), RuntimeError>
```

ベアメタル／独自 OS 向けファイルシステムドライバ（[`BareMetalFsDriver`](./BareMetalFsDriver.md)）をアトミック VTable へ登録します。

* **引数：** `driver: &'static dyn BareMetalFsDriver` — 登録するドライバ実装の静的参照。
* **戻り値 / エラー条件：** `uefi` / `none` では登録完了後に `Ok(())`（上書き登録可）。Windows / Linux ホストでは常に `Err(UnsupportedPlatform)`。

### try_register_net_driver

[コード例を見る](../../examples/runtime/Runtime.md#try_register_net_driver)

```rust
pub fn try_register_net_driver(driver: &'static dyn BareMetalNetDriver) -> Result<(), RuntimeError>
```

ベアメタル／独自 OS 向けネットワークドライバ（[`BareMetalNetDriver`](./BareMetalNetDriver.md)）をアトミック VTable へ登録します。

* **引数：** `driver: &'static dyn BareMetalNetDriver` — 登録するドライバ実装の静的参照。
* **戻り値 / エラー条件：** `uefi` / `none` では登録完了後に `Ok(())`（上書き登録可）。Windows / Linux ホストでは常に `Err(UnsupportedPlatform)`。
