[サンプル集トップ](../index.md) > [System.IO](./index.md) > File ｜ [仕様リファレンスへ戻る](../../docs/System.IO/File.md)

# File コード例

`File` の全 55 公開メソッド（固有メソッド 48 件・トレイト実装メソッド 7 件）の Panic-Free なコード例です（`feature = "fs"` が必要です）。

## open
[仕様を見る](../../docs/System.IO/File.md#open)

```rust
use dotrs::prelude::*;

fn open_example(path: Path<'_>) -> IoResult<String> {
    let mut file = File::open(path)?;
    let mut text = String::new();
    file.read_to_string(&mut text)?;
    Ok(text)
}
```

## create
[仕様を見る](../../docs/System.IO/File.md#create)

```rust
use dotrs::prelude::*;

fn create_example() -> IoResult<()> {
    let dir = TempDirectory::create()?;
    let path = dir.path().join("created.txt");
    let mut file = File::create(&path)?;
    file.write_all(b"NEW_CONTENT")?;
    file.flush()
}
```

## create_new
[仕様を見る](../../examples/System.IO/File.md#create_new)

```rust
use dotrs::prelude::*;

fn create_new_example() -> IoResult<bool> {
    let dir = TempDirectory::create()?;
    let path = dir.path().join("unique.lock");
    let _first = File::create_new(&path)?;
    // 2 回目は AlreadyExists エラーになる
    let second_is_dup = match File::create_new(&path) {
        Err(err) => err.kind() == IoErrorKind::AlreadyExists,
        Ok(_) => false,
    };
    Ok(second_is_dup)
}
```

## open_rw
[仕様を見る](../../docs/System.IO/File.md#open_rw)

```rust
use dotrs::prelude::*;

fn open_rw_example() -> IoResult<String> {
    let dir = TempDirectory::create()?;
    let path = dir.path().join("rw.dat");
    let mut file = File::open_rw(&path)?;
    file.write_all(b"HELLO_RW")?;
    file.rewind()?;
    let mut out = String::new();
    file.read_to_string(&mut out)?;
    Ok(out)
}
```

## append
[仕様を見る](../../docs/System.IO/File.md#append)

```rust
use dotrs::prelude::*;

fn append_example() -> IoResult<String> {
    let dir = TempDirectory::create()?;
    let path = dir.path().join("app.log");
    File::write_all_text(&path, "A:")?;
    let mut f = File::append(&path)?;
    f.write_all(b"B")?;
    f.flush()?;
    drop(f);
    File::read_all_text(&path) // "A:B"
}
```

## len
[仕様を見る](../../docs/System.IO/File.md#len)

```rust
use dotrs::prelude::*;

fn len_example() -> IoResult<u64> {
    let dir = TempDirectory::create()?;
    let path = dir.path().join("size.bin");
    File::write_all_bytes(&path, b"123456")?;
    let file = File::open(&path)?;
    file.len() // 6
}
```

## is_empty
[仕様を見る](../../docs/System.IO/File.md#is_empty)

```rust
use dotrs::prelude::*;

fn is_empty_example() -> IoResult<bool> {
    let dir = TempDirectory::create()?;
    let path = dir.path().join("empty.bin");
    let file = File::create(&path)?;
    file.is_empty() // true
}
```

## set_len
[仕様を見る](../../docs/System.IO/File.md#set_len)

```rust
use dotrs::prelude::*;

fn set_len_example() -> IoResult<Vec<u8>> {
    let dir = TempDirectory::create()?;
    let path = dir.path().join("resize.bin");
    File::write_all_bytes(&path, b"0123456789")?;
    {
        let file = File::open_rw(&path)?;
        file.set_len(4)?; // "0123"
        file.set_len(6)?; // "0123\0\0"
    }
    File::read_all_bytes(&path)
}
```

## sync_all
[仕様を見る](../../docs/System.IO/File.md#sync_all)

```rust
use dotrs::prelude::*;

fn sync_all_example() -> IoResult<()> {
    let dir = TempDirectory::create()?;
    let path = dir.path().join("durable.bin");
    let mut file = File::create(&path)?;
    file.write_all(b"CRITICAL_RECORD")?;
    file.sync_all()
}
```

## lock_exclusive
[仕様を見る](../../docs/System.IO/File.md#lock_exclusive)

```rust
use dotrs::prelude::*;

fn lock_exclusive_example() -> IoResult<()> {
    let dir = TempDirectory::create()?;
    let path = dir.path().join("data.lock");
    let mut file = File::open_rw(&path)?;
    let guard = file.lock_exclusive()?;
    file.write_all(b"EXCLUSIVE")?;
    guard.unlock()
}
```

## try_lock_exclusive
[仕様を見る](../../docs/System.IO/File.md#try_lock_exclusive)

```rust
use dotrs::prelude::*;

fn try_lock_exclusive_example() -> IoResult<bool> {
    let dir = TempDirectory::create()?;
    let path = dir.path().join("try_ex.lock");
    let f1 = File::open_rw(&path)?;
    let f2 = File::open_rw(&path)?;

    let _held = f1.lock_exclusive()?;
    let blocked = f2.try_lock_exclusive()?.is_none();
    Ok(blocked)
}
```

## lock_shared
[仕様を見る](../../docs/System.IO/File.md#lock_shared)

```rust
use dotrs::prelude::*;

fn lock_shared_example() -> IoResult<Vec<u8>> {
    let dir = TempDirectory::create()?;
    let path = dir.path().join("shared.dat");
    File::write_all_bytes(&path, b"SHARED_READ")?;
    let mut file = File::open(&path)?;
    let _guard = file.lock_shared()?;
    let mut out = Vec::new();
    file.read_to_end(&mut out)?;
    Ok(out)
}
```

## try_lock_shared
[仕様を見る](../../docs/System.IO/File.md#try_lock_shared)

```rust
use dotrs::prelude::*;

fn try_lock_shared_example() -> IoResult<bool> {
    let dir = TempDirectory::create()?;
    let path = dir.path().join("try_sh.lock");
    let f1 = File::open_rw(&path)?;
    let f2 = File::open_rw(&path)?;

    let s1 = f1.try_lock_shared()?;
    let s2 = f2.try_lock_shared()?;
    Ok(s1.is_some() && s2.is_some())
}
```

## unlock
[仕様を見る](../../docs/System.IO/File.md#unlock)

```rust
use dotrs::prelude::*;

fn unlock_example() -> IoResult<()> {
    let dir = TempDirectory::create()?;
    let path = dir.path().join("manual.lock");
    let file = File::open_rw(&path)?;
    if let Some(guard) = file.try_lock_exclusive()? {
        core::mem::forget(guard);
        file.unlock()?;
    }
    Ok(())
}
```

## exists
[仕様を見る](../../docs/System.IO/File.md#exists)

```rust
use dotrs::prelude::*;

fn exists_example() -> IoResult<bool> {
    let dir = TempDirectory::create()?;
    let path = dir.path().join("check.txt");
    File::write_all_text(&path, "ok")?;
    Ok(File::exists(&path) && !File::exists(dir.path()))
}
```

## metadata
[仕様を見る](../../docs/System.IO/File.md#metadata)

```rust
use dotrs::prelude::*;

fn metadata_example() -> IoResult<(bool, u64)> {
    let dir = TempDirectory::create()?;
    let path = dir.path().join("meta.bin");
    File::write_all_bytes(&path, b"ABCDE")?;
    let meta = File::metadata(&path)?;
    Ok((meta.is_file(), meta.len()))
}
```

## symlink_metadata
[仕様を見る](../../docs/System.IO/File.md#symlink_metadata)

```rust
use dotrs::prelude::*;

fn symlink_metadata_example() -> IoResult<bool> {
    let dir = TempDirectory::create()?;
    let target = dir.path().join("target.txt");
    let link = dir.path().join("link.txt");
    File::write_all_text(&target, "hi")?;
    match File::create_symlink(&target, &link) {
        Ok(()) => Ok(File::symlink_metadata(&link)?.is_symlink()),
        Err(err) if err.kind() == IoErrorKind::PermissionDenied => Ok(false),
        Err(err) => Err(err),
    }
}
```

## set_modified
[仕様を見る](../../docs/System.IO/File.md#set_modified)

```rust
use dotrs::prelude::*;

fn set_modified_example() -> IoResult<Option<i64>> {
    let dir = TempDirectory::create()?;
    let path = dir.path().join("mtime.txt");
    File::write_all_text(&path, "time")?;
    if let Some(utc) = UtcDateTime::from_ymd_hms(2025, 1, 2, 3, 4, 5) {
        File::set_modified(&path, utc)?;
    }
    let meta = File::metadata(&path)?;
    Ok(meta.modified().map(|dt| dt.unix_secs()))
}
```

## set_readonly
[仕様を見る](../../docs/System.IO/File.md#set_readonly)

```rust
use dotrs::prelude::*;

fn set_readonly_example() -> IoResult<(bool, bool)> {
    let dir = TempDirectory::create()?;
    let path = dir.path().join("ro.txt");
    File::write_all_text(&path, "readonly-test")?;
    File::set_readonly(&path, true)?;
    let ro = File::metadata(&path)?.is_readonly();
    File::set_readonly(&path, false)?;
    let rw = !File::metadata(&path)?.is_readonly();
    Ok((ro, rw))
}
```

## read_all_bytes
[仕様を見る](../../docs/System.IO/File.md#read_all_bytes)

```rust
use dotrs::prelude::*;

fn read_all_bytes_example() -> IoResult<Vec<u8>> {
    let dir = TempDirectory::create()?;
    let path = dir.path().join("bytes.bin");
    File::write_all_bytes(&path, &[0x01, 0x02, 0xFF])?;
    File::read_all_bytes(&path)
}
```

## read_all_text
[仕様を見る](../../docs/System.IO/File.md#read_all_text)

```rust
use dotrs::prelude::*;

fn read_all_text_example() -> IoResult<String> {
    let dir = TempDirectory::create()?;
    let path = dir.path().join("note.txt");
    File::write_all_text(&path, "日本語テキスト")?;
    File::read_all_text(&path)
}
```

## write_all_bytes
[仕様を見る](../../docs/System.IO/File.md#write_all_bytes)

```rust
use dotrs::prelude::*;

fn write_all_bytes_example() -> IoResult<()> {
    let dir = TempDirectory::create()?;
    let path = dir.path().join("out.bin");
    File::write_all_bytes(&path, b"\xDE\xAD\xBE\xEF")
}
```

## write_all_text
[仕様を見る](../../docs/System.IO/File.md#write_all_text)

```rust
use dotrs::prelude::*;

fn write_all_text_example() -> IoResult<()> {
    let dir = TempDirectory::create()?;
    let path = dir.path().join("config.json");
    File::write_all_text(&path, "{\"enabled\":true}")
}
```

## append_all_bytes
[仕様を見る](../../docs/System.IO/File.md#append_all_bytes)

```rust
use dotrs::prelude::*;

fn append_all_bytes_example() -> IoResult<Vec<u8>> {
    let dir = TempDirectory::create()?;
    let path = dir.path().join("append.bin");
    File::write_all_bytes(&path, b"AB")?;
    File::append_all_bytes(&path, b"CD")?;
    File::read_all_bytes(&path) // b"ABCD"
}
```

## append_all_text
[仕様を見る](../../docs/System.IO/File.md#append_all_text)

```rust
use dotrs::prelude::*;

fn append_all_text_example() -> IoResult<String> {
    let dir = TempDirectory::create()?;
    let path = dir.path().join("log.txt");
    File::write_all_text(&path, "1行目\n")?;
    File::append_all_text(&path, "2行目")?;
    File::read_all_text(&path)
}
```

## read_lines
[仕様を見る](../../docs/System.IO/File.md#read_lines)

```rust
use dotrs::prelude::*;

fn read_lines_example() -> IoResult<Vec<String>> {
    let dir = TempDirectory::create()?;
    let path = dir.path().join("lines.txt");
    File::write_all_lines(&path, &["first", "second", "third"])?;
    let mut non_empty = Vec::new();
    for line_res in File::read_lines(&path)? {
        let line = line_res?;
        if !line.is_empty() {
            non_empty.push(line);
        }
    }
    Ok(non_empty)
}
```

## read_all_lines
[仕様を見る](../../docs/System.IO/File.md#read_all_lines)

```rust
use dotrs::prelude::*;

fn read_all_lines_example() -> IoResult<Vec<String>> {
    let dir = TempDirectory::create()?;
    let path = dir.path().join("all_lines.txt");
    File::write_all_lines(&path, &["alpha", "beta"])?;
    File::read_all_lines(&path)
}
```

## write_all_lines
[仕様を見る](../../docs/System.IO/File.md#write_all_lines)

```rust
use dotrs::prelude::*;

fn write_all_lines_example() -> IoResult<()> {
    let dir = TempDirectory::create()?;
    let path = dir.path().join("items.txt");
    let owned = vec![String::from("row1"), String::from("row2")];
    File::write_all_lines(&path, &owned)
}
```

## write_atomic
[仕様を見る](../../docs/System.IO/File.md#write_atomic)

```rust
use dotrs::prelude::*;

fn write_atomic_example() -> IoResult<Vec<u8>> {
    let dir = TempDirectory::create()?;
    let path = dir.path().join("state.bin");
    File::write_atomic(&path, b"OLD_STATE")?;
    File::write_atomic(&path, b"NEW_STATE")?;
    File::read_all_bytes(&path)
}
```

## write_atomic_text
[仕様を見る](../../docs/System.IO/File.md#write_atomic_text)

```rust
use dotrs::prelude::*;

fn write_atomic_text_example() -> IoResult<String> {
    let dir = TempDirectory::create()?;
    let path = dir.path().join("config.json");
    File::write_atomic_text(&path, "{\"version\":2}")?;
    File::read_all_text(&path)
}
```

## copy
[仕様を見る](../../docs/System.IO/File.md#copy)

```rust
use dotrs::prelude::*;

fn copy_example() -> IoResult<String> {
    let dir = TempDirectory::create()?;
    let src = dir.path().join("src.txt");
    let dst = dir.path().join("dst.txt");
    File::write_all_text(&src, "COPY_BODY")?;
    File::copy(&src, &dst, false)?;
    File::read_all_text(&dst)
}
```

## rename
[仕様を見る](../../docs/System.IO/File.md#rename)

```rust
use dotrs::prelude::*;

fn rename_example() -> IoResult<bool> {
    let dir = TempDirectory::create()?;
    let old_path = dir.path().join("before.txt");
    let new_path = dir.path().join("after.txt");
    File::write_all_text(&old_path, "MOVE_ME")?;
    File::rename(&old_path, &new_path)?;
    Ok(!File::exists(&old_path) && File::exists(&new_path))
}
```

## delete
[仕様を見る](../../docs/System.IO/File.md#delete)

```rust
use dotrs::prelude::*;

fn delete_example() -> IoResult<bool> {
    let dir = TempDirectory::create()?;
    let path = dir.path().join("temp.txt");
    File::write_all_text(&path, "bye")?;
    File::delete(&path)?;
    Ok(!File::exists(&path))
}
```

## create_hard_link
[仕様を見る](../../docs/System.IO/File.md#create_hard_link)

```rust
use dotrs::prelude::*;

fn create_hard_link_example() -> IoResult<String> {
    let dir = TempDirectory::create()?;
    let orig = dir.path().join("orig.txt");
    let hard = dir.path().join("hard.txt");
    File::write_all_text(&orig, "HARD_DATA")?;
    File::create_hard_link(&orig, &hard)?;
    File::delete(&orig)?;
    File::read_all_text(&hard)
}
```

## create_symlink
[仕様を見る](../../docs/System.IO/File.md#create_symlink)

```rust
use dotrs::prelude::*;

fn create_symlink_example() -> IoResult<bool> {
    let dir = TempDirectory::create()?;
    let target = dir.path().join("real.txt");
    let link = dir.path().join("sym.txt");
    File::write_all_text(&target, "SYM_TARGET")?;
    match File::create_symlink(&target, &link) {
        Ok(()) => Ok(File::exists(&link)),
        Err(err) if err.kind() == IoErrorKind::PermissionDenied => Ok(false),
        Err(err) => Err(err),
    }
}
```

## read_link
[仕様を見る](../../docs/System.IO/File.md#read_link)

```rust
use dotrs::prelude::*;

fn read_link_example() -> IoResult<Option<PathBuf>> {
    let dir = TempDirectory::create()?;
    let link = dir.path().join("broken.lnk");
    match File::create_symlink(dir.path().join("missing.txt"), &link) {
        Ok(()) => Ok(Some(File::read_link(&link)?)),
        Err(err) if err.kind() == IoErrorKind::PermissionDenied => Ok(None),
        Err(err) => Err(err),
    }
}
```

## open_async
[仕様を見る](../../docs/System.IO/File.md#open_async)

```rust
use dotrs::prelude::*;

fn open_async_example() -> IoResult<String> {
    let dir = TempDirectory::create()?;
    let path = dir.path().join("async_read.txt");
    File::write_all_text(&path, "ASYNC_OPEN")?;
    block_on(async {
        let mut f = File::open_async(&path).await?;
        let mut out = String::new();
        f.read_to_string_async(&mut out).await?;
        Ok(out)
    })
}
```

## create_async
[仕様を見る](../../docs/System.IO/File.md#create_async)

```rust
use dotrs::prelude::*;

fn create_async_example() -> IoResult<String> {
    let dir = TempDirectory::create()?;
    let path = dir.path().join("async_create.txt");
    block_on(async {
        let mut f = File::create_async(&path).await?;
        f.write_all_async(b"CREATED_ASYNC").await?;
        f.flush_async().await?;
        drop(f);
        File::read_all_text_async(&path).await
    })
}
```

## read_all_bytes_async
[仕様を見る](../../docs/System.IO/File.md#read_all_bytes_async)

```rust
use dotrs::prelude::*;

fn read_all_bytes_async_example() -> IoResult<Vec<u8>> {
    let dir = TempDirectory::create()?;
    let path = dir.path().join("async.bin");
    File::write_all_bytes(&path, b"BIN")?;
    block_on(File::read_all_bytes_async(&path))
}
```

## read_all_text_async
[仕様を見る](../../docs/System.IO/File.md#read_all_text_async)

```rust
use dotrs::prelude::*;

fn read_all_text_async_example() -> IoResult<String> {
    let dir = TempDirectory::create()?;
    let path = dir.path().join("async.txt");
    File::write_all_text(&path, "非同期テキスト")?;
    block_on(File::read_all_text_async(&path))
}
```

## write_all_bytes_async
[仕様を見る](../../docs/System.IO/File.md#write_all_bytes_async)

```rust
use dotrs::prelude::*;

fn write_all_bytes_async_example() -> IoResult<()> {
    let dir = TempDirectory::create()?;
    let path = dir.path().join("w_async.bin");
    block_on(File::write_all_bytes_async(&path, b"PAYLOAD"))
}
```

## write_all_text_async
[仕様を見る](../../docs/System.IO/File.md#write_all_text_async)

```rust
use dotrs::prelude::*;

fn write_all_text_async_example() -> IoResult<()> {
    let dir = TempDirectory::create()?;
    let path = dir.path().join("w_async.txt");
    block_on(File::write_all_text_async(&path, "非同期書き込み"))
}
```

## append_all_bytes_async
[仕様を見る](../../docs/System.IO/File.md#append_all_bytes_async)

```rust
use dotrs::prelude::*;

fn append_all_bytes_async_example() -> IoResult<Vec<u8>> {
    let dir = TempDirectory::create()?;
    let path = dir.path().join("ap_async.bin");
    block_on(async {
        File::write_all_bytes_async(&path, b"A").await?;
        File::append_all_bytes_async(&path, b"B").await?;
        File::read_all_bytes_async(&path).await
    })
}
```

## append_all_text_async
[仕様を見る](../../docs/System.IO/File.md#append_all_text_async)

```rust
use dotrs::prelude::*;

fn append_all_text_async_example() -> IoResult<String> {
    let dir = TempDirectory::create()?;
    let path = dir.path().join("ap_async.txt");
    block_on(async {
        File::write_all_text_async(&path, "前").await?;
        File::append_all_text_async(&path, "後").await?;
        File::read_all_text_async(&path).await
    })
}
```

## read_all_lines_async
[仕様を見る](../../docs/System.IO/File.md#read_all_lines_async)

```rust
use dotrs::prelude::*;

fn read_all_lines_async_example() -> IoResult<Vec<String>> {
    let dir = TempDirectory::create()?;
    let path = dir.path().join("lines_async.txt");
    block_on(async {
        File::write_all_lines_async(&path, &["L1", "L2"]).await?;
        File::read_all_lines_async(&path).await
    })
}
```

## write_all_lines_async
[仕様を見る](../../docs/System.IO/File.md#write_all_lines_async)

```rust
use dotrs::prelude::*;

fn write_all_lines_async_example() -> IoResult<()> {
    let dir = TempDirectory::create()?;
    let path = dir.path().join("w_lines_async.txt");
    block_on(File::write_all_lines_async(&path, &["row1", "row2"]))
}
```

## write_atomic_async
[仕様を見る](../../docs/System.IO/File.md#write_atomic_async)

```rust
use dotrs::prelude::*;

fn write_atomic_async_example() -> IoResult<Vec<u8>> {
    let dir = TempDirectory::create()?;
    let path = dir.path().join("atomic_async.bin");
    block_on(async {
        File::write_atomic_async(&path, b"ATOMIC_ASYNC_DATA").await?;
        File::read_all_bytes_async(&path).await
    })
}
```

## write_atomic_text_async
[仕様を見る](../../docs/System.IO/File.md#write_atomic_text_async)

```rust
use dotrs::prelude::*;

fn write_atomic_text_async_example() -> IoResult<String> {
    let dir = TempDirectory::create()?;
    let path = dir.path().join("atomic_async.json");
    block_on(async {
        File::write_atomic_text_async(&path, "{\"ok\":true}").await?;
        File::read_all_text_async(&path).await
    })
}
```

## read
[仕様を見る](../../docs/System.IO/File.md#read)

```rust
use dotrs::prelude::*;

fn read_example() -> IoResult<Vec<u8>> {
    let dir = TempDirectory::create()?;
    let path = dir.path().join("stream.bin");
    File::write_all_bytes(&path, b"STREAM")?;
    let mut f = File::open(&path)?;
    let mut buf = [0u8; 8];
    let n = f.read(&mut buf)?;
    Ok(buf.get(..n).unwrap_or(&[]).to_vec())
}
```

## write
[仕様を見る](../../docs/System.IO/File.md#write)

```rust
use dotrs::prelude::*;

fn write_example() -> IoResult<usize> {
    let dir = TempDirectory::create()?;
    let path = dir.path().join("stream_w.bin");
    let mut f = File::create(&path)?;
    f.write(b"CHUNK")
}
```

## flush
[仕様を見る](../../docs/System.IO/File.md#flush)

```rust
use dotrs::prelude::*;

fn flush_example() -> IoResult<()> {
    let dir = TempDirectory::create()?;
    let path = dir.path().join("flush.bin");
    let mut f = File::create(&path)?;
    f.write_all(b"DATA")?;
    f.flush()
}
```

## seek
[仕様を見る](../../docs/System.IO/File.md#seek)

```rust
use dotrs::prelude::*;

fn seek_example() -> IoResult<String> {
    let dir = TempDirectory::create()?;
    let path = dir.path().join("seek.bin");
    let mut f = File::open_rw(&path)?;
    f.write_all(b"HEADER:BODY")?;
    f.seek(SeekFrom::Start(7))?;
    let mut tail = String::new();
    f.read_to_string(&mut tail)?;
    Ok(tail) // "BODY"
}
```

## read_async
[仕様を見る](../../docs/System.IO/File.md#read_async)

```rust
use dotrs::prelude::*;

fn read_async_example() -> IoResult<Vec<u8>> {
    let dir = TempDirectory::create()?;
    let path = dir.path().join("ar.bin");
    File::write_all_bytes(&path, b"ASYNC_READ")?;
    block_on(async {
        let mut f = File::open_async(&path).await?;
        let mut buf = [0u8; 16];
        let n = f.read_async(&mut buf).await?;
        Ok(buf.get(..n).unwrap_or(&[]).to_vec())
    })
}
```

## write_async
[仕様を見る](../../docs/System.IO/File.md#write_async)

```rust
use dotrs::prelude::*;

fn write_async_example() -> IoResult<usize> {
    let dir = TempDirectory::create()?;
    let path = dir.path().join("aw.bin");
    block_on(async {
        let mut f = File::create_async(&path).await?;
        f.write_async(b"ASYNC_WRITE").await
    })
}
```

## flush_async
[仕様を見る](../../docs/System.IO/File.md#flush_async)

```rust
use dotrs::prelude::*;

fn flush_async_example() -> IoResult<()> {
    let dir = TempDirectory::create()?;
    let path = dir.path().join("af.bin");
    block_on(async {
        let mut f = File::create_async(&path).await?;
        f.write_all_async(b"FLUSH_ME").await?;
        f.flush_async().await
    })
}
```
