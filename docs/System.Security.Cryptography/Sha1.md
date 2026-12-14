[仕様トップ](../index.md) > [System.Security.Cryptography](./index.md) > Sha1 ｜ [このクラスのコード例一覧へ](../../examples/System.Security.Cryptography/Sha1.md)

# Sha1

FIPS 180-4 準拠の SHA-1 ハッシュ計算機です（**レガシープロトコル互換限定**）。Pure Safe Rust で実装されており、160 ビット（20 バイト）のダイジェストをワンショットまたはストリーミング分割入力で計算します。

> [!CAUTION]
> **セキュリティ警告（レガシープロトコル互換限定）**
> SHA-1 は現実的な計算量による衝突攻撃（Chosen-Prefix Collision 等）に対して暗号学的に脆弱であり、**新規のデジタル署名・証明書検証・ファイルや通信の整合性保証には絶対に使用しないでください**。
> 本実装は以下の既存プロトコル互換用途に限定して提供されています。
> * RFC 6455 WebSocket ハンドシェイク（`Sec-WebSocket-Accept` ヘッダ計算）
> * TDS（Tabular Data Stream）等のレガシープロトコル仕様
> * レガシーシステム互換の PBKDF2-HMAC-SHA1（`HmacSha1` / `Pbkdf2`）
>
> 通常のハッシュ用途・整合性チェック・新規システム設計には、必ず [`Sha256`](./Sha256.md)・[`Sha384`](./Sha384.md)・[`Sha512`](./Sha512.md) を使用してください。

* **名前空間：** `dotrs::System::Security::Cryptography`
* **対応する .NET 11 型：** `System.Security.Cryptography.SHA1` / `System.Security.Cryptography.IncrementalHash`
* **必要な Cargo Feature：** `crypto`
* **導出・実装トレイト：** `Clone`, `Default`, `core::fmt::Debug`, `Drop`

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点**
> * **スタック上の純粋値型（`Drop` による自動消去）：** .NET 11 の `SHA1` / `IncrementalHash` と異なり、動的確保や `IDisposable` 不要の値型として提供され、`Drop`・`finalize`・`finalize_reset`・`reset` 時に内部状態とバッファを安全にゼロ消去します。
> * **常に固定長配列 `[u8; 20]` を返却：** 出力サイズが定数 `OUTPUT_SIZE`（`20`）で確定しているため、バッファ長不足によるエラーや例外が発生しません。
> * **`const fn` 構築と `Clone` による状態分岐：** `Sha1::new()` は `const` コンテキストで評価でき、`Clone` により中間状態の複製が可能です。
> * **`dotrs::prelude` には含まれません：** 誤用を防ぐ意味も含め、`Sha1` は `dotrs::prelude::*` に含まれていません。互換用途で利用する場合は `dotrs::System::Security::Cryptography::Sha1` を明示的にインポートしてください。
> * **`Debug` 出力のマスク化：** デバッグフォーマット時は常に `"Sha1([REDACTED])"` を出力します。

## 定数一覧

| 定数 | 型 | 値 / 説明 |
| :--- | :--- | :--- |
| `BLOCK_SIZE` | `usize` | `64` — SHA-1 の圧縮ブロックサイズ（バイト単位） |
| `OUTPUT_SIZE` | `usize` | `20` — 生成されるダイジェスト出力サイズ（バイト単位 / 160 bit） |

