[仕様トップ](../../index.md) > [System.IO](../index.md) > AsyncRead ｜ [この型のコード例一覧へ](../../../examples/System.IO/types/AsyncRead.md)

# AsyncRead

バイト列を非同期に読み取るための基本トレイトです。ファイル・TCP/TLS ストリーム・HTTP レスポンスストリーム・バッファ付きリーダー・`&[u8]` スライス等を統一インターフェースで抽象化します。

* **名前空間：** `dotrs::System::IO`（`dotrs::prelude::AsyncRead` でも再公開）
* **対応する .NET 11 型：** `System.IO.Stream`（`ReadAsync` 系メソッド群）
* **必要な Cargo Feature：** なし（常時有効）

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点**
> * **Rust ネイティブ `async fn` トレイト：** `dotrs` は Rust Edition 2024 のネイティブ `async fn in trait` を直接採用しており、外部クレート依存や手動の `Pin<Box<dyn Future>>` 割り当てを必須とせず `await` できます。
> * **キャンセル対応の分離設計：** .NET の `ReadAsync(Memory<byte>, CancellationToken)` のように `AsyncRead` 自身へ `CancellationToken` を毎回渡すのではなく、トレイト自体は簡潔な `read_async(&mut self, buf: &mut [u8])` とし、必要な場合は [`Task::with_timeout`](../../System.Threading/Task.md) やトークン連携コンビネータ、あるいは各具象型の `*_with_token_async` メソッドと組み合わせて使用します。
> * **UTF-8 不正時の非破壊保証：** `read_to_string_async` は一時 `Vec<u8>` へ読み切ってから UTF-8 検証を行うため、不正バイト列（`IoErrorKind::InvalidUtf8`）で失敗しても呼び出し元の `out: &mut String` は変更されません。

---

## トレイト定義と実装型

```rust
pub trait AsyncRead {
    async fn read_async(&mut self, buf: &mut [u8]) -> IoResult<usize>;
    async fn read_exact_async(&mut self, buf: &mut [u8]) -> IoResult<()> { /* デフォルト実装あり */ }
    async fn read_to_end_async(&mut self, out: &mut Vec<u8>) -> IoResult<usize> { /* デフォルト実装あり */ }
    async fn read_to_string_async(&mut self, out: &mut String) -> IoResult<usize> { /* デフォルト実装あり */ }
}
```

### 主な実装型

* `&mut R`（`R: AsyncRead + ?Sized`）— 可変参照のまま非同期トレイト境界へ委譲
* `&[u8]` — メモリ上のバイトスライスに対する同期互換の非同期読み取り
* [`Take<R>`](./Take.md)（`R: AsyncRead`）— 最大読み取りバイト数を制限するアダプタ
* [`BufReader<R>`](../BufReader.md)（`R: AsyncRead`）— 内部バッファリング付き非同期リーダー
* [`File`](../File.md)（`feature = "fs"`）— `Task::run` ベースの非同期ファイルストリーム

---

## メソッド一覧

