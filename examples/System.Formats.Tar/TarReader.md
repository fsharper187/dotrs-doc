[サンプル集トップ](../index.md) > [System.Formats.Tar](./index.md) > TarReader ｜ [仕様リファレンスへ戻る](../../docs/System.Formats.Tar/TarReader.md)

# TarReader コード例

`TarReader<R>` の全 8 公開メソッド（同期・非同期・クォータ・macOS 判定・ストリーム取り出し）の Panic-Free なコード例です。

## new
[仕様を見る](../../docs/System.Formats.Tar/TarReader.md#new)

```rust
use dotrs::System::Formats::Tar::{TarEntry, TarEntryType, TarReader, TarWriter};
use dotrs::System::IO::Compression::CompressionResult;
use dotrs::prelude::*;

fn tar_reader_new_example() -> CompressionResult<Vec<String>> {
    let mut entry = TarEntry::new(TarEntryType::RegularFile, "hello.txt")?;
    entry.set_data(b"hello tar".to_vec());

    let mut writer = TarWriter::new(Cursor::new(Vec::new()));
    writer.write_entry(&entry)?;
    let archive_bytes = writer.finish()?.into_inner();

    let mut reader = TarReader::new(Cursor::new(archive_bytes));
    let mut names = Vec::new();
    while let Some(item) = reader.get_next_entry()? {
        names.push(String::from(item.name()));
    }
    Ok(names)
}
```

## with_options
[仕様を見る](../../docs/System.Formats.Tar/TarReader.md#with_options)

```rust
use dotrs::System::Formats::Tar::{
    TarEntry, TarEntryType, TarReadOptions, TarReader, TarWriter,
};
use dotrs::System::IO::Compression::{CompressionErrorKind, CompressionResult, FilenameEncoding};
use dotrs::prelude::*;

fn tar_reader_with_options_example() -> CompressionResult<bool> {
    let mut entry = TarEntry::new(TarEntryType::RegularFile, "large.bin")?;
    entry.set_data(vec![b'A'; 64]);

    let mut writer = TarWriter::new(Cursor::new(Vec::new()));
    writer.write_entry(&entry)?;
    let archive_bytes = writer.finish()?.into_inner();

    let options = TarReadOptions::new()
        .with_filename_encoding(FilenameEncoding::Auto)
        .with_max_entry_bytes(Some(16));
    let mut reader = TarReader::with_options(Cursor::new(archive_bytes), options);

    let rejected = matches!(
        reader.get_next_entry(),
        Err(ref err) if err.kind() == CompressionErrorKind::QuotaExceeded
    );
    Ok(rejected)
}
```

## is_macos_origin
[仕様を見る](../../docs/System.Formats.Tar/TarReader.md#is_macos_origin)

```rust
use dotrs::System::Formats::Tar::{TarEntry, TarEntryType, TarReader, TarWriter};
use dotrs::System::IO::Compression::CompressionResult;
use dotrs::prelude::*;

fn tar_reader_is_macos_origin_example() -> CompressionResult<(bool, bool)> {
    let mut entry = TarEntry::new(TarEntryType::RegularFile, "資料/か\u{3099}.txt")?;
    entry.insert_pax_attribute("LIBARCHIVE.xattr.com.apple.quarantine", "0081;demo");
    entry.set_data(b"mac".to_vec());

    let mut writer = TarWriter::new(Cursor::new(Vec::new()));
    writer.write_entry(&entry)?;
    let archive_bytes = writer.finish()?.into_inner();

    let mut reader = TarReader::new(Cursor::new(archive_bytes));
    let before = reader.is_macos_origin();
    let _item = reader.get_next_entry()?;
    let after = reader.is_macos_origin();
    Ok((before, after))
}
```

## into_inner
[仕様を見る](../../docs/System.Formats.Tar/TarReader.md#into_inner)

```rust
use dotrs::System::Formats::Tar::{TarEntry, TarEntryType, TarReader, TarWriter};
use dotrs::System::IO::Compression::CompressionResult;
use dotrs::prelude::*;

fn tar_reader_into_inner_example() -> CompressionResult<u64> {
    let mut entry = TarEntry::new(TarEntryType::RegularFile, "item.txt")?;
    entry.set_data(b"abc".to_vec());

    let mut writer = TarWriter::new(Cursor::new(Vec::new()));
    writer.write_entry(&entry)?;
    let archive_bytes = writer.finish()?.into_inner();

    let mut reader = TarReader::new(Cursor::new(archive_bytes));
    while reader.get_next_entry()?.is_some() {}

    let cursor = reader.into_inner();
    Ok(cursor.position())
}
```

## get_ref
[仕様を見る](../../docs/System.Formats.Tar/TarReader.md#get_ref)

```rust
use dotrs::System::Formats::Tar::{TarEntry, TarEntryType, TarReader, TarWriter};
use dotrs::System::IO::Compression::CompressionResult;
use dotrs::prelude::*;

fn tar_reader_get_ref_example() -> CompressionResult<(u64, u64)> {
    let mut entry = TarEntry::new(TarEntryType::RegularFile, "data.bin")?;
    entry.set_data(b"payload".to_vec());

    let mut writer = TarWriter::new(Cursor::new(Vec::new()));
    writer.write_entry(&entry)?;
    let archive_bytes = writer.finish()?.into_inner();

    let mut reader = TarReader::new(Cursor::new(archive_bytes));
    let pos_before = reader.get_ref().position();
    let _ = reader.get_next_entry()?;
    let pos_after = reader.get_ref().position();
    Ok((pos_before, pos_after))
}
```

## get_mut
[仕様を見る](../../docs/System.Formats.Tar/TarReader.md#get_mut)

```rust
use dotrs::System::Formats::Tar::{TarEntry, TarEntryType, TarReader, TarWriter};
use dotrs::System::IO::Compression::CompressionResult;
use dotrs::prelude::*;

fn tar_reader_get_mut_example() -> CompressionResult<Option<String>> {
    let mut entry = TarEntry::new(TarEntryType::RegularFile, "rewind.txt")?;
    entry.set_data(b"once".to_vec());

    let mut writer = TarWriter::new(Cursor::new(Vec::new()));
    writer.write_entry(&entry)?;
    let archive_bytes = writer.finish()?.into_inner();

    // 全件読み切り前の未使用状態や、終端検査目的で下位ストリーム位置を戻す例
    let mut reader = TarReader::new(Cursor::new(archive_bytes));
    let first = reader.get_next_entry()?;
    reader.get_mut().set_position(0);
    let _ = reader.get_ref().position();
    Ok(first.map(|e| String::from(e.name())))
}
```

## get_next_entry
[仕様を見る](../../docs/System.Formats.Tar/TarReader.md#get_next_entry)

```rust
use dotrs::System::Formats::Tar::{TarEntry, TarEntryType, TarReader, TarWriter};
use dotrs::System::IO::Compression::CompressionResult;
use dotrs::prelude::*;

fn tar_reader_get_next_entry_example() -> CompressionResult<Vec<(String, usize)>> {
    let mut dir = TarEntry::new(TarEntryType::Directory, "docs/")?;
    dir.set_mode(0o755);
    let mut file = TarEntry::new(TarEntryType::RegularFile, "docs/か\u{3099}.txt")?;
    file.set_data(b"japanese".to_vec());

    let mut writer = TarWriter::new(Cursor::new(Vec::new()));
    writer.write_entry(&dir)?;
    writer.write_entry(&file)?;
    let archive_bytes = writer.finish()?.into_inner();

    let mut reader = TarReader::new(Cursor::new(archive_bytes));
    let mut summary = Vec::new();
    while let Some(entry) = reader.get_next_entry()? {
        summary.push((entry.composed_name(), entry.data().len()));
    }
    Ok(summary)
}
```

## get_next_entry_async
[仕様を見る](../../docs/System.Formats.Tar/TarReader.md#get_next_entry_async)

```rust
use dotrs::System::Formats::Tar::{TarEntry, TarEntryType, TarReader, TarWriter};
use dotrs::System::IO::Compression::CompressionResult;
use dotrs::prelude::*;

fn tar_reader_get_next_entry_async_example() -> CompressionResult<Vec<String>> {
    block_on(async {
        let mut entry = TarEntry::new(TarEntryType::RegularFile, "非同期/通知.txt")?;
        entry.set_data(b"async tar payload".to_vec());

        let mut writer = TarWriter::new(Cursor::new(Vec::new()));
        writer.write_entry_async(&entry).await?;
        let archive_bytes = writer.finish_async().await?.into_inner();

        let mut reader = TarReader::new(Cursor::new(archive_bytes));
        let mut names = Vec::new();
        while let Some(item) = reader.get_next_entry_async().await? {
            names.push(String::from(item.name()));
        }
        Ok(names)
    })
}
```
