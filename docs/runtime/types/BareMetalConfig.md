[仕様トップ](../../index.md) > [runtime](../index.md) > BareMetalConfig ｜ [この型のコード例一覧へ](../../../examples/runtime/types/BareMetalConfig.md)

# BareMetalConfig

[`try_init_bare_metal`](../Runtime.md#try_init_bare_metal) に渡す、ベアメタル／UEFI ベアメタルモード向けランタイム構成ビルダー構造体です。静的ヒープ領域（`&'static mut [u8]`）と各種低水準フック（コンソール・時刻・スリープ・乱数・終了ハンドラ）を安全（Safe）な関数ポインタとして設定できます。

* **名前空間：** `dotrs::runtime`
* **対応する .NET 11 型：** なし（`dotrs` 独自拡張）
* **必要な Cargo Feature：** なし（常時有効。`standalone-runtime` の有効／無効を問わず全 5 ターゲットで公開）

> [!NOTE]
> **設計上の特徴**
> * **内部フィールド非公開・ビルダー構成：** 全フィールドは非公開で、`Default` および `Debug`（ヒープ長と各フックの登録有無 `bool` を出力）を実装しています。
> * **Safe なヒープ登録：** `with_heap` は `&'static mut [u8]` を受け取るため、公開 API 上に `unsafe fn` を一切設けずにフリーリストアロケータを初期化できます。
> * **部分更新のサポート：** `try_init_bare_metal` では `Some` が指定されたフックのみがアトミック VTable へ上書き登録され、`None` の項目は既存設定を維持します。

## 構造体定義

```rust
pub struct BareMetalConfig { /* 内部フィールド非公開 */ }
```

* **トレイト実装：** `Default`（`BareMetalConfig::new()` を呼ぶ）、`core::fmt::Debug`

## メソッド一覧

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :---: |
| `new()` | なし | `Self` | すべて未設定の空構成を生成（`const fn`） | [例](../../../examples/runtime/types/BareMetalConfig.md#new) |
| `with_heap(region)` | なし | `Self` | フリーリストアロケータ用の静的ヒープ領域を設定 | [例](../../../examples/runtime/types/BareMetalConfig.md#with_heap) |
| `with_console_write(f)` | なし | `Self` | 標準出力書き込みフックを設定 | [例](../../../examples/runtime/types/BareMetalConfig.md#with_console_write) |
| `with_console_error_write(f)` | なし | `Self` | 標準エラー出力書き込みフックを設定 | [例](../../../examples/runtime/types/BareMetalConfig.md#with_console_error_write) |
| `with_console_read(f)` | なし | `Self` | 標準入力読み取りフックを設定 | [例](../../../examples/runtime/types/BareMetalConfig.md#with_console_read) |
| `with_monotonic_micros(f)` | なし | `Self` | 単調増加クロック（マイクロ秒）取得フックを設定 | [例](../../../examples/runtime/types/BareMetalConfig.md#with_monotonic_micros) |
| `with_utc_unix_nanos(f)` | なし | `Self` | UTC Unix エポック経過ナノ秒取得フックを設定 | [例](../../../examples/runtime/types/BareMetalConfig.md#with_utc_unix_nanos) |
| `with_sleep_micros(f)` | なし | `Self` | マイクロ秒スリープフックを設定 | [例](../../../examples/runtime/types/BareMetalConfig.md#with_sleep_micros) |
| `with_fill_random(f)` | なし | `Self` | 暗号論的乱数バイト充填フックを設定 | [例](../../../examples/runtime/types/BareMetalConfig.md#with_fill_random) |
| `with_exit_handler(f)` | なし | `Self` | システム／プロセス終了ハンドラフックを設定 | [例](../../../examples/runtime/types/BareMetalConfig.md#with_exit_handler) |

## メソッド詳細

### new

[コード例を見る](../../../examples/runtime/types/BareMetalConfig.md#new)

```rust
pub const fn new() -> Self
```

すべてのフックおよびヒープ領域が `None` の空 `BareMetalConfig` を生成します。

### with_heap

[コード例を見る](../../../examples/runtime/types/BareMetalConfig.md#with_heap)

```rust
pub fn with_heap(mut self, region: &'static mut [u8]) -> Self
```

ベアメタルモード用フリーリストアロケータの静的ヒープ領域を指定します。

* **引数：** `region: &'static mut [u8]` — 64 バイト以上の静的バッファ（16 バイト境界整合後に 64 バイト未満となる場合も [`try_init_bare_metal`](../Runtime.md#try_init_bare_metal) で `Err(RuntimeErrorKind::InvalidInput)` を返します）。
* **エラー条件（登録時）：** 既にヒープが初期化済みの場合は `Err(RuntimeErrorKind::AlreadyInitialized)`。

### with_console_write

[コード例を見る](../../../examples/runtime/types/BareMetalConfig.md#with_console_write)

```rust
pub fn with_console_write(mut self, f: fn(&[u8]) -> Result<(), RuntimeError>) -> Self
```

標準出力（`Console::write*` 等）へ出力するバイト列を受け取るフック関数を登録します。

### with_console_error_write

[コード例を見る](../../../examples/runtime/types/BareMetalConfig.md#with_console_error_write)

```rust
pub fn with_console_error_write(mut self, f: fn(&[u8]) -> Result<(), RuntimeError>) -> Self
```

標準エラー出力（`Console::write_error*` 等）へ出力するバイト列を受け取るフック関数を登録します。

### with_console_read

[コード例を見る](../../../examples/runtime/types/BareMetalConfig.md#with_console_read)

```rust
pub fn with_console_read(mut self, f: fn(&mut [u8]) -> Result<usize, RuntimeError>) -> Self
```

標準入力からバイト列を読み取り、格納したバイト数を返すフック関数を登録します。

### with_monotonic_micros

[コード例を見る](../../../examples/runtime/types/BareMetalConfig.md#with_monotonic_micros)

```rust
pub fn with_monotonic_micros(mut self, f: fn() -> u64) -> Self
```

[`now_micros`](../Runtime.md#now_micros) および単調増加タイマー（`Stopwatch` / 非同期遅延等）が参照するマイクロ秒カウンタ取得フックを登録します。

### with_utc_unix_nanos

[コード例を見る](../../../examples/runtime/types/BareMetalConfig.md#with_utc_unix_nanos)

```rust
pub fn with_utc_unix_nanos(mut self, f: fn() -> Option<i128>) -> Self
```

Unix エポック（1970-01-01T00:00:00Z）からの UTC 経過ナノ秒を返す壁時計フックを登録します（`None` 返却時は `0` として扱われます）。

### with_sleep_micros

[コード例を見る](../../../examples/runtime/types/BareMetalConfig.md#with_sleep_micros)

```rust
pub fn with_sleep_micros(mut self, f: fn(u64)) -> Self
```

指定したマイクロ秒だけ待機するスリープフックを登録します。

### with_fill_random

[コード例を見る](../../../examples/runtime/types/BareMetalConfig.md#with_fill_random)

```rust
pub fn with_fill_random(mut self, f: fn(&mut [u8]) -> Result<(), RuntimeError>) -> Self
```

暗号論的乱数生成器（`RandomNumberGenerator` 等）が呼び出すエントロピー充填フックを登録します。

### with_exit_handler

[コード例を見る](../../../examples/runtime/types/BareMetalConfig.md#with_exit_handler)

```rust
pub fn with_exit_handler(mut self, f: fn(i32) -> !) -> Self
```

[`exit_process`](../Runtime.md#exit_process) 実行時に最優先で呼び出される発散終了ハンドラ（`i32` 終了コードを受理）を登録します。
