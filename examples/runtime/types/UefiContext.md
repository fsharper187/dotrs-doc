[サンプル集トップ](../../index.md) > [runtime](../index.md) > UefiContext ｜ [仕様リファレンスへ戻る](../../../docs/runtime/types/UefiContext.md)

# UefiContext コード例

## from_raw_addrs

[仕様を見る](../../../docs/runtime/types/UefiContext.md#from_raw_addrs)

```rust
use dotrs::runtime::UefiContext;

pub fn build_context(image_handle: usize, system_table: usize) -> UefiContext {
    UefiContext::from_raw_addrs(image_handle, system_table)
}
```

## image_handle_addr

[仕様を見る](../../../docs/runtime/types/UefiContext.md#image_handle_addr)

```rust
use dotrs::runtime::UefiContext;

pub fn read_image_handle_addr(ctx: UefiContext) -> usize {
    ctx.image_handle_addr()
}
```

## system_table_addr

[仕様を見る](../../../docs/runtime/types/UefiContext.md#system_table_addr)

```rust
use dotrs::runtime::UefiContext;

pub fn read_system_table_addr(ctx: UefiContext) -> usize {
    ctx.system_table_addr()
}
```

## image_handle_ptr

[仕様を見る](../../../docs/runtime/types/UefiContext.md#image_handle_ptr)

```rust
use core::ffi::c_void;
use dotrs::runtime::UefiContext;

pub fn read_image_handle_ptr(ctx: UefiContext) -> *mut c_void {
    ctx.image_handle_ptr()
}
```

## system_table_ptr

[仕様を見る](../../../docs/runtime/types/UefiContext.md#system_table_ptr)

```rust
use core::ffi::c_void;
use dotrs::runtime::UefiContext;

pub fn read_system_table_ptr(ctx: UefiContext) -> *mut c_void {
    ctx.system_table_ptr()
}
```
