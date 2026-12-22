[サンプル集トップ](../index.md) > [System.IO.Compression](./index.md) > ZipArchive ｜ [仕様リファレンスへ戻る](../../docs/System.IO.Compression/ZipArchive.md)

# ZipArchive コード例

`ZipArchive<S>` の全 18 公開メソッドの Panic-Free なコード例です。

## open
[仕様を見る](../../docs/System.IO.Compression/ZipArchive.md#open)

```rust
use dotrs::System::IO::Compression::{
    CompressionResult, ZipArchive, ZipEntryOptions,
};
use dotrs::prelude::*;

fn open_example() -> CompressionResult<usize> {
    let mut writer = ZipArchive::create(Cursor::new(Vec::new()))?;
    let mut entry = writer.create_entry("hello.txt", ZipEntryOptions::new())?;
    entry.write_all(b"hello zip")?;
    entry.finish()?;
    let bytes = writer.finish()?.into_inner();

    let archive = ZipArchive::open(Cursor::new(bytes))?;
    Ok(archive.entry_count()) // 1
}
```

## open_with_options
[仕様を見る](../../docs/System.IO.Compression/ZipArchive.md#open_with_options)

```rust
use dotrs::System::IO::Compression::{
    CompressionResult, FilenameEncoding, ZipArchive, ZipOpenOptions, ZipTextEncoding,
};
use dotrs::System::Text::GlyphStyle;
use dotrs::prelude::*;

fn open_with_options_example(zip_bytes: Vec<u8>) -> CompressionResult<usize> {
    let options = ZipOpenOptions::new()
        .with_filename_encoding(FilenameEncoding::Auto)
        .with_glyph_style(GlyphStyle::PreferJisStandard)
        .with_text_encoding(ZipTextEncoding::ModernUtf8);
    let archive = ZipArchive::open_with_options(Cursor::new(zip_bytes), options)?;
    Ok(archive.entry_count())
}
```

## open_entry
[仕様を見る](../../docs/System.IO.Compression/ZipArchive.md#open_entry)

```rust
use dotrs::System::IO::Compression::{
    CompressionResult, ZipArchive, ZipCompressionMethod, ZipEntryOptions,
};
use dotrs::prelude::*;

fn open_entry_example() -> CompressionResult<Vec<u8>> {
    let mut writer = ZipArchive::create(Cursor::new(Vec::new()))?;
    let opts = ZipEntryOptions::new().with_method(ZipCompressionMethod::Stored);
    let mut w = writer.create_entry("data.bin", opts)?;
    w.write_all(b"payload")?;
    w.finish()?;
    let bytes = writer.finish()?.into_inner();

    let mut reader_archive = ZipArchive::open(Cursor::new(bytes))?;
    let mut entry_reader = reader_archive.open_entry(0)?;
    let mut out = Vec::new();
    entry_reader.read_to_end(&mut out)?;
    Ok(out) // b"payload"
}
```

## open_entry_by_name
[仕様を見る](../../docs/System.IO.Compression/ZipArchive.md#open_entry_by_name)

```rust
use dotrs::System::IO::Compression::{
    CompressionResult, ZipArchive, ZipCompressionMethod, ZipEntryOptions,
};
use dotrs::prelude::*;

fn open_entry_by_name_example() -> CompressionResult<String> {
    let mut writer = ZipArchive::create(Cursor::new(Vec::new()))?;
    let opts = ZipEntryOptions::new().with_method(ZipCompressionMethod::Zstandard);
    let mut w = writer.create_entry("docs/readme.txt", opts)?;
    w.write_all(b"zstd entry text")?;
    w.finish()?;
    let bytes = writer.finish()?.into_inner();

    let mut reader_archive = ZipArchive::open(Cursor::new(bytes))?;
    let mut r = reader_archive.open_entry_by_name("docs/readme.txt")?;
    let mut text = String::new();
    r.read_to_string(&mut text)?;
    Ok(text)
}
```

## mode
[仕様を見る](../../docs/System.IO.Compression/ZipArchive.md#mode)

```rust
use dotrs::System::IO::Compression::{CompressionResult, ZipArchive, ZipArchiveMode};
use dotrs::prelude::*;

fn mode_example() -> CompressionResult<bool> {
    let archive = ZipArchive::create(Cursor::new(Vec::new()))?;
    Ok(archive.mode() == ZipArchiveMode::Create) // true
}
```

## options
[仕様を見る](../../docs/System.IO.Compression/ZipArchive.md#options)

```rust
use dotrs::System::IO::Compression::{
    CompressionResult, ZipArchive, ZipOpenOptions, ZipTextEncoding,
};
use dotrs::prelude::*;

fn options_example() -> CompressionResult<bool> {
    let opts = ZipOpenOptions::new().with_text_encoding(ZipTextEncoding::LegacyJapaneseDual);
    let archive = ZipArchive::create_with_options(Cursor::new(Vec::new()), opts)?;
    Ok(archive.options().text_encoding == ZipTextEncoding::LegacyJapaneseDual) // true
}
```

## comment
[仕様を見る](../../docs/System.IO.Compression/ZipArchive.md#comment)

```rust
use dotrs::System::IO::Compression::{CompressionResult, ZipArchive};
use dotrs::prelude::*;

fn comment_example(zip_bytes: Vec<u8>) -> CompressionResult<String> {
    let archive = ZipArchive::open(Cursor::new(zip_bytes))?;
    Ok(String::from(archive.comment()))
}
```

## entries
[仕様を見る](../../docs/System.IO.Compression/ZipArchive.md#entries)

```rust
use dotrs::System::IO::Compression::{CompressionResult, ZipArchive, ZipEntryOptions};
use dotrs::prelude::*;

fn entries_example() -> CompressionResult<Vec<String>> {
    let mut writer = ZipArchive::create(Cursor::new(Vec::new()))?;
    let mut w = writer.create_entry("a.txt", ZipEntryOptions::new())?;
    w.write_all(b"abc")?;
    w.finish()?;
    let bytes = writer.finish()?.into_inner();

    let archive = ZipArchive::open(Cursor::new(bytes))?;
    let names = archive
        .entries()
        .iter()
        .map(|meta| String::from(meta.name()))
        .collect();
    Ok(names) // ["a.txt"]
}
```

## entry_count
[仕様を見る](../../docs/System.IO.Compression/ZipArchive.md#entry_count)

```rust
use dotrs::System::IO::Compression::{CompressionResult, ZipArchive, ZipEntryOptions};
use dotrs::prelude::*;

fn entry_count_example() -> CompressionResult<usize> {
    let mut writer = ZipArchive::create(Cursor::new(Vec::new()))?;
    let w1 = writer.create_entry("dir/", ZipEntryOptions::new())?;
    w1.finish()?;
    let mut w2 = writer.create_entry("dir/file.txt", ZipEntryOptions::new())?;
    w2.write_all(b"ok")?;
    w2.finish()?;
    Ok(writer.entry_count()) // 2
}
```

## get_entry
[仕様を見る](../../docs/System.IO.Compression/ZipArchive.md#get_entry)

```rust
use dotrs::System::IO::Compression::{CompressionResult, ZipArchive, ZipEntryOptions};
use dotrs::prelude::*;

fn get_entry_example() -> CompressionResult<Option<u64>> {
    let mut writer = ZipArchive::create(Cursor::new(Vec::new()))?;
    let mut w = writer.create_entry("info.txt", ZipEntryOptions::new())?;
    w.write_all(b"12345")?;
    w.finish()?;
    let bytes = writer.finish()?.into_inner();

    let archive = ZipArchive::open(Cursor::new(bytes))?;
    Ok(archive.get_entry("info.txt").map(|meta| meta.length())) // Some(5)
}
```

## is_macos_origin
[仕様を見る](../../docs/System.IO.Compression/ZipArchive.md#is_macos_origin)

```rust
use dotrs::System::IO::Compression::{CompressionResult, ZipArchive};
use dotrs::prelude::*;

fn is_macos_origin_example(zip_bytes: Vec<u8>) -> CompressionResult<bool> {
    let archive = ZipArchive::open(Cursor::new(zip_bytes))?;
    Ok(archive.is_macos_origin())
}
```

## into_inner
[仕様を見る](../../docs/System.IO.Compression/ZipArchive.md#into_inner)

```rust
use dotrs::System::IO::Compression::{CompressionResult, ZipArchive};
use dotrs::prelude::*;

fn into_inner_example(zip_bytes: Vec<u8>) -> CompressionResult<usize> {
    let archive = ZipArchive::open(Cursor::new(zip_bytes))?;
    let cursor = archive.into_inner();
    Ok(cursor.into_inner().len())
}
```

## create
[仕様を見る](../../docs/System.IO.Compression/ZipArchive.md#create)

```rust
use dotrs::System::IO::Compression::{CompressionResult, ZipArchive, ZipEntryOptions};
use dotrs::prelude::*;

fn create_example() -> CompressionResult<Vec<u8>> {
    let mut archive = ZipArchive::create(Cursor::new(Vec::new()))?;
    let mut w = archive.create_entry("note.txt", ZipEntryOptions::new())?;
    w.write_all(b"created with default options")?;
    w.finish()?;
    Ok(archive.finish()?.into_inner())
}
```

## create_with_options
[仕様を見る](../../docs/System.IO.Compression/ZipArchive.md#create_with_options)

```rust
use dotrs::System::IO::Compression::{
    CompressionResult, ZipArchive, ZipCompressionMethod, ZipEntryOptions, ZipOpenOptions,
    ZipTextEncoding,
};
use dotrs::prelude::*;

fn create_with_options_example() -> CompressionResult<Vec<u8>> {
    let open_opts = ZipOpenOptions::new().with_text_encoding(ZipTextEncoding::LegacyJapaneseDual);
    let mut archive = ZipArchive::create_with_options(Cursor::new(Vec::new()), open_opts)?;
    let entry_opts = ZipEntryOptions::new().with_method(ZipCompressionMethod::Stored);
    let mut w = archive.create_entry("報告書.txt", entry_opts)?;
    w.write_all("日本語本文".as_bytes())?;
    w.finish()?;
    Ok(archive.finish()?.into_inner())
}
```

## create_entry
[仕様を見る](../../docs/System.IO.Compression/ZipArchive.md#create_entry)

```rust
use dotrs::System::IO::Compression::{
    CompressionErrorKind, CompressionLevel, CompressionResult, ZipArchive, ZipCompressionMethod,
    ZipEntryOptions,
};
use dotrs::prelude::*;

fn create_entry_example() -> CompressionResult<(Vec<u8>, bool)> {
    let mut archive = ZipArchive::create(Cursor::new(Vec::new()))?;

    // 親ディレクトリ参照を含む危険なパスは UnsafePath で拒否される
    let rejected = match archive.create_entry("../escape.txt", ZipEntryOptions::new()) {
        Err(err) => err.kind() == CompressionErrorKind::UnsafePath,
        Ok(_) => false,
    };

    let opts = ZipEntryOptions::new()
        .with_method(ZipCompressionMethod::Deflate)
        .with_level(CompressionLevel::SmallestSize)
        .with_modified_time(UtcDateTime::from_ymd_hms(2026, 5, 10, 8, 20, 30));
    let mut w = archive.create_entry("sub/item.txt", opts)?;
    w.write_all(b"safe relative entry")?;
    w.finish()?;
    Ok((archive.finish()?.into_inner(), rejected))
}
```

## finish
[仕様を見る](../../docs/System.IO.Compression/ZipArchive.md#finish)

```rust
use dotrs::System::IO::Compression::{CompressionResult, ZipArchive, ZipEntryOptions};
use dotrs::prelude::*;

fn finish_example() -> CompressionResult<Vec<u8>> {
    let mut archive = ZipArchive::create(Cursor::new(Vec::new()))?;
    let mut w = archive.create_entry("final.txt", ZipEntryOptions::new())?;
    w.write_all(b"done")?;
    w.finish()?;
    // CD・必要時の ZIP64 EOCD・EOCD を出力して確定する
    let cursor = archive.finish()?;
    Ok(cursor.into_inner())
}
```

## open_mode
[仕様を見る](../../docs/System.IO.Compression/ZipArchive.md#open_mode)

```rust
use dotrs::System::IO::Compression::{
    CompressionResult, ZipArchive, ZipArchiveMode, ZipEntryOptions, ZipOpenOptions,
};
use dotrs::prelude::*;

fn open_mode_example() -> CompressionResult<usize> {
    // 空ストリームを Update モードで開くと新規アーカイブとして初期化される
    let mut archive = ZipArchive::open_mode(
        Cursor::new(Vec::new()),
        ZipArchiveMode::Update,
        ZipOpenOptions::new(),
    )?;
    let mut w = archive.create_entry("first.txt", ZipEntryOptions::new())?;
    w.write_all(b"v1")?;
    w.finish()?;
    let bytes = archive.finish()?.into_inner();

    let mut reopened = ZipArchive::open_mode(
        Cursor::new(bytes),
        ZipArchiveMode::Update,
        ZipOpenOptions::new(),
    )?;
    let mut w2 = reopened.create_entry("second.txt", ZipEntryOptions::new())?;
    w2.write_all(b"v2")?;
    w2.finish()?;
    let updated = reopened.finish()?.into_inner();
    Ok(ZipArchive::open(Cursor::new(updated))?.entry_count()) // 2
}
```

## delete_entry
[仕様を見る](../../docs/System.IO.Compression/ZipArchive.md#delete_entry)

```rust
use dotrs::System::IO::Compression::{
    CompressionResult, ZipArchive, ZipArchiveMode, ZipEntryOptions, ZipOpenOptions,
};
use dotrs::prelude::*;

fn delete_entry_example() -> CompressionResult<(bool, bool, usize)> {
    let mut writer = ZipArchive::create(Cursor::new(Vec::new()))?;
    for (name, body) in [("a.txt", b"aaa".as_slice()), ("b.txt", b"bbb".as_slice())] {
        let mut w = writer.create_entry(name, ZipEntryOptions::new())?;
        w.write_all(body)?;
        w.finish()?;
    }
    let bytes = writer.finish()?.into_inner();

    let mut updater = ZipArchive::open_mode(
        Cursor::new(bytes),
        ZipArchiveMode::Update,
        ZipOpenOptions::new(),
    )?;
    let removed = updater.delete_entry("a.txt")?; // true
    let missing = updater.delete_entry("none.txt")?; // false
    let updated = updater.finish()?.into_inner();
    let count = ZipArchive::open(Cursor::new(updated))?.entry_count(); // 1
    Ok((removed, missing, count))
}
```
