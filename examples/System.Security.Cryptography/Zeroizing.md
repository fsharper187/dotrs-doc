[サンプル集トップ](../index.md) > [System.Security.Cryptography](./index.md) > Zeroizing ｜ [仕様リファレンスへ戻る](../../docs/System.Security.Cryptography/Zeroizing.md)

# Zeroizing / fixed_time_eq / zeroize_bytes コード例

## new

[仕様を見る](../../docs/System.Security.Cryptography/Zeroizing.md#new)

```rust
use dotrs::prelude::{String, Vec, Zeroizing, format};
use dotrs::System::Security::Cryptography::Zeroize;

fn example() {
    // 固定長配列を Zeroizing で保護（const コンテキストでも生成可能）
    const ZERO_KEY: Zeroizing<[u8; 16]> = Zeroizing::new([0u8; 16]);
    let mut session_key = Zeroizing::new([0x42u8; 32]);
    if let Some(first) = session_key.first_mut() {
        *first = 0x99;
    }

    // Debug 出力は秘密値を含まず常に REDACTED 表記になる
    let redacted = format!("{session_key:?}");
    let _is_redacted = redacted == "Zeroizing([REDACTED])";

    // Clone / Default / From の利用
    let cloned = session_key.clone();
    let default_key = Zeroizing::<[u8; 16]>::default();
    let mut secret_vec = Zeroizing::from(Vec::from(b"bearer-token-value".as_slice()));
    let mut secret_str = Zeroizing::new(String::from("db-password"));

    // 必要に応じてスコープ途中でも明示的にゼロ化可能
    secret_vec.zeroize();
    secret_str.zeroize();

    let _len_sum = ZERO_KEY.len() + cloned.len() + default_key.len();
}
```

## fixed_time_eq

[仕様を見る](../../docs/System.Security.Cryptography/Zeroizing.md#fixed_time_eq)

```rust
use dotrs::System::Security::Cryptography::fixed_time_eq;

fn verify_mac_token(expected: &[u8], provided: &[u8]) -> bool {
    fixed_time_eq(expected, provided)
}

fn example() {
    let expected = [0xA5u8; 32];
    let matched = [0xA5u8; 32];
    let mut tampered = [0xA5u8; 32];
    if let Some(last) = tampered.last_mut() {
        *last ^= 0x01;
    }

    let _ok = verify_mac_token(&expected, &matched); // true
    let _ng_diff = verify_mac_token(&expected, &tampered); // false
    let _ng_len = verify_mac_token(&expected, &[0xA5u8; 31]); // false
    let _ok_empty = fixed_time_eq(&[], &[]); // true
}
```

## zeroize_bytes

[仕様を見る](../../docs/System.Security.Cryptography/Zeroizing.md#zeroize_bytes)

```rust
use dotrs::System::Security::Cryptography::zeroize_bytes;

fn process_temporary_key(seed: &[u8]) {
    let mut work_buf = [0u8; 32];
    let copy_len = seed.len().min(work_buf.len());
    if let (Some(dst), Some(src)) = (work_buf.get_mut(..copy_len), seed.get(..copy_len)) {
        dst.copy_from_slice(src);
    }

    // 鍵素材の使用処理を行った後、スタック領域を確実にゼロ消去する
    zeroize_bytes(&mut work_buf);
}

fn example() {
    process_temporary_key(b"ephemeral-key-material");
}
```
