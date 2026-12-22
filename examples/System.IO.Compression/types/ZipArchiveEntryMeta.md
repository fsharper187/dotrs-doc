[サンプル集トップ](../../index.md) > [System.IO.Compression](../index.md) > ZipArchiveEntryMeta ｜ [仕様リファレンスへ戻る](../../../docs/System.IO.Compression/types/ZipArchiveEntryMeta.md)

# ZipArchiveEntryMeta コード例

`ZipArchiveEntryMeta`（全 13 メソッド）、`ZipEntryReader<'a>`（`Read` 利用例）、および `ZipEntryWriter<'a, S>`（`Write`・`finish`）の Panic-Free なコード例です。

## ziparchiveentrymeta_name
[仕様を見る](../../../docs/System.IO.Compression/types/ZipArchiveEntryMeta.md#ziparchiveentrymeta_name)

```rust
use dotrs::System::IO::Compression::{CompressionResult, ZipArchive, ZipEntryOptions};
use dotrs::prelude::*;

fn ziparchiveentrymeta_name_example() -> CompressionResult<Option<String>> {
    let mut writer = ZipArchive::create(Cursor::new(Vec::new()))?;
    let mut w = writer.create_entry("か\u{3099}.txt", ZipEntryOptions::new())?;
    w.write_all(b"nfd")?;
    w.finish()?;
    let bytes = writer.finish()?.into_inner();

    let archive = ZipArchive::open(Cursor::new(bytes))?;
    // 無変換 (Preserve) のまま返される
    Ok(archive.entries().first().map(|m| String::from(m.name())))
}
```

## ziparchiveentrymeta_composed_name
[仕様を見る](../../../docs/System.IO.Compression/types/ZipArchiveEntryMeta.md#ziparchiveentrymeta_composed_name)

```rust
use dotrs::System::IO::Compression::{CompressionResult, ZipArchive, ZipEntryOptions};
use dotrs::prelude::*;

fn ziparchiveentrymeta_composed_name_example() -> CompressionResult<Option<String>> {
    let mut writer = ZipArchive::create(Cursor::new(Vec::new()))?;
    let mut w = writer.create_entry("か\u{3099}_は\u{309A}_゛_ﾞ.txt", ZipEntryOptions::new())?;
    w.write_all(b"data")?;
    w.finish()?;
    let bytes = writer.finish()?.into_inner();

    let archive = ZipArchive::open(Cursor::new(bytes))?;
    // Some("が_ぱ_゛_ﾞ.txt") — 単独濁点と半角カナ濁点は保持される
    Ok(archive.entries().first().map(|m| m.composed_name()))
}
```

## ziparchiveentrymeta_full_name
[仕様を見る](../../../docs/System.IO.Compression/types/ZipArchiveEntryMeta.md#ziparchiveentrymeta_full_name)

```rust
use dotrs::System::IO::Compression::{CompressionResult, ZipArchive, ZipEntryOptions};
use dotrs::prelude::*;

fn ziparchiveentrymeta_full_name_example() -> CompressionResult<bool> {
    let mut writer = ZipArchive::create(Cursor::new(Vec::new()))?;
    let mut w = writer.create_entry("dir/sub/file.txt", ZipEntryOptions::new())?;
    w.write_all(b"ok")?;
    w.finish()?;
    let bytes = writer.finish()?.into_inner();

    let archive = ZipArchive::open(Cursor::new(bytes))?;
    Ok(archive
        .entries()
        .first()
        .map(|m| m.full_name() == m.name())
        == Some(true))
}
```

## ziparchiveentrymeta_comment
[仕様を見る](../../../docs/System.IO.Compression/types/ZipArchiveEntryMeta.md#ziparchiveentrymeta_comment)

```rust
use dotrs::System::IO::Compression::{CompressionResult, ZipArchive};
use dotrs::prelude::*;

fn ziparchiveentrymeta_comment_example(zip_bytes: Vec<u8>) -> CompressionResult<String> {
    let archive = ZipArchive::open(Cursor::new(zip_bytes))?;
    let first_comment = match archive.entries().first() {
        Some(meta) => String::from(meta.comment()),
        None => String::new(),
    };
    Ok(first_comment)
}
```

## ziparchiveentrymeta_compressed_length
[仕様を見る](../../../docs/System.IO.Compression/types/ZipArchiveEntryMeta.md#ziparchiveentrymeta_compressed_length)

```rust
use dotrs::System::IO::Compression::{
    CompressionResult, ZipArchive, ZipCompressionMethod, ZipEntryOptions,
};
use dotrs::prelude::*;

fn ziparchiveentrymeta_compressed_length_example() -> CompressionResult<Option<u64>> {
    let mut writer = ZipArchive::create(Cursor::new(Vec::new()))?;
    let opts = ZipEntryOptions::new().with_method(ZipCompressionMethod::Deflate);
    let mut w = writer.create_entry("rep.txt", opts)?;
    w.write_all(b"repeated repeated repeated repeated")?;
    w.finish()?;
    let bytes = writer.finish()?.into_inner();

    let archive = ZipArchive::open(Cursor::new(bytes))?;
    Ok(archive.entries().first().map(|m| m.compressed_length()))
}
```

## ziparchiveentrymeta_length
[仕様を見る](../../../docs/System.IO.Compression/types/ZipArchiveEntryMeta.md#ziparchiveentrymeta_length)

```rust
use dotrs::System::IO::Compression::{CompressionResult, ZipArchive, ZipEntryOptions};
use dotrs::prelude::*;

fn ziparchiveentrymeta_length_example() -> CompressionResult<Option<u64>> {
    let mut writer = ZipArchive::create(Cursor::new(Vec::new()))?;
    let mut w = writer.create_entry("len.txt", ZipEntryOptions::new())?;
    w.write_all(b"1234567890")?;
    w.finish()?;
    let bytes = writer.finish()?.into_inner();

    let archive = ZipArchive::open(Cursor::new(bytes))?;
    Ok(archive.entries().first().map(|m| m.length())) // Some(10)
}
```

## ziparchiveentrymeta_crc32
[仕様を見る](../../../docs/System.IO.Compression/types/ZipArchiveEntryMeta.md#ziparchiveentrymeta_crc32)

```rust
use dotrs::System::IO::Compression::{CompressionResult, ZipArchive, ZipEntryOptions};
use dotrs::prelude::*;

fn ziparchiveentrymeta_crc32_example() -> CompressionResult<Option<u32>> {
    let mut writer = ZipArchive::create(Cursor::new(Vec::new()))?;
    let mut w = writer.create_entry("crc.txt", ZipEntryOptions::new())?;
    w.write_all(b"checksum target")?;
    w.finish()?;
    let bytes = writer.finish()?.into_inner();

    let archive = ZipArchive::open(Cursor::new(bytes))?;
    Ok(archive.entries().first().map(|m| m.crc32()))
}
```

## ziparchiveentrymeta_compression_method
[仕様を見る](../../../docs/System.IO.Compression/types/ZipArchiveEntryMeta.md#ziparchiveentrymeta_compression_method)

```rust
use dotrs::System::IO::Compression::{
    CompressionResult, ZipArchive, ZipCompressionMethod, ZipEntryOptions,
};
use dotrs::prelude::*;

fn ziparchiveentrymeta_compression_method_example() -> CompressionResult<Option<u16>> {
    let mut writer = ZipArchive::create(Cursor::new(Vec::new()))?;
    let opts = ZipEntryOptions::new().with_method(ZipCompressionMethod::Zstandard);
    let mut w = writer.create_entry("zstd.bin", opts)?;
    w.write_all(b"zstd payload")?;
    w.finish()?;
    let bytes = writer.finish()?.into_inner();

    let archive = ZipArchive::open(Cursor::new(bytes))?;
    Ok(archive.entries().first().map(|m| m.compression_method())) // Some(93)
}
```

## ziparchiveentrymeta_last_write_time
[仕様を見る](../../../docs/System.IO.Compression/types/ZipArchiveEntryMeta.md#ziparchiveentrymeta_last_write_time)

```rust
use dotrs::System::IO::Compression::{CompressionResult, ZipArchive, ZipEntryOptions};
use dotrs::prelude::*;

fn ziparchiveentrymeta_last_write_time_example() -> CompressionResult<Option<UtcDateTime>> {
    let dt = UtcDateTime::from_ymd_hms(2026, 4, 1, 12, 0, 0);
    let mut writer = ZipArchive::create(Cursor::new(Vec::new()))?;
    let opts = ZipEntryOptions::new().with_modified_time(dt);
    let mut w = writer.create_entry("time.txt", opts)?;
    w.write_all(b"timestamp")?;
    w.finish()?;
    let bytes = writer.finish()?.into_inner();

    let archive = ZipArchive::open(Cursor::new(bytes))?;
    Ok(archive.entries().first().and_then(|m| m.last_write_time()))
}
```

## ziparchiveentrymeta_external_attributes
[仕様を見る](../../../docs/System.IO.Compression/types/ZipArchiveEntryMeta.md#ziparchiveentrymeta_external_attributes)

```rust
use dotrs::System::IO::Compression::{CompressionResult, ZipArchive, ZipEntryOptions};
use dotrs::prelude::*;

fn ziparchiveentrymeta_external_attributes_example() -> CompressionResult<Option<u32>> {
    let mut writer = ZipArchive::create(Cursor::new(Vec::new()))?;
    let opts = ZipEntryOptions::new().with_external_attributes((0o100444u32 << 16) | 0x01);
    let mut w = writer.create_entry("ro.txt", opts)?;
    w.write_all(b"readonly")?;
    w.finish()?;
    let bytes = writer.finish()?.into_inner();

    let archive = ZipArchive::open(Cursor::new(bytes))?;
    Ok(archive.entries().first().map(|m| m.external_attributes()))
}
```

## ziparchiveentrymeta_is_directory
[仕様を見る](../../../docs/System.IO.Compression/types/ZipArchiveEntryMeta.md#ziparchiveentrymeta_is_directory)

```rust
use dotrs::System::IO::Compression::{
    CompressionResult, ZipArchive, ZipCompressionMethod, ZipEntryOptions,
};
use dotrs::prelude::*;

fn ziparchiveentrymeta_is_directory_example() -> CompressionResult<bool> {
    let mut writer = ZipArchive::create(Cursor::new(Vec::new()))?;
    let opts = ZipEntryOptions::new().with_method(ZipCompressionMethod::Stored);
    let w = writer.create_entry("folder/", opts)?;
    w.finish()?;
    let bytes = writer.finish()?.into_inner();

    let archive = ZipArchive::open(Cursor::new(bytes))?;
    Ok(archive.entries().first().map(|m| m.is_directory()) == Some(true))
}
```

## ziparchiveentrymeta_is_encrypted
[仕様を見る](../../../docs/System.IO.Compression/types/ZipArchiveEntryMeta.md#ziparchiveentrymeta_is_encrypted)

```rust
use dotrs::System::IO::Compression::{CompressionResult, ZipArchive};
use dotrs::prelude::*;

fn ziparchiveentrymeta_is_encrypted_example(zip_bytes: Vec<u8>) -> CompressionResult<bool> {
    let archive = ZipArchive::open(Cursor::new(zip_bytes))?;
    let has_encrypted = archive.entries().iter().any(|m| m.is_encrypted());
    Ok(has_encrypted)
}
```

## ziparchiveentrymeta_host_os
[仕様を見る](../../../docs/System.IO.Compression/types/ZipArchiveEntryMeta.md#ziparchiveentrymeta_host_os)

```rust
use dotrs::System::IO::Compression::{CompressionResult, ZipArchive, ZipEntryOptions};
use dotrs::prelude::*;

fn ziparchiveentrymeta_host_os_example() -> CompressionResult<Option<u8>> {
    let mut writer = ZipArchive::create(Cursor::new(Vec::new()))?;
    let mut w = writer.create_entry("host.txt", ZipEntryOptions::new())?;
    w.write_all(b"os")?;
    w.finish()?;
    let bytes = writer.finish()?.into_inner();

    let archive = ZipArchive::open(Cursor::new(bytes))?;
    // Windows では Some(0)、Unix 系では Some(3)
    Ok(archive.entries().first().map(|m| m.host_os()))
}
```

## zipentryreader_usage
[仕様を見る](../../../docs/System.IO.Compression/types/ZipArchiveEntryMeta.md#zipentryreader_usage)

```rust
use dotrs::System::IO::Compression::{
    CompressionResult, ZipArchive, ZipEntryOptions, ZipEntryReader,
};
use dotrs::prelude::*;

fn zipentryreader_usage_example() -> CompressionResult<Vec<u8>> {
    let mut writer = ZipArchive::create(Cursor::new(Vec::new()))?;
    let mut w = writer.create_entry("stream.bin", ZipEntryOptions::new())?;
    w.write_all(b"streamed content")?;
    w.finish()?;
    let bytes = writer.finish()?.into_inner();

    let mut archive = ZipArchive::open(Cursor::new(bytes))?;
    let mut reader: ZipEntryReader<'_> = archive.open_entry(0)?;
    let mut out = Vec::new();
    // Read トレイト経由で展開・CRC-32 / サイズ検証を実行する
    reader.read_to_end(&mut out)?;
    Ok(out)
}
```

## zipentrywriter_finish
[仕様を見る](../../../docs/System.IO.Compression/types/ZipArchiveEntryMeta.md#zipentrywriter_finish)

```rust
use dotrs::System::IO::Compression::{
    CompressionResult, ZipArchive, ZipCompressionMethod, ZipEntryOptions, ZipEntryWriter,
};
use dotrs::prelude::*;

fn zipentrywriter_finish_example() -> CompressionResult<Vec<u8>> {
    let mut archive = ZipArchive::create(Cursor::new(Vec::new()))?;
    let opts = ZipEntryOptions::new().with_method(ZipCompressionMethod::Deflate);
    let mut writer: ZipEntryWriter<'_, Cursor<Vec<u8>>> =
        archive.create_entry("report.txt", opts)?;
    writer.write_all(b"first part ")?;
    writer.write_all(b"second part")?;
    writer.flush()?;
    // 圧縮終端・CRC-32・サイズ・必要時の ZIP64 昇格を確定してロックを解除する
    writer.finish()?;
    Ok(archive.finish()?.into_inner())
}
```
