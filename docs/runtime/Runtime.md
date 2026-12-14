[仕様トップ](../index.md) > [runtime](./index.md) > Runtime ｜ [このクラスのコード例一覧へ](../../examples/runtime/Runtime.md)

# Runtime

`#![no_std]` + `#![no_main]` バイナリ向けのエントリポイント生成マクロ（`entry!`, `async_entry!`）、OS ヒープと `alloc` クレートを接続するグローバルアロケータ `SystemAllocator`、プロセス即時終了関数 `exit_process`、および単調増加マイクロ秒タイマー `now_micros` を提供します。

* **名前空間：** `dotrs::runtime`（エントリマクロはクレートルート `dotrs::{entry!, async_entry!}`）
* **対応する .NET 11 型：** なし（.NET CLR のプログラム起動・GC・`Environment.Exit`・パニック終了処理に相当する `#![no_std]` 基盤）
* **必要な Cargo Feature：** `standalone-runtime`（`entry!`・`async_entry!`・自動 `#[global_allocator]` 登録に必要。`SystemAllocator`・`exit_process`・`now_micros` は常時有効）

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点**
> * **明示的なエントリポイントとパニックハンドラ生成：** `.NET` では CLR がアプリケーションの起動と未処理例外を管理しますが、`dotrs` は `#![no_std]` + `#![no_main]` + `panic = "abort"` を前提としているため、`dotrs::entry!` / `dotrs::async_entry!` が OS 固有エントリポイント（Windows `mainCRTStartup` / Linux `main`）と `#[panic_handler]`（発生時は終了コード `101` で即時終了）を生成します。
> * **戻り値トレイトの拡張：** エントリ関数の戻り値は [`IntoExitCode`](./types/IntoExitCode.md) により `()`, `u32`, `i32`, `Result<T, E>`（`E: core::fmt::Display`）を受け付けます。`Err(err)` の場合は標準エラー出力へ `Error: {err}` を出力したうえで終了コード `1` で終了します。
> * **`cdylib` での切り離し設計：** `standalone-runtime` Feature を無効にすると、自動 `#[global_allocator]` 登録および C ABI 補助シンボル（`memcpy`, `memset`, `memcmp`, `memmove`, `strlen` 等）の定義が切り離され、ホスト側バイナリとのリンク衝突を回避できます。独立ヒープが必要な場合のみ `SystemAllocator` を手動登録します。

## API 一覧

