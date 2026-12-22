[仕様トップ](../../index.md) > [System.IO.Compression](../index.md) > ZstdCodecsAndOptions ｜ [この型のコード例一覧へ](../../../examples/System.IO.Compression/types/ZstdCodecsAndOptions.md)

# ZstdCodecsAndOptions

RFC 8878 Zstandard 形式の低レベル Sans-I/O コーデック（`ZstdEncoder`, `ZstdDecoder`）およびその動作オプション型（`ZstdEncoderOptions`, `ZstdDecoderOptions`）をまとめたリファレンスです。[`ZstandardStream`](../ZstandardStream.md) を介さずに、自前のバッファリング・非同期ランタイム・プロトコル層へ直接組み込む場合や、詳細オプションを指定して [`ZstandardStream::with_encoder_options`](../ZstandardStream.md#with_encoder_options) / [`with_decoder_options`](../ZstandardStream.md#with_decoder_options) を構築する場合に使用します。

* **名前空間：** `dotrs::System::IO::Compression`（`dotrs::prelude` には収録されないため明示 `use` が必要）
* **対応する .NET 11 型：** なし（`dotrs` 独自拡張・RFC 8878 準拠 Sans-I/O コーデック）
* **必要な Cargo Feature：** `compression`（`dotrs` クレート既定で有効。`dotrs-compression` 内部機能としては `zstd`）

> [!NOTE]
> **仕様上の重要な注意点・セキュリティ設計**
> * **`ZstdEncoder` は `Default` 未実装：** `ZstdEncoder` は生成時に圧縮レベルの選択を必須とするため `Default` を実装していません。標準設定で生成する場合は `ZstdEncoder::new(CompressionLevel::Optimal)` を呼び出してください（`ZstdDecoder`・`ZstdEncoderOptions`・`ZstdDecoderOptions` は `Default` 実装済みです）。
> * **`reset()` 時の辞書保持仕様の非対称性：**
>   * [`ZstdEncoder::reset`](#zstdencoder_reset) は履歴バッファ・`dict_id`・エントロピーテーブルを含む全内部状態をクリアするため、[`ZstdEncoder::with_dictionary`](#zstdencoder_with_dictionary) で組み込んだ辞書状態も解除されます。
>   * [`ZstdDecoder::reset`](#zstddecoder_reset) は設定済み `options` および辞書データ（`dict_id`・コンテンツ・Huffman/FSE 表・初期 `Repeated_Offsets`）を保持したまま、進行状態・`frame_count`・累計展開バイト数・xxHash64・リングウィンドウのみを初期化します。
> * **メモリ確保前のウィンドウ上限防御：** [`ZstdDecoder`](#zstddecoder) はフレームヘッダの要求ウィンドウサイズをリングバッファ確保前に `options.max_window_size`（既定 `128 MiB`）・アドレス空間上限・`window_log <= 30` と照合し、超過時はメモリ確保せず `CompressionErrorKind::WindowLimitExceeded` を返します。また `options.max_output_size`（既定 `None`＝無制限）設定時は累計展開バイト数超過を `CompressionErrorKind::QuotaExceeded` で拒否します。
> * **1 ページ複数型のためアンカーに型名プレフィックスを使用：** 本ページの各見出し・アンカーは衝突防止のため `<型名小文字>_<メソッド名>` 形式（例：`zstdencoder_new`）で統一しています。

---

## 収録型定義・フィールド・トレイト実装

### `ZstdEncoder`

```rust
#[derive(Clone, Debug)]
pub struct ZstdEncoder { /* 内部フィールド非公開 */ }
```

* **導出トレイト：** `Clone`, `Debug`
* **未実装の標準トレイト：** `Copy`, `Default`, `PartialEq`, `Eq`

### `ZstdDecoder`

```rust
#[derive(Clone, Debug)]
pub struct ZstdDecoder { /* 内部フィールド非公開 */ }
```

* **導出トレイト：** `Clone`, `Debug`
* **トレイト実装：** `Default`（`ZstdDecoder::new()` を返却）
* **未実装の標準トレイト：** `Copy`, `PartialEq`, `Eq`

### `ZstdEncoderOptions`

```rust
#[derive(Clone, Copy, Debug, PartialEq, Eq)]
pub struct ZstdEncoderOptions {
    pub level: CompressionLevel,
    pub checksum: bool,
    pub window_log: Option<u8>,
    pub pledged_size: Option<u64>,
}
```

* **導出トレイト：** `Clone`, `Copy`, `Debug`, `PartialEq`, `Eq`
* **トレイト実装：** `Default`（`ZstdEncoderOptions::new()` を返却）

| フィールド | 型 | 既定値 | 説明 |
| :--- | :--- | :--- | :--- |
| `level` | `CompressionLevel` | `CompressionLevel::Optimal` | 圧縮レベル設定。`NoCompression` 時は常に Raw ブロック出力、`Optimal` はレベル `3`、`SmallestSize` はレベル `19`、`Fastest` はレベル `1`、`Level(n)` は `1..=22` にクランプ。 |
| `checksum` | `bool` | `false` | フレーム末尾にコンテンツ全体の xxHash64 下位 32 bit（LE）チェックサムを付与するかどうか。 |
| `window_log` | `Option<u8>` | `None` | ウィンドウログの上書き値。`Some(wl)` 時は内部で `10..=30` にクランプされ、`None` 時はレベル既定値を使用。 |
| `pledged_size` | `Option<u64>` | `None` | 事前判明している元データ総サイズ（フレームヘッダの `Frame_Content_Size` 出力および探索ヒントに使用）。 |

### `ZstdDecoderOptions`

```rust
#[derive(Clone, Copy, Debug, PartialEq, Eq)]
pub struct ZstdDecoderOptions {
    pub max_window_size: usize,
    pub max_output_size: Option<u64>,
}
```

* **導出トレイト：** `Clone`, `Copy`, `Debug`, `PartialEq`, `Eq`
* **トレイト実装：** `Default`（`ZstdDecoderOptions::new()` を返却）

| フィールド | 型 | 既定値 | 説明 |
| :--- | :--- | :--- | :--- |
| `max_window_size` | `usize` | `128 * 1024 * 1024`（128 MiB） | 許容する最大ウィンドウサイズ（バイト）。超過時はメモリ確保前に `WindowLimitExceeded` で拒否。 |
| `max_output_size` | `Option<u64>` | `None`（無制限） | デコーダ全体（連結マルチフレーム合計）で許容する最大展開出力バイト数。超過時は `QuotaExceeded` で拒否。 |

---

## 圧縮レベル 1〜22 内部パラメータ一覧

`CompressionLevel::to_zstd_level()` で解決された `1..=22` に対する既定探索戦略およびウィンドウログ等の一覧です（`window_log` は `ZstdEncoderOptions::window_log` で `10..=30` の範囲へ上書き可能です）。

| レベル | 探索戦略 | `window_log` | `hash_log` | `chain_log` | `search_log` | `min_match` | `target_len` |
| ---: | :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| 1 | `Fast` | 19 | 14 | 0 | 1 | 5 | 0 |
| 2 | `Fast` | 19 | 15 | 0 | 1 | 5 | 0 |
| 3 | `DoubleFast` | 20 | 15 | 15 | 1 | 5 | 0 |
| 4 | `DoubleFast` | 20 | 16 | 16 | 1 | 4 | 0 |
| 5 | `Greedy` | 20 | 16 | 16 | 2 | 4 | 0 |
| 6 | `Lazy` | 21 | 16 | 16 | 3 | 4 | 0 |
| 7 | `Lazy` | 21 | 17 | 17 | 4 | 4 | 0 |
| 8 | `Lazy2` | 21 | 17 | 17 | 5 | 3 | 0 |
| 9 | `Lazy2` | 22 | 18 | 18 | 6 | 3 | 0 |
| 10 | `BtLazy2` | 22 | 18 | 18 | 6 | 3 | 0 |
| 11 | `BtLazy2` | 22 | 19 | 19 | 7 | 3 | 0 |
| 12 | `BtLazy2` | 22 | 19 | 19 | 8 | 3 | 0 |
| 13 | `BtOpt` | 22 | 19 | 19 | 6 | 3 | 32 |
| 14 | `BtOpt` | 22 | 20 | 20 | 7 | 3 | 48 |
| 15 | `BtOpt` | 23 | 20 | 20 | 7 | 3 | 64 |
| 16 | `BtOpt` | 23 | 20 | 20 | 8 | 3 | 96 |
| 17 | `BtOpt` | 23 | 21 | 21 | 8 | 3 | 128 |
| 18 | `BtUltra` | 23 | 21 | 21 | 8 | 3 | 256 |
| 19 | `BtUltra` | 23 | 21 | 21 | 9 | 3 | 512 |
| 20 | `BtUltra` | 23 | 22 | 22 | 9 | 3 | 640 |
| 21 | `BtUltra` | 23 | 22 | 22 | 10 | 3 | 768 |
| 22 | `BtUltra` | 23 | 22 | 22 | 10 | 3 | 999 |

---

## メソッド一覧

### `ZstdEncoder` メソッド（5 件）

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `new` | なし（`dotrs` 独自拡張） | `Self` | 指定圧縮レベルでエンコーダを生成 | [例](../../../examples/System.IO.Compression/types/ZstdCodecsAndOptions.md#zstdencoder_new) |
| `with_options` | なし（`dotrs` 独自拡張） | `Self` | `ZstdEncoderOptions` 指定でエンコーダを生成 | [例](../../../examples/System.IO.Compression/types/ZstdCodecsAndOptions.md#zstdencoder_with_options) |
| `with_dictionary` | なし（`dotrs` 独自拡張） | `Self` | オプションと [`ZstdDictionary`](../ZstdDictionary.md) を指定して生成 | [例](../../../examples/System.IO.Compression/types/ZstdCodecsAndOptions.md#zstdencoder_with_dictionary) |
| `reset` | なし（`dotrs` 独自拡張） | `()` | 内部状態（辞書状態を含む）を初期状態へリセット | [例](../../../examples/System.IO.Compression/types/ZstdCodecsAndOptions.md#zstdencoder_reset) |
| `encode_step` | なし（`dotrs` 独自拡張） | `CompressionResult<(usize, bool)>` | 入力チャンクを圧縮して `output` へ追記 | [例](../../../examples/System.IO.Compression/types/ZstdCodecsAndOptions.md#zstdencoder_encode_step) |

### `ZstdDecoder` メソッド（6 件）

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `new` | なし（`dotrs` 独自拡張） | `Self` | 既定オプションでデコーダを生成 | [例](../../../examples/System.IO.Compression/types/ZstdCodecsAndOptions.md#zstddecoder_new) |
| `with_options` | なし（`dotrs` 独自拡張） | `Self` | `ZstdDecoderOptions` 指定でデコーダを生成 | [例](../../../examples/System.IO.Compression/types/ZstdCodecsAndOptions.md#zstddecoder_with_options) |
| `with_dictionary` | なし（`dotrs` 独自拡張） | `Self` | オプションと [`ZstdDictionary`](../ZstdDictionary.md) を指定して生成 | [例](../../../examples/System.IO.Compression/types/ZstdCodecsAndOptions.md#zstddecoder_with_dictionary) |
| `reset` | なし（`dotrs` 独自拡張） | `()` | 辞書・オプションを保持したまま進行状態をリセット | [例](../../../examples/System.IO.Compression/types/ZstdCodecsAndOptions.md#zstddecoder_reset) |
| `frame_count` | なし（`dotrs` 独自拡張） | `usize` | 検証完了したフレーム数（Skippable 含む）を返却（`const fn`） | [例](../../../examples/System.IO.Compression/types/ZstdCodecsAndOptions.md#zstddecoder_frame_count) |
| `decode_step` | なし（`dotrs` 独自拡張） | `CompressionResult<(usize, bool)>` | 入力チャンクを復号して `output` へ追記 | [例](../../../examples/System.IO.Compression/types/ZstdCodecsAndOptions.md#zstddecoder_decode_step) |

### `ZstdEncoderOptions` メソッド（5 件・すべて `const fn`）

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `new` | なし（`dotrs` 独自拡張） | `Self` | 既定値でオプションを生成 | [例](../../../examples/System.IO.Compression/types/ZstdCodecsAndOptions.md#zstdencoderoptions_new) |
| `with_level` | なし（`dotrs` 独自拡張） | `Self` | 圧縮レベルを設定 | [例](../../../examples/System.IO.Compression/types/ZstdCodecsAndOptions.md#zstdencoderoptions_with_level) |
| `with_checksum` | なし（`dotrs` 独自拡張） | `Self` | xxHash64 チェックサム付与の有無を設定 | [例](../../../examples/System.IO.Compression/types/ZstdCodecsAndOptions.md#zstdencoderoptions_with_checksum) |
| `with_window_log` | なし（`dotrs` 独自拡張） | `Self` | ウィンドウログ上書き値を設定 | [例](../../../examples/System.IO.Compression/types/ZstdCodecsAndOptions.md#zstdencoderoptions_with_window_log) |
| `with_pledged_size` | なし（`dotrs` 独自拡張） | `Self` | 入力総サイズ（`Frame_Content_Size`）を設定 | [例](../../../examples/System.IO.Compression/types/ZstdCodecsAndOptions.md#zstdencoderoptions_with_pledged_size) |

### `ZstdDecoderOptions` メソッド（3 件・すべて `const fn`）

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `new` | なし（`dotrs` 独自拡張） | `Self` | 既定値（128 MiB・出力上限なし）で生成 | [例](../../../examples/System.IO.Compression/types/ZstdCodecsAndOptions.md#zstddecoderoptions_new) |
| `with_max_window_size` | なし（`dotrs` 独自拡張） | `Self` | 許容する最大ウィンドウサイズ（バイト）を設定 | [例](../../../examples/System.IO.Compression/types/ZstdCodecsAndOptions.md#zstddecoderoptions_with_max_window_size) |
| `with_max_output_size` | なし（`dotrs` 独自拡張） | `Self` | 許容する最大展開出力バイト数を設定 | [例](../../../examples/System.IO.Compression/types/ZstdCodecsAndOptions.md#zstddecoderoptions_with_max_output_size) |

---

## メソッド詳細

### zstdencoder_new

[コード例を見る](../../../examples/System.IO.Compression/types/ZstdCodecsAndOptions.md#zstdencoder_new)

```rust
impl ZstdEncoder {
    pub fn new(level: CompressionLevel) -> Self
}
```

指定した圧縮レベル `level` を設定した `ZstdEncoderOptions::new().with_level(level)` を用いて `ZstdEncoder` を生成します。

* **引数：**
  * `level: CompressionLevel` — 圧縮レベル
* **戻り値：** 初期化された `ZstdEncoder`

### zstdencoder_with_options

[コード例を見る](../../../examples/System.IO.Compression/types/ZstdCodecsAndOptions.md#zstdencoder_with_options)

```rust
impl ZstdEncoder {
    pub fn with_options(options: ZstdEncoderOptions) -> Self
}
```

指定した `ZstdEncoderOptions` を用いて `ZstdEncoder` を生成します。`options.pledged_size` はフレームヘッダ出力だけでなく探索エンジンのサイズヒントにも利用されます。

* **引数：**
  * `options: ZstdEncoderOptions` — エンコーダ動作オプション
* **戻り値：** 初期化された `ZstdEncoder`
* **境界挙動：** `window_size` は有効化された `window_log`（`10..=30` にクランプ）から `1usize << window_log` で算出されます（シフトオーバーフロー時は既定の `1 << 23`）。

### zstdencoder_with_dictionary

[コード例を見る](../../../examples/System.IO.Compression/types/ZstdCodecsAndOptions.md#zstdencoder_with_dictionary)

```rust
impl ZstdEncoder {
    pub fn with_dictionary(options: ZstdEncoderOptions, dict: ZstdDictionary) -> Self
}
```

指定した `ZstdEncoderOptions` と [`ZstdDictionary`](../ZstdDictionary.md) を用いて `ZstdEncoder` を生成します。

* **引数：**
  * `options: ZstdEncoderOptions` — エンコーダ動作オプション
  * `dict: ZstdDictionary` — 組み込む辞書インスタンス（所有権を移動）
* **戻り値：** 辞書ウォームアップ済みの `ZstdEncoder`
* **境界挙動：**
  * 辞書コンテンツが `window_size` より大きい場合、末尾の `window_size` バイトのみが履歴バッファ（プレフィックス）として採用されます。
  * フォーマット済み辞書では初期 Huffman/FSE 表および初期 `Repeated_Offsets` もブロック状態へ設定されます。
  * `dict.dictionary_id()` が非ゼロの場合はフレームヘッダに 1 / 2 / 4 バイトの最小幅で `Dictionary_ID` が書き込まれます。

### zstdencoder_reset

[コード例を見る](../../../examples/System.IO.Compression/types/ZstdCodecsAndOptions.md#zstdencoder_reset)

```rust
impl ZstdEncoder {
    pub fn reset(&mut self)
}
```

エンコーダの内部状態を初期化し、同一インスタンスで新規 Zstandard フレームを圧縮可能にします。設定済みの `options` と `params` は維持されます。

* **引数：** なし
* **戻り値：** なし
* **境界挙動：** `history_buf`・`block_state`・`dict_id`（`0` に戻ります）・`xxh64`・`header_written`・`finished`・作業スクラッチ領域をすべて初期化します。辞書圧縮を別フレームで再利用したい場合は [`with_dictionary`](#zstdencoder_with_dictionary) で新しく生成してください。

### zstdencoder_encode_step

[コード例を見る](../../../examples/System.IO.Compression/types/ZstdCodecsAndOptions.md#zstdencoder_encode_step)

```rust
impl ZstdEncoder {
    pub fn encode_step(
        &mut self,
        input: &[u8],
        output: &mut Vec<u8>,
        flush: FlushMode,
    ) -> CompressionResult<(usize, bool)>
}
```

入力チャンク `input` をエンコーダへ取り込み、`flush` 方針に従って圧縮済みバイト列を `output` へ追記します。

* **引数：**
  * `input: &[u8]` — 入力バイトスライス
  * `output: &mut Vec<u8>` — 圧縮データの追記先バッファ
  * `flush: FlushMode` — フラッシュ制御モード（`None` / `Sync` / `Finish`）
* **戻り値：** `(消費バイト数, 完了フラグ)`
* **動作・境界挙動：**
  * すでに `FlushMode::Finish` 完了済みの場合は何もせず `Ok((0, true))` を返します。
  * `FlushMode::None`：未出力保留サイズが `max_block`（`window_size.min(128 KiB)`）以上になった分だけブロックを出力します。
  * `FlushMode::Sync`：保留データを `max_block` 以下ずつ非終端ブロックとしてフラッシュ出力します（フレームは閉じません）。
  * `FlushMode::Finish`：全保留データを最終ブロックまで出力し、`options.checksum == true` 時は xxHash64 下位 32 bit（LE）を末尾へ付与して完了フラグ `true` を返します。
  * 各ブロックは全バイト同一なら RLE ブロック（種別 `1`）、`CompressionLevel::NoCompression` または圧縮結果が元サイズ以上の場合は Raw ブロック（種別 `0`）、それ以外は圧縮ブロック（種別 `2`）を出力します。
  * 履歴バッファの未処理開始位置が `window_size * 2` 以上になると、直近 `window_size` バイトを残して古い領域を自動破棄します。

### zstddecoder_new

[コード例を見る](../../../examples/System.IO.Compression/types/ZstdCodecsAndOptions.md#zstddecoder_new)

```rust
impl ZstdDecoder {
    pub fn new() -> Self
}
```

既定オプション（[`ZstdDecoderOptions::new()`](#zstddecoderoptions_new)：最大ウィンドウ `128 MiB`、出力上限なし）で `ZstdDecoder` を生成します。

* **引数：** なし
* **戻り値：** 初期化された `ZstdDecoder`

### zstddecoder_with_options

[コード例を見る](../../../examples/System.IO.Compression/types/ZstdCodecsAndOptions.md#zstddecoder_with_options)

```rust
impl ZstdDecoder {
    pub fn with_options(options: ZstdDecoderOptions) -> Self
}
```

指定した `ZstdDecoderOptions` で `ZstdDecoder` を生成します。

* **引数：**
  * `options: ZstdDecoderOptions` — ウィンドウサイズ・最大出力バイト数などのデコーダ設定
* **戻り値：** 初期化された `ZstdDecoder`

### zstddecoder_with_dictionary

[コード例を見る](../../../examples/System.IO.Compression/types/ZstdCodecsAndOptions.md#zstddecoder_with_dictionary)

```rust
impl ZstdDecoder {
    pub fn with_dictionary(options: ZstdDecoderOptions, dict: ZstdDictionary) -> Self
}
```

指定した `ZstdDecoderOptions` と [`ZstdDictionary`](../ZstdDictionary.md) を組み込んだ `ZstdDecoder` を生成します。

* **引数：**
  * `options: ZstdDecoderOptions` — デコーダ設定
  * `dict: ZstdDictionary` — 組み込む辞書インスタンス（所有権を移動）
* **戻り値：** 辞書設定済みの `ZstdDecoder`
* **境界挙動：** フォーマット済み辞書の場合は初期 Huffman/FSE 復号表と初期 `Repeated_Offsets` も事前構築して保持します。辞書 ID が `0` でないフレームが来た際、保持中の `dict_id` と一致しなければ `DictionaryMismatch` で拒否します。

### zstddecoder_reset

[コード例を見る](../../../examples/System.IO.Compression/types/ZstdCodecsAndOptions.md#zstddecoder_reset)

```rust
impl ZstdDecoder {
    pub fn reset(&mut self)
}
```

デコーダの進行状態を初期状態へリセットし、新しい入力ストリームを最初から復号可能にします。

* **引数：** なし
* **戻り値：** なし
* **境界挙動：** `state`・`header_buf`・`frame_header`・`block_ctx`・`window`・`xxh64`・`frame_decoded_bytes`・`total_decoded_bytes`・`skippable_remaining`・`frame_count` をリセットします。設定済みの `options` および辞書データ（`dict_id`, `dict_content`, 事前構築済みテーブル）は維持されます。

### zstddecoder_frame_count

[コード例を見る](../../../examples/System.IO.Compression/types/ZstdCodecsAndOptions.md#zstddecoder_frame_count)

```rust
impl ZstdDecoder {
    pub const fn frame_count(&self) -> usize
}
```

これまでに検証および復号（スキップ）が完了したフレームの総数を返します。Skippable フレーム（`0x184D2A50..=0x184D2A5F`）も 1 フレームとしてカウントされます。`const` コンテキストでも呼び出し可能です。

* **引数：** なし
* **戻り値：** 完了済みフレーム数（`usize`）

### zstddecoder_decode_step

[コード例を見る](../../../examples/System.IO.Compression/types/ZstdCodecsAndOptions.md#zstddecoder_decode_step)

```rust
impl ZstdDecoder {
    pub fn decode_step(
        &mut self,
        input: &[u8],
        output: &mut Vec<u8>,
        eof: bool,
    ) -> CompressionResult<(usize, bool)>
}
```

入力チャンク `input` を復号して `output` へ追記し、`(消費バイト数, 完了フラグ)` を返します。連結マルチフレーム、Skippable フレーム、および 1 バイト単位の細切れ入力に完全対応しています。

* **引数：**
  * `input: &[u8]` — 圧縮入力バイトスライス
  * `output: &mut Vec<u8>` — 展開データの追記先バッファ
  * `eof: bool` — これ以降の入力が存在しない（終端到達）場合は `true`
* **戻り値：** `(消費バイト数, 完了フラグ)`
* **エラー条件：**
  * `UnexpectedEof`：`frame_count == 0` のまま空入力で `eof == true` になった場合、またはヘッダ・ブロック・チェックサム・Skippable ペイロードの途中で `eof == true` に達した場合
  * `CorruptData`：不正マジックナンバー、`Frame_Header_Descriptor` の予約ビット非ゼロ、予約ブロック種別 `3`、`block_size > max_block_size`、`Frame_Content_Size` 超過または不一致、エントロピーテーブル・シーケンス破損
  * `WindowLimitExceeded`：要求ウィンドウが `options.max_window_size`、`usize` 範囲、または `window_log` 上限 `30` を超過した場合（メモリ確保前に拒否）
  * `DictionaryMismatch`：フレームが非ゼロの `Dictionary_ID` を要求し、保持している辞書 ID が `0` または不一致の場合
  * `QuotaExceeded`：累計展開バイト数 `total_decoded_bytes` が `options.max_output_size` を超過した場合
  * `ChecksumMismatch`：フレーム末尾の xxHash64 下位 32 bit（LE）が計算値と一致しない場合
* **境界挙動：** すでに完了状態（`Finished`）に達している場合は `Ok((0, true))` を返します。1 フレーム以上の処理を終えた状態でフレーム境界に空入力と `eof == true` が渡されると、完了状態へ遷移して `Ok((pos, true))` を返します。

### zstdencoderoptions_new

[コード例を見る](../../../examples/System.IO.Compression/types/ZstdCodecsAndOptions.md#zstdencoderoptions_new)

```rust
impl ZstdEncoderOptions {
    pub const fn new() -> Self
}
```

既定値（`level = CompressionLevel::Optimal`, `checksum = false`, `window_log = None`, `pledged_size = None`）で `ZstdEncoderOptions` を生成します。

* **引数：** なし
* **戻り値：** 既定設定の `ZstdEncoderOptions`

### zstdencoderoptions_with_level

[コード例を見る](../../../examples/System.IO.Compression/types/ZstdCodecsAndOptions.md#zstdencoderoptions_with_level)

```rust
impl ZstdEncoderOptions {
    pub const fn with_level(mut self, level: CompressionLevel) -> Self
}
```

圧縮レベル `level` を設定した新しい `ZstdEncoderOptions` を返します。

* **引数：**
  * `level: CompressionLevel` — 圧縮レベル
* **戻り値：** 更新後の `ZstdEncoderOptions`

### zstdencoderoptions_with_checksum

[コード例を見る](../../../examples/System.IO.Compression/types/ZstdCodecsAndOptions.md#zstdencoderoptions_with_checksum)

```rust
impl ZstdEncoderOptions {
    pub const fn with_checksum(mut self, checksum: bool) -> Self
}
```

フレーム末尾への xxHash64 下位 32 bit チェックサム出力の有無を設定した新しい `ZstdEncoderOptions` を返します。

* **引数：**
  * `checksum: bool` — `true` でチェックサムを付与、`false` で省略
* **戻り値：** 更新後の `ZstdEncoderOptions`

### zstdencoderoptions_with_window_log

[コード例を見る](../../../examples/System.IO.Compression/types/ZstdCodecsAndOptions.md#zstdencoderoptions_with_window_log)

```rust
impl ZstdEncoderOptions {
    pub const fn with_window_log(mut self, window_log: Option<u8>) -> Self
}
```

ウィンドウログの上書き値を設定した新しい `ZstdEncoderOptions` を返します。

* **引数：**
  * `window_log: Option<u8>` — `Some(n)` で上書き（エンコーダ初期化時に `10..=30` にクランプ）、`None` でレベル既定値を使用
* **戻り値：** 更新後の `ZstdEncoderOptions`

### zstdencoderoptions_with_pledged_size

[コード例を見る](../../../examples/System.IO.Compression/types/ZstdCodecsAndOptions.md#zstdencoderoptions_with_pledged_size)

```rust
impl ZstdEncoderOptions {
    pub const fn with_pledged_size(mut self, pledged_size: Option<u64>) -> Self
}
```

事前判明している入力総サイズ（フレームヘッダの `Frame_Content_Size`）を設定した新しい `ZstdEncoderOptions` を返します。

* **引数：**
  * `pledged_size: Option<u64>` — 入力総バイト数（`None` でヘッダ省略）
* **戻り値：** 更新後の `ZstdEncoderOptions`
* **境界挙動：** 実際の入力総サイズが `pledged_size` と一致しないフレームを生成した場合、展開側デコーダは `Frame_Content_Size` 不一致（`CorruptData`）として拒否します。

### zstddecoderoptions_new

[コード例を見る](../../../examples/System.IO.Compression/types/ZstdCodecsAndOptions.md#zstddecoderoptions_new)

```rust
impl ZstdDecoderOptions {
    pub const fn new() -> Self
}
```

既定値（`max_window_size = 128 * 1024 * 1024`, `max_output_size = None`）で `ZstdDecoderOptions` を生成します。

* **引数：** なし
* **戻り値：** 既定設定の `ZstdDecoderOptions`

### zstddecoderoptions_with_max_window_size

[コード例を見る](../../../examples/System.IO.Compression/types/ZstdCodecsAndOptions.md#zstddecoderoptions_with_max_window_size)

```rust
impl ZstdDecoderOptions {
    pub const fn with_max_window_size(mut self, bytes: usize) -> Self
}
```

デコーダが許容する最大ウィンドウサイズ（バイト）を設定した新しい `ZstdDecoderOptions` を返します。

* **引数：**
  * `bytes: usize` — 最大許容ウィンドウサイズ（バイト）
* **戻り値：** 更新後の `ZstdDecoderOptions`
* **境界挙動：** 実際の Zstandard ウィンドウ上限は `window_log = 30`（`1 GiB`）であるため、それ以上の値を指定しても `window_log > 30` のフレームは常に `WindowLimitExceeded` で拒否されます。

### zstddecoderoptions_with_max_output_size

[コード例を見る](../../../examples/System.IO.Compression/types/ZstdCodecsAndOptions.md#zstddecoderoptions_with_max_output_size)

```rust
impl ZstdDecoderOptions {
    pub const fn with_max_output_size(mut self, bytes: Option<u64>) -> Self
}
```

デコーダ全体（連結マルチフレーム合計）で許容する最大展開出力バイト数を設定した新しい `ZstdDecoderOptions` を返します。

* **引数：**
  * `bytes: Option<u64>` — 上限バイト数（`None` で無制限）
* **戻り値：** 更新後の `ZstdDecoderOptions`
