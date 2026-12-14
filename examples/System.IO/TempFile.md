[サンプル集トップ](../index.md) > [System.IO](./index.md) > TempFile ｜ [仕様リファレンスへ戻る](../../docs/System.IO/TempFile.md)

# TempFile コード例

`TempFile` の全 12 公開メソッド（固有メソッド 8 件・トレイト実装メソッド 4 件）の Panic-Free なコード例です（`feature = "fs"` が必要です）。

## create
[仕様を見る](../../docs/System.IO/TempFile.md#create)

```rust
use dotrs::prelude::*;

fn create_example() -> IoResult<bool> {
    let created_path;
    {
        let mut tmp = TempFile::create()?;
        created_path = tmp.path().to_path_buf();
        tmp.write_all(b"AUTO_CLEANUP")?;
        if !File::exists(&created_path) {
            return Ok(false);
        }
    } // スコープ終了で自動削除される
    Ok(!File::exists(&created_path))
}
```

## create_in
[仕様を見る](../../docs/System.IO/TempFile.md#create_in)

```rust
use dotrs::prelude::*;

fn create_in_example() -> IoResult<PathBuf> {
    let dir = TempDirectory::create()?;
    let mut tmp = TempFile::create_in(dir.path())?;
    tmp.write_all(b"IN_CUSTOM_DIR")?;
    let target = dir.path().join("output.bin");
    tmp.persist(&target)
}
```

## with_prefix_suffix
[仕様を見る](../../docs/System.IO/TempFile.md#with_prefix_suffix)

```rust
use dotrs::prelude::*;

fn with_prefix_suffix_example() -> IoResult<bool> {
    let dir = TempDirectory::create()?;
    let tmp = TempFile::with_prefix_suffix(dir.path(), "work_", ".json")?;
    let name_ok = tmp
        .path()
        .file_name()
        .is_some_and(|n| n.starts_with("work_") && n.ends_with(".json"));
    Ok(name_ok)
}
```

## path
[仕様を見る](../../docs/System.IO/TempFile.md#path)

```rust
use dotrs::prelude::*;

fn path_example() -> IoResult<PathBuf> {
    let tmp = TempFile::create()?;
    Ok(tmp.path().to_path_buf())
}
```

## as_file
[仕様を見る](../../docs/System.IO/TempFile.md#as_file)

```rust
use dotrs::prelude::*;

fn as_file_example() -> IoResult<u64> {
    let mut tmp = TempFile::create()?;
    tmp.write_all(b"SYNC_AND_LEN")?;
    let file_ref: &File = tmp.as_file()?;
    file_ref.sync_all()?;
    file_ref.len()
}
```

## as_file_mut
[仕様を見る](../../docs/System.IO/TempFile.md#as_file_mut)

```rust
use dotrs::prelude::*;

fn as_file_mut_example() -> IoResult<()> {
    let mut tmp = TempFile::create()?;
    let file_mut: &mut File = tmp.as_file_mut()?;
    let mut writer = BufWriter::new(file_mut);
    writer.write_all(b"BUFFERED_TEMP")?;
    writer.flush()
}
```

## persist
[仕様を見る](../../docs/System.IO/TempFile.md#persist)

```rust
use dotrs::prelude::*;

fn persist_example() -> IoResult<String> {
    let dir = TempDirectory::create()?;
    let target = dir.path().join("config.json");
    let mut tmp = TempFile::with_prefix_suffix(dir.path(), ".tmp_", ".cfg")?;
    tmp.write_all(b"{\"mode\":\"prod\"}")?;
    tmp.as_file()?.sync_all()?;
    let saved_path = tmp.persist(&target)?;
    File::read_all_text(&saved_path)
}
```

## keep
[仕様を見る](../../docs/System.IO/TempFile.md#keep)

```rust
use dotrs::prelude::*;

fn keep_example() -> IoResult<String> {
    let tmp = TempFile::create()?;
    let mut tmp = tmp;
    tmp.write_all(b"PERSISTENT_SAMPLE")?;
    let kept_path = tmp.keep();
    let content = File::read_all_text(&kept_path)?;
    // 不要になったら明示削除する
    File::delete(&kept_path)?;
    Ok(content)
}
```

## read
[仕様を見る](../../docs/System.IO/TempFile.md#read)

```rust
use dotrs::prelude::*;

fn read_example() -> IoResult<Vec<u8>> {
    let mut tmp = TempFile::create()?;
    tmp.write_all(b"TEMP_BYTES")?;
    tmp.rewind()?;
    let mut buf = [0u8; 16];
    let n = tmp.read(&mut buf)?;
    Ok(buf.get(..n).unwrap_or(&[]).to_vec())
}
```

## write
[仕様を見る](../../docs/System.IO/TempFile.md#write)

```rust
use dotrs::prelude::*;

fn write_example() -> IoResult<usize> {
    let mut tmp = TempFile::create()?;
    tmp.write(b"CHUNK_DATA")
}
```

## flush
[仕様を見る](../../docs/System.IO/TempFile.md#flush)

```rust
use dotrs::prelude::*;

fn flush_example() -> IoResult<()> {
    let mut tmp = TempFile::create()?;
    tmp.write_all(b"FLUSH_TARGET")?;
    tmp.flush()
}
```

## seek
[仕様を見る](../../docs/System.IO/TempFile.md#seek)

```rust
use dotrs::prelude::*;

fn seek_example() -> IoResult<String> {
    let mut tmp = TempFile::create()?;
    tmp.write_all(b"PREFIX_BODY")?;
    tmp.seek(SeekFrom::Start(7))?;
    let mut tail = String::new();
    tmp.read_to_string(&mut tail)?;
    Ok(tail) // "BODY"
}
```
