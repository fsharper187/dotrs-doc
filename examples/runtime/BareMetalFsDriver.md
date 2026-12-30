[サンプル集トップ](../index.md) > [runtime](./index.md) > BareMetalFsDriver ｜ [仕様リファレンスへ戻る](../../docs/runtime/BareMetalFsDriver.md)

# BareMetalFsDriver コード例

## open

[仕様を見る](../../docs/runtime/BareMetalFsDriver.md#open)

```rust
use dotrs::runtime::{BareMetalFileStat, BareMetalFsDriver, RuntimeError, RuntimeErrorKind};

pub struct MemoryFsDriver;

impl BareMetalFsDriver for MemoryFsDriver {
    fn open(&self, path: &str, flags: u32) -> Result<u64, RuntimeError> {
        let can_read = (flags & BareMetalFileStat::OPEN_READ) != 0;
        if path == "/hello.txt" && can_read {
            Ok(1)
        } else {
            Err(RuntimeError::new(RuntimeErrorKind::NotFound))
        }
    }
}
```

## read

[仕様を見る](../../docs/runtime/BareMetalFsDriver.md#read)

```rust
use dotrs::runtime::{BareMetalFsDriver, RuntimeError, RuntimeErrorKind};

pub struct ConstReadDriver;

impl BareMetalFsDriver for ConstReadDriver {
    fn read(&self, handle: u64, buf: &mut [u8]) -> Result<usize, RuntimeError> {
        if handle != 1 {
            return Err(RuntimeError::new(RuntimeErrorKind::NotFound));
        }
        let mut count = 0usize;
        for (src, dst) in b"dotrs".iter().zip(buf.iter_mut()) {
            *dst = *src;
            count = count.saturating_add(1);
        }
        Ok(count)
    }
}
```

## write

[仕様を見る](../../docs/runtime/BareMetalFsDriver.md#write)

```rust
use dotrs::runtime::{BareMetalFsDriver, RuntimeError, RuntimeErrorKind};

pub struct SinkWriteDriver;

impl BareMetalFsDriver for SinkWriteDriver {
    fn write(&self, handle: u64, buf: &[u8]) -> Result<usize, RuntimeError> {
        if handle == 1 {
            Ok(buf.len())
        } else {
            Err(RuntimeError::new(RuntimeErrorKind::NotFound))
        }
    }
}
```

## seek

[仕様を見る](../../docs/runtime/BareMetalFsDriver.md#seek)

```rust
use dotrs::runtime::{BareMetalFileStat, BareMetalFsDriver, RuntimeError, RuntimeErrorKind};

pub struct SeekSampleDriver;

impl BareMetalFsDriver for SeekSampleDriver {
    fn seek(&self, handle: u64, offset: i64, whence: u8) -> Result<u64, RuntimeError> {
        if handle != 1 {
            return Err(RuntimeError::new(RuntimeErrorKind::NotFound));
        }
        let base = match whence {
            BareMetalFileStat::SEEK_START => 0i64,
            BareMetalFileStat::SEEK_CURRENT => 4i64,
            BareMetalFileStat::SEEK_END => 16i64,
            _ => return Err(RuntimeError::new(RuntimeErrorKind::InvalidInput)),
        };
        let next = base
            .checked_add(offset)
            .ok_or_else(|| RuntimeError::new(RuntimeErrorKind::InvalidInput))?;
        if next < 0 {
            Err(RuntimeError::new(RuntimeErrorKind::InvalidInput))
        } else {
            Ok(next as u64)
        }
    }
}
```

## flush

[仕様を見る](../../docs/runtime/BareMetalFsDriver.md#flush)

```rust
use dotrs::runtime::{BareMetalFsDriver, RuntimeError};

pub struct FlushSampleDriver;

impl BareMetalFsDriver for FlushSampleDriver {
    fn flush(&self, _handle: u64) -> Result<(), RuntimeError> {
        Ok(())
    }
}
```

## file_stat

[仕様を見る](../../docs/runtime/BareMetalFsDriver.md#file_stat)

```rust
use dotrs::runtime::{BareMetalFileStat, BareMetalFsDriver, RuntimeError, RuntimeErrorKind};

pub struct FileStatDriver;

impl BareMetalFsDriver for FileStatDriver {
    fn file_stat(&self, handle: u64) -> Result<BareMetalFileStat, RuntimeError> {
        if handle == 1 {
            Ok(BareMetalFileStat::file(5).with_readonly(true))
        } else {
            Err(RuntimeError::new(RuntimeErrorKind::NotFound))
        }
    }
}
```

## set_len

[仕様を見る](../../docs/runtime/BareMetalFsDriver.md#set_len)

```rust
use dotrs::runtime::{BareMetalFsDriver, RuntimeError, RuntimeErrorKind};

pub struct SetLenDriver;

impl BareMetalFsDriver for SetLenDriver {
    fn set_len(&self, handle: u64, _size: u64) -> Result<(), RuntimeError> {
        if handle == 1 {
            Err(RuntimeError::new(RuntimeErrorKind::PermissionDenied))
        } else {
            Err(RuntimeError::new(RuntimeErrorKind::NotFound))
        }
    }
}
```

## close

[仕様を見る](../../docs/runtime/BareMetalFsDriver.md#close)

```rust
use dotrs::runtime::{BareMetalFsDriver, RuntimeError};

pub struct CloseSampleDriver;

impl BareMetalFsDriver for CloseSampleDriver {
    fn close(&self, _handle: u64) -> Result<(), RuntimeError> {
        Ok(())
    }
}
```

## stat

[仕様を見る](../../docs/runtime/BareMetalFsDriver.md#stat)

```rust
use dotrs::runtime::{BareMetalFileStat, BareMetalFsDriver, RuntimeError, RuntimeErrorKind};

pub struct StatSampleDriver;

impl BareMetalFsDriver for StatSampleDriver {
    fn stat(&self, path: &str) -> Result<BareMetalFileStat, RuntimeError> {
        match path {
            "/" => Ok(BareMetalFileStat::directory()),
            "/hello.txt" => Ok(BareMetalFileStat::file(5).with_readonly(true)),
            _ => Err(RuntimeError::new(RuntimeErrorKind::NotFound)),
        }
    }
}
```

## read_dir

[仕様を見る](../../docs/runtime/BareMetalFsDriver.md#read_dir)

```rust
use dotrs::prelude::*;
use dotrs::runtime::{BareMetalFileStat, BareMetalFsDriver, RuntimeError, RuntimeErrorKind};

pub struct ReadDirDriver;

impl BareMetalFsDriver for ReadDirDriver {
    fn read_dir(&self, path: &str) -> Result<Vec<(String, BareMetalFileStat)>, RuntimeError> {
        if path != "/" {
            return Err(RuntimeError::new(RuntimeErrorKind::NotFound));
        }
        let mut entries = Vec::new();
        entries.push((String::from("hello.txt"), BareMetalFileStat::file(5)));
        Ok(entries)
    }
}
```

## create_dir

[仕様を見る](../../docs/runtime/BareMetalFsDriver.md#create_dir)

```rust
use dotrs::runtime::{BareMetalFsDriver, RuntimeError, RuntimeErrorKind};

pub struct CreateDirDriver;

impl BareMetalFsDriver for CreateDirDriver {
    fn create_dir(&self, path: &str) -> Result<(), RuntimeError> {
        if path == "/" {
            Err(RuntimeError::new(RuntimeErrorKind::AlreadyExists))
        } else {
            Err(RuntimeError::new(RuntimeErrorKind::UnsupportedPlatform))
        }
    }
}
```

## remove_file

[仕様を見る](../../docs/runtime/BareMetalFsDriver.md#remove_file)

```rust
use dotrs::runtime::{BareMetalFsDriver, RuntimeError, RuntimeErrorKind};

pub struct RemoveFileDriver;

impl BareMetalFsDriver for RemoveFileDriver {
    fn remove_file(&self, path: &str) -> Result<(), RuntimeError> {
        if path == "/hello.txt" {
            Err(RuntimeError::new(RuntimeErrorKind::PermissionDenied))
        } else {
            Err(RuntimeError::new(RuntimeErrorKind::NotFound))
        }
    }
}
```

## remove_dir

[仕様を見る](../../docs/runtime/BareMetalFsDriver.md#remove_dir)

```rust
use dotrs::runtime::{BareMetalFsDriver, RuntimeError, RuntimeErrorKind};

pub struct RemoveDirDriver;

impl BareMetalFsDriver for RemoveDirDriver {
    fn remove_dir(&self, _path: &str) -> Result<(), RuntimeError> {
        Err(RuntimeError::new(RuntimeErrorKind::PermissionDenied))
    }
}
```

## rename

[仕様を見る](../../docs/runtime/BareMetalFsDriver.md#rename)

```rust
use dotrs::runtime::{BareMetalFsDriver, RuntimeError, RuntimeErrorKind};

pub struct RenameDriver;

impl BareMetalFsDriver for RenameDriver {
    fn rename(&self, from: &str, to: &str) -> Result<(), RuntimeError> {
        if from.is_empty() || to.is_empty() {
            Err(RuntimeError::new(RuntimeErrorKind::InvalidInput))
        } else {
            Err(RuntimeError::new(RuntimeErrorKind::UnsupportedPlatform))
        }
    }
}
```
