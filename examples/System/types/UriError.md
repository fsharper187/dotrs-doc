[サンプル集トップ](../../index.md) > [System](../index.md) > UriError ｜ [仕様リファレンスへ戻る](../../../docs/System/types/UriError.md)

# UriError コード例

`dotrs::System::UriError` を受け取って [`Uri`](../../../docs/System/Uri.md) や [`UriBuilder`](../../../docs/System/UriBuilder.md) の失敗要因を分岐処理するサンプルです。

## basic_usage
[仕様を見る](../../../docs/System/types/UriError.md)

```rust
use dotrs::prelude::*;

fn classify_uri_error(raw: &str) {
    match Uri::parse(raw) {
        Ok(uri) => Console::write_line(&format!("有効な URI: {uri}")),
        Err(err) => {
            let label = match err {
                UriError::Empty => "空入力",
                UriError::MissingScheme => "スキーム欠落",
                UriError::InvalidScheme => "不正なスキーム",
                UriError::EmptyHost => "ホスト欠落",
                UriError::InvalidHost => "ホスト/IPv6 不正",
                UriError::InvalidPort => "ポート番号不正",
                UriError::InvalidCharacter => "禁止文字・制御文字検出",
                UriError::InvalidPercentEncoding => "不正な %XX",
                UriError::InvalidUtf8 => "UTF-8 デコード不可",
                UriError::InvalidFilePath => "不正なファイルパス変換",
            };
            Console::write_line(&format!("エラー [{label}]: {err}"));
        }
    }
}

fn run_samples() {
    for sample in [
        "",
        "example.com/api",
        "http:///path",
        "http://::1/",
        "http://example.com:99999/",
        "http://example.com/a\r\nb",
    ] {
        classify_uri_error(sample);
    }
}
```
