[仕様トップ](../index.md) > [System.IO.Compression](./index.md) > ZstandardStream ｜ [このクラスのコード例一覧へ](../../examples/System.IO.Compression/ZstandardStream.md)

# ZstandardStream

RFC 8878 準拠の Zstandard コンテナ形式に対する同期・非同期ストリームラッパー `ZstandardStream<S>`、および一括圧縮・展開ヘルパー関数群（`zstd_compress`, `zstd_decompress`, `zstd_compress_with_dict`, `zstd_decompress_with_dict`）を提供します。内部は [`ZstdEncoder`](./types/ZstdCodecsAndOptions.md) / [`ZstdDecoder`](./types/ZstdCodecsAndOptions.md) による Pure Safe Rust 実装で、圧縮レベル 1〜22、xxHash64 チェックサム検証、連結マルチフレームおよび Skippable フレーム（`0x184D2A50..=0x184D2A5F`）の展開、ならびに辞書圧縮・展開に対応しています。

* **名前空間：** `dotrs::System::IO::Compression`（`dotrs::prelude` には収録されないため明示 `use` が必要）
* **対応する .NET 11 型：** `System.IO.Compression.ZstandardStream`（`zstd_compress` 系一括関数は `dotrs` 独自拡張）
* **必要な Cargo Feature：** `compression`（`dotrs` クレート既定で有効。`dotrs-compression` 内部機能としては `zstd`）

