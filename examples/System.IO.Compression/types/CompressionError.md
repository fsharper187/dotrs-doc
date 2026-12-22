[サンプル集トップ](../../index.md) > [System.IO.Compression](../index.md) > CompressionError ｜ [仕様リファレンスへ戻る](../../../docs/System.IO.Compression/types/CompressionError.md)

# CompressionError コード例

`CompressionError`・`CompressionErrorKind`・`CompressionResult<T>` の `#![no_std]` + `alloc` 対応 Panic-Free コード例です。

## compressionerror_new

[仕様を見る](../../../docs/System.IO.Compression/types/CompressionError.md#compressionerror_new)

```rust
use dotrs::System::IO::Compression::{CompressionError, CompressionErrorKind, CompressionResult};

const BAD_PARAM: CompressionError = CompressionError::new(
    CompressionErrorKind::InvalidParameter,
    "圧縮パラメータが無効です",
);

fn check_non_empty(data: &[u8]) -> CompressionResult<()> {
    if data.is_empty() {
        return Err(BAD_PARAM);
    }
    Ok(())
}
```

## compressionerror_from_io

[仕様を見る](../../../docs/System.IO.Compression/types/CompressionError.md#compressionerror_from_io)

```rust
use dotrs::System::IO::Compression::CompressionError;
use dotrs::System::IO::{IoError, IoErrorKind};

const CONVERTED_EOF: CompressionError =
    CompressionError::from_io(IoError::new(IoErrorKind::UnexpectedEof, "EOF 到達"));

fn convert_io_error(err: IoError) -> CompressionError {
    CompressionError::from_io(err)
}

fn sample_converted() -> CompressionError {
    CONVERTED_EOF
}
```

## compressionerror_kind

[仕様を見る](../../../docs/System.IO.Compression/types/CompressionError.md#compressionerror_kind)

```rust
use dotrs::System::IO::Compression::{CompressionError, CompressionErrorKind};

fn is_integrity_error(err: &CompressionError) -> bool {
    matches!(
        err.kind(),
        CompressionErrorKind::CorruptData | CompressionErrorKind::ChecksumMismatch
    )
}
```

## compressionerror_message

[仕様を見る](../../../docs/System.IO.Compression/types/CompressionError.md#compressionerror_message)

```rust
use dotrs::System::IO::Compression::{CompressionError, CompressionErrorKind};

fn error_summary() -> &'static str {
    let err = CompressionError::new(
        CompressionErrorKind::ChecksumMismatch,
        "CRC-32 チェックサムが一致しません",
    );
    err.message()
}
```

## compressionerror_io_error_kind

[仕様を見る](../../../docs/System.IO.Compression/types/CompressionError.md#compressionerror_io_error_kind)

```rust
use dotrs::System::IO::Compression::CompressionError;
use dotrs::System::IO::IoErrorKind;
use dotrs::System::Threading::OperationCanceledError;

fn was_canceled(err: &CompressionError) -> bool {
    err.io_error_kind() == Some(IoErrorKind::OperationCanceled)
}

fn detect_cancel() -> bool {
    let err: CompressionError = OperationCanceledError.into();
    was_canceled(&err)
}
```

## compressionerror_raw_os_error

[仕様を見る](../../../docs/System.IO.Compression/types/CompressionError.md#compressionerror_raw_os_error)

```rust
use alloc::format;
use alloc::string::String;
use dotrs::System::IO::Compression::CompressionError;
use dotrs::System::IO::IoError;

fn describe_os_error(code: u32) -> String {
    let comp_err = CompressionError::from_io(IoError::from_os_error(code));
    match comp_err.raw_os_error() {
        Some(raw) => format!("OS error: {raw}"),
        None => String::from("no OS error"),
    }
}
```

## compressionerrorkind_usage

[仕様を見る](../../../docs/System.IO.Compression/types/CompressionError.md#compressionerrorkind)

```rust
use dotrs::System::IO::Compression::CompressionErrorKind;

fn classify_label(kind: CompressionErrorKind) -> &'static str {
    match kind {
        CompressionErrorKind::CorruptData => "破損データ",
        CompressionErrorKind::ChecksumMismatch => "チェックサム不一致",
        CompressionErrorKind::UnexpectedEof => "予期しないEOF",
        CompressionErrorKind::InvalidParameter => "無効なパラメータ",
        CompressionErrorKind::UnsupportedMethod => "未対応の圧縮方式",
        CompressionErrorKind::UnsupportedFeature => "未対応の機能",
        CompressionErrorKind::DictionaryMismatch => "辞書不一致",
        CompressionErrorKind::WindowLimitExceeded => "ウィンドウ上限超過",
        CompressionErrorKind::QuotaExceeded => "展開クォータ超過",
        CompressionErrorKind::UnsafePath => "安全でないパス",
        CompressionErrorKind::EncodingFailed => "文字コード変換失敗",
        CompressionErrorKind::Io => "入出力エラー",
    }
}
```

## compressionresult_usage

[仕様を見る](../../../docs/System.IO.Compression/types/CompressionError.md#compressionresultt)

```rust
use alloc::vec::Vec;
use dotrs::System::IO::Compression::{
    CompressionErrorKind, CompressionLevel, CompressionResult, gzip_compress, gzip_decompress,
};

fn safe_roundtrip(data: &[u8]) -> CompressionResult<Vec<u8>> {
    let compressed = gzip_compress(data, CompressionLevel::Optimal)?;
    gzip_decompress(&compressed)
}

fn handle_result(bytes: &[u8]) -> &'static str {
    match safe_roundtrip(bytes) {
        Ok(_) => "成功",
        Err(err) => match err.kind() {
            CompressionErrorKind::UnexpectedEof => "入力不足",
            CompressionErrorKind::ChecksumMismatch => "検証失敗",
            _ => "その他エラー",
        },
    }
}
```

## compressionerror_conversions

[仕様を見る](../../../docs/System.IO.Compression/types/CompressionError.md#compressionerror)

```rust
use alloc::format;
use alloc::string::String;
use dotrs::System::IO::Compression::{CompressionError, CompressionErrorKind};
use dotrs::System::IO::{IoError, IoErrorKind};
use dotrs::System::Threading::OperationCanceledError;

fn roundtrip_conversions() -> (String, IoErrorKind, IoErrorKind, IoErrorKind) {
    let err = CompressionError::new(
        CompressionErrorKind::CorruptData,
        "テスト用破損データエラー",
    );
    let display_text = format!("{err}");

    let input_comp = CompressionError::from(IoError::new(IoErrorKind::InvalidInput, "不正引数"));
    let input_back: IoError = input_comp.into();

    let cancel_comp: CompressionError = OperationCanceledError.into();
    let cancel_back: IoError = cancel_comp.into();

    let checksum_back: IoError = CompressionError::new(
        CompressionErrorKind::ChecksumMismatch,
        "チェックサム不一致",
    )
    .into();

    (
        display_text,
        input_back.kind(),
        cancel_back.kind(),
        checksum_back.kind(),
    )
}
```
