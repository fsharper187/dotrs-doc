[仕様トップ](../index.md) > [System.Security.Cryptography](./index.md) > Ripemd160 ｜ [このクラスのコード例一覧へ](../../examples/System.Security.Cryptography/Ripemd160.md)

# Ripemd160

ISO/IEC 10118-3 準拠の RIPEMD-160 暗号学的ハッシュ計算機です。Pure Safe Rust で実装されており、160 ビット（20 バイト）のメッセージダイジェストをワンショットまたはストリーミング分割入力で計算します。

`Sha256` と組み合わせた `HASH160`（`Ripemd160::hash(&Sha256::hash(pubkey))`）の計算や、レガシー暗号プロトコルとの互換用途で使用できます。`Drop`・`finalize`・`finalize_reset`・`reset` 実行時には内部状態ワードとブロックバッファを安全にゼロ消去し、`Debug` 出力は常に `"Ripemd160([REDACTED])"` となります。

* **名前空間：** `dotrs::System::Security::Cryptography`
* **対応する .NET 11 型：** なし（`dotrs` 独自拡張 / .NET 5+ で `RIPEMD160` は廃止）
* **必要な Cargo Feature：** `crypto`
* **導出・実装トレイト：** `Clone`, `Default`, `core::fmt::Debug`, `Drop`

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点**
> * **.NET 11 には存在しないアルゴリズムの提供：** `System.Security.Cryptography.RIPEMD160` は .NET Core 以降で削除されていますが、`dotrs` では互換性やアドレス生成（`HASH160` 等）のために Pure Safe Rust 実装として標準搭載しています。
> * **スタック上の純粋値型（`Drop` による自動消去）：** 動的メモリ確保や破棄用メソッド（`Dispose`）を持たない軽量な値型であり、他のハッシュ型（`Sha256` 等）と完全に同一の API 体系（`new`・`update`・`finalize`・`finalize_reset`・`reset`・`hash`）を備えています。
> * **リトルエンディアン内部表現：** ISO/IEC 10118-3 仕様に従い、パディング時の 64 ビット長フィールドおよび最終ダイジェスト出力のワード変換はリトルエンディアンで行われます。
> * **`dotrs::prelude` には含まれません：** 使用する場合は `dotrs::System::Security::Cryptography::Ripemd160` を明示的にインポートしてください。
> * **セキュリティに関する補足：** ダイジェスト長が 160 ビット（衝突耐性 80 ビット相当）であるため、新規の汎用衝突耐性ハッシュとしては [`Sha256`](./Sha256.md)・[`Sha384`](./Sha384.md)・[`Sha512`](./Sha512.md) を優先して選択してください。

## 定数一覧

| 定数 | 型 | 値 / 説明 |
| :--- | :--- | :--- |
| `BLOCK_SIZE` | `usize` | `64` — RIPEMD-160 の圧縮ブロックサイズ（バイト単位） |
| `OUTPUT_SIZE` | `usize` | `20` — 生成されるダイジェスト出力サイズ（バイト単位 / 160 bit） |

