[サンプル集トップ](../../index.md) > [System](../index.md) > VersionParseError ｜ [仕様リファレンスへ戻る](../../../docs/System/types/VersionParseError.md)

# VersionParseError コード例

`dotrs::System::VersionParseError` を使って [`Version`](../../../docs/System/Version.md) や [`SemVer`](../../../docs/System/SemVer.md) のパース失敗理由を分岐処理するサンプルです。

## basic_usage
[仕様を見る](../../../docs/System/types/VersionParseError.md)

```rust
use dotrs::System::VersionParseError;
use dotrs::prelude::*;

fn inspect_semver_error(input: &str) {
    match SemVer::parse(input) {
        Ok(sv) => Console::write_line(&format!("有効なバージョン: {sv}")),
        Err(err) => {
            let reason = match err {
                VersionParseError::Empty => "空文字列",
                VersionParseError::InvalidComponentCount => "要素数不正",
                VersionParseError::InvalidNumber => "数値形式不正または先行ゼロ",
                VersionParseError::InvalidPreRelease => "プレリリース識別子不正",
                VersionParseError::InvalidBuildMetadata => "ビルドメタデータ不正",
            };
            Console::write_line(&format!("解析失敗 ({reason}): {err}"));
        }
    }
}

fn run_samples() {
    for sample in ["", "1.2", "01.2.3", "1.2.3-01", "1.2.3+"] {
        inspect_semver_error(sample);
    }
}
```
