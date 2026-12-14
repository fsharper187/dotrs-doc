[サンプル集トップ](../../index.md) > [System.Security.Cryptography](../index.md) > Zeroize ｜ [仕様リファレンスへ戻る](../../../docs/System.Security.Cryptography/types/Zeroize.md)

# Zeroize コード例

## zeroize

[仕様を見る](../../../docs/System.Security.Cryptography/types/Zeroize.md#zeroize)

```rust
use dotrs::prelude::{Box, String, Vec, Zeroizing, vec};
use dotrs::System::Security::Cryptography::Zeroize;

struct CustomSecret {
    seed: [u8; 16],
    label: String,
}

impl Zeroize for CustomSecret {
    fn zeroize(&mut self) {
        self.seed.zeroize();
        self.label.zeroize();
    }
}

fn example() {
    // 1. 固定長配列・Box<[u8]>・スライスのゼロ化
    let mut arr_u8 = [0xFFu8; 16];
    let mut arr_u32 = [0x1234_5678u32; 4];
    let mut arr_u64 = [0xDEAD_BEEF_CAFE_BABEu64; 2];
    let mut boxed_slice: Box<[u8]> = vec![0x77u8; 24].into_boxed_slice();
    arr_u8.zeroize();
    arr_u32.zeroize();
    arr_u64.zeroize();
    boxed_slice.zeroize();

    // 2. reserve 済み Vec<u8> の全キャパシティゼロ化（再確保なし）
    let mut buf = Vec::with_capacity(64);
    buf.extend_from_slice(b"sensitive-key-material");
    buf.zeroize();
    let _cleared_len_is_zero = buf.is_empty();

    // 3. String のゼロ化
    let mut password = String::from("temporary-passphrase");
    password.zeroize();

    // 4. 自作型へ Zeroize を実装して Zeroizing でラップ
    let wrapped = Zeroizing::new(CustomSecret {
        seed: [0xABu8; 16],
        label: String::from("master-key"),
    });
    let _len = wrapped.seed.len();
}
```
