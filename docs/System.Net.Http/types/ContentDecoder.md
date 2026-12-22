[仕様トップ](../../index.md) > [System.Net.Http](../index.md) > ContentDecoder ｜ [この型のコード例一覧へ](../../../examples/System.Net.Http/types/ContentDecoder.md)

# ContentDecoder

[`HttpClient`](../HttpClient.md) の自動レスポンス展開機構へ外部の圧縮展開アルゴリズム（`gzip`, `deflate`, `br`, `zstd` 等）を差し込むためのトレイト [`ContentDecoder`](#contentdecoder) と、そのファクトリ型エイリアス [`ContentDecoderFactory`](#contentdecoderfactory) を定義しています。

* **名前空間：** `dotrs::System::Net::Http`（`ContentDecoder` は `dotrs::prelude::*` でも再公開）
* **対応する .NET 11 型：** なし（`dotrs` 独自拡張 — .NET の `System.Net.DecompressionMethods` 相当をプラガブル拡張として提供）
* **必要な Cargo Feature：** `net`

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点**
> * **外部依存ゼロを保つプラガブル設計：** .NET の `SocketsHttpHandler.AutomaticDecompression` はランタイム組み込みの GZip/Deflate/Brotli デコーダを使用しますが、`dotrs-net` 単体は圧縮クレート非依存を保ち、展開アルゴリズムを内蔵せず `HttpClientBuilder::register_content_decoder` 経由で `ContentDecoder` 実装を登録する方式を採用しています。なお、`dotrs` ファサードで `net` と `compression` の両 Feature が有効な場合は、[`System::IO::Compression`](../../System.IO.Compression/HttpCompression.md) に標準 4 デコーダ（`GZipContentDecoder`, `DeflateContentDecoder`, `ZLibContentDecoder`, `ZstandardContentDecoder`）および `HttpClientBuilderCompressionExt` / `register_all_decoders` が合流公開されます。
> * **`Accept-Encoding` と `Content-Encoding` の自動連携：** `auto_decompress` が有効（既定 `true`）かつ 1 つ以上のデコーダが登録されている場合、リクエストに `Accept-Encoding` と `Range` のいずれも未指定であれば登録済みエンコーディング名（小文字正規化）をカンマ区切りで `Accept-Encoding` に自動付与します。レスポンス受信時は `HEAD`・成功 `CONNECT`・1xx・204・304 を除き、`Content-Encoding` に含まれる全エンコーディング（`identity` を除く）が登録済みの場合に限り逆順（外側から内側へ）の展開パイプラインを構築し、成功時に `Content-Encoding` と `Content-Length` をレスポンスヘッダーから自動削除します。未登録エンコーディングが含まれる場合は生バイト列とヘッダーをそのまま保持します。
> * **登録名の検証：** 登録時のエンコーディング名は HTTP トークン文字のみ許可され（空文字列・空白・カンマ・CRLF 等は `HttpError::InvalidHeader`）、`"identity"` の上書き登録も `HttpError::InvalidHeader` で拒否されます。
> * **解凍爆弾（Decompression Bomb）防御：** 展開パイプラインの合計出力バイト数は `Http1Options::max_response_body_bytes` で監視され、上限を超過すると一括受信では `HttpError::BodyTooLarge`、ストリーミング受信（[`HttpResponseStream`](./HttpResponseStream.md)）では `IoErrorKind::InvalidData` で即座に遮断します。

## ContentDecoderFactory

[コード例を見る](../../../examples/System.Net.Http/types/ContentDecoder.md#contentdecoderfactory_usage)

```rust
pub type ContentDecoderFactory = Arc<dyn Fn() -> IoResult<Box<dyn ContentDecoder>> + Send + Sync>;
```

`Content-Encoding` トークン名に対応して、レスポンスごとに新しい `Box<dyn ContentDecoder>` インスタンスを生成するスレッド安全なファクトリ関数型エイリアスです。[`HttpClient`](../HttpClient.md) の複数スレッド・複数並行リクエストから同時に呼び出せるよう `Send + Sync` 境界を持ちます。

## ContentDecoder トレイト

```rust
pub trait ContentDecoder: Send {
    fn decode(&mut self, input: &[u8], output: &mut Vec<u8>, eof: bool) -> IoResult<usize>;
}
```

### メソッド一覧

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `contentdecoder_decode` (`ContentDecoder::decode`) | 独自拡張（`Stream.Read` 相当の Push/Pull 型逐次展開） | `IoResult<usize>` | `input` を逐次展開して `output` へ追記し、消費バイト数を返します | [例](../../../examples/System.Net.Http/types/ContentDecoder.md#contentdecoder_decode) |

## メソッド詳細

### contentdecoder_decode
[コード例を見る](../../../examples/System.Net.Http/types/ContentDecoder.md#contentdecoder_decode)

```rust
fn decode(&mut self, input: &[u8], output: &mut Vec<u8>, eof: bool) -> IoResult<usize>
```

圧縮データチャンク `input` を展開して `output` の末尾へ追記し、今回の呼び出しで `input` の先頭から完全に消費したバイト数を返します。

* **引数：**
  * `input: &[u8]` — 未消費の圧縮データスライス（終端フラッシュ時は空スライス `&[]` の場合あり）
  * `output: &mut Vec<u8>` — 展開済みバイト列を追記する出力バッファ
  * `eof: bool` — 入力ストリームの終端に到達したか（`true` の場合は現在渡された `input` の末尾で圧縮ストリームが完了）
* **戻り値：** [`IoResult<usize>`](../../System.IO/types/IoError.md)（`input` から消費したバイト数 `0..=input.len()`）
* **エラー条件：**
  * デコード中のデータ破損やトレーラー/チェックサム不整合は適切な `IoError`（`InvalidData` / `UnexpectedEof` 等）を返します。
  * 返却した消費バイト数が `input.len()` を超えた場合、パイプラインが `IoErrorKind::InvalidData` エラーとして異常終了します。
  * `eof == true` かつ `input` に未消費データが残っている状態で `consumed == 0` かつ `output` が 1 バイトも増加しない場合、パイプラインは不完全な圧縮終端とみなして `IoErrorKind::UnexpectedEof` を返します。
* **境界挙動：** チャンク分割境界により末尾の数バイトだけでは復号単位が揃わない場合（例: 2 バイト単位や可変長シンボル境界）、消費した分だけのバイト数を返せば、未消費の末尾バイト列はパイプラインが保持し次の追加入力と連結して再度 `decode` へ渡します。`eof == true` で `input` が空になった際にも最後にフラッシュ確認が行われます。
