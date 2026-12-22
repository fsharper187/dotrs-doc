[サンプル集トップ](../../index.md) > [System.Formats.Tar](../index.md) > TarEntry ｜ [仕様リファレンスへ戻る](../../../docs/System.Formats.Tar/types/TarEntry.md)

# TarEntry / TarEntryType コード例

すべてのサンプルは `#![no_std]` + `alloc`（`dotrs` の `features = ["compression"]`）環境を前提とし、パニック誘発や直接添字・範囲スライスを使用しません。

## tarentry_new

[仕様を見る](../../../docs/System.Formats.Tar/types/TarEntry.md#tarentry_new)

```rust
use dotrs::System::Formats::Tar::{TarEntry, TarEntryType};
use dotrs::System::IO::Compression::{CompressionErrorKind, CompressionResult};

fn create_entries() -> CompressionResult<(TarEntry, bool)> {
    let dir = TarEntry::new(TarEntryType::Directory, "docs/")?;
    let _dir_mode = dir.mode(); // 0o755
    let file = TarEntry::new(TarEntryType::RegularFile, "docs/readme.txt")?;
    let _file_mode = file.mode(); // 0o644

    let empty_rejected = match TarEntry::new(TarEntryType::RegularFile, "") {
        Err(err) => err.kind() == CompressionErrorKind::InvalidParameter,
        Ok(_) => false,
    };
    Ok((file, empty_rejected))
}
```

## tarentry_name

[仕様を見る](../../../docs/System.Formats.Tar/types/TarEntry.md#tarentry_name)

```rust
use dotrs::System::Formats::Tar::{TarEntry, TarEntryType};
use dotrs::System::IO::Compression::CompressionResult;

fn inspect_raw_name() -> CompressionResult<bool> {
    let entry = TarEntry::new(TarEntryType::RegularFile, "か\u{3099}.txt")?;
    Ok(entry.name() == "か\u{3099}.txt")
}
```

## tarentry_composed_name

[仕様を見る](../../../docs/System.Formats.Tar/types/TarEntry.md#tarentry_composed_name)

```rust
use dotrs::System::Formats::Tar::{TarEntry, TarEntryType};
use dotrs::System::IO::Compression::CompressionResult;

fn inspect_composed_name() -> CompressionResult<bool> {
    let entry = TarEntry::new(TarEntryType::RegularFile, "か\u{3099}_は\u{309A}_゛.txt")?;
    Ok(entry.composed_name() == "が_ぱ_゛.txt")
}
```

## tarentry_entry_type

[仕様を見る](../../../docs/System.Formats.Tar/types/TarEntry.md#tarentry_entry_type)

```rust
use dotrs::System::Formats::Tar::{TarEntry, TarEntryType};
use dotrs::System::IO::Compression::CompressionResult;

fn is_symlink_entry() -> CompressionResult<bool> {
    let entry = TarEntry::new(TarEntryType::SymbolicLink, "latest.txt")?;
    Ok(entry.entry_type() == TarEntryType::SymbolicLink && entry.mode() == 0o777)
}
```

## tarentry_length

[仕様を見る](../../../docs/System.Formats.Tar/types/TarEntry.md#tarentry_length)

```rust
use dotrs::System::Formats::Tar::{TarEntry, TarEntryType};
use dotrs::System::IO::Compression::CompressionResult;

fn check_declared_length() -> CompressionResult<u64> {
    let mut entry = TarEntry::new(TarEntryType::RegularFile, "blob.bin")?;
    entry.set_length(1024);
    Ok(entry.length()) // 1024
}
```

## tarentry_mode

[仕様を見る](../../../docs/System.Formats.Tar/types/TarEntry.md#tarentry_mode)

```rust
use dotrs::System::Formats::Tar::{TarEntry, TarEntryType};
use dotrs::System::IO::Compression::CompressionResult;

fn check_default_mode() -> CompressionResult<u32> {
    let dir = TarEntry::new(TarEntryType::Directory, "assets/")?;
    Ok(dir.mode()) // 0o755
}
```

## tarentry_uid

[仕様を見る](../../../docs/System.Formats.Tar/types/TarEntry.md#tarentry_uid)

```rust
use dotrs::System::Formats::Tar::{TarEntry, TarEntryType};
use dotrs::System::IO::Compression::CompressionResult;

fn read_uid() -> CompressionResult<u64> {
    let mut entry = TarEntry::new(TarEntryType::RegularFile, "data.bin")?;
    entry.set_uid_gid(1000, 2000);
    Ok(entry.uid()) // 1000
}
```

## tarentry_gid

[仕様を見る](../../../docs/System.Formats.Tar/types/TarEntry.md#tarentry_gid)

```rust
use dotrs::System::Formats::Tar::{TarEntry, TarEntryType};
use dotrs::System::IO::Compression::CompressionResult;

fn read_gid() -> CompressionResult<u64> {
    let mut entry = TarEntry::new(TarEntryType::RegularFile, "data.bin")?;
    entry.set_uid_gid(1000, 2000);
    Ok(entry.gid()) // 2000
}
```

## tarentry_modified_time

[仕様を見る](../../../docs/System.Formats.Tar/types/TarEntry.md#tarentry_modified_time)

```rust
use dotrs::System::Formats::Tar::{TarEntry, TarEntryType};
use dotrs::System::IO::Compression::CompressionResult;
use dotrs::System::UtcDateTime;

fn read_modified_time() -> CompressionResult<Option<UtcDateTime>> {
    let ts = UtcDateTime::from_ymd_hms(2026, 7, 20, 15, 45, 30);
    let mut entry = TarEntry::new(TarEntryType::RegularFile, "note.txt")?;
    entry.set_modified_time(ts);
    Ok(entry.modified_time())
}
```

## tarentry_link_name

[仕様を見る](../../../docs/System.Formats.Tar/types/TarEntry.md#tarentry_link_name)

```rust
use dotrs::System::Formats::Tar::{TarEntry, TarEntryType};
use dotrs::System::IO::Compression::CompressionResult;
use dotrs::prelude::String;

fn read_link_target() -> CompressionResult<bool> {
    let mut entry = TarEntry::new(TarEntryType::SymbolicLink, "current")?;
    entry.set_link_name(Some(String::from("v1.2")))?;
    Ok(entry.link_name() == Some("v1.2"))
}
```

## tarentry_user_name

[仕様を見る](../../../docs/System.Formats.Tar/types/TarEntry.md#tarentry_user_name)

```rust
use dotrs::System::Formats::Tar::{TarEntry, TarEntryType};
use dotrs::System::IO::Compression::CompressionResult;
use dotrs::prelude::String;

fn read_owner_user() -> CompressionResult<bool> {
    let mut entry = TarEntry::new(TarEntryType::RegularFile, "report.txt")?;
    entry.set_user_name(Some(String::from("alice")))?;
    Ok(entry.user_name() == Some("alice"))
}
```

## tarentry_group_name

[仕様を見る](../../../docs/System.Formats.Tar/types/TarEntry.md#tarentry_group_name)

```rust
use dotrs::System::Formats::Tar::{TarEntry, TarEntryType};
use dotrs::System::IO::Compression::CompressionResult;
use dotrs::prelude::String;

fn read_owner_group() -> CompressionResult<bool> {
    let mut entry = TarEntry::new(TarEntryType::RegularFile, "report.txt")?;
    entry.set_group_name(Some(String::from("staff")))?;
    Ok(entry.group_name() == Some("staff"))
}
```

## tarentry_pax_attributes

[仕様を見る](../../../docs/System.Formats.Tar/types/TarEntry.md#tarentry_pax_attributes)

```rust
use dotrs::System::Formats::Tar::{TarEntry, TarEntryType};
use dotrs::System::IO::Compression::CompressionResult;

fn has_note_attribute() -> CompressionResult<bool> {
    let mut entry = TarEntry::new(TarEntryType::RegularFile, "memo.txt")?;
    entry.insert_pax_attribute("SCHILY.xattr.user.note", "important");
    Ok(entry
        .pax_attributes()
        .iter()
        .any(|(k, v)| k == "SCHILY.xattr.user.note" && v == "important"))
}
```

## tarentry_data

[仕様を見る](../../../docs/System.Formats.Tar/types/TarEntry.md#tarentry_data)

```rust
use dotrs::System::Formats::Tar::{TarEntry, TarEntryType};
use dotrs::System::IO::Compression::CompressionResult;

fn inspect_data_slice() -> CompressionResult<Option<u8>> {
    let mut entry = TarEntry::new(TarEntryType::RegularFile, "hello.txt")?;
    entry.set_data(b"Hello".to_vec());
    Ok(entry.data().first().copied()) // Some(b'H')
}
```

## tarentry_into_data

[仕様を見る](../../../docs/System.Formats.Tar/types/TarEntry.md#tarentry_into_data)

```rust
use dotrs::System::Formats::Tar::{TarEntry, TarEntryType};
use dotrs::System::IO::Compression::CompressionResult;
use dotrs::prelude::Vec;

fn take_payload() -> CompressionResult<Vec<u8>> {
    let mut entry = TarEntry::new(TarEntryType::RegularFile, "payload.bin")?;
    entry.set_data(b"abc".to_vec());
    Ok(entry.into_data())
}
```

## tarentry_set_mode

[仕様を見る](../../../docs/System.Formats.Tar/types/TarEntry.md#tarentry_set_mode)

```rust
use dotrs::System::Formats::Tar::{TarEntry, TarEntryType};
use dotrs::System::IO::Compression::CompressionResult;

fn make_readonly_entry() -> CompressionResult<u32> {
    let mut entry = TarEntry::new(TarEntryType::RegularFile, "lock.txt")?;
    entry.set_mode(0o444);
    Ok(entry.mode()) // 0o444
}
```

## tarentry_set_uid_gid

[仕様を見る](../../../docs/System.Formats.Tar/types/TarEntry.md#tarentry_set_uid_gid)

```rust
use dotrs::System::Formats::Tar::{TarEntry, TarEntryType};
use dotrs::System::IO::Compression::CompressionResult;

fn assign_large_ids() -> CompressionResult<(u64, u64)> {
    let mut entry = TarEntry::new(TarEntryType::RegularFile, "big_id.txt")?;
    // 8 進 7 桁超のため TarFormat::Pax では自動で PAX 拡張レコードへ昇格
    entry.set_uid_gid(3_000_000, 0x1_0000_0000);
    Ok((entry.uid(), entry.gid()))
}
```

## tarentry_set_modified_time

[仕様を見る](../../../docs/System.Formats.Tar/types/TarEntry.md#tarentry_set_modified_time)

```rust
use dotrs::System::Formats::Tar::{TarEntry, TarEntryType};
use dotrs::System::IO::Compression::CompressionResult;
use dotrs::System::UtcDateTime;

fn assign_subsec_timestamp() -> CompressionResult<Option<UtcDateTime>> {
    let ts = UtcDateTime::from_ymd_hms_nano(2026, 7, 20, 15, 45, 30, 123_456_789);
    let mut entry = TarEntry::new(TarEntryType::RegularFile, "event.log")?;
    entry.set_modified_time(ts);
    Ok(entry.modified_time())
}
```

## tarentry_set_link_name

[仕様を見る](../../../docs/System.Formats.Tar/types/TarEntry.md#tarentry_set_link_name)

```rust
use dotrs::System::Formats::Tar::{TarEntry, TarEntryType};
use dotrs::System::IO::Compression::{CompressionErrorKind, CompressionResult};
use dotrs::prelude::String;

fn update_link_name() -> CompressionResult<bool> {
    let mut entry = TarEntry::new(TarEntryType::HardLink, "alias.txt")?;
    entry.set_link_name(Some(String::from("origin.txt")))?;
    let nul_rejected = match entry.set_link_name(Some(String::from("bad\0name"))) {
        Err(err) => err.kind() == CompressionErrorKind::InvalidParameter,
        Ok(()) => false,
    };
    Ok(nul_rejected && entry.link_name() == Some("origin.txt"))
}
```

## tarentry_set_user_name

[仕様を見る](../../../docs/System.Formats.Tar/types/TarEntry.md#tarentry_set_user_name)

```rust
use dotrs::System::Formats::Tar::{TarEntry, TarEntryType};
use dotrs::System::IO::Compression::{CompressionErrorKind, CompressionResult};
use dotrs::prelude::String;

fn update_user_name() -> CompressionResult<bool> {
    let mut entry = TarEntry::new(TarEntryType::RegularFile, "file.txt")?;
    entry.set_user_name(Some(String::from("alice")))?;
    let nul_rejected = match entry.set_user_name(Some(String::from("a\0b"))) {
        Err(err) => err.kind() == CompressionErrorKind::InvalidParameter,
        Ok(()) => false,
    };
    Ok(nul_rejected && entry.user_name() == Some("alice"))
}
```

## tarentry_set_group_name

[仕様を見る](../../../docs/System.Formats.Tar/types/TarEntry.md#tarentry_set_group_name)

```rust
use dotrs::System::Formats::Tar::{TarEntry, TarEntryType};
use dotrs::System::IO::Compression::{CompressionErrorKind, CompressionResult};
use dotrs::prelude::String;

fn update_group_name() -> CompressionResult<bool> {
    let mut entry = TarEntry::new(TarEntryType::RegularFile, "file.txt")?;
    entry.set_group_name(Some(String::from("staff")))?;
    let nul_rejected = match entry.set_group_name(Some(String::from("g\0x"))) {
        Err(err) => err.kind() == CompressionErrorKind::InvalidParameter,
        Ok(()) => false,
    };
    Ok(nul_rejected && entry.group_name() == Some("staff"))
}
```

## tarentry_set_length

[仕様を見る](../../../docs/System.Formats.Tar/types/TarEntry.md#tarentry_set_length)

```rust
use dotrs::System::Formats::Tar::{TarEntry, TarEntryType, TarWriter};
use dotrs::System::IO::Compression::CompressionResult;
use dotrs::System::IO::Cursor;
use dotrs::prelude::Vec;

fn write_streaming_entry() -> CompressionResult<Vec<u8>> {
    let mut entry = TarEntry::new(TarEntryType::RegularFile, "streamed.bin")?;
    entry.set_length(5);
    let mut src = Cursor::new(b"ABCDE".as_slice());
    let mut writer = TarWriter::new(Cursor::new(Vec::new()));
    writer.write_entry_from_reader(&entry, &mut src)?;
    Ok(writer.finish()?.into_inner())
}
```

## tarentry_set_data

[仕様を見る](../../../docs/System.Formats.Tar/types/TarEntry.md#tarentry_set_data)

```rust
use dotrs::System::Formats::Tar::{TarEntry, TarEntryType};
use dotrs::System::IO::Compression::CompressionResult;

fn attach_payload() -> CompressionResult<bool> {
    let mut entry = TarEntry::new(TarEntryType::RegularFile, "hello.txt")?;
    entry.set_data(b"Hello TAR!".to_vec());
    Ok(entry.length() == 10 && entry.data() == b"Hello TAR!")
}
```

## tarentry_insert_pax_attribute

[仕様を見る](../../../docs/System.Formats.Tar/types/TarEntry.md#tarentry_insert_pax_attribute)

```rust
use dotrs::System::Formats::Tar::{TarEntry, TarEntryType};
use dotrs::System::IO::Compression::CompressionResult;

fn upsert_pax() -> CompressionResult<bool> {
    let mut entry = TarEntry::new(TarEntryType::RegularFile, "item.txt")?;
    entry.insert_pax_attribute("comment", "first");
    entry.insert_pax_attribute("comment", "second");
    Ok(entry.pax_attributes().len() == 1
        && entry
            .pax_attributes()
            .first()
            .is_some_and(|(k, v)| k == "comment" && v == "second"))
}
```

## tarentrytype_from_typeflag

[仕様を見る](../../../docs/System.Formats.Tar/types/TarEntry.md#tarentrytype_from_typeflag)

```rust
use dotrs::System::Formats::Tar::TarEntryType;

const FILE_KIND: TarEntryType = TarEntryType::from_typeflag(b'0');
const NUL_FILE_KIND: TarEntryType = TarEntryType::from_typeflag(0);
const CUSTOM_KIND: TarEntryType = TarEntryType::from_typeflag(b'V');

fn verify_decode() -> bool {
    FILE_KIND == TarEntryType::RegularFile
        && NUL_FILE_KIND == TarEntryType::RegularFile
        && CUSTOM_KIND == TarEntryType::Other(b'V')
}
```

## tarentrytype_to_typeflag

[仕様を見る](../../../docs/System.Formats.Tar/types/TarEntry.md#tarentrytype_to_typeflag)

```rust
use dotrs::System::Formats::Tar::TarEntryType;

const DIR_FLAG: u8 = TarEntryType::Directory.to_typeflag();
const SYM_FLAG: u8 = TarEntryType::SymbolicLink.to_typeflag();
const CUSTOM_FLAG: u8 = TarEntryType::Other(b'V').to_typeflag();

fn verify_encode() -> bool {
    DIR_FLAG == b'5' && SYM_FLAG == b'2' && CUSTOM_FLAG == b'V'
}
```

## tarentrytype_usage

[仕様を見る](../../../docs/System.Formats.Tar/types/TarEntry.md#tarentrytype_usage)

```rust
use dotrs::System::Formats::Tar::TarEntryType;

fn describe_entry_type(kind: TarEntryType) -> &'static str {
    match kind {
        TarEntryType::RegularFile => "通常ファイル",
        TarEntryType::Directory => "ディレクトリ",
        TarEntryType::SymbolicLink => "シンボリックリンク",
        TarEntryType::HardLink => "ハードリンク",
        TarEntryType::Fifo => "FIFO (名前付きパイプ)",
        TarEntryType::CharacterDevice => "キャラクタデバイス",
        TarEntryType::BlockDevice => "ブロックデバイス",
        TarEntryType::Other(_) => "その他の拡張タイプフラグ",
    }
}

fn check_all_variants() -> bool {
    describe_entry_type(TarEntryType::RegularFile) == "通常ファイル"
        && describe_entry_type(TarEntryType::Fifo) == "FIFO (名前付きパイプ)"
        && describe_entry_type(TarEntryType::Other(b'x')) == "その他の拡張タイプフラグ"
}
```