> [!NOTE]
> **`.NET 11` からの仕様変更・セキュリティ設計**
> * **明示的な終端確定 (`finish` / `finish_async`)：** `Drop` による暗黙的な終端ブロック出力や I/O エラー握り潰しを行いません。圧縮モードでは必ず [`finish`](#finish) または [`finish_async`](#finish_async) を呼び出して最終ブロック（および有効時の xxHash64 下位 32 bit チェックサム）をフラッシュしてください。
> * **辞書 ID・ウィンドウ・出力サイズ上限の防御：** 既定の展開設定では最大ウィンドウサイズ `128 MiB`、展開出力総量上限なしです。メモリ確保前にフレームヘッダの要求ウィンドウを検証するため、信頼できない入力を扱う場合は [`with_decoder_options`](#with_decoder_options) で [`ZstdDecoderOptions`](./types/ZstdCodecsAndOptions.md) の `max_window_size` と `max_output_size` を制限してください。
> * **例外廃止とエラー型変換：** 固有メソッド（`finish` / `finish_async` および一括関数群）は `CompressionResult<T>` を返します。`Read` / `Write` / `AsyncRead` / `AsyncWrite` 実装は `CompressionError` を [`IoError`](../System.IO/types/IoError.md) へ変換して返却します（`UnexpectedEof` → `IoErrorKind::UnexpectedEof`、`InvalidParameter` → `IoErrorKind::InvalidInput`、`Io` → 元の `IoErrorKind` / OS コード、その他破損・チェックサム不一致・辞書不一致・上限超過 → `IoErrorKind::InvalidData`）。
> * **`CompressionLevel::NoCompression` の扱い：** `CompressionLevel::to_zstd_level()` 単体は `1` を返しますが、Zstandard エンコーダ本体は `CompressionLevel::NoCompression` 指定時に常に非圧縮 Raw ブロック（ブロック種別 `0`）を出力します。また `CompressionLevel::Optimal` は Zstandard レベル `3`、`SmallestSize` はレベル `19` へ対応します。
> * **モード不一致操作の拒否：** 圧縮モードで `read` / `read_async` を呼ぶ場合、および展開モードで `write` / `write_async` / `flush` / `flush_async` / `finish` / `finish_async` を呼ぶ場合はエラー（`IoErrorKind::InvalidInput` または `CompressionErrorKind::InvalidParameter`）を返します。

---

## 型定義・トレイト実装

```rust
#[derive(Debug)]
pub struct ZstandardStream<S> { /* 内部フィールド非公開 */ }
```

* **導出トレイト：** `Debug`（`S: Debug` の場合）
* **未実装の標準トレイト：** `Clone`, `Copy`, `Default`, `PartialEq`, `Eq`（および `Drop` での自動終端処理なし）

| トレイト | 型制約 | 提供メソッド / 動作 |
| :--- | :--- | :--- |
| `Read` | `S: Read` | `read(&mut self, buf: &mut [u8]) -> IoResult<usize>`。展開モードで復号結果を読み取ります。`buf` が空の場合は `Ok(0)`。下位ストリームが `IoErrorKind::Interrupted` を返した場合は自動再試行します。圧縮モード時は `IoErrorKind::InvalidInput`。 |
| `Write` | `S: Write` | `write(&mut self, buf: &[u8]) -> IoResult<usize>`、`flush(&mut self) -> IoResult<()>`。圧縮モードで入力を圧縮し、`flush()` は `FlushMode::Sync` で保留データを非終端ブロックとして書き出して下位 `flush()` を呼びます（フレームは閉じません）。下位 `write` の `Ok(0)` は `IoErrorKind::WriteZero`、`Interrupted` は自動再試行、`finish` 済み後の `write` や展開モードでの呼び出しは `IoErrorKind::InvalidInput`。 |
| `AsyncRead` | `S: AsyncRead` | `read_async(&mut self, buf: &mut [u8]) -> IoResult<usize>`。同期 `Read` と同一のモード検証・エラー変換・`Interrupted` 再試行を行います。 |
| `AsyncWrite` | `S: AsyncWrite` | `write_async(&mut self, buf: &[u8]) -> IoResult<usize>`、`flush_async(&mut self) -> IoResult<()>`。同期 `Write` と同一のモード検証・`FlushMode::Sync` 挙動・エラー変換を行います。 |

---

## メソッド・自由関数一覧

### `ZstandardStream<S>` メソッド

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `new` | `new ZstandardStream(Stream, CompressionMode)` | `Self` | 展開または標準レベル（`Optimal`）圧縮モードで生成 | [例](../../examples/System.IO.Compression/ZstandardStream.md#new) |
| `with_level` | `new ZstandardStream(Stream, CompressionLevel)` | `Self` | 指定圧縮レベルで圧縮モードのストリームを生成 | [例](../../examples/System.IO.Compression/ZstandardStream.md#with_level) |
| `with_encoder_options` | `new ZstandardStream(Stream, ZstandardEncoderOptions)` 相当 | `Self` | [`ZstdEncoderOptions`](./types/ZstdCodecsAndOptions.md) を指定して圧縮モードで生成 | [例](../../examples/System.IO.Compression/ZstandardStream.md#with_encoder_options) |
| `with_decoder_options` | `new ZstandardStream(Stream, ZstandardDecoderOptions)` 相当 | `Self` | [`ZstdDecoderOptions`](./types/ZstdCodecsAndOptions.md) を指定して展開モードで生成 | [例](../../examples/System.IO.Compression/ZstandardStream.md#with_decoder_options) |
| `with_dictionary` | 辞書付き `ZstandardStream`（`dotrs` 拡張） | `Self` | モード・レベル・[`ZstdDictionary`](./ZstdDictionary.md) を指定して生成 | [例](../../examples/System.IO.Compression/ZstandardStream.md#with_dictionary) |
| `into_inner` | `BaseStream` 取り出し相当 | `S` | ストリームを消費して内部ストリーム `S` を返却 | [例](../../examples/System.IO.Compression/ZstandardStream.md#into_inner) |
| `get_ref` | `BaseStream`（読み取り参照） | `&S` | 内部ストリームへの不変参照を返却（`const fn`） | [例](../../examples/System.IO.Compression/ZstandardStream.md#get_ref) |
| `get_mut` | `BaseStream`（可変参照） | `&mut S` | 内部ストリームへの可変参照を返却 | [例](../../examples/System.IO.Compression/ZstandardStream.md#get_mut) |
| `finish` | `Dispose()` / 終端フラッシュ相当 | `CompressionResult<S>` | 同期で最終ブロック・チェックサムを出力し内部ストリームを返却（`S: Write`） | [例](../../examples/System.IO.Compression/ZstandardStream.md#finish) |
| `finish_async` | `DisposeAsync()` / 終端フラッシュ相当 | `CompressionResult<S>` | 非同期で最終ブロック・チェックサムを出力し内部ストリームを返却（`S: AsyncWrite`） | [例](../../examples/System.IO.Compression/ZstandardStream.md#finish_async) |

### 一括圧縮・展開ヘルパー自由関数

| 関数 | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `zstd_compress` | `dotrs` 独自拡張 | `CompressionResult<Vec<u8>>` | バイト列を指定圧縮レベルで単一 Zstandard フレームへ一括圧縮 | [例](../../examples/System.IO.Compression/ZstandardStream.md#zstd_compress) |
| `zstd_decompress` | `dotrs` 独自拡張 | `CompressionResult<Vec<u8>>` | Zstandard バイト列（連結マルチフレーム・Skippable 対応）を一括展開 | [例](../../examples/System.IO.Compression/ZstandardStream.md#zstd_decompress) |
| `zstd_compress_with_dict` | `dotrs` 独自拡張 | `CompressionResult<Vec<u8>>` | [`ZstdDictionary`](./ZstdDictionary.md) を用いてバイト列を一括圧縮 | [例](../../examples/System.IO.Compression/ZstandardStream.md#zstd_compress_with_dict) |
| `zstd_decompress_with_dict` | `dotrs` 独自拡張 | `CompressionResult<Vec<u8>>` | [`ZstdDictionary`](./ZstdDictionary.md) を用いて圧縮バイト列を一括展開 | [例](../../examples/System.IO.Compression/ZstandardStream.md#zstd_decompress_with_dict) |

---

## メソッド詳細

### new

[コード例を見る](../../examples/System.IO.Compression/ZstandardStream.md#new)

```rust
impl<S> ZstandardStream<S> {
    pub fn new(inner: S, mode: CompressionMode) -> Self
}
```

指定した動作モード（`CompressionMode::Decompress` または `CompressionMode::Compress`）で `ZstandardStream<S>` を生成します。

* **引数：**
  * `inner: S` — ラップ対象の下位ストリーム（展開時は `Read` / `AsyncRead`、圧縮時は `Write` / `AsyncWrite` 実装型）
  * `mode: CompressionMode` — 動作モード
* **戻り値：** 初期化された `ZstandardStream<S>`
* **境界挙動：** `Decompress` 時は `ZstdDecoder::new()`（最大ウィンドウ `128 MiB`、出力上限なし）、`Compress` 時は `ZstdEncoder::new(CompressionLevel::Optimal)`（Zstandard レベル `3`、チェックサム無効）を使用します。内部入力バッファとして `Decompress` 時に 8 KiB を確保します。

### with_level

[コード例を見る](../../examples/System.IO.Compression/ZstandardStream.md#with_level)

```rust
impl<S> ZstandardStream<S> {
    pub fn with_level(inner: S, level: CompressionLevel) -> Self
}
```

指定した圧縮レベルで圧縮モードの `ZstandardStream<S>` を生成します。

* **引数：**
  * `inner: S` — 書き込み先の下位ストリーム
  * `level: CompressionLevel` — 圧縮レベル（`NoCompression` は Raw ブロック、`Fastest` は 1、`Optimal` は 3、`SmallestSize` は 19、`Level(n)` は `1..=22` にクランプ）
* **戻り値：** 圧縮モードの `ZstandardStream<S>`
* **境界挙動：** チェックサム出力は無効、ウィンドウログはレベル既定値、`pledged_size` は `None`（ストリーム終端まで未知）で初期化されます。

### with_encoder_options

[コード例を見る](../../examples/System.IO.Compression/ZstandardStream.md#with_encoder_options)

```rust
impl<S> ZstandardStream<S> {
    pub fn with_encoder_options(inner: S, options: ZstdEncoderOptions) -> Self
}
```

指定した [`ZstdEncoderOptions`](./types/ZstdCodecsAndOptions.md) で圧縮モードの `ZstandardStream<S>` を生成します。xxHash64 チェックサム出力、ウィンドウログ上書き、`pledged_size`（`Frame_Content_Size`）の明示指定が必要な場合に使用します。

* **引数：**
  * `inner: S` — 書き込み先の下位ストリーム
  * `options: ZstdEncoderOptions` — エンコーダ設定
* **戻り値：** 圧縮モードの `ZstandardStream<S>`
* **境界挙動：** `options.window_log` に `10..=30` 範囲外の値を指定した場合、エンコーダ初期化時に `10..=30` へクランプされます。

### with_decoder_options

[コード例を見る](../../examples/System.IO.Compression/ZstandardStream.md#with_decoder_options)

```rust
impl<S> ZstandardStream<S> {
    pub fn with_decoder_options(inner: S, options: ZstdDecoderOptions) -> Self
}
```

指定した [`ZstdDecoderOptions`](./types/ZstdCodecsAndOptions.md) で展開モードの `ZstandardStream<S>` を生成します。展開爆弾防御として許容最大ウィンドウサイズおよび最大展開出力バイト数を制限する場合に使用します。

* **引数：**
  * `inner: S` — 読み取り元の下位ストリーム
  * `options: ZstdDecoderOptions` — デコーダ設定
* **戻り値：** 展開モードの `ZstandardStream<S>`
* **エラー・境界挙動：** 読み取り時に要求ウィンドウが `options.max_window_size` を超過すると `CompressionErrorKind::WindowLimitExceeded`（`IoErrorKind::InvalidData`）、累計展開バイト数が `options.max_output_size` を超過すると `CompressionErrorKind::QuotaExceeded`（`IoErrorKind::InvalidData`）で拒否されます。

### with_dictionary

[コード例を見る](../../examples/System.IO.Compression/ZstandardStream.md#with_dictionary)

```rust
impl<S> ZstandardStream<S> {
    pub fn with_dictionary(
        inner: S,
        mode: CompressionMode,
        level: CompressionLevel,
        dict: ZstdDictionary,
    ) -> Self
}
```

指定した動作モード・圧縮レベル・[`ZstdDictionary`](./ZstdDictionary.md) を用いて `ZstandardStream<S>` を生成します。フォーマット済み辞書と Raw 辞書の両方に対応します。

* **引数：**
  * `inner: S` — 対象の下位ストリーム
  * `mode: CompressionMode` — `Compress` または `Decompress`
  * `level: CompressionLevel` — 圧縮モード時に適用する圧縮レベル（展開モード時は参照されません）
  * `dict: ZstdDictionary` — 所有権を移動して組み込む辞書インスタンス
* **戻り値：** 辞書設定済みの `ZstandardStream<S>`
* **境界挙動：** 展開モードでは既定の `ZstdDecoderOptions::new()`（最大ウィンドウ `128 MiB`・出力上限なし）が適用されます。フレームが非ゼロの `Dictionary_ID` を要求し `dict.dictionary_id()` と一致しない場合は、読み取り時に `DictionaryMismatch`（`IoErrorKind::InvalidData`）となります。

### into_inner

[コード例を見る](../../examples/System.IO.Compression/ZstandardStream.md#into_inner)

```rust
impl<S> ZstandardStream<S> {
    pub fn into_inner(self) -> S
}
```

`ZstandardStream<S>` を消費し、内部ストリーム `S` をそのまま取り出します。

* **引数：** なし
* **戻り値：** 内部ストリーム `S`
* **境界挙動：** フラッシュや終端ブロック出力は一切行いません。圧縮モードで有効な Zstandard フレームを完成させるには、本メソッドではなく [`finish`](#finish) または [`finish_async`](#finish_async) を使用してください。

### get_ref

[コード例を見る](../../examples/System.IO.Compression/ZstandardStream.md#get_ref)

```rust
impl<S> ZstandardStream<S> {
    pub const fn get_ref(&self) -> &S
}
```

内部ストリーム `S` への不変参照を返します。`const` コンテキストでも呼び出し可能です。

* **引数：** なし
* **戻り値：** `&S`

### get_mut

[コード例を見る](../../examples/System.IO.Compression/ZstandardStream.md#get_mut)

```rust
impl<S> ZstandardStream<S> {
    pub fn get_mut(&mut self) -> &mut S
}
```

内部ストリーム `S` への可変参照を返します。

* **引数：** なし
* **戻り値：** `&mut S`
* **境界挙動：** 内部ストリームへ直接書き込むと Zstandard フレーム構造が破損する可能性があるため、圧縮状態の整合性を保って使用してください。

### finish

[コード例を見る](../../examples/System.IO.Compression/ZstandardStream.md#finish)

```rust
impl<S: Write> ZstandardStream<S> {
    pub fn finish(mut self) -> CompressionResult<S>
}
```

圧縮モードの未出力データと最終ブロック（`Last_Block = 1`）、および `checksum == true` 時は xxHash64 下位 32 bit チェックサム（LE）を同期的に下位ストリームへ書き出し、下位ストリームの `flush()` を完了させたうえで内部ストリーム `S` を返します。

* **引数：** なし
* **戻り値：** 成功時は `Ok(S)`、失敗時は `Err(CompressionError)`
* **エラー条件：**
  * 展開モードで呼び出した場合：`CompressionErrorKind::InvalidParameter`（`"展開モードの ZstandardStream に対して finish を呼び出すことはできません"`）
  * 下位 `write` が `0` を返した場合、または下位 I/O 失敗時：`CompressionErrorKind::Io` 等（`CompressionError::from_io` 経由）

### finish_async

[コード例を見る](../../examples/System.IO.Compression/ZstandardStream.md#finish_async)

```rust
impl<S: AsyncWrite> ZstandardStream<S> {
    pub async fn finish_async(mut self) -> CompressionResult<S>
}
```

圧縮モードの未出力データと最終ブロック、および必要に応じて xxHash64 下位 32 bit チェックサムを非同期に書き出し、下位ストリームの `flush_async()` を完了させたうえで内部ストリーム `S` を返します。

* **引数：** なし
* **戻り値：** 成功時は `Ok(S)`、失敗時は `Err(CompressionError)`
* **エラー条件：**
  * 展開モードで呼び出した場合：`CompressionErrorKind::InvalidParameter`（`"展開モードの ZstandardStream に対して finish_async を呼び出すことはできません"`）
  * 下位 `write_async` が `0` を返した場合、または下位非同期 I/O 失敗時：`CompressionErrorKind::Io` 等

### zstd_compress

[コード例を見る](../../examples/System.IO.Compression/ZstandardStream.md#zstd_compress)

```rust
pub fn zstd_compress(data: &[u8], level: CompressionLevel) -> CompressionResult<Vec<u8>>
```

バイトスライス `data` 全体を、指定した圧縮レベルで RFC 8878 Zstandard 単一フレームへ一括圧縮します。`pledged_size` に `Some(data.len() as u64)` を設定するため、フレームヘッダに `Frame_Content_Size`（およびウィンドウサイズ以下の場合は `Single_Segment` フラグ）が記録されます。

* **引数：**
  * `data: &[u8]` — 圧縮対象のバイト列
  * `level: CompressionLevel` — 圧縮レベル
* **戻り値：** 圧縮済み Zstandard バイト列 `Vec<u8>`
* **エラー・境界挙動：** 空スライス `&[]` を渡しても有効な空フレームを生成します。内部の符号化処理が入力末尾まで完了しない異常時は `CompressionErrorKind::CorruptData` を返します。

### zstd_decompress

[コード例を見る](../../examples/System.IO.Compression/ZstandardStream.md#zstd_decompress)

```rust
pub fn zstd_decompress(data: &[u8]) -> CompressionResult<Vec<u8>>
```

RFC 8878 Zstandard バイト列を一括展開します。連結された複数フレームおよび Skippable フレーム（マジックナンバー `0x184D2A50..=0x184D2A5F`）を連続処理できます。

* **引数：**
  * `data: &[u8]` — 展開対象の Zstandard バイト列
* **戻り値：** 展開後の元バイト列 `Vec<u8>`
* **エラー条件：**
  * 入力が空、またはフレーム・ブロック・チェックサム・Skippable ペイロードの途中で終端に達した場合：`UnexpectedEof`
  * 不正マジックナンバー、予約ビット非ゼロ、予約ブロック種別 `3`、`block_size` 上限超過、`Frame_Content_Size` 不一致、エントロピーテーブル破損：`CorruptData`
  * xxHash64 下位 32 bit チェックサム不一致：`ChecksumMismatch`
  * フレームが非ゼロの `Dictionary_ID` を要求している場合：`DictionaryMismatch`
  * 要求ウィンドウが既定上限 `128 MiB`（または `window_log > 30` / アドレス空間）を超過した場合：`WindowLimitExceeded`
* **境界挙動：** 出力総量制限（`max_output_size`）は無制限です。外部入力に対してクォータを設定したい場合は [`ZstdDecoder::with_options`](./types/ZstdCodecsAndOptions.md#zstddecoder_with_options) または [`ZstandardStream::with_decoder_options`](#with_decoder_options) を使用してください。

### zstd_compress_with_dict

[コード例を見る](../../examples/System.IO.Compression/ZstandardStream.md#zstd_compress_with_dict)

```rust
pub fn zstd_compress_with_dict(
    data: &[u8],
    level: CompressionLevel,
    dict: &ZstdDictionary,
) -> CompressionResult<Vec<u8>>
```

指定した [`ZstdDictionary`](./ZstdDictionary.md) を参照してバイトスライス `data` を一括圧縮します。`pledged_size` には `Some(data.len() as u64)` が設定されます。

* **引数：**
  * `data: &[u8]` — 圧縮対象のバイト列
  * `level: CompressionLevel` — 圧縮レベル
  * `dict: &ZstdDictionary` — 使用する辞書（内部で `clone()` されます）
* **戻り値：** 圧縮済み Zstandard バイト列 `Vec<u8>`
* **エラー・境界挙動：** フォーマット済み辞書では `Dictionary_ID`・初期 Huffman/FSE 表・初期 `Repeated_Offsets`・コンテンツプレフィックスを適用します。Raw 辞書ではコンテンツプレフィックスのみ（`dictionary_id != 0` の場合はヘッダに ID も出力）を適用します。符号化が入力末尾まで完了しない異常時は `CorruptData` を返します。

### zstd_decompress_with_dict

[コード例を見る](../../examples/System.IO.Compression/ZstandardStream.md#zstd_decompress_with_dict)

```rust
pub fn zstd_decompress_with_dict(data: &[u8], dict: &ZstdDictionary) -> CompressionResult<Vec<u8>>
```

指定した [`ZstdDictionary`](./ZstdDictionary.md) を用いて Zstandard 圧縮バイト列（連結マルチフレーム・Skippable 対応）を一括展開します。

* **引数：**
  * `data: &[u8]` — 展開対象の Zstandard バイト列
  * `dict: &ZstdDictionary` — 圧縮時と一致する辞書（内部で `clone()` されます）
* **戻り値：** 展開後の元バイト列 `Vec<u8>`
* **エラー・境界挙動：**
  * フレームが非ゼロの `Dictionary_ID` を要求し、`dict.dictionary_id() == 0` または両者が一致しない場合：`DictionaryMismatch`
  * フレームが `Dictionary_ID == 0`（辞書非要求）かつ `dict.dictionary_id() == 0` の Raw 辞書を渡した場合、`dict.content()` がプレフィックスとして適用されます。
  * その他の破損・チェックサム不一致・ウィンドウ上限 `128 MiB` 超過・途中終端のエラー条件は [`zstd_decompress`](#zstd_decompress) と同一です。
