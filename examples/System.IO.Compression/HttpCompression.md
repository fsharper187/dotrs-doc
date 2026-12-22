[サンプル集トップ](../index.md) > [System.IO.Compression](./index.md) > HttpCompression ｜ [仕様リファレンスへ戻る](../../docs/System.IO.Compression/HttpCompression.md)

# HttpCompression コード例

`GZipContentDecoder`・`ZLibContentDecoder`・`DeflateContentDecoder`・`ZstandardContentDecoder`・`HttpClientBuilderCompressionExt`・`register_all_decoders` の `#![no_std]` + `alloc` 対応 Panic-Free コード例です（`compression` かつ `net` Feature 有効時のみ利用可能）。

## gzipcontentdecoder_new

[仕様を見る](../../docs/System.IO.Compression/HttpCompression.md#gzipcontentdecoder_new)

```rust
use alloc::boxed::Box;
use dotrs::System::IO::Compression::GZipContentDecoder;
use dotrs::System::Net::Http::{HttpClient, HttpResult};

fn build_gzip_only_client() -> HttpResult<HttpClient> {
    let _by_new = GZipContentDecoder::new();
    let _by_default = GZipContentDecoder::default();
    let client = HttpClient::builder()
        .register_content_decoder("gzip", || Ok(Box::new(GZipContentDecoder::new())))?
        .build();
    Ok(client)
}
```

## gzipcontentdecoder_decode

[仕様を見る](../../docs/System.IO.Compression/HttpCompression.md#gzipcontentdecoder_decode)

```rust
use alloc::vec::Vec;
use dotrs::System::IO::Compression::{
    CompressionLevel, GZipContentDecoder, gzip_compress,
};
use dotrs::System::IO::{IoError, IoErrorKind, IoResult};
use dotrs::System::Net::Http::ContentDecoder;

fn decode_gzip_chunked(plain: &[u8]) -> IoResult<Vec<u8>> {
    let compressed = gzip_compress(plain, CompressionLevel::Optimal).map_err(IoError::from)?;
    let mut decoder = GZipContentDecoder::new();
    let mut output = Vec::new();
    let mut pending = Vec::new();
    let total_chunks = compressed.chunks(5).len();

    for (idx, chunk) in compressed.chunks(5).enumerate() {
        let is_eof = idx.saturating_add(1) == total_chunks;
        pending.extend_from_slice(chunk);
        let mut offset = 0usize;
        while offset < pending.len() {
            let sub = pending.get(offset..).unwrap_or(&[]);
            let consumed = decoder.decode(sub, &mut output, is_eof)?;
            if consumed == 0 {
                if is_eof {
                    return Err(IoError::new(IoErrorKind::UnexpectedEof, "GZip が途切れています"));
                }
                break;
            }
            offset = offset.saturating_add(consumed);
        }
        let _ = pending.drain(..offset.min(pending.len()));
    }

    // 終端完了後の空 EOF 呼び出しは冪等に Ok(0)
    let _ = decoder.decode(&[], &mut output, true)?;
    Ok(output)
}

fn decode_empty_gzip_body() -> IoResult<Vec<u8>> {
    // HTTP 層では Content-Encoding: gzip 付きの 0 バイト空ボディを正常完了扱いする
    let mut decoder = GZipContentDecoder::new();
    let mut output = Vec::new();
    let _ = decoder.decode(&[], &mut output, true)?;
    Ok(output)
}
```

## zlibcontentdecoder_new

[仕様を見る](../../docs/System.IO.Compression/HttpCompression.md#zlibcontentdecoder_new)

```rust
use alloc::boxed::Box;
use dotrs::System::IO::Compression::ZLibContentDecoder;
use dotrs::System::Net::Http::{HttpClient, HttpResult};

fn build_strict_zlib_client() -> HttpResult<HttpClient> {
    let _by_new = ZLibContentDecoder::new();
    let _by_default = ZLibContentDecoder::default();
    let client = HttpClient::builder()
        .register_content_decoder("x-zlib", || Ok(Box::new(ZLibContentDecoder::new())))?
        .build();
    Ok(client)
}
```

## zlibcontentdecoder_decode

[仕様を見る](../../docs/System.IO.Compression/HttpCompression.md#zlibcontentdecoder_decode)

```rust
use alloc::vec::Vec;
use dotrs::System::IO::Compression::{
    CompressionLevel, ZLibContentDecoder, deflate_compress, zlib_compress,
};
use dotrs::System::IO::{IoError, IoResult};
use dotrs::System::Net::Http::ContentDecoder;

fn decode_zlib_only(plain: &[u8]) -> IoResult<(Vec<u8>, bool)> {
    let zlib_bytes = zlib_compress(plain, CompressionLevel::Optimal).map_err(IoError::from)?;
    let raw_bytes = deflate_compress(plain, CompressionLevel::Optimal).map_err(IoError::from)?;

    let mut dec_zlib = ZLibContentDecoder::new();
    let mut out = Vec::new();
    let _ = dec_zlib.decode(&zlib_bytes, &mut out, true)?;

    // ZLibContentDecoder は RFC 1950 専用のため Raw Deflate はエラーで拒否される
    let mut dec_raw = ZLibContentDecoder::new();
    let mut raw_out = Vec::new();
    let raw_rejected = dec_raw.decode(&raw_bytes, &mut raw_out, true).is_err();

    Ok((out, raw_rejected))
}
```

## deflatecontentdecoder_new

[仕様を見る](../../docs/System.IO.Compression/HttpCompression.md#deflatecontentdecoder_new)

```rust
use alloc::boxed::Box;
use dotrs::System::IO::Compression::DeflateContentDecoder;
use dotrs::System::Net::Http::{HttpClient, HttpResult};

fn build_deflate_client() -> HttpResult<HttpClient> {
    let _by_new = DeflateContentDecoder::new();
    let _by_default = DeflateContentDecoder::default();
    let client = HttpClient::builder()
        .register_content_decoder("deflate", || Ok(Box::new(DeflateContentDecoder::new())))?
        .build();
    Ok(client)
}
```

## deflatecontentdecoder_decode

[仕様を見る](../../docs/System.IO.Compression/HttpCompression.md#deflatecontentdecoder_decode)

```rust
use alloc::vec;
use alloc::vec::Vec;
use dotrs::System::IO::Compression::{
    CompressionLevel, DeflateContentDecoder, deflate_compress, zlib_compress,
};
use dotrs::System::IO::{IoError, IoResult};
use dotrs::System::Net::Http::ContentDecoder;

fn decode_both_deflate_variants(plain: &[u8]) -> IoResult<(Vec<u8>, Vec<u8>)> {
    let zlib_data = zlib_compress(plain, CompressionLevel::Optimal).map_err(IoError::from)?;
    let raw_data = deflate_compress(plain, CompressionLevel::Optimal).map_err(IoError::from)?;

    let mut out_zlib = Vec::new();
    let mut dec_zlib = DeflateContentDecoder::new();
    let _ = dec_zlib.decode(&zlib_data, &mut out_zlib, true)?;

    let mut out_raw = Vec::new();
    let mut dec_raw = DeflateContentDecoder::new();
    let _ = dec_raw.decode(&raw_data, &mut out_raw, true)?;

    Ok((out_zlib, out_raw))
}

fn decode_false_positive_zlib_header_raw_deflate() -> IoResult<Vec<u8>> {
    // 先頭 2 バイトが偶然 [0x78, 0x9C] (ZLib ヘッダ一致) となる有効な Raw Deflate 非圧縮ブロック
    let mut tricky_raw = vec![0x78, 0x9C, 0x00, 0x63, 0xFF];
    for i in 0..156u8 {
        tricky_raw.push(i.wrapping_mul(7).wrapping_add(3));
    }
    tricky_raw.extend_from_slice(&[0x03, 0x00]);

    let mut decoder = DeflateContentDecoder::new();
    let mut out = Vec::new();
    let _ = decoder.decode(&tricky_raw, &mut out, true)?;
    Ok(out)
}
```

## zstandardcontentdecoder_new

[仕様を見る](../../docs/System.IO.Compression/HttpCompression.md#zstandardcontentdecoder_new)

```rust
use alloc::boxed::Box;
use dotrs::System::IO::Compression::ZstandardContentDecoder;
use dotrs::System::Net::Http::{HttpClient, HttpResult};

fn build_zstd_only_client() -> HttpResult<HttpClient> {
    let _by_new = ZstandardContentDecoder::new();
    let _by_default = ZstandardContentDecoder::default();
    let client = HttpClient::builder()
        .register_content_decoder("zstd", || Ok(Box::new(ZstandardContentDecoder::new())))?
        .build();
    Ok(client)
}
```

## zstandardcontentdecoder_decode

[仕様を見る](../../docs/System.IO.Compression/HttpCompression.md#zstandardcontentdecoder_decode)

```rust
use alloc::vec::Vec;
use dotrs::System::IO::Compression::{
    CompressionLevel, ZstandardContentDecoder, zstd_compress,
};
use dotrs::System::IO::{IoError, IoErrorKind, IoResult};
use dotrs::System::Net::Http::ContentDecoder;

fn decode_zstd_stream_chunks(plain: &[u8]) -> IoResult<Vec<u8>> {
    let compressed = zstd_compress(plain, CompressionLevel::Optimal).map_err(IoError::from)?;
    let mut decoder = ZstandardContentDecoder::new();
    let mut output = Vec::new();
    let mut pending = Vec::new();
    let total_chunks = compressed.chunks(4).len();

    for (idx, chunk) in compressed.chunks(4).enumerate() {
        let is_eof = idx.saturating_add(1) == total_chunks;
        pending.extend_from_slice(chunk);
        let mut offset = 0usize;
        while offset < pending.len() {
            let sub = pending.get(offset..).unwrap_or(&[]);
            let consumed = decoder.decode(sub, &mut output, is_eof)?;
            if consumed == 0 {
                if is_eof {
                    return Err(IoError::new(IoErrorKind::UnexpectedEof, "Zstd が途切れています"));
                }
                break;
            }
            offset = offset.saturating_add(consumed);
        }
        let _ = pending.drain(..offset.min(pending.len()));
    }

    let _ = decoder.decode(&[], &mut output, true)?;
    Ok(output)
}
```

## httpclientbuildercompressionext_register_compression_decoders

[仕様を見る](../../docs/System.IO.Compression/HttpCompression.md#httpclientbuildercompressionext_register_compression_decoders)

```rust
use alloc::string::String;
use dotrs::System::IO::Compression::HttpClientBuilderCompressionExt;
use dotrs::System::Net::Http::{Http1Options, HttpClient, HttpResult};

fn fetch_with_auto_decompression(url: &str) -> HttpResult<String> {
    // 展開爆弾対策として max_body_bytes を制限しつつ gzip / deflate / zstd を一括登録
    let client = HttpClient::builder()
        .http1_options(Http1Options::new().with_max_body_bytes(4 * 1024 * 1024))
        .register_compression_decoders()?
        .build();

    // リクエストには Accept-Encoding: gzip, deflate, zstd が自動付与される
    client.get_string(url)
}
```

## register_all_decoders

[仕様を見る](../../docs/System.IO.Compression/HttpCompression.md#register_all_decoders)

```rust
use dotrs::System::IO::Compression::register_all_decoders;
use dotrs::System::Net::Http::{HttpClient, HttpResult};

fn build_client_via_function() -> HttpResult<HttpClient> {
    let builder = HttpClient::builder();
    let builder = register_all_decoders(builder)?;
    Ok(builder.build())
}
```
