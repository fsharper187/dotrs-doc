[仕様トップ](../index.md) > [System.IO.Compression](./index.md) > ZstdDictionary ｜ [このクラスのコード例一覧へ](../../examples/System.IO.Compression/ZstdDictionary.md)

# ZstdDictionary

RFC 8878 §5 準拠の Zstandard 辞書（フォーマット済み辞書および Raw 辞書）を表現する `ZstdDictionary` と、フォーマット済み辞書マジックナンバー定数 `ZSTD_DICT_MAGIC` を提供します。小サイズ JSON やログ等の繰り返し構造を持つデータ群に対して、Pure Safe Rust の FastCover アルゴリズムで辞書を学習し、[`ZstandardStream`](./ZstandardStream.md)・[`zstd_compress_with_dict`](./ZstandardStream.md#zstd_compress_with_dict)・[`ZstdEncoder`](./types/ZstdCodecsAndOptions.md)・[`ZstdDecoder`](./types/ZstdCodecsAndOptions.md) と組み合わせて高い圧縮率を得られます。

* **名前空間：** `dotrs::System::IO::Compression`（`dotrs::prelude` には収録されないため明示 `use` が必要）
* **対応する .NET 11 型：** なし（`dotrs` 独自拡張・RFC 8878 §5 準拠）
* **必要な Cargo Feature：** `compression`（`dotrs` クレート既定で有効。`dotrs-compression` 内部機能としては `zstd`）

> [!NOTE]
> **設計上の特徴と制限**
> * **2 種類の辞書形式：**
>   * **フォーマット済み辞書（`is_formatted() == true`）：** 先頭マジックナンバー `0xEC30_A437`（LE）、非ゼロの `Dictionary_ID`、Huffman 重みヘッダ、FSE テーブル（`Offset` → `Match_Length` → `Literal_Length` の RFC 8878 §5.1 順）、初期 `Repeated_Offsets` 3 値（各 4 バイト LE）、および 1 バイト以上の辞書コンテンツで構成されます。
>   * **Raw 辞書（`is_formatted() == false`）：** 任意の 1 バイト以上の生バイト列をプレフィックスとして保持します（`dictionary_id == 0` も許容、初期 `Repeated_Offsets` は `[1, 4, 8]`）。[`from_raw`](#from_raw) は先頭 4 バイトが `ZSTD_DICT_MAGIC` であっても Raw 辞書として扱います。
> * **FastCover 学習の上限・クランプ動作：** [`train`](#train) / [`train_with_options`](#train_with_options) は、k-mer スコア収集および候補抽出で先頭 `512 KiB`、エントロピー統計収集で先頭 `64 KiB` までを走査します。抽出された高スコアの共通フレーズは、マッチ参照距離を最小化するために `content` の末尾側へ配置されます。
> * **検証済みパース：** [`parse`](#parse) はマジック・非ゼロ ID・Huffman/FSE テーブル・初期 `Repeated_Offsets`（`1 <= r <= content.len()`）の妥当性をすべて検証し、不正データは `CompressionErrorKind::CorruptData` で拒否します。

---

## 定数一覧

| 定数 | 型・値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- |
| `ZSTD_DICT_MAGIC` | `pub const ZSTD_DICT_MAGIC: u32 = 0xEC30_A437` | RFC 8878 §5 フォーマット済み Zstandard 辞書のマジックナンバー（リトルエンディアン 4 バイト：`[0x37, 0xA4, 0x30, 0xEC]`） | [例](../../examples/System.IO.Compression/ZstdDictionary.md#zstd_dict_magic) |

---

## 型定義・トレイト実装

```rust
#[derive(Clone, Debug, PartialEq, Eq)]
pub struct ZstdDictionary { /* 内部フィールド非公開 */ }
```

* **導出トレイト：** `Clone`, `Debug`, `PartialEq`, `Eq`
* **未実装の標準トレイト：** `Copy`, `Default`

---

## メソッド一覧

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `parse` | なし（`dotrs` 独自拡張） | `CompressionResult<Self>` | バイト列をフォーマット済み辞書または Raw 辞書として解析 | [例](../../examples/System.IO.Compression/ZstdDictionary.md#parse) |
| `from_raw` | なし（`dotrs` 独自拡張） | `CompressionResult<Self>` | 生バイト列から Raw 辞書を生成（マジック開始でも Raw 維持） | [例](../../examples/System.IO.Compression/ZstdDictionary.md#from_raw) |
| `train` | なし（`dotrs` 独自拡張） | `CompressionResult<Self>` | 既定オプションの FastCover でフォーマット済み辞書を学習 | [例](../../examples/System.IO.Compression/ZstdDictionary.md#train) |
| `train_with_options` | なし（`dotrs` 独自拡張） | `CompressionResult<Self>` | [`ZstdDictTrainOptions`](./types/ZstdDictTrainOptions.md) 指定で FastCover 辞書学習 | [例](../../examples/System.IO.Compression/ZstdDictionary.md#train_with_options) |
| `dictionary_id` | なし（`dotrs` 独自拡張） | `u32` | 辞書 ID を取得（Raw 辞書未指定時は `0`、`const fn`） | [例](../../examples/System.IO.Compression/ZstdDictionary.md#dictionary_id) |
| `is_formatted` | なし（`dotrs` 独自拡張） | `bool` | RFC 8878 §5 フォーマット済み辞書かを判定（`const fn`） | [例](../../examples/System.IO.Compression/ZstdDictionary.md#is_formatted) |
| `content` | なし（`dotrs` 独自拡張） | `&[u8]` | 辞書のプレフィックスコンテンツバイト列への参照を返却 | [例](../../examples/System.IO.Compression/ZstdDictionary.md#content) |
| `to_bytes` | なし（`dotrs` 独自拡張） | `CompressionResult<Vec<u8>>` | フォーマット済み形式または生バイト列へ直列化 | [例](../../examples/System.IO.Compression/ZstdDictionary.md#to_bytes) |

---

## メソッド・定数詳細

### zstd_dict_magic

[コード例を見る](../../examples/System.IO.Compression/ZstdDictionary.md#zstd_dict_magic)

```rust
pub const ZSTD_DICT_MAGIC: u32 = 0xEC30_A437;
```

RFC 8878 §5 フォーマット済み Zstandard 辞書の先頭 4 バイトにリトルエンディアンで格納されるマジックナンバーです。[`parse`](#parse) は入力先頭 4 バイトが本定数と一致するかどうかでフォーマット済み辞書か Raw 辞書かを判別します。

### parse

[コード例を見る](../../examples/System.IO.Compression/ZstdDictionary.md#parse)

```rust
pub fn parse(bytes: &[u8]) -> CompressionResult<Self>
```

バイト列から `ZstdDictionary` を解析します。先頭 4 バイトがリトルエンディアンで `ZSTD_DICT_MAGIC`（`0xEC30_A437`）と一致する場合は RFC 8878 §5 フォーマット済み辞書として厳密に解析し、一致しない場合（4 バイト未満を含む）は `dictionary_id = 0` の Raw 辞書として [`from_raw`](#from_raw) へ委譲します。

* **引数：**
  * `bytes: &[u8]` — 解析対象の辞書バイト列
* **戻り値：** 検証済みの `ZstdDictionary`
* **エラー条件（すべて `CompressionErrorKind::CorruptData`）：**
  * `bytes` が空スライス
  * フォーマット済み辞書で `Dictionary_ID` が不足している、または `0` である
  * Huffman 重みヘッダ、または `Offset`（最大シンボル `31`・最大ログ `8`）/ `Match_Length`（最大シンボル `52`・最大ログ `9`）/ `Literal_Length`（最大シンボル `35`・最大ログ `9`）のいずれかの FSE テーブルが欠落または破損している
  * 初期 `Repeated_Offset[0..3]`（各 4 バイト LE）が不足している、またはいずれかが `0` もしくは `content.len()` を超えている
  * ヘッダ解析後のコンテンツ領域が 0 バイトである

### from_raw

[コード例を見る](../../examples/System.IO.Compression/ZstdDictionary.md#from_raw)

```rust
pub fn from_raw(content: &[u8], dictionary_id: u32) -> CompressionResult<Self>
```

任意の生バイト列から Raw Zstandard 辞書を生成します。先頭 4 バイトが `ZSTD_DICT_MAGIC` と一致していてもフォーマット済み辞書としては解釈せず、そのまま Raw 辞書として保持します。

* **引数：**
  * `content: &[u8]` — プレフィックスとして用いる生バイト列（1 バイト以上必須）
  * `dictionary_id: u32` — 辞書 ID（未指定時は `0`）
* **戻り値：** `is_formatted() == false`、初期 `Repeated_Offsets = [1, 4, 8]` の `ZstdDictionary`
* **エラー条件：** `content` が空の場合は `CompressionErrorKind::InvalidParameter`。

### train

[コード例を見る](../../examples/System.IO.Compression/ZstdDictionary.md#train)

```rust
pub fn train(samples: &[&[u8]], max_dict_size: usize) -> CompressionResult<Self>
```

サンプルバイト列群から、既定オプション（[`ZstdDictTrainOptions::new()`](./types/ZstdDictTrainOptions.md#new)：`kmer_len = 8`, `segment_size = 2048`, `notification_id = None`）を用いた FastCover アルゴリズムでフォーマット済み辞書を学習します。動作・エラー条件は [`train_with_options`](#train_with_options) と同一です。

* **引数：**
  * `samples: &[&[u8]]` — 学習用サンプル群
  * `max_dict_size: usize` — フォーマット済み直列化後の最大辞書バイトサイズ（`256` 以上必須）
* **戻り値：** 学習・自己検証済みのフォーマット済み `ZstdDictionary`
* **エラー条件：** [`train_with_options`](#train_with_options) と同一（空サンプル、合計 64 バイト未満、`max_dict_size < 256` 等で `InvalidParameter`）。

### train_with_options

[コード例を見る](../../examples/System.IO.Compression/ZstdDictionary.md#train_with_options)

```rust
pub fn train_with_options(
    samples: &[&[u8]],
    max_dict_size: usize,
    options: ZstdDictTrainOptions,
) -> CompressionResult<Self>
```

サンプルバイト列群と [`ZstdDictTrainOptions`](./types/ZstdDictTrainOptions.md) から FastCover アルゴリズムでフォーマット済み辞書を学習します。生成された辞書は内部で [`parse`](#parse) による自己検証を経て返却されます。

* **引数：**
  * `samples: &[&[u8]]` — 学習用サンプル群
  * `max_dict_size: usize` — フォーマット済み直列化後の最大辞書サイズ（`256` 以上必須）
  * `options: ZstdDictTrainOptions` — 学習パラメータ（`kmer_len`, `segment_size`, `notification_id`）
* **戻り値：** 学習・自己検証済みのフォーマット済み `ZstdDictionary`
* **学習アルゴリズム詳細・境界挙動：**
  * `kmer_len` は `6..=16` にクランプされます。
  * ヘッダ予約領域 `header_reserve = 256.min(max_dict_size / 2)` を確保した残り `content_cap = max_dict_size.saturating_sub(header_reserve).max(1)` がコンテンツ容量の上限となり、`segment_size` は `64..=8192` かつ `content_cap` 以下にクランプされます。
  * k-mer 出現頻度収集と候補セグメント抽出は先頭 `512 KiB` までを走査し、2 サンプル以上に出現する k-mer を共通利得として評価します。重複シグネチャ（XxHash64）および同一サンプル内の重複区間は除外され、高スコアのセグメントほど `content` 末尾側へ配置されます。
  * 抽出コンテンツが `64.min(content_cap)` バイト未満の場合は、サンプル先頭から補完します。
  * エントロピー統計（Huffman / FSE テーブル構築）は先頭 `64 KiB` までのサンプルから収集します。
  * `options.notification_id` が `None` の場合、`content` の XxHash64 の上下 32 bit を XOR した値を辞書 ID に設定します（結果が `0` の場合は `0x4449_4354` を採用）。
  * 最終的な「ヘッダ + 初期 `Repeated_Offsets` 12 バイト + `content`」が `max_dict_size` を超える場合は、`content` 先頭を切り詰めて収めます（最低 1 バイトを保持）。
* **エラー条件（`CompressionErrorKind::InvalidParameter` 等）：**
  * `samples` が空
  * 全サンプルの合計長が `64` バイト未満
  * `max_dict_size` が `256` 未満
  * `options.notification_id` が `Some(0)`
  * 有効な辞書コンテンツを抽出できない場合、またはエントロピーテーブル構築・自己検証失敗時

### dictionary_id

[コード例を見る](../../examples/System.IO.Compression/ZstdDictionary.md#dictionary_id)

```rust
pub const fn dictionary_id(&self) -> u32
```

辞書に割り当てられている `Dictionary_ID` を返します。フォーマット済み辞書では常に非ゼロ、Raw 辞書で未指定の場合は `0` を返します。`const` コンテキストでも呼び出し可能です。

* **引数：** なし
* **戻り値：** 辞書 ID（`u32`）

### is_formatted

[コード例を見る](../../examples/System.IO.Compression/ZstdDictionary.md#is_formatted)

```rust
pub const fn is_formatted(&self) -> bool
```

本インスタンスが RFC 8878 §5 フォーマット済み辞書（Huffman / FSE テーブル・初期 `Repeated_Offsets` 付き）であれば `true`、Raw 辞書であれば `false` を返します。`const` コンテキストでも呼び出し可能です。

* **引数：** なし
* **戻り値：** フォーマット済み辞書の場合 `true`

### content

[コード例を見る](../../examples/System.IO.Compression/ZstdDictionary.md#content)

```rust
pub fn content(&self) -> &[u8]
```

辞書のプレフィックスコンテンツバイト列への不変スライスを返します。

* **引数：** なし
* **戻り値：** 辞書コンテンツ `&[u8]`（公開 API 経由で生成した辞書は常に 1 バイト以上）

### to_bytes

[コード例を見る](../../examples/System.IO.Compression/ZstdDictionary.md#to_bytes)

```rust
pub fn to_bytes(&self) -> CompressionResult<Vec<u8>>
```

辞書をバイト列へ直列化します。フォーマット済み辞書は `ZSTD_DICT_MAGIC` ヘッダ付きの RFC 8878 §5 バイナリ形式で出力し、[`parse`](#parse) で完全復元できます。Raw 辞書の場合は `self.content()` の複製をそのまま返します。

* **引数：** なし
* **戻り値：** 直列化された辞書バイト列 `Vec<u8>`
* **エラー条件：** フォーマット済み辞書で `dictionary_id == 0` の場合、または内部 Huffman / FSE テーブルが欠落・不正な場合は `CompressionErrorKind::InvalidParameter` 等を返します（公開 API 経由の通常利用では発生しません）。
