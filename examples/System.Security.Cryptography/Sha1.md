[サンプル集トップ](../index.md) > [System.Security.Cryptography](./index.md) > Sha1 ｜ [仕様リファレンスへ戻る](../../docs/System.Security.Cryptography/Sha1.md)

# Sha1 コード例

`Sha1` の全 6 公開メソッドと定数に対するコンパイル可能な Panic-Free コード例です（`feature = "crypto"` が必要です）。

> [!CAUTION]
> **セキュリティ注意:** `Sha1` は RFC 6455 WebSocket ハンドシェイク（`Sec-WebSocket-Accept`）、TDS、レガシー PBKDF2-HMAC-SHA1 等の互換用途限定です。新規の整合性検証・署名・証明書検証には使用せず、[`Sha256`](./Sha256.md)・[`Sha384`](./Sha384.md)・[`Sha512`](./Sha512.md) を使用してください。

## new
[仕様を見る](../../docs/System.Security.Cryptography/Sha1.md#new)

```rust
use dotrs::System::Security::Cryptography::Sha1;

fn new_sha1_example() -> bool {
    const INITIAL: Sha1 = Sha1::new();
    let digest = INITIAL.finalize();
    digest.len() == Sha1::OUTPUT_SIZE && Sha1::BLOCK_SIZE == 64
}
```

## update
[仕様を見る](../../docs/System.Security.Cryptography/Sha1.md#update)

```rust
use dotrs::prelude::*;
use dotrs::System::Security::Cryptography::Sha1;

// RFC 6455 WebSocket Sec-WebSocket-Accept 互換計算の例
fn websocket_accept_key_base64(sec_websocket_key: &str) -> String {
    const WS_GUID: &[u8] = b"258EAFA5-E914-47DA-95CA-C5AB0DC85B11";
    let mut hasher = Sha1::new();
    hasher.update(sec_websocket_key.as_bytes());
    hasher.update(WS_GUID);
    let digest = hasher.finalize();
    Convert::to_base64_string(&digest)
}
```

## finalize
[仕様を見る](../../docs/System.Security.Cryptography/Sha1.md#finalize)

```rust
use dotrs::System::Security::Cryptography::Sha1;

fn finalize_with_clone_branch() -> ([u8; 20], [u8; 20]) {
    let mut base = Sha1::new();
    base.update(b"ab");

    let mut branch = base.clone();
    base.update(b"c");
    branch.update(b"d");

    (base.finalize(), branch.finalize())
}
```

## finalize_reset
[仕様を見る](../../docs/System.Security.Cryptography/Sha1.md#finalize_reset)

```rust
use dotrs::prelude::*;
use dotrs::System::Security::Cryptography::Sha1;

fn reuse_hasher_example() -> (String, String) {
    let mut hasher = Sha1::default();

    hasher.update(b"abc");
    let first = Convert::to_hex_string_lower(&hasher.finalize_reset());

    hasher.update(b"");
    let second = Convert::to_hex_string_lower(&hasher.finalize_reset());

    (first, second)
}
```

## reset
[仕様を見る](../../docs/System.Security.Cryptography/Sha1.md#reset)

```rust
use dotrs::System::Security::Cryptography::Sha1;

fn discard_partial_input() -> [u8; 20] {
    let mut hasher = Sha1::new();
    hasher.update(b"legacy-prefix");

    hasher.reset();
    hasher.update(b"abc");
    hasher.finalize()
}
```

## hash
[仕様を見る](../../docs/System.Security.Cryptography/Sha1.md#hash)

```rust
use dotrs::prelude::*;
use dotrs::System::Security::Cryptography::Sha1;

fn oneshot_sha1_hex_compat() -> String {
    // 互換プロトコル用途に限定して利用する
    let digest = Sha1::hash(b"abc");
    Convert::to_hex_string_lower(&digest)
}
```
