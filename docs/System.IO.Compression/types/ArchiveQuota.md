[仕様トップ](../../index.md) > [System.IO.Compression](../index.md) > ArchiveQuota ｜ [この型のコード例一覧へ](../../../examples/System.IO.Compression/types/ArchiveQuota.md)

# ArchiveQuota

ZIP および TAR アーカイブの展開時に展開爆弾（アーカイブボム／Zip Bomb）によるディスク・メモリ枯渇を防ぐためのリソース上限定義構造体 `ArchiveQuota` です。4 つの公開フィールドと、すべて `const fn` の 6 つの構築・設定メソッドを提供します。

* **名前空間：** `dotrs::System::IO::Compression`（`dotrs::prelude` 非収録のため明示 `use` が必要）
* **対応する .NET 11 型：** なし（`dotrs` 独自セキュリティ拡張）
* **必要な Cargo Feature：** `compression`（`dotrs` クレートの `default` / `offline` に含まれます。`default-features = false` 指定時は `features = ["compression"]` が必要）

```rust
#[derive(Clone, Copy, Debug, PartialEq, Eq)]
pub struct ArchiveQuota {
    pub max_entries: Option<usize>,
    pub max_entry_size: Option<u64>,
    pub max_total_size: Option<u64>,
    pub max_compression_ratio: Option<u32>,
}
```

