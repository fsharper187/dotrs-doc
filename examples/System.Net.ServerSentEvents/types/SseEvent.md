[サンプル集トップ](../../index.md) > [System.Net.ServerSentEvents](../index.md) > SseEvent ｜ [仕様リファレンスへ戻る](../../../docs/System.Net.ServerSentEvents/types/SseEvent.md)

# SseEvent コード例

`SseEvent` の全 6 公開メソッドの Panic-Free なコード例です（`feature = "net"` が必要、`parse_json` / `deserialize_json` は加えて `feature = "json"` が必要です）。

## event_type
[仕様を見る](../../../docs/System.Net.ServerSentEvents/types/SseEvent.md#event_type)

```rust
use dotrs::prelude::*;

fn is_done_event(ev: &SseEvent) -> bool {
    ev.event_type() == "done"
}
```

## data
[仕様を見る](../../../docs/System.Net.ServerSentEvents/types/SseEvent.md#data)

```rust
use dotrs::prelude::*;

fn read_event_payload(ev: &SseEvent) -> &str {
    ev.data()
}
```

## last_event_id
[仕様を見る](../../../docs/System.Net.ServerSentEvents/types/SseEvent.md#last_event_id)

```rust
use dotrs::prelude::*;

fn record_checkpoint<'a>(ev: &'a SseEvent, fallback: &'a str) -> &'a str {
    ev.last_event_id().unwrap_or(fallback)
}
```

## retry
[仕様を見る](../../../docs/System.Net.ServerSentEvents/types/SseEvent.md#retry)

```rust
use core::time::Duration;
use dotrs::prelude::*;

fn reconnect_delay_or_default(ev: &SseEvent) -> Duration {
    ev.retry().unwrap_or(Duration::from_millis(3000))
}
```

## parse_json
[仕様を見る](../../../docs/System.Net.ServerSentEvents/types/SseEvent.md#parse_json)

```rust
use dotrs::prelude::*;

fn extract_sequence_number(ev: &SseEvent) -> JsonResult<Option<u64>> {
    let val = ev.parse_json()?;
    Ok(val.get("seq").and_then(|v| v.as_u64()))
}
```

## deserialize_json
[仕様を見る](../../../docs/System.Net.ServerSentEvents/types/SseEvent.md#deserialize_json)

```rust
use dotrs::prelude::*;

#[derive(Clone, Debug)]
struct DeltaChunk {
    seq: u32,
    text: String,
}

impl_json_struct!(DeltaChunk {
    seq: u32,
    text: String,
});

fn decode_delta_chunk(ev: &SseEvent) -> JsonResult<DeltaChunk> {
    ev.deserialize_json()
}
```
