[サンプル集トップ](../index.md) > [System.Formats.Tar](./index.md) > TarWriter ｜ [仕様リファレンスへ戻る](../../docs/System.Formats.Tar/TarWriter.md)

# TarWriter コード例

`TarWriter<W>` の全 11 公開メソッド（フォーマット選択・同期／ストリーミング書込・非同期書込・終端確定）の Panic-Free なコード例です。

## new
[仕様を見る](../../docs/System.Formats.Tar/TarWriter.md#new)

```rust
use dotrs::System::Formats::Tar::{TarEntry, TarEntryType, TarWriter};
use dotrs::System::IO::Compression::CompressionResult;
use dotrs::prelude::*;

fn tar_writer_new_example() -> CompressionResult<Vec<u8>> {
    let mut entry = TarEntry::new(TarEntryType::RegularFile, "日本語/報告.txt")?;
    entry.set_data(b"PAX auto header".to_vec());

    let mut writer = TarWriter::new(Cursor::new(Vec::new()));
    writer.write_entry(&entry)?;
    let cursor = writer.finish()?;
    Ok(cursor.into_inner())
}
```

## with_format
[仕様を見る](../../docs/System.Formats.Tar/TarWriter.md#with_format)

```rust
use dotrs::System::Formats::Tar::{TarEntry, TarEntryType, TarFormat, TarWriter};
use dotrs::System::IO::Compression::{CompressionErrorKind, CompressionResult};
use dotrs::prelude::*;

fn tar_writer_with_format_example() -> CompressionResult<bool> {
    let mut ascii_entry = TarEntry::new(TarEntryType::RegularFile, "plain.txt")?;
    ascii_entry.set_data(b"USTAR ok".to_vec());

    let mut non_ascii_entry = TarEntry::new(TarEntryType::RegularFile, "日本語.txt")?;
    non_ascii_entry.set_data(vec![1]);

    let mut writer = TarWriter::with_format(Cursor::new(Vec::new()), TarFormat::Ustar);
    writer.write_entry(&ascii_entry)?;
    let rejected = matches!(
        writer.write_entry(&non_ascii_entry),
        Err(ref err) if err.kind() == CompressionErrorKind::InvalidParameter
    );
    let _ = writer.finish()?;
    Ok(rejected)
}
```

## format
[仕様を見る](../../docs/System.Formats.Tar/TarWriter.md#format)

```rust
use dotrs::System::Formats::Tar::{TarFormat, TarWriter};
use dotrs::prelude::*;

fn tar_writer_format_example() -> (TarFormat, TarFormat) {
    let pax_writer = TarWriter::new(Cursor::new(Vec::<u8>::new()));
    let ustar_writer = TarWriter::with_format(Cursor::new(Vec::<u8>::new()), TarFormat::Ustar);
    (pax_writer.format(), ustar_writer.format())
}
```

## into_inner
[仕様を見る](../../docs/System.Formats.Tar/TarWriter.md#into_inner)

```rust
use dotrs::System::Formats::Tar::{TarEntry, TarEntryType, TarWriter};
use dotrs::System::IO::Compression::CompressionResult;
use dotrs::prelude::*;

fn tar_writer_into_inner_example() -> CompressionResult<Vec<u8>> {
    let mut entry = TarEntry::new(TarEntryType::RegularFile, "raw.txt")?;
    entry.set_data(b"no trailer".to_vec());

    let mut writer = TarWriter::new(Cursor::new(Vec::new()));
    writer.write_entry(&entry)?;
    // 終端 1,024 バイトを出力せずに下位ストリームを回収（通常は finish() を使用）
    let raw_cursor = writer.into_inner();
    Ok(raw_cursor.into_inner())
}
```

## get_ref
[仕様を見る](../../docs/System.Formats.Tar/TarWriter.md#get_ref)

```rust
use dotrs::System::Formats::Tar::{TarEntry, TarEntryType, TarWriter};
use dotrs::System::IO::Compression::CompressionResult;
use dotrs::prelude::*;

fn tar_writer_get_ref_example() -> CompressionResult<usize> {
    let mut entry = TarEntry::new(TarEntryType::RegularFile, "size.txt")?;
    entry.set_data(b"measure me".to_vec());

    let mut writer = TarWriter::new(Cursor::new(Vec::new()));
    writer.write_entry(&entry)?;
    let written_before_finish = writer.get_ref().get_ref().len();
    let _ = writer.finish()?;
    Ok(written_before_finish)
}
```

## get_mut
[仕様を見る](../../docs/System.Formats.Tar/TarWriter.md#get_mut)

```rust
use dotrs::System::Formats::Tar::{TarEntry, TarEntryType, TarWriter};
use dotrs::System::IO::Compression::CompressionResult;
use dotrs::prelude::*;

fn tar_writer_get_mut_example() -> CompressionResult<u64> {
    let mut entry = TarEntry::new(TarEntryType::RegularFile, "check.txt")?;
    entry.set_data(b"flush".to_vec());

    let mut writer = TarWriter::new(Cursor::new(Vec::new()));
    writer.write_entry(&entry)?;
    writer.get_mut().flush()?;
    let pos = writer.get_ref().position();
    let _ = writer.finish()?;
    Ok(pos)
}
```

## write_entry
[仕様を見る](../../docs/System.Formats.Tar/TarWriter.md#write_entry)

```rust
use dotrs::System::Formats::Tar::{TarEntry, TarEntryType, TarWriter};
use dotrs::System::IO::Compression::CompressionResult;
use dotrs::prelude::*;

fn tar_writer_write_entry_example() -> CompressionResult<Vec<u8>> {
    let mut dir = TarEntry::new(TarEntryType::Directory, "sub/")?;
    dir.set_mode(0o755);

    let mut file = TarEntry::new(TarEntryType::RegularFile, "sub/hello.txt")?;
    file.set_mode(0o640);
    file.set_uid_gid(1000, 2000);
    file.set_modified_time(UtcDateTime::from_ymd_hms_nano(2026, 7, 20, 15, 45, 30, 123_456_789));
    file.set_user_name(Some(String::from("alice")))?;
    file.set_group_name(Some(String::from("staff")))?;
    file.insert_pax_attribute("SCHILY.xattr.user.note", "sample");
    file.set_data(b"Hello PAX TAR!".to_vec());

    let mut writer = TarWriter::new(Cursor::new(Vec::new()));
    writer.write_entry(&dir)?;
    writer.write_entry(&file)?;
    Ok(writer.finish()?.into_inner())
}
```

## write_entry_from_reader
[仕様を見る](../../docs/System.Formats.Tar/TarWriter.md#write_entry_from_reader)

```rust
use dotrs::System::Formats::Tar::{TarEntry, TarEntryType, TarFormat, TarWriter};
use dotrs::System::IO::Compression::CompressionResult;
use dotrs::prelude::*;

fn tar_writer_write_entry_from_reader_example() -> CompressionResult<Vec<u8>> {
    let payload = b"STREAMED_BYTES";
    let mut entry = TarEntry::new(TarEntryType::RegularFile, "streamed.bin")?;
    entry.set_length(payload.len() as u64);

    let mut src_reader = Cursor::new(payload.as_slice());
    let mut writer = TarWriter::with_format(Cursor::new(Vec::new()), TarFormat::Ustar);
    writer.write_entry_from_reader(&entry, &mut src_reader)?;
    Ok(writer.finish()?.into_inner())
}
```

## finish
[仕様を見る](../../docs/System.Formats.Tar/TarWriter.md#finish)

```rust
use dotrs::System::Formats::Tar::{TarEntry, TarEntryType, TarWriter};
use dotrs::System::IO::Compression::CompressionResult;
use dotrs::prelude::*;

fn tar_writer_finish_example() -> CompressionResult<bool> {
    let mut entry = TarEntry::new(TarEntryType::RegularFile, "end.txt")?;
    entry.set_data(b"done".to_vec());

    let mut writer = TarWriter::new(Cursor::new(Vec::new()));
    writer.write_entry(&entry)?;
    let archive = writer.finish()?.into_inner();

    let tail_ok = archive.len() >= 1024
        && archive
            .get(archive.len().saturating_sub(1024)..)
            .is_some_and(|tail| tail.iter().all(|&b| b == 0));
    Ok(tail_ok)
}
```

## write_entry_async
[仕様を見る](../../docs/System.Formats.Tar/TarWriter.md#write_entry_async)

```rust
use dotrs::System::Formats::Tar::{TarEntry, TarEntryType, TarWriter};
use dotrs::System::IO::Compression::CompressionResult;
use dotrs::prelude::*;

fn tar_writer_write_entry_async_example() -> CompressionResult<Vec<u8>> {
    block_on(async {
        let mut entry = TarEntry::new(TarEntryType::RegularFile, "非同期/出力.bin")?;
        entry.set_data(b"async tar data".to_vec());

        let mut writer = TarWriter::new(Cursor::new(Vec::new()));
        writer.write_entry_async(&entry).await?;
        let cursor = writer.finish_async().await?;
        Ok(cursor.into_inner())
    })
}
```

## finish_async
[仕様を見る](../../docs/System.Formats.Tar/TarWriter.md#finish_async)

```rust
use dotrs::System::Formats::Tar::{TarEntry, TarEntryType, TarWriter};
use dotrs::System::IO::Compression::CompressionResult;
use dotrs::prelude::*;

fn tar_writer_finish_async_example() -> CompressionResult<usize> {
    block_on(async {
        let mut entry = TarEntry::new(TarEntryType::RegularFile, "a.txt")?;
        entry.set_data(b"abc".to_vec());

        let mut writer = TarWriter::new(Cursor::new(Vec::new()));
        writer.write_entry_async(&entry).await?;
        let archive = writer.finish_async().await?.into_inner();
        Ok(archive.len())
    })
}
```
