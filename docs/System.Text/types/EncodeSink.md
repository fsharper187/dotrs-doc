[仕様トップ](../../index.md) > [System.Text](../index.md) > EncodeSink ｜ [この型のコード例一覧へ](../../../examples/System.Text/types/EncodeSink.md)

# EncodeSink (`EncodeSink`, `UnmappedChar`, `UnmappedBytes`)

[`Encoding::encode_with_hook`](../Encoding.md#encode_with_hook) および [`Encoding::decode_with_hook`](../Encoding.md#decode_with_hook) の動的フォールバックフックで使用されるコンテキスト型・シンク型群です。未変換文字情報 [`UnmappedChar`](#unmappedchar)、未変換バイト列情報 [`UnmappedBytes`](#unmappedbytes)、およびシフト状態整合性を保護しながら代替出力を書き込む [`EncodeSink`](#encodesink) で構成されます。

* **名前空間：** `dotrs::System::Text`
* **対応する .NET 11 型：** `System.Text.EncoderFallbackBuffer` / `System.Text.DecoderFallbackBuffer` 相当
* **必要な Cargo Feature：** `encoding`（既定で有効）

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点**
> * **クロージャ＋シンクによる安全な状態管理：** .NET のステートフルな `FallbackBuffer` 継承クラスに代えて、引数として渡される `UnmappedChar` / `UnmappedBytes` と `&mut EncodeSink<'_>` を用いた関数型フック API を提供します。
> * **シフト状態の自動保守：** `Iso2022Jp` や EBCDIC（`Cp930` / `Cp939`）のエンコード中に `EncodeSink::write_raw_sbcs` / `write_raw_dbcs_pair` / `write_replacement_str` を呼び出すと、現在のシフト状態に応じて必要なエスケープシーケンス（`ESC ( B` / `ESC $ B`）や `SO (0x0E)` / `SI (0x0F)` が自動で挿入・更新されるため、フック実装側がシフト状態の崩れを気にする必要がありません。

---

## 型定義一覧

### EncodeSink

```rust
pub struct EncodeSink<'a> { /* 内部フィールド非公開 */ }
```

`Encoding::encode_with_hook` のフック内で、出力バッファと現在のシフト状態へ安全にアクセスするためのライタシンクです。

### UnmappedChar

```rust
#[derive(Clone, Copy, Debug, PartialEq, Eq)]
pub struct UnmappedChar {
    pub offset: usize,
    pub ch: char,
}
```

`Encoding::encode_with_hook` のフックへ渡される未変換文字情報です。

* **導出トレイト：** `Clone`, `Copy`, `Debug`, `PartialEq`, `Eq`

| フィールド | 型 | 説明 |
| :--- | :--- | :--- |
| `offset` | `usize` | 入力文字列 `&str` 先頭からの UTF-8 バイトオフセット |
| `ch` | `char` | ターゲットエンコーディングで表現できなかった Unicode 文字 |

### UnmappedBytes

```rust
#[derive(Clone, Copy, Debug, PartialEq, Eq)]
pub struct UnmappedBytes<'a> {
    pub offset: usize,
    pub bytes: &'a [u8],
    pub kind: EncodingErrorKind,
}
```

`Encoding::decode_with_hook` のフックへ渡される不正・未定義バイト列情報です。

* **導出トレイト：** `Clone`, `Copy`, `Debug`, `PartialEq`, `Eq`

| フィールド | 型 | 説明 |
| :--- | :--- | :--- |
| `offset` | `usize` | 入力バイト列 `&[u8]` 先頭からのバイトオフセット |
| `bytes` | `&'a [u8]` | 不正または未定義と判定されたバイト列スライス |
| `kind` | [`EncodingErrorKind`](./EncodingError.md) | 検出されたエラーの分類（`InvalidByteSequence` / `UnexpectedEof` / `UndefinedCode` 等） |

---

## メソッド一覧 (`EncodeSink`)

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `write_replacement_str` | `EncoderFallbackBuffer` 置換返却相当 | `Result<(), EncodingError>` | 代替文字列をターゲットエンコーディングで厳密エンコードして書き込みます | [例](../../../examples/System.Text/types/EncodeSink.md#encodesink_write_replacement_str) |
| `write_raw_sbcs` | 独自拡張 | `Result<(), EncodingError>` | 生の 1 バイト系バイト列をシフト整合性を保ちながら書き込みます | [例](../../../examples/System.Text/types/EncodeSink.md#encodesink_write_raw_sbcs) |
| `write_raw_dbcs_pair` | 独自拡張 | `Result<(), EncodingError>` | 生の 2 バイト文字ペア（外字 DBCS 等）をシフト整合性を保ちながら書き込みます | [例](../../../examples/System.Text/types/EncodeSink.md#encodesink_write_raw_dbcs_pair) |

## メソッド詳細 (`EncodeSink`)

### encodesink_write_replacement_str
[コード例を見る](../../../examples/System.Text/types/EncodeSink.md#encodesink_write_replacement_str)

```rust
pub fn write_replacement_str(&mut self, s: &str) -> Result<(), EncodingError>
```

代替 UTF-8 文字列 `s` を現在のターゲットエンコーディングおよび現在のシフト状態（EBCDIC `in_dbcs` / `Iso2022Jp` `IsoState`）を引き継いで厳密エンコードし、出力バッファへ書き込みます。

* **引数：**
  * `s: &str` — 出力する代替 UTF-8 文字列
* **戻り値：** 成功時は `Ok(())`
* **エラー条件：** `s` に対象エンコーディングで表現できない文字が含まれる場合は [`EncodingError`](./EncodingError.md)（`UnmappableChar`）を返します

### encodesink_write_raw_sbcs
[コード例を見る](../../../examples/System.Text/types/EncodeSink.md#encodesink_write_raw_sbcs)

```rust
pub fn write_raw_sbcs(&mut self, bytes: &[u8]) -> Result<(), EncodingError>
```

生の 1 バイト系バイト列 `bytes` をそのまま出力バッファへ書き込みます。

* **引数：**
  * `bytes: &[u8]` — 書き込む生 SBCS バイト列
* **戻り値：** 成功時は `Ok(())`
* **境界挙動：**
  * `Iso2022Jp` で現在 ASCII 以外のシフト状態にある場合は、自動的に `ESC ( B` を出力して ASCII 状態へ戻してから `bytes` を書き込みます。
  * EBCDIC（`Cp930` / `Cp939`）で現在 DBCS シフト中（`SO` 内）にある場合は、自動的に `SI (0x0F)` を出力して SBCS 状態へ戻してから `bytes` を書き込みます（`bytes` が空の場合は何もしません）。
* **エラー条件：** EBCDIC（`Cp930` / `Cp939`）時に `bytes` 内にシフト制御バイト `0x0E` (`SO`) または `0x0F` (`SI`) が含まれている場合は `EncodingErrorKind::InvalidByteSequence` を返します

### encodesink_write_raw_dbcs_pair
[コード例を見る](../../../examples/System.Text/types/EncodeSink.md#encodesink_write_raw_dbcs_pair)

```rust
pub fn write_raw_dbcs_pair(&mut self, b1: u8, b2: u8) -> Result<(), EncodingError>
```

生の 2 バイト文字コード `(b1, b2)`（DBCS 外字やカスタム 2 バイトコード等）を、シフト整合性を保ちながら出力バッファへ書き込みます。

* **引数：**
  * `b1: u8` — 2 バイト文字の第 1 バイト
  * `b2: u8` — 2 バイト文字の第 2 バイト
* **戻り値：** 成功時は `Ok(())`
* **境界挙動：**
  * `Iso2022Jp` で現在 `Jis0208` 以外の状態にある場合は、自動的に `ESC $ B` を出力してから `[b1, b2]` を書き込みます。
  * EBCDIC（`Cp930` / `Cp939`）で現在 SBCS 状態にある場合は、自動的に `SO (0x0E)` を出力して DBCS 状態へ遷移してから `[b1, b2]` を書き込みます（連続する DBCS 書き込み時は冗長な `SO` を出しません）。
* **エラー条件：** EBCDIC（`Cp930` / `Cp939`）時に `(b1, b2)` が `(0x40, 0x40)` または双方 `0x41..=0xFE` の範囲外である場合は `EncodingErrorKind::InvalidByteSequence` を返します