| メソッド | 種別 | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `read_async` | 必須 | `Stream.ReadAsync(Memory<byte>)` | [`IoResult<usize>`](./IoError.md) | 読み取れる範囲のバイト列を非同期で `buf` へ読み込み、バイト数を返します | [例](../../../examples/System.IO/types/AsyncRead.md#read_async) |
| `read_exact_async` | デフォルト | `Stream.ReadExactlyAsync(Memory<byte>)` | [`IoResult<()>`](./IoError.md) | `buf` を満たすまで非同期で繰り返し読み取り、途中で終端に達するとエラーを返します | [例](../../../examples/System.IO/types/AsyncRead.md#read_exact_async) |
| `read_to_end_async` | デフォルト | `Stream.CopyToAsync` 等価 | [`IoResult<usize>`](./IoError.md) | 終端（EOF）まで非同期で全バイトを読み取って `out` の末尾へ追記します | [例](../../../examples/System.IO/types/AsyncRead.md#read_to_end_async) |
| `read_to_string_async` | デフォルト | `StreamReader.ReadToEndAsync` | [`IoResult<usize>`](./IoError.md) | 終端（EOF）まで非同期で読み取って UTF-8 検証し、`out` へ追記します | [例](../../../examples/System.IO/types/AsyncRead.md#read_to_string_async) |

---

## メソッド詳細

### read_async
[コード例を見る](../../../examples/System.IO/types/AsyncRead.md#read_async)

```rust
async fn read_async(&mut self, buf: &mut [u8]) -> IoResult<usize>
```

ストリームから非同期にバイト列を読み取り、`buf` の先頭から最大 `buf.len()` バイトまで格納して、実際に読み取ったバイト数を返します。このメソッドは実装型が必ず提供します。

* **引数：**
  * `buf: &mut [u8]` — 読み取ったデータを格納する可変バイトスライス
* **戻り値：** 読み取ったバイト数 `Ok(n)`（`0 <= n <= buf.len()`）
* **境界挙動：** `Ok(0)` はストリーム終端（EOF）到達、または `buf.is_empty()` が渡されたことを示します
* **エラー条件：** 下位の非同期入出力エラー（[`IoError`](./IoError.md)）

### read_exact_async
[コード例を見る](../../../examples/System.IO/types/AsyncRead.md#read_exact_async)

```rust
async fn read_exact_async(&mut self, mut buf: &mut [u8]) -> IoResult<()>
```

`buf` の全要素が埋まるまで `read_async(...).await` を繰り返し実行します。フレームヘッダや固定長メッセージの非同期受信に適しています。

* **引数：**
  * `buf: &mut [u8]` — 正確に `buf.len()` バイトだけ読み取る対象バッファ
* **戻り値：** バッファ全量の読み取りに成功した場合は `Ok(())`
* **境界挙動：** `buf` が空スライスの場合は即座に `Ok(())` を返します
* **エラー条件：**
  * バッファを満たす前に `read_async` が `Ok(0)` を返した場合：[`IoErrorKind::UnexpectedEof`](./IoError.md)
  * `read_async` が `buf.len()` を超える値を返した場合：[`IoErrorKind::InvalidData`](./IoError.md)
  * その他 `read_async` が返した [`IoError`](./IoError.md)

### read_to_end_async
[コード例を見る](../../../examples/System.IO/types/AsyncRead.md#read_to_end_async)

```rust
async fn read_to_end_async(&mut self, out: &mut Vec<u8>) -> IoResult<usize>
```

内部の 4096 バイトチャンクバッファを用いて `read_async(...).await` が `Ok(0)` を返すまで読み取りを続け、取得したバイト列を `out` の末尾へ追記します。

* **引数：**
  * `out: &mut Vec<u8>` — 読み取った全バイトを追記するベクタ
* **戻り値：** 今回新たに読み取って追記した合計バイト数 `Ok(total)`（オーバーフロー時は `usize::MAX` へ飽和）
* **エラー条件：**
  * `read_async` がチャンク長を超える値を返した場合：[`IoErrorKind::InvalidData`](./IoError.md)
  * 読み取り途中で発生した [`IoError`](./IoError.md)

### read_to_string_async
[コード例を見る](../../../examples/System.IO/types/AsyncRead.md#read_to_string_async)

```rust
async fn read_to_string_async(&mut self, out: &mut String) -> IoResult<usize>
```

`read_to_end_async` で終端まで全バイトを一時 `Vec<u8>` へ読み取ったうえで有効な UTF-8 かを検証し、成功した場合のみ `out` へ追記します。

* **引数：**
  * `out: &mut String` — デコードした UTF-8 文字列を追記する `String`
* **戻り値：** 今回読み取ったバイト数 `Ok(n)`
* **エラー条件：**
  * 読み取ったバイト列が有効な UTF-8 でない場合：[`IoErrorKind::InvalidUtf8`](./IoError.md)（`out` は変更されません）
  * 読み取り途中で発生した [`IoError`](./IoError.md)
