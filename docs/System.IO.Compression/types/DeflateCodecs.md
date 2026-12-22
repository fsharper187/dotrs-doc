[仕様トップ](../../index.md) > [System.IO.Compression](../index.md) > DeflateCodecs ｜ [この型のコード例一覧へ](../../../examples/System.IO.Compression/types/DeflateCodecs.md)

# DeflateCodecs (`DeflateEncoder`, `DeflateDecoder`, `ZLibEncoder`, `ZLibDecoder`)

I/O トレイトに依存せずバイトスライス単位で状態遷移駆動する Sans-I/O Deflate（RFC 1951）および ZLib（RFC 1950）コーデック 4 型です。[`DeflateStream`](../DeflateStream.md) と [`ZLibStream`](../ZLibStream.md) の内部エンジンであるほか、カスタムプロトコルやイベントループ・リングバッファ上での直接駆動・1 バイト単位分割処理・インスタンス再利用に利用できます。

* **名前空間：** `dotrs::System::IO::Compression`（`dotrs::prelude` 非収録のため明示 `use` が必要）
* **対応する .NET 11 型：** なし（`dotrs` 独自 Sans-I/O API）
* **必要な Cargo Feature：** `compression`（`dotrs` 経由で `deflate` 等全 6 サブ Feature・`fs`・`encoding` が自動有効）
* **共通導出トレイト：** `Clone`, `Debug`（加えて 4 型すべてで `Default` を手動実装）

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点と設計**
> * **I/O 非依存の Sans-I/O ステートマシン：** 下位ストリームやヒープ上の余分なアダプタを持たず、`encode_step` / `decode_step` へ入力 `&[u8]` と追記先 `&mut Vec<u8>` を渡すだけで任意のチャンク分割（1 バイト単位を含む）で動作します。
> * **厳格な RFC 1951 / 1950 検証：** 予約ブロック種別（`BTYPE=11`）・Stored `LEN`/`NLEN` 補数不一致・`HLIT > 286` / `HDIST > 32`・Kraft 不等式の過大購読および不完全木・終端シンボル `256` 欠落・予約シンボル `286`/`287`・予約距離コード `30`/`31`・履歴外距離参照・ZLib `CM`/`CINFO`/`FCHECK mod 31` 不正・`DICTID` 不一致・Adler-32 不一致を例外ではなく `CompressionError` として拒否します。
> * **トレーラー境界での正確な停止：** `DeflateDecoder::decode_step` および `ZLibDecoder::decode_step` は終端到達位置で消費バイト数を正確に返却し、後続バイト（上位コンテナのトレーラーや連結フレーム）を消費せずに残します。
> * **高エントロピー非膨張選択：** `DeflateEncoder`（レベル `1..=9`）は最大 32 KiB ブロックごとに Stored / Fixed Huffman / Dynamic Huffman のビット長を比較して最小方式を自動選択します。

---

## 型定義一覧

### `DeflateEncoder`

```rust
#[derive(Clone, Debug)]
pub struct DeflateEncoder { /* 内部フィールド非公開 */ }
```

RFC 1951 準拠の Sans-I/O Deflate エンコーダ（レベル `0..=9`）です。`Default::default()` は `DeflateEncoder::new(CompressionLevel::Optimal)`（レベル 6）を返します。

### `DeflateDecoder`

```rust
#[derive(Clone, Debug)]
pub struct DeflateDecoder { /* 内部フィールド非公開 */ }
```

RFC 1951 準拠の Sans-I/O Deflate デコーダです。全 3 ブロック種別（Stored / Fixed Huffman / Dynamic Huffman）および 32 KiB 遅延拡張リングウィンドウに対応します。`Default::default()` は `DeflateDecoder::new()` を返します。

### `ZLibEncoder`

```rust
#[derive(Clone, Debug)]
pub struct ZLibEncoder { /* 内部フィールド非公開 */ }
```