## メソッド一覧

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `new` | 独自拡張 | `Self` | 初期状態の `Ripemd160` インスタンスを生成します（`const fn`） | [例](../../examples/System.Security.Cryptography/Ripemd160.md#new) |
| `update` | 独自拡張 | `()` | 入力バイト列を追加してハッシュ状態を更新します | [例](../../examples/System.Security.Cryptography/Ripemd160.md#update) |
| `finalize` | 独自拡張 | `[u8; 20]` | 計算を確定して 20 バイトのダイジェストを返し、状態を消去します | [例](../../examples/System.Security.Cryptography/Ripemd160.md#finalize) |
| `finalize_reset` | 独自拡張 | `[u8; 20]` | ダイジェストを返したうえでインスタンスを初期状態へリセットします | [例](../../examples/System.Security.Cryptography/Ripemd160.md#finalize_reset) |
| `reset` | 独自拡張 | `()` | 内部状態とバッファをゼロ消去して初期状態へ戻します | [例](../../examples/System.Security.Cryptography/Ripemd160.md#reset) |
| `hash` | 独自拡張 | `[u8; 20]` | 入力バイト列の RIPEMD-160 ダイジェストをワンショットで計算します | [例](../../examples/System.Security.Cryptography/Ripemd160.md#hash) |

## メソッド詳細

### new
[コード例を見る](../../examples/System.Security.Cryptography/Ripemd160.md#new)

```rust
pub const fn new() -> Self
```

ISO/IEC 10118-3 既定の初期ベクトル（`H_RIPEMD160_INIT`）で初期化された `Ripemd160` インスタンスを生成します。`Default::default()` と等価であり、`const` コンテキストでも呼び出せます。

* **引数：** なし
* **戻り値：** 初期状態の `Ripemd160` インスタンス

### update
[コード例を見る](../../examples/System.Security.Cryptography/Ripemd160.md#update)

```rust
pub fn update(&mut self, data: &[u8])
```

入力バイトスライス `data` をハッシュ状態へ追加します。64 バイトブロック単位で左右 2 系統（各 80 ステップ）の圧縮を行い、端数を内部バッファに保持するため、分割入力しても一括計算と同一の結果になります。

* **引数：**
  * `data: &[u8]` — ハッシュ計算対象へ追加する入力バイト列
* **戻り値：** なし
* **境界挙動：** `data` が空スライス（`&[]`）の場合は何もせず即座に戻ります

### finalize
[コード例を見る](../../examples/System.Security.Cryptography/Ripemd160.md#finalize)

```rust
pub fn finalize(mut self) -> [u8; Self::OUTPUT_SIZE]
```

終端パディングと総ビット長（64 ビットリトルエンディアン）を適用して最終圧縮を実行し、20 バイト（`Self::OUTPUT_SIZE`）の RIPEMD-160 ダイジェストを返します。`self` を所有権ごと消費し、完了時に内部状態と未処理バッファを安全にゼロ消去します。

* **引数：** なし（`self` を所有権ごと消費）
* **戻り値：** 20 バイトの RIPEMD-160 ダイジェスト配列 `[u8; 20]`
* **境界挙動：** `update` を一度も呼ばずに `finalize` を呼んだ場合は空データ `b""` の RIPEMD-160 ダイジェスト（`9c1185a5...`）を返します

### finalize_reset
[コード例を見る](../../examples/System.Security.Cryptography/Ripemd160.md#finalize_reset)

```rust
pub fn finalize_reset(&mut self) -> [u8; Self::OUTPUT_SIZE]
```

現在の計算を確定して 20 バイトのダイジェストを返した後、内部状態と 64 バイトバッファをゼロ消去して初期状態へリセットします。インスタンスを再利用して連続的に計算する場合に適しています。

* **引数：** なし
* **戻り値：** 20 バイトの RIPEMD-160 ダイジェスト配列 `[u8; 20]`

### reset
[コード例を見る](../../examples/System.Security.Cryptography/Ripemd160.md#reset)

```rust
pub fn reset(&mut self)
```

途中まで入力した内部状態（`[u32; 5]`）と 64 バイトバッファを `zeroize` 系関数で安全に消去し、バイト長カウンタを `0` にリセットして初期状態へ戻します。

* **引数：** なし
* **戻り値：** なし

### hash
[コード例を見る](../../examples/System.Security.Cryptography/Ripemd160.md#hash)

```rust
pub fn hash(data: &[u8]) -> [u8; Self::OUTPUT_SIZE]
```

単一のバイトスライス `data` に対する RIPEMD-160 ダイジェストをワンショットで計算して返します。内部で `Self::new()`・`update(data)`・`finalize()` を順に実行します。

* **引数：**
  * `data: &[u8]` — ハッシュを計算する入力バイト列
* **戻り値：** 20 バイトの RIPEMD-160 ダイジェスト配列 `[u8; 20]`
* **境界挙動：** 空スライス `b""` を渡した場合もパニックせず、正規の空入力ダイジェストを返します
