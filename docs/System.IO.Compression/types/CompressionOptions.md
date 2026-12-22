[仕様トップ](../../index.md) > [System.IO.Compression](../index.md) > CompressionOptions ｜ [この型のコード例一覧へ](../../../examples/System.IO.Compression/types/CompressionOptions.md)

# CompressionOptions (`CompressionMode`, `CompressionLevel`, `FlushMode`)

`dotrs::System::IO::Compression` のストリーム API（[`GZipStream`](../GZipStream.md) 等）および低レベルエンコーダ（[`GZipEncoder`](./GZipTypes.md#gzipencoder) 等）で共通利用される基本動作モード [`CompressionMode`](#compressionmode)、圧縮レベル指定 [`CompressionLevel`](#compressionlevel)、およびフラッシュ制御モード [`FlushMode`](#flushmode) をまとめた補助型ページです。

* **名前空間：** `dotrs::System::IO::Compression::{CompressionMode, CompressionLevel, FlushMode}`（`dotrs::prelude` 非収録のため明示 `use` が必要）
* **対応する .NET 11 型：** `System.IO.Compression.CompressionMode` / `System.IO.Compression.CompressionLevel`（`FlushMode` および `CompressionLevel::Level(i32)`・変換メソッド群は dotrs 独自拡張）
* **必要な Cargo Feature：** `compression`（`dotrs` クレートの `default` / `offline` に含まれます。`default-features = false` 指定時は `features = ["compression"]` が必要）

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点**
> * **直接数値指定とクランプ変換：** .NET 11 の `CompressionLevel` は 4 種類の列挙値（`Optimal` / `Fastest` / `NoCompression` / `SmallestSize`）のみですが、`dotrs` ではコーデック固有の数値レベルを直接渡せる `Level(i32)` バリアントを追加しています。範囲外の整数を指定してもパニックやエラーにならず、`to_deflate_level()` では `0..=9`、`to_zstd_level()` では `1..=22` の有効範囲へ安全にクランプされます。
> * **既定値 (`Default`) の実装：** 全 3 列挙型が `Default` を実装しており、`CompressionMode::Decompress`・`CompressionLevel::Optimal`・`FlushMode::None` が既定値です。
> * **フラッシュ制御の明示化：** 低レベルエンコーダの `encode_step` で利用する `FlushMode` を型として独立させており、`None`（継続入力）・`Sync`（バイト境界フラッシュ）・`Finish`（終端確定）を明示的に切り替えられます。

---

## 型定義一覧

### `CompressionMode`

[コード例を見る](../../../examples/System.IO.Compression/types/CompressionOptions.md#compressionmode_usage)

ストリームの動作モード（圧縮または展開）を表す列挙型です。固有のメソッドはありません。

```rust
#[derive(Clone, Copy, Debug, Default, PartialEq, Eq)]
pub enum CompressionMode {
    #[default]
    Decompress,
    Compress,
}
```

* **導出トレイト：** `Clone`, `Copy`, `Debug`, `Default`, `PartialEq`, `Eq`

#### バリアント一覧（全 2 件）

| バリアント | 既定値 | 対応する .NET 11 値 | 説明 |
| :--- | :--- | :--- | :--- |
| `Decompress` | 既定 | `CompressionMode.Decompress` | 圧縮データを元のデータへ展開（解凍）します。 |
| `Compress` | — | `CompressionMode.Compress` | 入力データを圧縮します。 |

### `CompressionLevel`

圧縮レベルを指定する列挙型です。Deflate / ZLib / GZip 系および Zstandard 系へ変換するための `const fn` メソッドを 2 件備えています。

```rust
#[derive(Clone, Copy, Debug, Default, PartialEq, Eq)]
pub enum CompressionLevel {
    NoCompression,
    Fastest,
    #[default]
    Optimal,
    SmallestSize,
    Level(i32),
}
```

* **導出トレイト：** `Clone`, `Copy`, `Debug`, `Default`, `PartialEq`, `Eq`

#### バリアント一覧（全 5 件）

| バリアント | ペイロード | 既定値 | 対応する .NET 11 値 | Deflate / ZLib / GZip | Zstandard | 説明 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `NoCompression` | なし | — | `CompressionLevel.NoCompression` | `0` | `1` | 無圧縮（格納のみ、または最小オーバーヘッド） |
| `Fastest` | なし | — | `CompressionLevel.Fastest` | `1` | `1` | 速度優先の最速圧縮 |
| `Optimal` | なし | 既定 | `CompressionLevel.Optimal` | `6` | `3` | 速度と圧縮率のバランスを取った標準設定 |
| `SmallestSize` | なし | — | `CompressionLevel.SmallestSize` | `9` | `19` | 圧縮率優先の最大圧縮 |
| `Level` | `i32` | — | なし（dotrs 独自拡張） | `0..=9` にクランプ | `1..=22` にクランプ | コーデック固有の数値レベル直接指定 |

### `FlushMode`

[コード例を見る](../../../examples/System.IO.Compression/types/CompressionOptions.md#flushmode_usage)

低レベルエンコーダ（[`GZipEncoder::encode_step`](./GZipTypes.md#gzipencoder_encode_step) 等）におけるフラッシュ制御モードを表す列挙型です。固有のメソッドはありません。

```rust
#[derive(Clone, Copy, Debug, Default, PartialEq, Eq)]
pub enum FlushMode {
    #[default]
    None,
    Sync,
    Finish,
}
```

* **導出トレイト：** `Clone`, `Copy`, `Debug`, `Default`, `PartialEq`, `Eq`

#### バリアント一覧（全 3 件）

| バリアント | 既定値 | 説明 |
| :--- | :--- | :--- |
| `None` | 既定 | 通常の継続入力（必要に応じて内部バッファへ蓄積） |
| `Sync` | — | これまで入力されたデータをバイト境界までフラッシュ出力します。 |
| `Finish` | — | 入力の終端を通知し、ストリームの終端ヘッダ・フッタを確定します。 |

---

## メソッド一覧

`CompressionLevel` が提供する公開メソッド（全 2 件）です。`CompressionMode` および `FlushMode` に固有メソッドはありません。

| メソッド | 型 | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `to_deflate_level` | `CompressionLevel` | なし（dotrs 独自拡張） | `u8` | Deflate / ZLib / GZip 用の数値レベル（`0..=9`）へ変換（`const fn`） | [例](../../../examples/System.IO.Compression/types/CompressionOptions.md#compressionlevel_to_deflate_level) |
| `to_zstd_level` | `CompressionLevel` | なし（dotrs 独自拡張） | `i32` | Zstandard 用の数値レベル（`1..=22`）へ変換（`const fn`） | [例](../../../examples/System.IO.Compression/types/CompressionOptions.md#compressionlevel_to_zstd_level) |

---

## メソッド詳細

### compressionlevel_to_deflate_level

[コード例を見る](../../../examples/System.IO.Compression/types/CompressionOptions.md#compressionlevel_to_deflate_level)

```rust
pub const fn to_deflate_level(self) -> u8
```

`CompressionLevel` を Deflate / ZLib / GZip 用の圧縮レベル（`0..=9` の `u8`）へ変換します。`const fn` として定義されています。

* **引数：** なし（`self` を値受け取り）
* **戻り値：**
  * `NoCompression` → `0`
  * `Fastest` → `1`
  * `Optimal` → `6`
  * `SmallestSize` → `9`
  * `Level(n)` → `n <= 0` なら `0`、`n >= 9` なら `9`、それ以外は `n as u8`
* **境界挙動：** 負値（例：`Level(-10)`）や `9` を超える値（例：`Level(100)`）を渡してもエラーにならず、それぞれ `0`・`9` に安全にクランプされます。

### compressionlevel_to_zstd_level

[コード例を見る](../../../examples/System.IO.Compression/types/CompressionOptions.md#compressionlevel_to_zstd_level)

```rust
pub const fn to_zstd_level(self) -> i32
```

`CompressionLevel` を Zstandard 用の圧縮レベル（`1..=22` の `i32`）へ変換します。`const fn` として定義されています。

* **引数：** なし（`self` を値受け取り）
* **戻り値：**
  * `NoCompression` → `1`
  * `Fastest` → `1`
  * `Optimal` → `3`
  * `SmallestSize` → `19`
  * `Level(n)` → `n <= 1` なら `1`、`n >= 22` なら `22`、それ以外は `n`
* **境界挙動：** `0` 以下（例：`Level(-10)`・`Level(0)`）や `22` を超える値（例：`Level(100)`）を渡してもエラーにならず、それぞれ `1`・`22` に安全にクランプされます。
