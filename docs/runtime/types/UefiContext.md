[仕様トップ](../../index.md) > [runtime](../index.md) > UefiContext ｜ [この型のコード例一覧へ](../../../examples/runtime/types/UefiContext.md)

# UefiContext

UEFI エントリポイント（`efi_main`）へ渡された `ImageHandle` と `SystemTable` のアドレスを保持する軽量構造体です。[`uefi_context`](../Runtime.md#uefi_context) から取得できます。

* **名前空間：** `dotrs::runtime`
* **対応する .NET 11 型：** なし（`dotrs` 独自拡張）
* **必要な Cargo Feature：** なし（常時有効。`standalone-runtime` の有効／無効を問わず全 5 ターゲットで公開）

> [!NOTE]
> **安全性の設計ポイント**
> * **生ポインタではなく `usize` で保持：** 内部フィールドを `usize` とすることで、`unsafe impl Send / Sync` を書くことなく Safe なまま `Clone + Copy + Send + Sync` を満たします。
> * **Boot Services 有効期間のみ取得可能：** [`uefi_context`](../Runtime.md#uefi_context) は `x86_64-unknown-uefi` の Boot Services モード中のみ `Some(UefiContext)` を返し、Windows / Linux / `none` 環境および [`try_enter_bare_metal_mode`](../Runtime.md#try_enter_bare_metal_mode) 遷移後は `None` を返します。

## 構造体定義

```rust
#[derive(Clone, Copy, Debug, PartialEq, Eq)]
pub struct UefiContext { /* 内部フィールド非公開 */ }
```

* **導出トレイト：** `Clone`, `Copy`, `Debug`, `PartialEq`, `Eq`

## メソッド一覧

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :---: |
| `from_raw_addrs(image_handle, system_table)` | なし | `Self` | 生アドレス値から `UefiContext` を生成（`const fn`） | [例](../../../examples/runtime/types/UefiContext.md#from_raw_addrs) |
| `image_handle_addr()` | なし | `usize` | `ImageHandle` のアドレス値を返す（`const fn`） | [例](../../../examples/runtime/types/UefiContext.md#image_handle_addr) |
| `system_table_addr()` | なし | `usize` | `SystemTable` のアドレス値を返す（`const fn`） | [例](../../../examples/runtime/types/UefiContext.md#system_table_addr) |
| `image_handle_ptr()` | なし | `*mut c_void` | `ImageHandle` を生ポインタとして返す | [例](../../../examples/runtime/types/UefiContext.md#image_handle_ptr) |
| `system_table_ptr()` | なし | `*mut c_void` | `SystemTable` を生ポインタとして返す | [例](../../../examples/runtime/types/UefiContext.md#system_table_ptr) |

## メソッド詳細

### from_raw_addrs

[コード例を見る](../../../examples/runtime/types/UefiContext.md#from_raw_addrs)

```rust
pub const fn from_raw_addrs(image_handle: usize, system_table: usize) -> Self
```

`ImageHandle` および `SystemTable` の数値アドレス（`usize`）から `UefiContext` を構築します。

### image_handle_addr

[コード例を見る](../../../examples/runtime/types/UefiContext.md#image_handle_addr)

```rust
pub const fn image_handle_addr(&self) -> usize
```

保持している UEFI `ImageHandle` のアドレス値を返します。

### system_table_addr

[コード例を見る](../../../examples/runtime/types/UefiContext.md#system_table_addr)

```rust
pub const fn system_table_addr(&self) -> usize
```

保持している UEFI `SystemTable` のアドレス値を返します。

### image_handle_ptr

[コード例を見る](../../../examples/runtime/types/UefiContext.md#image_handle_ptr)

```rust
pub fn image_handle_ptr(&self) -> *mut c_void
```

`ImageHandle` アドレスを `*mut core::ffi::c_void` ポインタとして返します。ポインタの生成自体は Safe ですが、参照外しには外部 FFI クレート等での適切な検証が必要です。

### system_table_ptr

[コード例を見る](../../../examples/runtime/types/UefiContext.md#system_table_ptr)

```rust
pub fn system_table_ptr(&self) -> *mut c_void
```

`SystemTable` アドレスを `*mut core::ffi::c_void` ポインタとして返します。
