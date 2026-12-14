[サンプル集トップ](../../index.md) > [System.Net.Sockets](../index.md) > Shutdown ｜ [仕様リファレンスへ戻る](../../../docs/System.Net.Sockets/types/Shutdown.md)

# Shutdown コード例

`Shutdown` を用いた TCP 半閉鎖（送信終了通知後のレスポンス受信）および双方向シャットダウンのコンパイル可能な Panic-Free コード例です（`feature = "net"` が必要です）。

## basic_usage
[仕様を見る](../../../docs/System.Net.Sockets/types/Shutdown.md)

```rust
use dotrs::System::Net::Sockets::Shutdown;
use dotrs::prelude::*;

fn send_request_half_close(stream: &mut TcpStream, req: &[u8]) -> IoResult<String> {
    stream.write_all(req)?;
    // 送信側のみ閉じて相手へ EOF を通知し、応答の受信は継続する
    stream.shutdown(Shutdown::Write)?;

    let mut response = String::new();
    stream.read_to_string(&mut response)?;
    let _ = stream.shutdown(Shutdown::Both);
    Ok(response)
}
```