## メソッド一覧

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `new` | `IncrementalHash.CreateHash(SHA1)` | `Self` | 初期状態の `Sha1` インスタンスを生成します（`const fn`） | [例](../../examples/System.Security.Cryptography/Sha1.md#new) |
| `update` | `IncrementalHash.AppendData(ReadOnlySpan<byte>)` | `()` | 入力バイト列を追加してハッシュ状態を更新します | [例](../../examples/System.Security.Cryptography/Sha1.md#update) |
| `finalize` | `IncrementalHash.GetCurrentHash()`（値消費版） | `[u8; 20]` | 計算を確定して 20 バイトのダイジェストを返し、状態を消去します | [例](../../examples/System.Security.Cryptography/Sha1.md#finalize) |
| `finalize_reset` | `IncrementalHash.GetHashAndReset()` | `[u8; 20]` | ダイジェストを返したうえでインスタンスを初期状態へリセットします | [例](../../examples/System.Security.Cryptography/Sha1.md#finalize_reset) |
| `reset` | 独自拡張 | `()` | 内部状態とバッファをゼロ消去して初期状態へ戻します | [例](../../examples/System.Security.Cryptography/Sha1.md#reset) |
| `hash` | `SHA1.HashData(ReadOnlySpan<byte>)` | `[u8; 20]` | 入力バイト列の SHA-1 ダイジェストをワンショットで計算します | [例](../../examples/System.Security.Cryptography/Sha1.md#hash) |

## メソッド詳細

### new
[コード例を見る](../../examples/System.Security.Cryptography/Sha1.md#new)

```rust
pub const fn new() -> Self
```

FIPS 180-4 既定の初期ベクトル（`H1_INIT`）で初期化された `Sha1` インスタンスを生成します。`Default::default()` と等価であり、`const` コンテキストでも呼び出せます。

* **引数：** なし
* **戻り値：** 初期状態の `Sha1` インスタンス

### update
[コード例を見る](../../examples/System.Security.Cryptography/Sha1.md#update)

```rust
pub fn update(&mut self, data: &[u8])
```

入力バイトスライス `data` をハッシュ状態へ追加します。64 バイトブロック単位で圧縮を行い、端数を内部バッファに保持するため、分割して複数回呼び出しても一括計算と同一の結果になります。

* **引数：**
  * `data: &[u8]` — ハッシュ計算対象へ追加する入力バイト列
* **戻り値：** なし
* **境界挙動：** `data` が空スライス（`&[]`）の場合は何もせず即座に戻ります

### finalize
[コード例を見る](../../examples/System.Security.Cryptography/Sha1.md#finalize)

```rust
pub fn finalize(mut self) -> [u8; Self::OUTPUT_SIZE]
```

終端パディングと総ビット長（64 ビットビッグエンディアン）を適用して最終圧縮を実行し、20 バイト（`Self::OUTPUT_SIZE`）の SHA-1 ダイジェストを返します。`self` を所有権ごと消費し、完了時に内部状態と未処理バッファを安全にゼロ消去します。

* **引数：** なし（`self` を所有権ごと消費）
* **戻り値：** 20 バイトのビッグエンディアン SHA-1 ダイジェスト配列 `[u8; 20]`
* **境界挙動：** `update` を一度も呼ばずに `finalize` を呼んだ場合は空データ `b""` の SHA-1 ダイジェスト（`da39a3ee...`）を返します

### finalize_reset
[コード例を見る](../../examples/System.Security.Cryptography/Sha1.md#finalize_reset)

```rust
pub fn finalize_reset(&mut self) -> [u8; Self::OUTPUT_SIZE]
```

現在の計算を確定して 20 バイトのダイジェストを返した後、内部状態と 64 バイトバッファをゼロ消去して初期状態へリセットします。同一インスタンスを再利用して連続的に計算する場合に適しています。

* **引数：** なし
* **戻り値：** 20 バイトの SHA-1 ダイジェスト配列 `[u8; 20]`

### reset
[コード例を見る](../../examples/System.Security.Cryptography/Sha1.md#reset)

```rust
pub fn reset(&mut self)
```

途中まで入力した内部状態（`[u32; 5]`）と 64 バイトバッファを `zeroize` 系関数で安全に消去し、バイト長カウンタを `0` にリセットして初期状態へ戻します。

* **引数：** なし
* **戻り値：** なし

### hash
[コード例を見る](../../examples/System.Security.Cryptography/Sha1.md#hash)

```rust
pub fn hash(data: &[u8]) -> [u8; Self::OUTPUT_SIZE]
```

単一のバイトスライス `data` に対する SHA-1 ダイジェストをワンショットで計算して返します。内部で `Self::new()`・`update(data)`・`finalize()` を順に実行します。

> [!WARNING]
> **互換用途限定：** SHA-1 は衝突攻撃に対して脆弱であるため、この関数を新規の整合性検証・デジタル署名・証明書検証に使用しないでください。RFC 6455 WebSocket の `Sec-WebSocket-Accept` 算出、TDS、レガシー PBKDF2-HMAC-SHA1 等のプロトコル互換目的にのみ使用し、通常用途には [`Sha256::hash`](./Sha256.md#hash) 等を使用してください。

* **引数：**
  * `data: &[u8]` — ハッシュを計算する入力バイト列
* **戻り値：** 20 バイトの SHA-1 ダイジェスト配列 `[u8; 20]`
* **境界挙動：** 空スライス `b""` を渡した場合もパニックせず、正規の空入力ダイジェストを返します
