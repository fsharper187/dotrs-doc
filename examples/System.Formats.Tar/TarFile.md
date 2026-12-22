[サンプル集トップ](../index.md) > [System.Formats.Tar](./index.md) > TarFile ｜ [仕様リファレンスへ戻る](../../docs/System.Formats.Tar/TarFile.md)

# TarFile コード例

`TarFile` の全 8 公開メソッド（`.tar` / `.tar.gz` / `.tar.zst` 変換・マジックナンバー自動判別・クォータ・非同期・キャンセルトークン）の Panic-Free なコード例です。

## create_from_directory
[仕様を見る](../../docs/System.Formats.Tar/TarFile.md#create_from_directory)

```rust
use dotrs::System::Formats::Tar::TarFile;
use dotrs::System::IO::Compression::CompressionResult;
use dotrs::prelude::*;

fn tar_file_create_from_directory_example() -> CompressionResult<()> {
    let temp = TempDirectory::create()?;
    let src_dir = temp.path().join("src");
    let dst_tgz = temp.path().join("bundle.tar.gz");

    Directory::create_all(&src_dir)?;
    File::write_all_text(src_dir.join("hello.txt"), "hello tar.gz")?;
    // 拡張子 .tar.gz から GZip 圧縮を自動選択
    TarFile::create_from_directory(&src_dir, &dst_tgz)?;
    Ok(())
}
```

## create_from_directory_with_options
[仕様を見る](../../docs/System.Formats.Tar/TarFile.md#create_from_directory_with_options)

```rust
use dotrs::System::Formats::Tar::{TarCompression, TarCreateOptions, TarFile, TarFormat};
use dotrs::System::IO::Compression::{CompressionLevel, CompressionResult};
use dotrs::prelude::*;

fn tar_file_create_from_directory_with_options_example() -> CompressionResult<()> {
    let temp = TempDirectory::create()?;
    let src_dir = temp.path().join("配布資料");
    let dst_zst = temp.path().join("archive.tar.zst");

    Directory::create_all(&src_dir)?;
    File::write_all_text(src_dir.join("説明.txt"), "Zstandard + PAX")?;

    let options = TarCreateOptions::new()
        .with_compression(TarCompression::Zstandard)
        .with_level(CompressionLevel::Optimal)
        .with_format(TarFormat::Pax)
        .with_include_base_dir(true)
        .with_follow_symlinks(false);
    TarFile::create_from_directory_with_options(&src_dir, &dst_zst, options)?;
    Ok(())
}
```

## extract_to_directory
[仕様を見る](../../docs/System.Formats.Tar/TarFile.md#extract_to_directory)

```rust
use dotrs::System::Formats::Tar::TarFile;
use dotrs::System::IO::Compression::CompressionResult;
use dotrs::prelude::*;

fn tar_file_extract_to_directory_example() -> CompressionResult<String> {
    let temp = TempDirectory::create()?;
    let src_dir = temp.path().join("src");
    let archive_path = temp.path().join("data.tar.gz");
    let unknown_ext = temp.path().join("mystery.dat");
    let out_dir = temp.path().join("out");

    Directory::create_all(&src_dir)?;
    File::write_all_text(src_dir.join("msg.txt"), "magic detect")?;
    TarFile::create_from_directory(&src_dir, &archive_path)?;
    File::copy(&archive_path, &unknown_ext, true)?;

    // 拡張子に依存せず先頭マジックナンバーから GZip を自動判別して展開
    TarFile::extract_to_directory(&unknown_ext, &out_dir)?;
    Ok(File::read_all_text(out_dir.join("msg.txt"))?)
}
```

## extract_to_directory_with_options
[仕様を見る](../../docs/System.Formats.Tar/TarFile.md#extract_to_directory_with_options)

```rust
use dotrs::System::Formats::Tar::TarFile;
use dotrs::System::IO::Compression::{
    ArchiveQuota, CompressionResult, ExtractOptions, FilenameEncoding, SymlinkPolicy,
    UnicodeNameNormalization,
};
use dotrs::prelude::*;

fn tar_file_extract_to_directory_with_options_example() -> CompressionResult<()> {
    let temp = TempDirectory::create()?;
    let src_dir = temp.path().join("src");
    let archive_path = temp.path().join("safe.tar.zst");
    let out_dir = temp.path().join("out");

    Directory::create_all(&src_dir)?;
    File::write_all_text(src_dir.join("item.txt"), "safe payload")?;
    TarFile::create_from_directory(&src_dir, &archive_path)?;

    let quota = ArchiveQuota::new()
        .with_max_entries(Some(500))
        .with_max_total_size(Some(32 * 1024 * 1024))
        .with_max_compression_ratio(Some(100));
    let options = ExtractOptions::new()
        .with_overwrite(true)
        .with_filename_encoding(FilenameEncoding::Auto)
        .with_unicode_normalization(UnicodeNameNormalization::Auto)
        .with_symlink_policy(SymlinkPolicy::Reject)
        .with_preserve_modified_time(true)
        .with_preserve_readonly(true)
        .with_quota(quota);

    TarFile::extract_to_directory_with_options(&archive_path, &out_dir, options)?;
    Ok(())
}
```

## create_from_directory_async
[仕様を見る](../../docs/System.Formats.Tar/TarFile.md#create_from_directory_async)

```rust
use dotrs::System::Formats::Tar::TarFile;
use dotrs::System::IO::Compression::CompressionResult;
use dotrs::prelude::*;

fn tar_file_create_from_directory_async_example() -> CompressionResult<()> {
    block_on(async {
        let temp = TempDirectory::create()?;
        let src_dir = temp.path().join("async_src");
        let dst_tgz = temp.path().join("async.tar.gz");

        Directory::create_all(&src_dir)?;
        File::write_all_text(src_dir.join("a.txt"), "async create")?;
        TarFile::create_from_directory_async(&src_dir, &dst_tgz).await?;
        Ok(())
    })
}
```

## create_from_directory_with_token_async
[仕様を見る](../../docs/System.Formats.Tar/TarFile.md#create_from_directory_with_token_async)

```rust
use dotrs::System::Formats::Tar::{TarCreateOptions, TarFile};
use dotrs::System::IO::Compression::{CompressionErrorKind, CompressionResult};
use dotrs::prelude::*;

fn tar_file_create_from_directory_with_token_async_example() -> CompressionResult<bool> {
    block_on(async {
        let temp = TempDirectory::create()?;
        let src_dir = temp.path().join("src");
        let dst_tar = temp.path().join("canceled.tar");

        Directory::create_all(&src_dir)?;
        File::write_all_text(src_dir.join("a.txt"), "content")?;

        let cts = CancellationTokenSource::new();
        let token = cts.token();
        cts.cancel();

        let res = TarFile::create_from_directory_with_token_async(
            &src_dir,
            &dst_tar,
            TarCreateOptions::new(),
            &token,
        )
        .await;
        // キャンセル時は CompressionErrorKind::Io が返り、途中ファイルは自動削除される
        let canceled = matches!(res, Err(ref err) if err.kind() == CompressionErrorKind::Io);
        Ok(canceled && !dst_tar.exists())
    })
}
```

## extract_to_directory_async
[仕様を見る](../../docs/System.Formats.Tar/TarFile.md#extract_to_directory_async)

```rust
use dotrs::System::Formats::Tar::TarFile;
use dotrs::System::IO::Compression::CompressionResult;
use dotrs::prelude::*;

fn tar_file_extract_to_directory_async_example() -> CompressionResult<String> {
    block_on(async {
        let temp = TempDirectory::create()?;
        let src_dir = temp.path().join("src");
        let archive_path = temp.path().join("data.tar.gz");
        let out_dir = temp.path().join("out");

        Directory::create_all(&src_dir)?;
        File::write_all_text(src_dir.join("note.txt"), "async extract")?;
        TarFile::create_from_directory_async(&src_dir, &archive_path).await?;
        TarFile::extract_to_directory_async(&archive_path, &out_dir).await?;
        Ok(File::read_all_text(out_dir.join("note.txt"))?)
    })
}
```

## extract_to_directory_with_token_async
[仕様を見る](../../docs/System.Formats.Tar/TarFile.md#extract_to_directory_with_token_async)

```rust
use dotrs::System::Formats::Tar::TarFile;
use dotrs::System::IO::Compression::{CompressionResult, ExtractOptions};
use dotrs::prelude::*;

fn tar_file_extract_to_directory_with_token_async_example() -> CompressionResult<String> {
    block_on(async {
        let temp = TempDirectory::create()?;
        let src_dir = temp.path().join("src");
        let archive_path = temp.path().join("data.tar.gz");
        let out_dir = temp.path().join("out");

        Directory::create_all(&src_dir)?;
        File::write_all_text(src_dir.join("ok.txt"), "with token")?;
        TarFile::create_from_directory_async(&src_dir, &archive_path).await?;

        let cts = CancellationTokenSource::new();
        let token = cts.token();
        TarFile::extract_to_directory_with_token_async(
            &archive_path,
            &out_dir,
            ExtractOptions::new().with_overwrite(true),
            &token,
        )
        .await?;
        Ok(File::read_all_text(out_dir.join("ok.txt"))?)
    })
}
```
