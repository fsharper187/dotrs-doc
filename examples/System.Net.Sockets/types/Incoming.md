[サンプル集トップ](../../index.md) > [System.Net.Sockets](../index.md) > Incoming ｜ [仕様リファレンスへ戻る](../../../docs/System.Net.Sockets/types/Incoming.md)

# Incoming コード例

`Incoming<'a>` による着信 TCP 接続ループのコンパイル可能な Panic-Free コード例です（`feature = "net"` が必要です）。

## next
[仕様を見る](../../../docs/System.Net.Sockets/types/Incoming.md#next)

```rust
use dotrs::System::Net::Sockets::Incoming;
use dotrs::prelude::*;

fn accept_up_to_limit(listener: &TcpListener, max_clients: usize) -> IoResult<usize> {
    let mut accepted = 0usize;
    let incoming: Incoming<'_> = listener.incoming();

    for stream_res in incoming.take(max_clients) {
        let mut stream = stream_res?;
        stream.write_all(b"HELLO\n")?;
        accepted += 1;
    }
    Ok(accepted)
}
```
