[仕様トップ](../../index.md) > [System.IO.Compression](../index.md) > ZstdDictTrainOptions ｜ [この型のコード例一覧へ](../../../examples/System.IO.Compression/types/ZstdDictTrainOptions.md)

# ZstdDictTrainOptions

Pure Safe Rust の FastCover Zstandard 辞書トレーナー（[`ZstdDictionary::train_with_options`](../ZstdDictionary.md#train_with_options)）へ渡す学習パラメータオプションです。すべてのビルダーメソッドが `const fn` として実装されており、コンパイル時定数としても構築できます。

* **名前空間：** `dotrs::System::IO::Compression::ZstdDictTrainOptions`（`dotrs::prelude` には収録されないため明示 `use` が必要）
* **対応する .NET 11 型：** なし（`dotrs` 独自拡張・FastCover 辞書学習オプション）
* **必要な Cargo Feature：** `compression`（`dotrs` クレート既定で有効。`dotrs-compression` 内部機能としては `zstd`）

> [!NOTE]
> **フィールド名・クランプ・検証上の注意**
> * **フィールド名 `notification_id` とメソッド名 `with_dictionary_id`：** 構造体フィールド名は `notification_id: Option<u32>` ですが、ビルダーメソッド名は [`with_dictionary_id`](#with_dictionary_id) です。直接フィールド初期化やパターンマッチを行う場合は `notification_id` を使用してください。
> * **学習時のクランプ挙動：** `kmer_len` は `6..=16`、`segment_size` は `64..=8192`（かつヘッダ予約後コンテンツ容量 `content_cap` 以下）へ学習実行時に自動クランプされます。
> * **ゼロ辞書 ID の拒否：** フォーマット済み辞書では `Dictionary_ID == 0` が RFC 8878 §5 上禁止されているため、`notification_id = Some(0)` を指定して学習を実行すると `CompressionErrorKind::InvalidParameter` が返されます。

---

## 型定義・フィールド・トレイト実装

```rust
#[derive(Clone, Copy, Debug, PartialEq, Eq)]
pub struct ZstdDictTrainOptions {
    pub kmer_len: usize,
    pub segment_size: usize,
    pub notification_id: Option<u32>,
}
```

* **導出トレイト：** `Clone`, `Copy`, `Debug`, `PartialEq`, `Eq`
* **トレイト実装：** `Default`（`ZstdDictTrainOptions::new()` を返却）

| フィールド | 型 | 既定値 | 説明 |
| :--- | :--- | :--- | :--- |
| `kmer_len` | `usize` | `8` | 共通フレーズ探索に使用する k-mer 長。学習時に `6..=16` へクランプ。 |
| `segment_size` | `usize` | `2048` | 辞書へ切り出す候補セグメント幅（バイト）。学習時に `64..=8192` かつコンテンツ容量上限 `content_cap` 以下へクランプ。 |
| `notification_id` | `Option<u32>` | `None` | 生成する辞書へ付与する明示的 `Dictionary_ID`。`None` 時は抽出コンテンツの xxHash64 由来値（結果 `0` 時は `0x4449_4354`）、`Some(0)` 時はエラー。 |

---

## メソッド一覧

すべてのメソッドが `const fn` です。

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `new` | なし（`dotrs` 独自拡張） | `Self` | 既定値（`kmer_len = 8`, `segment_size = 2048`, `notification_id = None`）で生成 | [例](../../../examples/System.IO.Compression/types/ZstdDictTrainOptions.md#new) |
| `with_kmer_len` | なし（`dotrs` 独自拡張） | `Self` | 探索 k-mer 長 `kmer_len` を設定 | [例](../../../examples/System.IO.Compression/types/ZstdDictTrainOptions.md#with_kmer_len) |
| `with_segment_size` | なし（`dotrs` 独自拡張） | `Self` | 候補セグメント幅 `segment_size` を設定 | [例](../../../examples/System.IO.Compression/types/ZstdDictTrainOptions.md#with_segment_size) |
| `with_dictionary_id` | なし（`dotrs` 独自拡張） | `Self` | 付与する辞書 ID（`notification_id`）を設定 | [例](../../../examples/System.IO.Compression/types/ZstdDictTrainOptions.md#with_dictionary_id) |

---

## メソッド詳細

### new

[コード例を見る](../../../examples/System.IO.Compression/types/ZstdDictTrainOptions.md#new)

```rust
pub const fn new() -> Self
```

既定値（`kmer_len = 8`, `segment_size = 2048`, `notification_id = None`）で `ZstdDictTrainOptions` を生成します。

* **引数：** なし
* **戻り値：** 既定設定の `ZstdDictTrainOptions`

### with_kmer_len

[コード例を見る](../../../examples/System.IO.Compression/types/ZstdDictTrainOptions.md#with_kmer_len)

```rust
pub const fn with_kmer_len(mut self, d: usize) -> Self
```

共通フレーズ探索に使用する k-mer 長（`self.kmer_len`）を設定した新しい `ZstdDictTrainOptions` を返します。

* **引数：**
  * `d: usize` — k-mer 長（学習実行時に `6..=16` へクランプ）
* **戻り値：** 更新後の `ZstdDictTrainOptions`
* **境界挙動：** 短いキーやトークンを拾いたい場合は小さめ（`6`〜`8`）、長めの定型句を優先したい場合は大きめ（`10`〜`16`）を指定します。

### with_segment_size

[コード例を見る](../../../examples/System.IO.Compression/types/ZstdDictTrainOptions.md#with_segment_size)

```rust
pub const fn with_segment_size(mut self, size: usize) -> Self
```

候補セグメント幅（`self.segment_size`）を設定した新しい `ZstdDictTrainOptions` を返します。

* **引数：**
  * `size: usize` — 切り出し候補セグメント幅（バイト。学習実行時に `64..=8192` かつ `content_cap` 以下へクランプ）
* **戻り値：** 更新後の `ZstdDictTrainOptions`
* **境界挙動：** 小さな JSON レコード群から多種のテンプレート断片を集めたい場合は `256`〜`512` 程度が適しています。

### with_dictionary_id

[コード例を見る](../../../examples/System.IO.Compression/types/ZstdDictTrainOptions.md#with_dictionary_id)

```rust
pub const fn with_dictionary_id(mut self, id: Option<u32>) -> Self
```

生成するフォーマット済み辞書へ付与する明示的 `Dictionary_ID`（`self.notification_id`）を設定した新しい `ZstdDictTrainOptions` を返します。

* **引数：**
  * `id: Option<u32>` — 非ゼロの辞書 ID、または自動生成時は `None`
* **戻り値：** 更新後の `ZstdDictTrainOptions`
* **エラー・境界挙動：** `Some(0)` を設定して [`ZstdDictionary::train_with_options`](../ZstdDictionary.md#train_with_options) を呼び出すと、`CompressionErrorKind::InvalidParameter` が返されます。
