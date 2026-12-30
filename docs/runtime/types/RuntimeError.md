[仕様トップ](../../index.md) > [runtime](../index.md) > RuntimeError ｜ [この型のコード例一覧へ](../../../examples/runtime/types/RuntimeError.md)

# RuntimeError (`RuntimeError`, `RuntimeErrorKind`)

ベアメタル／UEFI ランタイム基盤（[`try_init_bare_metal`](../Runtime.md#try_init_bare_metal), [`try_enter_bare_metal_mode`](../Runtime.md#try_enter_bare_metal_mode), [`try_register_fs_driver`](../Runtime.md#try_register_fs_driver), [`try_register_net_driver`](../Runtime.md#try_register_net_driver)）およびカスタムドライバ（[`BareMetalFsDriver`](../BareMetalFsDriver.md), [`BareMetalNetDriver`](../BareMetalNetDriver.md)）で使用されるエラー型群です。[`RuntimeError`](#runtimeerror) がエラー種別を保持し、[`RuntimeErrorKind`](#runtimeerrorkind) が全 13 バリアントの原因分類を表します。

* **名前空間：** `dotrs::runtime`
* **対応する .NET 11 型：** なし（`dotrs` 独自拡張）
* **必要な Cargo Feature：** なし（常時有効。`standalone-runtime` の有効／無効を問わず全 5 ターゲットで公開）

> [!NOTE]
> **設計上の特徴**
> * **ヒープ確保なしの `Copy` エラー型：** 内部フィールドは [`RuntimeErrorKind`](#runtimeerrorkind) のみで、`new` / `kind` / `message` はすべて `const fn` です。
> * **I/O 層への 1:1 マッピング：** ベアメタル／UEFI の `dotrs-pal` 内部ディスパッチャが各 `RuntimeErrorKind` を `PalErrorKind`（上位の [`IoErrorKind`](../../System.IO/types/IoError.md)）へ変換して上位 API へ伝播します。

---

## 型定義一覧

### `RuntimeError`

```rust
#[derive(Clone, Copy, Debug, PartialEq, Eq)]
pub struct RuntimeError { /* 内部フィールド非公開 */ }
```

* **導出トレイト：** `Clone`, `Copy`, `Debug`, `PartialEq`, `Eq`
* **トレイト実装：** `core::fmt::Display`（`self.message()` をそのまま出力）

### `RuntimeErrorKind`

```rust
#[derive(Clone, Copy, Debug, PartialEq, Eq, Hash)]
pub enum RuntimeErrorKind {
    UnsupportedPlatform,
    AlreadyInitialized,
    NotInitialized,
    InvalidInput,
    NotFound,
    PermissionDenied,
    AlreadyExists,
    WouldBlock,
    TimedOut,
    ConnectionRefused,
    ConnectionReset,
    AddrInUse,
    IoError,
}
```

* **導出トレイト：** `Clone`, `Copy`, `Debug`, `PartialEq`, `Eq`, `Hash`

#### 全 13 バリアント一覧

| バリアント | `message()` の戻り値 | 意味 / 主な発生条件 |
| :--- | :--- | :--- |
| `UnsupportedPlatform` | `"operation is not supported on this platform"` | ホスト OS（Windows / Linux）でのベアメタル API 呼び出しやドライバ未対応操作 |
| `AlreadyInitialized` | `"bare-metal runtime resource is already initialized"` | ヒープの二重初期化、`try_enter_bare_metal_mode()` の 2 回目以降の呼び出し |
| `NotInitialized` | `"bare-metal runtime heap is not initialized"` | ヒープ未登録の状態でベアメタルモード遷移を実行 |
| `InvalidInput` | `"invalid runtime configuration or argument"` | 64 バイト未満のヒープ領域指定や不正な引数・フラグ |
| `NotFound` | `"entity not found"` | ファイル・ディレクトリ・ハンドル等が見つからない |
| `PermissionDenied` | `"permission denied"` | 読み取り専用対象への書き込みなどアクセス権限不足 |
| `AlreadyExists` | `"entity already exists"` | `OPEN_CREATE_NEW` 等で既存ファイル・ディレクトリと衝突 |
| `WouldBlock` | `"operation would block"` | ノンブロッキング操作で待機が必要 |
| `TimedOut` | `"operation timed out"` | ネットワーク・I/O 操作がタイムアウト |
| `ConnectionRefused` | `"connection refused"` | 接続先により接続が拒否された |
| `ConnectionReset` | `"connection reset"` | 相手側により接続がリセットされた |
| `AddrInUse` | `"address already in use"` | バインド対象のアドレス／ポートが既に使用中 |
| `IoError` | `"input/output error"` | 上記に該当しない一般的な入出力エラー |

---

## メソッド一覧

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :---: |
| `new(kind)` | なし | `Self` | エラー分類から `RuntimeError` を生成（`const fn`） | [例](../../../examples/runtime/types/RuntimeError.md#new) |
| `kind()` | なし | `RuntimeErrorKind` | 保持しているエラー分類を返す（`const fn`） | [例](../../../examples/runtime/types/RuntimeError.md#kind) |
| `message()` | なし | `&'static str` | エラー分類に対応する固定説明文字列を返す（`const fn`） | [例](../../../examples/runtime/types/RuntimeError.md#message) |

## メソッド詳細

### new

[コード例を見る](../../../examples/runtime/types/RuntimeError.md#new)

```rust
pub const fn new(kind: RuntimeErrorKind) -> Self
```

指定された [`RuntimeErrorKind`](#runtimeerrorkind) から `RuntimeError` を生成します。

### kind

[コード例を見る](../../../examples/runtime/types/RuntimeError.md#kind)

```rust
pub const fn kind(&self) -> RuntimeErrorKind
```

エラーの分類バリアントを返します。

### message

[コード例を見る](../../../examples/runtime/types/RuntimeError.md#message)

```rust
pub const fn message(&self) -> &'static str
```

エラー分類に対応する固定の静的説明文字列（ASCII 英語メッセージ）を返します。`Display` 実装でも同じ文字列が出力されます。
