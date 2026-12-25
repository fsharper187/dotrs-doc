[サンプル集トップ](../../index.md) > [System.Security.Cryptography](../index.md) > RsaSignaturePadding ｜ [仕様リファレンスへ戻る](../../../docs/System.Security.Cryptography/types/RsaSignaturePadding.md)

# RsaSignaturePadding コード例

## pkcs1
[仕様を見る](../../../docs/System.Security.Cryptography/types/RsaSignaturePadding.md#pkcs1)

```rust
use dotrs::System::Security::Cryptography::RsaSignaturePadding;

const P: RsaSignaturePadding = RsaSignaturePadding::pkcs1();
```

## pss
[仕様を見る](../../../docs/System.Security.Cryptography/types/RsaSignaturePadding.md#pss)

```rust
use dotrs::System::Security::Cryptography::RsaSignaturePadding;

const P: RsaSignaturePadding = RsaSignaturePadding::pss();
```

## pss_with_salt_len
[仕様を見る](../../../docs/System.Security.Cryptography/types/RsaSignaturePadding.md#pss_with_salt_len)

```rust
use dotrs::System::Security::Cryptography::RsaSignaturePadding;

const P: RsaSignaturePadding = RsaSignaturePadding::pss_with_salt_len(20);
```
