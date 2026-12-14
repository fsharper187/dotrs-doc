[サンプル集トップ](../../index.md) > [System.Security.Cryptography](../index.md) > CryptoError ｜ [仕様リファレンスへ戻る](../../../docs/System.Security.Cryptography/types/CryptoError.md)

# CryptoError コード例

`CryptoError`・`CryptoErrorKind`・`CryptoResult<T>` のコンパイル可能な Panic-Free コード例です（`feature = "crypto"` が必要です）。

## cryptoerror_new
[仕様を見る](../../../docs/System.Security.Cryptography/types/CryptoError.md#cryptoerror_new)

```rust
use dotrs::prelude::*;
use dotrs::System::Security::Cryptography::CryptoErrorKind;

const KEY_LEN_ERR: CryptoError =
    CryptoError::new(CryptoErrorKind::InvalidKeyLength, "鍵長が 32 バイトではありません");

fn validate_key_length(key: &[u8]) -> CryptoResult<()> {
    if key.len() != 32 {
        return Err(KEY_LEN_ERR);
    }
    Ok(())
}
```

## cryptoerror_kind
[仕様を見る](../../../docs/System.Security.Cryptography/types/CryptoError.md#cryptoerror_kind)

```rust
use dotrs::prelude::*;
use dotrs::System::Security::Cryptography::CryptoErrorKind;

fn describe_crypto_error(err: &CryptoError) -> &'static str {
    match err.kind() {
        CryptoErrorKind::AuthenticationFailed => "認証タグの検証に失敗しました",
        CryptoErrorKind::SignatureVerificationFailed => "署名の検証に失敗しました",
        CryptoErrorKind::InvalidKeyLength => "鍵長が不正です",
        CryptoErrorKind::InvalidNonceLength => "ナンス長が不正です",
        CryptoErrorKind::InvalidTagLength => "認証タグ長が不正です",
        CryptoErrorKind::InvalidOutputLength => "出力長が不正です",
        CryptoErrorKind::InvalidParameter => "パラメータが不正です",
        CryptoErrorKind::InvalidPrivateKey => "秘密鍵が不正です",
        CryptoErrorKind::InvalidPublicKey => "公開鍵が不正です",
        CryptoErrorKind::InvalidSignature => "署名データが不正です",
        CryptoErrorKind::InvalidPem => "PEM データが不正です",
        CryptoErrorKind::InvalidAsn1Der => "ASN.1 DER データが不正です",
        CryptoErrorKind::UnsupportedAlgorithm => "未対応のアルゴリズムです",
        CryptoErrorKind::RandomGenerationFailed => "OS の乱数生成に失敗しました",
    }
}
```

## cryptoerror_message
[仕様を見る](../../../docs/System.Security.Cryptography/types/CryptoError.md#cryptoerror_message)

```rust
use dotrs::prelude::*;
use dotrs::System::Security::Cryptography::CryptoErrorKind;

fn format_crypto_error() -> (String, &'static str) {
    let err = CryptoError::new(CryptoErrorKind::InvalidParameter, "上限値は 1 以上が必要です");
    let display_text = format!("{err}");
    let raw_msg = err.message();
    (display_text, raw_msg)
}
```

## basic_usage
[仕様を見る](../../../docs/System.Security.Cryptography/types/CryptoError.md)

```rust
use dotrs::prelude::*;
use dotrs::System::Security::Cryptography::CryptoErrorKind;

fn generate_bounded_or_fallback(upper_bound: u32) -> Result<u32, &'static str> {
    match RandomNumberGenerator::get_u32_below(upper_bound) {
        Ok(value) => Ok(value),
        Err(err) => match err.kind() {
            CryptoErrorKind::InvalidParameter => Err(err.message()),
            CryptoErrorKind::RandomGenerationFailed => Err("乱数取得に失敗しました"),
            _ => Err("暗号処理に失敗しました"),
        },
    }
}
```