| API | 種別 | 対応する .NET 11 要素 | 戻り値 / 型 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `dotrs::entry!` | マクロ (`standalone-runtime`) | `Main` エントリポイント | アイテム生成 | 同期エントリポイントと `#[panic_handler]` を定義 | [例](../../examples/runtime/Runtime.md#entry) |
| `dotrs::async_entry!` | マクロ (`standalone-runtime`) | `async Task Main` エントリポイント | アイテム生成 | 非同期エントリポイント（`block_on` 駆動）を定義 | [例](../../examples/runtime/Runtime.md#async_entry) |
| `SystemAllocator` | 構造体 | CLR ヒープマネージャ | `GlobalAlloc` 実装型 | Windows ヒープ / Linux `libc` ヒープ接続アロケータ | [例](../../examples/runtime/Runtime.md#system_allocator) |
| `exit_process` | 関数 | `System.Environment.Exit` | `!` | 指定した `u32` 終了コードでプロセスを即座に終了 | [例](../../examples/runtime/Runtime.md#exit_process) |
| `now_micros` | 関数 | 高精度経過時刻取得 | `u64` | 単調増加クロックの経過時間（マイクロ秒）を取得 | [例](../../examples/runtime/Runtime.md#now_micros) |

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

`#![no_std]` + `#![no_main]` バイナリ向けに、`#[panic_handler]` と OS 固有エントリポイント関数（Windows: `mainCRTStartup`、Linux: `main`）を生成し、指定された同期関数 `$main_fn` を呼び出します。

* **引数：**
  * `$main_fn:path` — 引数を取らず [`IntoExitCode`](./types/IntoExitCode.md) を実装した型を返す同期関数パス。
* **戻り値：** コンテキスト上にエントリ関数およびパニックハンドラを展開します。プロセス自体は `$main_fn()` の戻り値を `IntoExitCode::into_exit_code` で変換した `u32` コードで終了します。
* **エラー条件 / 境界挙動：**
  * `standalone-runtime` Cargo Feature が有効な場合のみ公開されます。
  * `$main_fn()` が `Result::Err(err)` を返した場合は、標準エラー出力へ `Error: {err}` を改行付きで出力し、終了コード `1` で終了します。
  * 実行中にパニックが発生した場合は、展開された `#[panic_handler]` が `dotrs::runtime::exit_process(101)` を呼び出してプロセスを即座に終了します。

### async_entry

[コード例を見る](../../examples/runtime/Runtime.md#async_entry)

```rust
#[cfg(feature = "standalone-runtime")]
#[macro_export]
macro_rules! async_entry {
    ($async_main_fn:path) => { ... };
}
```

`#![no_std]` + `#![no_main]` バイナリ向けに、`#[panic_handler]` と OS 固有エントリポイント関数を生成し、指定された非同期関数 `$async_main_fn` を [`dotrs::System::Threading::block_on`](../System.Threading/index.md) で同期的に完了まで駆動します。

* **引数：**
  * `$async_main_fn:path` — 引数を取らず、[`IntoExitCode`](./types/IntoExitCode.md) を実装した型へ解決される `Future` を返す `async fn` パス。
* **戻り値：** コンテキスト上に非同期駆動用エントリ関数およびパニックハンドラを展開します。プロセス自体は `Future` の結果を `IntoExitCode::into_exit_code` で変換した `u32` コードで終了します。
* **エラー条件 / 境界挙動：**
  * `standalone-runtime` Cargo Feature が有効な場合のみ公開されます。
  * `Result::Err(err)` 返却時は標準エラー出力へ `Error: {err}` を出力して終了コード `1` で終了し、パニック時は終了コード `101` で即時終了します。

### system_allocator

[コード例を見る](../../examples/runtime/Runtime.md#system_allocator)

```rust
pub struct SystemAllocator;
```

Rust の `alloc` クレート（`Vec`, `String`, `Box`, `Arc` 等）を OS のネイティブヒープへ接続するゼロサイズ構造体であり、`core::alloc::GlobalAlloc` トレイトを実装します。

* **プラットフォーム別の実体：**
  * **Windows：** `WindowsHeapAllocator`。`GetProcessHeap` / `HeapAlloc` / `HeapFree` を使用し、ポインタ直前に元アドレスを保持するヘッダを配置して任意アライメントの確保・解放を行います。
  * **Linux：** `LinuxLibcAllocator`。アライメント要求が `size_of::<usize>()` 以下の場合は `malloc`、それ以上は 2 のべき乗へ切り上げたうえで `posix_memalign`（サイズ 0 は最小 1 バイトに正規化）を使用し、解放時は `free` を呼び出します。
* **自動登録と手動登録：** `standalone-runtime` Feature が有効な場合は `dotrs-pal` 内部で自動的に `#[global_allocator]` として登録されます。`standalone-runtime` を無効化した `cdylib` 等で独自アロケータが必要な場合は `#[global_allocator] static ALLOCATOR: dotrs::runtime::SystemAllocator = dotrs::runtime::SystemAllocator;` のように明示登録します。
* **境界挙動：**
  * 確保サイズ計算がオーバーフローした場合や OS ヒープの取得・確保に失敗した場合はパニックせずヌルポインタを返します。
  * `dealloc` にヌルポインタが渡された場合は何もせず安全に復帰します。

### exit_process

[コード例を見る](../../examples/runtime/Runtime.md#exit_process)

```rust
pub fn exit_process(code: u32) -> !
```

指定した終了コードで現在のプロセス全体を即座に終了します。Windows では `ExitProcess(code)`、Linux では `_exit(code as i32)` を直接呼び出します。

* **引数：**
  * `code: u32` — OS に返すプロセス終了コード（通常正常終了は `0`）。
* **戻り値：** 呼び出し元へ戻らない発散型（`!`）。
* **エラー条件 / 境界挙動：**
  * OS 層を直接呼び出して即座に終了するため、ローカル変数の `Drop` デストラクタや出力ストリームのバッファフラッシュは自動実行されません。終了前に必要なフラッシュ（`Console::flush()` 等）やクリーンアップを完了させてから呼び出してください。
  * 符号付き終了コード `i32` を渡したい場合は [`Environment::exit`](../System/Environment.md#exit) も利用できます。

### now_micros

[コード例を見る](../../examples/runtime/Runtime.md#now_micros)

```rust
pub fn now_micros() -> u64
```

OS の単調増加クロックからシステム起動後の経過時間（マイクロ秒単位）を取得します。

* **引数：** なし。
* **戻り値：** 経過マイクロ秒を表す `u64` 値。
* **エラー条件 / 境界挙動：**
  * Windows では `QueryPerformanceCounter` / `QueryPerformanceFrequency` から算出したナノ秒を `1_000` で除算して返します（取得不可や周波数 `<= 0` の場合は `0`）。
  * Linux では `clock_gettime(CLOCK_MONOTONIC)` から算出したナノ秒を `1_000` で除算して返します（失敗や負値時は `0`）。
  * 経過時間の厳密な差分計算・単位変換には [`Stopwatch`](../System.Diagnostics/Stopwatch.md) の利用を推奨します。
