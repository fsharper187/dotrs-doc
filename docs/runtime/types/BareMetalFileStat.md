[仕様トップ](../../index.md) > [runtime](../index.md) > BareMetalFileStat ｜ [この型のコード例一覧へ](../../../examples/runtime/types/BareMetalFileStat.md)

# BareMetalFileStat

[`BareMetalFsDriver`](../BareMetalFsDriver.md) の `file_stat` / `stat` / `read_dir` で返される軽量なファイル・ディレクトリ属性情報構造体です。あわせて、[`BareMetalFsDriver`](../BareMetalFsDriver.md) のオブジェクト安全性を保つため、`open` 用ビットフラグ定数（`OPEN_*`）と `seek` 基準定数（`SEEK_*`）も本構造体上に定義されています。

* **名前空間：** `dotrs::runtime`
* **対応する .NET 11 型：** なし（`dotrs` 独自拡張）
* **必要な Cargo Feature：** なし（常時有効。`standalone-runtime` の有効／無効を問わず全 5 ターゲットで公開）

> [!NOTE]
> **設計上の特徴**
> * **ヒープ確保なしの `Copy` 値型：** すべての構築・取得メソッドが `const fn` として実装されています。
> * **定数の配置方針：** トレイト [`BareMetalFsDriver`](../BareMetalFsDriver.md) に `pub const` を置くと dyn 互換性を失うため、`OPEN_*` / `SEEK_*` 定数を `BareMetalFileStat` の関連定数として集約しています。

## 構造体定義

```rust
#[derive(Clone, Copy, Debug, PartialEq, Eq)]
pub struct BareMetalFileStat { /* 内部フィールド非公開 */ }
```

* **導出トレイト：** `Clone`, `Copy`, `Debug`, `PartialEq`, `Eq`

## 定数一覧

| 定数 | 型 | 値 | 説明 |
| :--- | :--- | :---: | :--- |
| `OPEN_READ` | `u32` | `0x01` | 読み取りオープンフラグ（`BareMetalFsDriver::open`） |
| `OPEN_WRITE` | `u32` | `0x02` | 書き込みオープンフラグ |
| `OPEN_CREATE` | `u32` | `0x04` | ファイル不在時に新規作成 |
| `OPEN_CREATE_NEW` | `u32` | `0x08` | 新規作成専用（既存時はエラー） |
| `OPEN_TRUNCATE` | `u32` | `0x10` | 既存内容を長さ 0 へ切り詰め |
| `OPEN_APPEND` | `u32` | `0x20` | 末尾追記モード |
| `SEEK_START` | `u8` | `0` | ファイル先頭基準シーク（`BareMetalFsDriver::seek`） |
| `SEEK_CURRENT` | `u8` | `1` | 現在位置基準シーク |
| `SEEK_END` | `u8` | `2` | ファイル末尾基準シーク |

## メソッド一覧

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :---: |
| `file(len)` | なし | `Self` | 通常ファイルの属性情報を生成（`const fn`） | [例](../../../examples/runtime/types/BareMetalFileStat.md#file) |
| `directory()` | なし | `Self` | ディレクトリの属性情報を生成（`const fn`） | [例](../../../examples/runtime/types/BareMetalFileStat.md#directory) |
| `with_readonly(readonly)` | なし | `Self` | 読み取り専用属性を設定（`const fn`） | [例](../../../examples/runtime/types/BareMetalFileStat.md#with_readonly) |
| `with_modified_unix_nanos(nanos)` | なし | `Self` | 最終更新日時（Unix ナノ秒）を設定（`const fn`） | [例](../../../examples/runtime/types/BareMetalFileStat.md#with_modified_unix_nanos) |
| `len()` | なし | `u64` | ファイルサイズ（バイト）を取得（`const fn`） | [例](../../../examples/runtime/types/BareMetalFileStat.md#len) |
| `is_empty()` | なし | `bool` | サイズが `0` バイトであるか判定（`const fn`） | [例](../../../examples/runtime/types/BareMetalFileStat.md#is_empty) |
| `is_file()` | なし | `bool` | 通常ファイルであるか判定（`const fn`） | [例](../../../examples/runtime/types/BareMetalFileStat.md#is_file) |
| `is_dir()` | なし | `bool` | ディレクトリであるか判定（`const fn`） | [例](../../../examples/runtime/types/BareMetalFileStat.md#is_dir) |
| `is_readonly()` | なし | `bool` | 読み取り専用であるか判定（`const fn`） | [例](../../../examples/runtime/types/BareMetalFileStat.md#is_readonly) |
| `modified_unix_nanos()` | なし | `Option<i128>` | 最終更新日時（Unix ナノ秒）を取得（`const fn`） | [例](../../../examples/runtime/types/BareMetalFileStat.md#modified_unix_nanos) |

## メソッド詳細

### file

[コード例を見る](../../../examples/runtime/types/BareMetalFileStat.md#file)

```rust
pub const fn file(len: u64) -> Self
```

指定バイト長 `len` を持つ通常ファイル属性（`is_dir = false`, `readonly = false`, `modified_unix_nanos = None`）を生成します。

### directory

[コード例を見る](../../../examples/runtime/types/BareMetalFileStat.md#directory)

```rust
pub const fn directory() -> Self
```

サイズ `0`・読み取り専用フラグ `false`・更新日時 `None` のディレクトリ属性を生成します。

### with_readonly

[コード例を見る](../../../examples/runtime/types/BareMetalFileStat.md#with_readonly)

```rust
pub const fn with_readonly(mut self, readonly: bool) -> Self
```

読み取り専用属性フラグを上書きした新しい `BareMetalFileStat` を返します。

### with_modified_unix_nanos

[コード例を見る](../../../examples/runtime/types/BareMetalFileStat.md#with_modified_unix_nanos)

```rust
pub const fn with_modified_unix_nanos(mut self, nanos: i128) -> Self
```

最終更新日時（Unix エポック 1970-01-01T00:00:00Z からの経過ナノ秒）を `Some(nanos)` に設定した値を返します。

### len

[コード例を見る](../../../examples/runtime/types/BareMetalFileStat.md#len)

```rust
pub const fn len(&self) -> u64
```

エントリのバイトサイズを返します（ディレクトリは通常 `0`）。

### is_empty

[コード例を見る](../../../examples/runtime/types/BareMetalFileStat.md#is_empty)

```rust
pub const fn is_empty(&self) -> bool
```

`len() == 0` の場合に `true` を返します。

### is_file

[コード例を見る](../../../examples/runtime/types/BareMetalFileStat.md#is_file)

```rust
pub const fn is_file(&self) -> bool
```

通常ファイルの場合に `true` を返します。

### is_dir

[コード例を見る](../../../examples/runtime/types/BareMetalFileStat.md#is_dir)

```rust
pub const fn is_dir(&self) -> bool
```

ディレクトリの場合に `true` を返します。

### is_readonly

[コード例を見る](../../../examples/runtime/types/BareMetalFileStat.md#is_readonly)

```rust
pub const fn is_readonly(&self) -> bool
```

読み取り専用属性が設定されている場合に `true` を返します。

### modified_unix_nanos

[コード例を見る](../../../examples/runtime/types/BareMetalFileStat.md#modified_unix_nanos)

```rust
pub const fn modified_unix_nanos(&self) -> Option<i128>
```

設定済みの最終更新日時（Unix エポックナノ秒）を返します。未設定の場合は `None`。
