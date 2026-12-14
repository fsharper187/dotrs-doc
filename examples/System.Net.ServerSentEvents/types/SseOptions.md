[サンプル集トップ](../../index.md) > [System.Net.ServerSentEvents](../index.md) > SseOptions ｜ [仕様リファレンスへ戻る](../../../docs/System.Net.ServerSentEvents/types/SseOptions.md)

# SseOptions コード例

`SseOptions` の全 3 公開メソッドの Panic-Free なコード例です（`feature = "net"` が必要です）。

## new
[仕様を見る](../../../docs/System.Net.ServerSentEvents/types/SseOptions.md#new)

```rust
use dotrs::System::Net::ServerSentEvents::SseOptions;

const DEFAULT_SSE_OPTIONS: SseOptions = SseOptions::new();

fn default_line_limit() -> usize {
    DEFAULT_SSE_OPTIONS.max_line_bytes
}
```

## with_max_line_bytes
[仕様を見る](../../../docs/System.Net.ServerSentEvents/types/SseOptions.md#with_max_line_bytes)

```rust
use dotrs::System::Net::ServerSentEvents::SseOptions;
use dotrs::prelude::*;

fn parser_with_small_line_limit() -> SseParser {
    let options = SseOptions::new().with_max_line_bytes(1024);
    SseParser::with_options(options)
}
```

## with_max_event_data_bytes
[仕様を見る](../../../docs/System.Net.ServerSentEvents/types/SseOptions.md#with_max_event_data_bytes)

```rust
use dotrs::System::Net::ServerSentEvents::SseOptions;
use dotrs::prelude::*;

fn parser_with_custom_event_limit() -> SseParser {
    let options = SseOptions::new()
        .with_max_line_bytes(4096)
        .with_max_event_data_bytes(65536);
    SseParser::with_options(options)
}
```
