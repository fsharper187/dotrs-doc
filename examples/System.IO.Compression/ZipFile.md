[サンプル集トップ](../index.md) > [System.IO.Compression](./index.md) > ZipFile ｜ [仕様リファレンスへ戻る](../../docs/System.IO.Compression/ZipFile.md)

# ZipFile コード例

`ZipFile` の全 8 公開メソッド（同期・非同期・キャンセルトークン付き）の Panic-Free なコード例です。

## create_from_directory
[仕様を見る](../../docs/System.IO.Compression/ZipFile.md#create_from_directory)

```rust
use dotrs::System::IO::Compression::{CompressionResult, ZipFile};
use dotrs::prelude::*;

fn create_from_directory_example() -> CompressionResult<()> {
    let temp = TempDirectory::create()?;
    let src_dir = temp.path().join("src");
    let dst_zip = temp.path().join("bundle.zip");

    Directory::create_all(&src_dir)?;
    File::write_all_text(src_dir.join("hello.txt"), "hello world")?;
    ZipFile::create_from_directory(&src_dir, &dst_zip)?;
    Ok(())
}
```

## create_from_directory_with_options
[仕様を見る](../../docs/System.IO.Compression/ZipFile.md#create_from_directory_with_options)

```rust
use dotrs::System::IO::Compression::{
    CompressionLevel, CompressionResult, ZipCompressionMethod, ZipEntryOptions, ZipFile,
    ZipTextEncoding,
};
use dotrs::prelude::*;

fn create_from_directory_with_options_example() -> CompressionResult<()> {
    let temp = TempDirectory::create()?;
    let src_dir = temp.path().join("配布資料");
    let dst_zip = temp.path().join("archive.zip");

    Directory::create_all(&src_dir)?;
    File::write_all_text(src_dir.join("説明.txt"), "Zstandard + LegacyJapaneseDual")?;

    let entry_opts = ZipEntryOptions::new()
        .with_method(ZipCompressionMethod::Zstandard)
        .with_level(CompressionLevel::Optimal);
    ZipFile::create_from_directory_with_options(
        &src_dir,
        &dst_zip,
        entry_opts,
        ZipTextEncoding::LegacyJapaneseDual,
        true,
    )?;
    Ok(())
}
```

## extract_to_directory
[仕様を見る](../../docs/System.IO.Compression/ZipFile.md#extract_to_directory)

```rust
use dotrs::System::IO::Compression::{CompressionResult, ZipFile};
use dotrs::prelude::*;

fn extract_to_directory_example() -> CompressionResult<String> {
    let temp = TempDirectory::create()?;
    let src_dir = temp.path().join("src");
    let zip_path = temp.path().join("data.zip");
    let out_dir = temp.path().join("out");

    Directory::create_all(&src_dir)?;
    File::write_all_text(src_dir.join("msg.txt"), "extracted text")?;
    ZipFile::create_from_directory(&src_dir, &zip_path)?;
    ZipFile::extract_to_directory(&zip_path, &out_dir)?;

    let text = File::read_all_text(out_dir.join("msg.txt"))?;
    Ok(text)
}
```

## extract_to_directory_with_options
[仕様を見る](../../docs/System.IO.Compression/ZipFile.md#extract_to_directory_with_options)

```rust
use dotrs::System::IO::Compression::{
    ArchiveQuota, CompressionResult, ExtractOptions, FilenameEncoding, SymlinkPolicy,
    UnicodeNameNormalization, ZipFile,
};
use dotrs::prelude::*;

fn extract_to_directory_with_options_example() -> CompressionResult<()> {
    let temp = TempDirectory::create()?;
    let src_dir = temp.path().join("src");
    let zip_path = temp.path().join("safe.zip");
    let out_dir = temp.path().join("out");

    Directory::create_all(&src_dir)?;
    File::write_all_text(src_dir.join("item.txt"), "safe payload")?;
    ZipFile::create_from_directory(&src_dir, &zip_path)?;

    let quota = ArchiveQuota::new()
        .with_max_entries(Some(100))
        .with_max_total_size(Some(16 * 1024 * 1024));
    let options = ExtractOptions::new()
        .with_overwrite(true)
        .with_filename_encoding(FilenameEncoding::Auto)
        .with_unicode_normalization(UnicodeNameNormalization::Auto)
        .with_symlink_policy(SymlinkPolicy::Reject)
        .with_preserve_modified_time(true)
        .with_preserve_readonly(true)
        .with_quota(quota);

    ZipFile::extract_to_directory_with_options(&zip_path, &out_dir, options)?;
    Ok(())
}
```

## create_from_directory_async
[仕様を見る](../../docs/System.IO.Compression/ZipFile.md#create_from_directory_async)

```rust
use dotrs::System::IO::Compression::{CompressionResult, ZipFile};
use dotrs::prelude::*;

fn create_from_directory_async_example() -> CompressionResult<()> {
    block_on(async {
        let temp = TempDirectory::create()?;
        let src_dir = temp.path().join("async_src");
        let dst_zip = temp.path().join("async.zip");
        Directory::create_all(&src_dir)?;
        File::write_all_text(src_dir.join("a.txt"), "async create")?;
        ZipFile::create_from_directory_async(&src_dir, &dst_zip).await?;
        Ok(())
    })
}
```

## create_from_directory_with_token_async
[仕様を見る](../../docs/System.IO.Compression/ZipFile.md#create_from_directory_with_token_async)

```rust
use dotrs::System::IO::Compression::{
    CompressionErrorKind, CompressionResult, ZipEntryOptions, ZipFile, ZipTextEncoding,
};
use dotrs::prelude::*;

fn create_from_directory_with_token_async_example() -> CompressionResult<bool> {
    block_on(async {
        let temp = TempDirectory::create()?;
        let src_dir = temp.path().join("src");
        let dst_zip = temp.path().join("canceled.zip");
        Directory::create_all(&src_dir)?;
        File::write_all_text(src_dir.join("a.txt"), "content")?;

        let cts = CancellationTokenSource::new();
        let token = cts.token();
        cts.cancel();

        let res = ZipFile::create_from_directory_with_token_async(
            &src_dir,
            &dst_zip,
            ZipEntryOptions::new(),
            ZipTextEncoding::ModernUtf8,
            false,
            &token,
        )
        .await;
        // キャンセル時は CompressionErrorKind::Io が返り、途中ファイルは削除される
        let canceled = matches!(res, Err(err) if err.kind() == CompressionErrorKind::Io);
        Ok(canceled && !dst_zip.exists())
    })
}
```

## extract_to_directory_async
[仕様を見る](../../docs/System.IO.Compression/ZipFile.md#extract_to_directory_async)

```rust
use dotrs::System::IO::Compression::{CompressionResult, ZipFile};
use dotrs::prelude::*;

fn extract_to_directory_async_example() -> CompressionResult<String> {
    block_on(async {
        let temp = TempDirectory::create()?;
        let src_dir = temp.path().join("src");
        let zip_path = temp.path().join("data.zip");
        let out_dir = temp.path().join("out");
        Directory::create_all(&src_dir)?;
        File::write_all_text(src_dir.join("note.txt"), "async extract")?;
        ZipFile::create_from_directory_async(&src_dir, &zip_path).await?;
        ZipFile::extract_to_directory_async(&zip_path, &out_dir).await?;
        Ok(File::read_all_text(out_dir.join("note.txt"))?)
    })
}
```

## extract_to_directory_with_token_async
[仕様を見る](../../docs/System.IO.Compression/ZipFile.md#extract_to_directory_with_token_async)

```rust
use dotrs::System::IO::Compression::{CompressionResult, ExtractOptions, ZipFile};
use dotrs::prelude::*;

fn extract_to_directory_with_token_async_example() -> CompressionResult<String> {
    block_on(async {
        let temp = TempDirectory::create()?;
        let src_dir = temp.path().join("src");
        let zip_path = temp.path().join("data.zip");
        let out_dir = temp.path().join("out");
        Directory::create_all(&src_dir)?;
        File::write_all_text(src_dir.join("ok.txt"), "with token")?;
        ZipFile::create_from_directory_async(&src_dir, &zip_path).await?;

        let cts = CancellationTokenSource::new();
        let token = cts.token();
        ZipFile::extract_to_directory_with_token_async(
            &zip_path,
            &out_dir,
            ExtractOptions::new().with_overwrite(true),
            &token,
        )
        .await?;
        Ok(File::read_all_text(out_dir.join("ok.txt"))?)
    })
}
```