> [!NOTE]
> **`.NET 11` からの仕様変更・セキュリティ設計**
> * **既定の展開爆弾防御上限：** [`ArchiveQuota::new()`](#new)（および `Default::default()`）は、最大エントリ数 `100,000` 件・1 エントリ最大展開サイズ `4 GiB`・合計最大展開サイズ `16 GiB`・最大圧縮率 `1,000` 倍を既定値として設定します。
> * **小サイズ誤検知を避ける圧縮率閾値：** `max_compression_ratio` の検査は、単一エントリの展開サイズが `64 KiB`（`65,536` バイト）を超え、かつ圧縮後サイズが `0` バイトより大きい場合にのみ `展開サイズ > 圧縮サイズ * max_compression_ratio`（飽和乗算 `saturating_mul`）で判定されます。小さな空白ファイルや構造化テキストによる誤拒否を防ぎつつ、巨大な高圧縮爆弾を確実に遮断します。
> * **オーバーフロー防御とエラー分類：** 展開処理でいずれかの上限を超過した場合、またはエントリ数・サイズ加算が `usize` / `u64` の上限をオーバーフロー（`checked_add` で検知）した場合は、[`CompressionErrorKind::QuotaExceeded`](./CompressionError.md#compressionerrorkind) を返して展開を中断します。
> * **無制限指定：** 信頼できるローカル資産等で上限を解除したい場合は [`unlimited()`](#unlimited) または個別フィールドへの `None` 指定を使用してください（ただし `usize` / `u64` の算術オーバーフロー防御は引き続き有効です）。

---

## フィールド一覧（全 4 件）

| 公開フィールド | 型 | 既定値（`new()`） | 説明 |
| :--- | :--- | :--- | :--- |
| `max_entries` | `Option<usize>` | `Some(100_000)` | 展開を許可する最大エントリ数（`None` で無制限） |
| `max_entry_size` | `Option<u64>` | `Some(4 * 1024 * 1024 * 1024)`（4 GiB） | 1 エントリあたりの最大展開バイト数（申告値・実展開値の双方を検証、`None` で無制限） |
| `max_total_size` | `Option<u64>` | `Some(16 * 1024 * 1024 * 1024)`（16 GiB） | アーカイブ全体の合計最大展開バイト数（見込み値・実展開値の双方を検証、`None` で無制限） |
| `max_compression_ratio` | `Option<u32>` | `Some(1000)` | 許容する最大圧縮率（展開サイズ / 圧縮サイズ、単体 `64 KiB` 超かつ圧縮サイズ `> 0` で適用、`None` で無制限） |

---

## 実装トレイト一覧

| トレイト | 振る舞い・備考 |
| :--- | :--- |
| `Clone`, `Copy` | 値コピー可能な軽量構造体（導出実装） |
| `Debug` | 各上限フィールドをデバッグ出力（導出実装） |
| `Default` | [`ArchiveQuota::new()`](#new) の既定安全上限を返却 |
| `PartialEq`, `Eq` | 4 フィールドすべての等価比較（導出実装） |

---

## メソッド一覧

`ArchiveQuota` が提供する全 6 公開メソッドです（すべて `const fn`）。

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `new` | 独自拡張 | `Self` | 既定の安全上限で生成します（`const fn`） | [例](../../../examples/System.IO.Compression/types/ArchiveQuota.md#new) |
| `unlimited` | 独自拡張 | `Self` | 全 4 項目を `None`（無制限）で生成します（`const fn`） | [例](../../../examples/System.IO.Compression/types/ArchiveQuota.md#unlimited) |
| `with_max_entries` | 独自拡張 | `Self` | 最大エントリ数を設定します（`const fn`） | [例](../../../examples/System.IO.Compression/types/ArchiveQuota.md#with_max_entries) |
| `with_max_entry_size` | 独自拡張 | `Self` | 1 エントリあたりの最大展開サイズを設定します（`const fn`） | [例](../../../examples/System.IO.Compression/types/ArchiveQuota.md#with_max_entry_size) |
| `with_max_total_size` | 独自拡張 | `Self` | アーカイブ全体の合計最大展開サイズを設定します（`const fn`） | [例](../../../examples/System.IO.Compression/types/ArchiveQuota.md#with_max_total_size) |
| `with_max_compression_ratio` | 独自拡張 | `Self` | 許容する最大圧縮率を設定します（`const fn`） | [例](../../../examples/System.IO.Compression/types/ArchiveQuota.md#with_max_compression_ratio) |

---

## メソッド詳細

### new
[コード例を見る](../../../examples/System.IO.Compression/types/ArchiveQuota.md#new)

```rust
pub const fn new() -> Self
```

既定の安全上限で `ArchiveQuota` を生成します。`Default::default()` と同一です。

* `max_entries: Some(100_000)`
* `max_entry_size: Some(4 * 1024 * 1024 * 1024)`（4 GiB）
* `max_total_size: Some(16 * 1024 * 1024 * 1024)`（16 GiB）
* `max_compression_ratio: Some(1000)`

* **引数：** なし
* **戻り値：** 既定安全上限の `ArchiveQuota`

### unlimited
[コード例を見る](../../../examples/System.IO.Compression/types/ArchiveQuota.md#unlimited)

```rust
pub const fn unlimited() -> Self
```

すべてのクォータ上限フィールドを `None`（無制限）に設定した `ArchiveQuota` を返します。

* **引数：** なし
* **戻り値：** 全項目 `None` の `ArchiveQuota`
* **注意点：** 信頼できない外部アーカイブへ `unlimited()` を適用すると展開爆弾攻撃に対して無防備になります。内部生成物や事前検証済みデータでのみ使用してください。

### with_max_entries
[コード例を見る](../../../examples/System.IO.Compression/types/ArchiveQuota.md#with_max_entries)

```rust
pub const fn with_max_entries(mut self, max: Option<usize>) -> Self
```

展開を許可する最大エントリ数を設定します。

* **引数：**
  * `max: Option<usize>` — 上限件数、または無制限にする場合は `None`
* **戻り値：** 設定更新後の `ArchiveQuota`
* **境界挙動：** エントリ数が `max` を超えた時点で `CompressionErrorKind::QuotaExceeded` を返します。`Some(0)` を指定すると 1 件目のエントリ開始時に即座に拒否されます。

### with_max_entry_size
[コード例を見る](../../../examples/System.IO.Compression/types/ArchiveQuota.md#with_max_entry_size)

```rust
pub const fn with_max_entry_size(mut self, max: Option<u64>) -> Self
```

1 エントリあたりの最大展開バイト数を設定します。

* **引数：**
  * `max: Option<u64>` — 上限バイト数、または無制限にする場合は `None`
* **戻り値：** 設定更新後の `ArchiveQuota`
* **境界挙動：** ヘッダの申告展開サイズと実際の展開書き出しバイト数の双方で検証され、超過時は `CompressionErrorKind::QuotaExceeded` を返します。

### with_max_total_size
[コード例を見る](../../../examples/System.IO.Compression/types/ArchiveQuota.md#with_max_total_size)

```rust
pub const fn with_max_total_size(mut self, max: Option<u64>) -> Self
```

アーカイブ全体の合計最大展開バイト数を設定します。

* **引数：**
  * `max: Option<u64>` — 合計上限バイト数、または無制限にする場合は `None`
* **戻り値：** 設定更新後の `ArchiveQuota`
* **境界挙動：** 累計展開済みバイト数に次エントリの申告サイズ（または実書き出し増分）を加えた値が `max` を超えると `CompressionErrorKind::QuotaExceeded` を返します。

### with_max_compression_ratio
[コード例を見る](../../../examples/System.IO.Compression/types/ArchiveQuota.md#with_max_compression_ratio)

```rust
pub const fn with_max_compression_ratio(mut self, ratio: Option<u32>) -> Self
```

許容する最大圧縮率（展開サイズ / 圧縮サイズ）を設定します。

* **引数：**
  * `ratio: Option<u32>` — 最大許容倍率、または圧縮率チェックを無効にする場合は `None`
* **戻り値：** 設定更新後の `ArchiveQuota`
* **境界挙動：** 検査は単一エントリの展開サイズが `64 KiB`（`65,536` バイト）を超過し、かつ累積圧縮サイズが `0` より大きいときにのみ実施されます。`next_entry > compressed_so_far.saturating_mul(u64::from(ratio))` の場合に `CompressionErrorKind::QuotaExceeded` を返します。