RFC 1950 準拠の Sans-I/O ZLib エンコーダです。初回ステップで 2 バイトヘッダ（`CMF=0x78`, `FDICT=0`, `FLEVEL`, `FCHECK`）を出力し、終了時にビッグエンディアン 4 バイトの Adler-32 トレーラーを追記します。`Default::default()` は `ZLibEncoder::new(CompressionLevel::Optimal)` を返します。

### `ZLibDecoder`

```rust
#[derive(Clone, Debug)]
pub struct ZLibDecoder { /* 内部フィールド非公開 */ }
```

RFC 1950 準拠の Sans-I/O ZLib デコーダです。ヘッダ検証、任意の事前定義辞書（`FDICT` / `DICTID`）検証、および末尾 4 バイト Adler-32 トレーラー照合を行います。`Default::default()` は `ZLibDecoder::new()` を返します。

---

## メソッド一覧

### `DeflateEncoder` のメソッド

| メソッド | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- |
| `new` | `Self` | 指定圧縮レベル（`0..=9` へ変換）で生成します | [例](../../../examples/System.IO.Compression/types/DeflateCodecs.md#deflateencoder_new) |
| `reset` | `()` | 内部状態を初期化し新しいストリーム圧縮に再利用可能にします | [例](../../../examples/System.IO.Compression/types/DeflateCodecs.md#deflateencoder_reset) |
| `is_finished` | `bool` | 終端ブロック（`BFINAL=1`）の出力完了を返します | [例](../../../examples/System.IO.Compression/types/DeflateCodecs.md#deflateencoder_is_finished) |
| `encode_step` | `CompressionResult<(usize, bool)>` | 入力チャンクを圧縮して `output` へ追記し、`(消費バイト数, 完了フラグ)` を返します | [例](../../../examples/System.IO.Compression/types/DeflateCodecs.md#deflateencoder_encode_step) |

### `DeflateDecoder` のメソッド

| メソッド | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- |
| `new` | `Self` | 初期状態の `DeflateDecoder` を生成します | [例](../../../examples/System.IO.Compression/types/DeflateCodecs.md#deflatedecoder_new) |
| `reset` | `()` | 状態を初期化し新しいストリーム復号に再利用可能にします | [例](../../../examples/System.IO.Compression/types/DeflateCodecs.md#deflatedecoder_reset) |
| `is_finished` | `bool` | 終端ブロック（`BFINAL=1`）の復号完了を返します | [例](../../../examples/System.IO.Compression/types/DeflateCodecs.md#deflatedecoder_is_finished) |
| `decode_step` | `CompressionResult<(usize, bool)>` | 入力チャンクを復号して `output` へ追記し、`(消費バイト数, 完了フラグ)` を返します | [例](../../../examples/System.IO.Compression/types/DeflateCodecs.md#deflatedecoder_decode_step) |

### `ZLibEncoder` のメソッド

| メソッド | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- |
| `new` | `Self` | 指定圧縮レベルで `ZLibEncoder` を生成します | [例](../../../examples/System.IO.Compression/types/DeflateCodecs.md#zlibencoder_new) |
| `reset` | `()` | 状態を初期化し新しい ZLib ストリーム圧縮に再利用可能にします | [例](../../../examples/System.IO.Compression/types/DeflateCodecs.md#zlibencoder_reset) |
| `is_finished` | `bool` | 終端ブロックと Adler-32 トレーラーの出力完了を返します | [例](../../../examples/System.IO.Compression/types/DeflateCodecs.md#zlibencoder_is_finished) |
| `adler32` | `u32` | これまでに供給された入力データの累計 Adler-32 値を返します | [例](../../../examples/System.IO.Compression/types/DeflateCodecs.md#zlibencoder_adler32) |
| `encode_step` | `CompressionResult<(usize, bool)>` | 入力チャンクを ZLib 圧縮して `output` へ追記し、`(消費バイト数, 完了フラグ)` を返します | [例](../../../examples/System.IO.Compression/types/DeflateCodecs.md#zlibencoder_encode_step) |

### `ZLibDecoder` のメソッド

| メソッド | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- |
| `new` | `Self` | 辞書なしの標準 `ZLibDecoder` を生成します | [例](../../../examples/System.IO.Compression/types/DeflateCodecs.md#zlibdecoder_new) |
| `with_dictionary` | `Self` | 事前定義辞書（RFC 1950 `FDICT`）付きの `ZLibDecoder` を生成します | [例](../../../examples/System.IO.Compression/types/DeflateCodecs.md#zlibdecoder_with_dictionary) |
| `reset` | `()` | 状態を初期化します（設定済みの辞書は保持されます） | [例](../../../examples/System.IO.Compression/types/DeflateCodecs.md#zlibdecoder_reset) |
| `is_finished` | `bool` | 復号と Adler-32 トレーラー検証の完了を返します | [例](../../../examples/System.IO.Compression/types/DeflateCodecs.md#zlibdecoder_is_finished) |
| `adler32` | `u32` | これまでに展開された出力データの累計 Adler-32 値を返します | [例](../../../examples/System.IO.Compression/types/DeflateCodecs.md#zlibdecoder_adler32) |
| `decode_step` | `CompressionResult<(usize, bool)>` | 入力チャンクを復号・検証して `output` へ追記し、`(消費バイト数, 完了フラグ)` を返します | [例](../../../examples/System.IO.Compression/types/DeflateCodecs.md#zlibdecoder_decode_step) |

---

## メソッド詳細

### deflateencoder_new
[コード例を見る](../../../examples/System.IO.Compression/types/DeflateCodecs.md#deflateencoder_new)

```rust
// DeflateEncoder::new
pub fn new(level: CompressionLevel) -> Self
```

指定した圧縮レベル（`NoCompression` → `0`, `Fastest` → `1`, `Optimal` → `6`, `SmallestSize` → `9`, `Level(n)` → `0..=9` クランプ値）で `DeflateEncoder` を生成します。

* **引数：**
  * `level: CompressionLevel` — 圧縮レベル指定
* **戻り値：** 初期化された `DeflateEncoder`

### deflateencoder_reset
[コード例を見る](../../../examples/System.IO.Compression/types/DeflateCodecs.md#deflateencoder_reset)

```rust
// DeflateEncoder::reset
pub fn reset(&mut self)
```

LZ77 探索テーブル・未圧縮バッファ・ビットライター・完了フラグを初期状態へ戻し、同じ圧縮レベル設定のまま新しいストリームの圧縮に再利用できるようにします。遅延キャッシュ済みの固定ハフマン符号表は維持されます。

* **引数：** なし
* **戻り値：** なし

### deflateencoder_is_finished
[コード例を見る](../../../examples/System.IO.Compression/types/DeflateCodecs.md#deflateencoder_is_finished)

```rust
// DeflateEncoder::is_finished
pub fn is_finished(&self) -> bool
```

`FlushMode::Finish` による終端ブロック（`BFINAL=1`）とバイト境界アラインの書き出しが完了したかを返します。

* **引数：** なし
* **戻り値：** 完了済みなら `true`、未完了なら `false`

### deflateencoder_encode_step
[コード例を見る](../../../examples/System.IO.Compression/types/DeflateCodecs.md#deflateencoder_encode_step)

```rust
// DeflateEncoder::encode_step
pub fn encode_step(
    &mut self,
    input: &[u8],
    output: &mut Vec<u8>,
    flush: FlushMode,
) -> CompressionResult<(usize, bool)>
```

`input` を内部バッファ（最大 `32,768` バイト）へ取り込み、満杯時または `flush` 指定に応じて圧縮ブロックを `output` の末尾へ追記します。

* **引数：**
  * `input: &[u8]` — 圧縮対象の入力バイトチャンク
  * `output: &mut Vec<u8>` — 圧縮出力の追記先バッファ（既存内容は保持される）
  * `flush: FlushMode` — `None`（通常蓄積）/ `Sync`（非終端フラッシュ ＋ `00 00 FF FF` 空 Stored ブロック）/ `Finish`（終端ブロック `BFINAL=1` ＋ バイトアライン）
* **戻り値：** `Ok((消費した入力バイト数, 完了フラグ))`
* **エラー・境界挙動：**
  * 完了済み（`is_finished() == true`）の状態で再呼び出しすると、何も出力せず即座に `Ok((0, true))` を返します。
  * レベル `0` では常に Stored ブロック（`BTYPE=00`）を出力します。レベル `1..=9` で空ブロックを終端する場合は Fixed Huffman 空ブロック（`BTYPE=01`, EOB `256`）を出力します。
  * 内部エラー（パラメータ範囲外・符号表生成失敗等）は `CompressionErrorKind::InvalidParameter` または `CompressionErrorKind::CorruptData` として返ります。

### deflatedecoder_new
[コード例を見る](../../../examples/System.IO.Compression/types/DeflateCodecs.md#deflatedecoder_new)

```rust
// DeflateDecoder::new
pub fn new() -> Self
```

初期状態の `DeflateDecoder` を生成します。32 KiB リングウィンドウおよび固定ハフマンテーブルは最初の必要時まで遅延確保されます。

* **引数：** なし
* **戻り値：** 初期化された `DeflateDecoder`

### deflatedecoder_reset
[コード例を見る](../../../examples/System.IO.Compression/types/DeflateCodecs.md#deflatedecoder_reset)

```rust
// DeflateDecoder::reset
pub fn reset(&mut self)
```

状態機械・ビットアキュムレータ・符号長配列・確保済みウィンドウの中身を初期化し、別の Deflate ストリームの復号に再利用できるようにします。

* **引数：** なし
* **戻り値：** なし

### deflatedecoder_is_finished
[コード例を見る](../../../examples/System.IO.Compression/types/DeflateCodecs.md#deflatedecoder_is_finished)

```rust
// DeflateDecoder::is_finished
pub fn is_finished(&self) -> bool
```

終端ブロック（`BFINAL=1`）の復号およびバイト境界アラインが完了したかを返します。

* **引数：** なし
* **戻り値：** 完了済みなら `true`、未完了なら `false`

### deflatedecoder_decode_step
[コード例を見る](../../../examples/System.IO.Compression/types/DeflateCodecs.md#deflatedecoder_decode_step)

```rust
// DeflateDecoder::decode_step
pub fn decode_step(
    &mut self,
    input: &[u8],
    output: &mut Vec<u8>,
    eof: bool,
) -> CompressionResult<(usize, bool)>
```

`input` を可能な限り復号し、展開済みバイト列を `output` の末尾へ追記します。1 バイトずつの分割供給から一括供給まで同一の結果を返します。

* **引数：**
  * `input: &[u8]` — 入力圧縮データのチャンク
  * `output: &mut Vec<u8>` — 展開結果の追記先バッファ（既存内容は保持される）
  * `eof: bool` — 入力末尾に到達したか（`false` の場合は追加入力待ちで `Ok((consumed, false))` を返す）
* **戻り値：** `Ok((消費した入力バイト数, 完了フラグ))`
* **エラー・境界挙動：**
  * 完了済み（`is_finished() == true`）の状態で再呼び出しすると `Ok((0, true))` を返します。
  * 終端到達後の後続バイト（例：トレーラーデータ）は消費せず、`consumed` はちょうど終端ブロック直後のバイト位置を指します。
  * `eof == true` で必要なビット/バイトが不足している場合：`CompressionErrorKind::UnexpectedEof`
  * 予約 `BTYPE=11`・Stored `LEN`/`NLEN` 不一致・`HLIT > 286` / `HDIST > 32`・ハフマン木不正（Kraft 過大購読/不完全木/符号長超過/EOB 欠落）・反復コード `16` の先頭出現・予約シンボル `286`/`287`・予約距離コード `30`/`31`・履歴外一致距離：`CompressionErrorKind::CorruptData`

### zlibencoder_new
[コード例を見る](../../../examples/System.IO.Compression/types/DeflateCodecs.md#zlibencoder_new)

```rust
// ZLibEncoder::new
pub fn new(level: CompressionLevel) -> Self
```

指定した圧縮レベルで `ZLibEncoder` を生成します。内部では [`DeflateEncoder`](#deflateencoder_new) と [`Adler32`](./Adler32.md) を保持します。

* **引数：**
  * `level: CompressionLevel` — 圧縮レベル指定（`0..=9` へ変換、`FLEVEL` ヘッダにも反映）
* **戻り値：** 初期化された `ZLibEncoder`

### zlibencoder_reset
[コード例を見る](../../../examples/System.IO.Compression/types/DeflateCodecs.md#zlibencoder_reset)

```rust
// ZLibEncoder::reset
pub fn reset(&mut self)
```

内部の Deflate エンコーダ・Adler-32 計算器・ヘッダ送出フラグ・完了フラグを初期状態へ戻し、同じ圧縮レベルで再利用可能にします。

* **引数：** なし
* **戻り値：** なし

### zlibencoder_is_finished
[コード例を見る](../../../examples/System.IO.Compression/types/DeflateCodecs.md#zlibencoder_is_finished)

```rust
// ZLibEncoder::is_finished
pub fn is_finished(&self) -> bool
```

終端 Deflate ブロックおよび 4 バイトビッグエンディアン Adler-32 トレーラーの出力が完了したかを返します。

* **引数：** なし
* **戻り値：** 完了済みなら `true`、未完了なら `false`

### zlibencoder_adler32
[コード例を見る](../../../examples/System.IO.Compression/types/DeflateCodecs.md#zlibencoder_adler32)

```rust
// ZLibEncoder::adler32
pub fn adler32(&self) -> u32
```

これまでに `encode_step` で消費された入力データの累計 Adler-32 チェックサム値を返します。

* **引数：** なし
* **戻り値：** 累計 Adler-32 値（`u32`、未処理時は `1`）

### zlibencoder_encode_step
[コード例を見る](../../../examples/System.IO.Compression/types/DeflateCodecs.md#zlibencoder_encode_step)

```rust
// ZLibEncoder::encode_step
pub fn encode_step(
    &mut self,
    input: &[u8],
    output: &mut Vec<u8>,
    flush: FlushMode,
) -> CompressionResult<(usize, bool)>
```

初回呼び出し時に 2 バイト RFC 1950 ヘッダ（`CMF=0x78`, `FDICT=0`, `FLEVEL`, `FCHECK`）を `output` へ出力し、続いて入力データを Deflate 圧縮しながら消費バイト分で Adler-32 を更新します。`flush == FlushMode::Finish` により圧縮が完了すると、末尾にビッグエンディアン 4 バイトの Adler-32 トレーラーを追記します。

* **引数：**
  * `input: &[u8]` — 圧縮対象の入力バイトチャンク
  * `output: &mut Vec<u8>` — ZLib 形式バイト列の追記先バッファ
  * `flush: FlushMode` — `None` / `Sync` / `Finish`
* **戻り値：** `Ok((消費した入力バイト数, 完了フラグ))`
* **エラー・境界挙動：** 完了済みの状態で再呼び出しすると何も追記せず `Ok((0, true))` を返します。初回呼び出しが空入力かつ `FlushMode::None` であっても 2 バイトヘッダは即座に出力されます。

### zlibdecoder_new
[コード例を見る](../../../examples/System.IO.Compression/types/DeflateCodecs.md#zlibdecoder_new)

```rust
// ZLibDecoder::new
pub fn new() -> Self
```

事前定義辞書を設定しない標準状態の `ZLibDecoder` を生成します。

* **引数：** なし
* **戻り値：** 初期化された `ZLibDecoder`

### zlibdecoder_with_dictionary
[コード例を見る](../../../examples/System.IO.Compression/types/DeflateCodecs.md#zlibdecoder_with_dictionary)

```rust
// ZLibDecoder::with_dictionary
pub fn with_dictionary(dict: &[u8]) -> Self
```

RFC 1950 の事前定義辞書（`FDICT`）バイト列を複製保持した `ZLibDecoder` を生成します。入力ストリームの `FLG & 0x20` が立っている場合、ヘッダ直後の `DICTID`（ビッグエンディアン 4 バイト）を [`Adler32::hash_to_u32(dict)`](./Adler32.md#hash_to_u32) と照合し、一致時のみデコーダの仮想履歴ウィンドウへ設定します。

* **引数：**
  * `dict: &[u8]` — 事前定義辞書のバイト列
* **戻り値：** 辞書付きの `ZLibDecoder`
* **境界挙動：** 入力ストリームで `FDICT == 0` の場合は辞書を使用せずに通常展開します。

### zlibdecoder_reset
[コード例を見る](../../../examples/System.IO.Compression/types/DeflateCodecs.md#zlibdecoder_reset)

```rust
// ZLibDecoder::reset
pub fn reset(&mut self)
```

状態機械・ヘッダ/辞書 ID/トレーラーバッファ・内部 Deflate デコーダ・Adler-32 計算器を初期状態へ戻します。[`with_dictionary`](#zlibdecoder_with_dictionary) で設定済みの辞書バイト列は保持されるため、同一辞書を使う複数ストリームの連続展開に再利用できます。

* **引数：** なし
* **戻り値：** なし

### zlibdecoder_is_finished
[コード例を見る](../../../examples/System.IO.Compression/types/DeflateCodecs.md#zlibdecoder_is_finished)

```rust
// ZLibDecoder::is_finished
pub fn is_finished(&self) -> bool
```

ZLib ヘッダ検証・Deflate 本体の復号・Adler-32 トレーラー検証のすべてが完了したかを返します。

* **引数：** なし
* **戻り値：** 検証完了済みなら `true`、未完了なら `false`

### zlibdecoder_adler32
[コード例を見る](../../../examples/System.IO.Compression/types/DeflateCodecs.md#zlibdecoder_adler32)

```rust
// ZLibDecoder::adler32
pub fn adler32(&self) -> u32
```

これまでに復号して `output` へ出力したデータの累計 Adler-32 値を返します。事前定義辞書のバイト列は RFC 1950 仕様どおり計算対象に含まれません。

* **引数：** なし
* **戻り値：** 累計 Adler-32 値（`u32`、未出力時は `1`）

### zlibdecoder_decode_step
[コード例を見る](../../../examples/System.IO.Compression/types/DeflateCodecs.md#zlibdecoder_decode_step)

```rust
// ZLibDecoder::decode_step
pub fn decode_step(
    &mut self,
    input: &[u8],
    output: &mut Vec<u8>,
    eof: bool,
) -> CompressionResult<(usize, bool)>
```

入力チャンクに対してヘッダ検証 → （`FDICT` 時のみ）`DICTID` 照合と辞書適用 → Deflate 復号と出力に対する Adler-32 更新 → 4 バイトビッグエンディアン Adler-32 トレーラー検証を段階実行します。

* **引数：**
  * `input: &[u8]` — ZLib 形式入力データのチャンク
  * `output: &mut Vec<u8>` — 展開結果の追記先バッファ
  * `eof: bool` — 入力末尾到達フラグ
* **戻り値：** `Ok((消費した入力バイト数, 完了フラグ))`
* **エラー・境界挙動：**
  * 完了済み（`is_finished() == true`）の状態で再呼び出しすると `Ok((0, true))` を返します。
  * ヘッダ `CM != 8` / `CINFO > 7` / `FCHECK mod 31 != 0`、または内部 Deflate 破損：`CompressionErrorKind::CorruptData`
  * `FDICT=1` なのに辞書未設定、または `DICTID` が `Adler32::hash_to_u32(dict)` と不一致：`CompressionErrorKind::DictionaryMismatch`
  * 末尾 Adler-32 トレーラーと計算値が不一致：`CompressionErrorKind::ChecksumMismatch`
  * `eof == true` でヘッダ・`DICTID`・本体・トレーラーが途中終了：`CompressionErrorKind::UnexpectedEof`
