[サンプル集トップ](../index.md) > [System.Diagnostics](./index.md) > Stopwatch ｜ [仕様リファレンスへ戻る](../../docs/System.Diagnostics/Stopwatch.md)

# Stopwatch コード例

`Stopwatch` の全 14 公開メソッドおよび定数 `FREQUENCY` のコンパイル可能なコード例です。

## new
[仕様を見る](../../docs/System.Diagnostics/Stopwatch.md#new)

```rust
use dotrs::prelude::*;

fn new_example() -> bool {
    let sw = Stopwatch::new();
    !sw.is_running() && sw.elapsed_nanos() == 0 && Stopwatch::FREQUENCY == 1_000_000_000
}
```

## get_timestamp
[仕様を見る](../../docs/System.Diagnostics/Stopwatch.md#get_timestamp)

```rust
use dotrs::prelude::*;
use dotrs::System::Threading;

fn get_timestamp_example() -> bool {
    let t1 = Stopwatch::get_timestamp();
    Threading::sleep(TimeSpan::from_millis(5));
    let t2 = Stopwatch::get_timestamp();
    t2 > t1
}
```

## get_elapsed_time
[仕様を見る](../../docs/System.Diagnostics/Stopwatch.md#get_elapsed_time)

```rust
use dotrs::prelude::*;
use dotrs::System::Threading;

fn get_elapsed_time_example() -> TimeSpan {
    let start = Stopwatch::get_timestamp();
    Threading::sleep(TimeSpan::from_millis(10));
    Stopwatch::get_elapsed_time(start)
}
```

## get_elapsed_time_between
[仕様を見る](../../docs/System.Diagnostics/Stopwatch.md#get_elapsed_time_between)

```rust
use dotrs::prelude::*;

fn get_elapsed_time_between_example() -> bool {
    const DELTA: TimeSpan = Stopwatch::get_elapsed_time_between(1_000_000, 3_500_000);
    const REVERSE: TimeSpan = Stopwatch::get_elapsed_time_between(3_500_000, 1_000_000);
    DELTA.total_nanos() == 2_500_000 && REVERSE.is_negative()
}
```

## start_new
[仕様を見る](../../docs/System.Diagnostics/Stopwatch.md#start_new)

```rust
use dotrs::prelude::*;

fn start_new_example() -> bool {
    let sw = Stopwatch::start_new();
    sw.is_running()
}
```

## start
[仕様を見る](../../docs/System.Diagnostics/Stopwatch.md#start)

```rust
use dotrs::prelude::*;
use dotrs::System::Threading;

fn start_example() -> i64 {
    let mut sw = Stopwatch::new();
    sw.start();
    Threading::sleep(TimeSpan::from_millis(5));
    sw.stop();
    sw.start();
    Threading::sleep(TimeSpan::from_millis(5));
    sw.stop();
    sw.elapsed_millis()
}
```

## stop
[仕様を見る](../../docs/System.Diagnostics/Stopwatch.md#stop)

```rust
use dotrs::prelude::*;
use dotrs::System::Threading;

fn stop_example() -> bool {
    let mut sw = Stopwatch::start_new();
    Threading::sleep(TimeSpan::from_millis(5));
    sw.stop();
    let frozen = sw.elapsed_nanos();
    Threading::sleep(TimeSpan::from_millis(5));
    !sw.is_running() && sw.elapsed_nanos() == frozen
}
```

## reset
[仕様を見る](../../docs/System.Diagnostics/Stopwatch.md#reset)

```rust
use dotrs::prelude::*;
use dotrs::System::Threading;

fn reset_example() -> bool {
    let mut sw = Stopwatch::start_new();
    Threading::sleep(TimeSpan::from_millis(5));
    sw.reset();
    !sw.is_running() && sw.elapsed_nanos() == 0
}
```

## restart
[仕様を見る](../../docs/System.Diagnostics/Stopwatch.md#restart)

```rust
use dotrs::prelude::*;
use dotrs::System::Threading;

fn restart_example() -> bool {
    let mut sw = Stopwatch::start_new();
    Threading::sleep(TimeSpan::from_millis(5));
    sw.restart();
    sw.is_running()
}
```

## is_running
[仕様を見る](../../docs/System.Diagnostics/Stopwatch.md#is_running)

```rust
use dotrs::prelude::*;

fn is_running_example() -> bool {
    let mut sw = Stopwatch::new();
    let before = sw.is_running();
    sw.start();
    let during = sw.is_running();
    sw.stop();
    let after = sw.is_running();
    !before && during && !after
}
```

## elapsed_nanos
[仕様を見る](../../docs/System.Diagnostics/Stopwatch.md#elapsed_nanos)

```rust
use dotrs::prelude::*;
use dotrs::System::Threading;

fn elapsed_nanos_example() -> u64 {
    let mut sw = Stopwatch::start_new();
    Threading::sleep(TimeSpan::from_millis(2));
    sw.stop();
    sw.elapsed_nanos()
}
```

## elapsed_micros
[仕様を見る](../../docs/System.Diagnostics/Stopwatch.md#elapsed_micros)

```rust
use dotrs::prelude::*;
use dotrs::System::Threading;

fn elapsed_micros_example() -> i64 {
    let mut sw = Stopwatch::start_new();
    Threading::sleep(TimeSpan::from_millis(2));
    sw.stop();
    sw.elapsed_micros()
}
```

## elapsed_millis
[仕様を見る](../../docs/System.Diagnostics/Stopwatch.md#elapsed_millis)

```rust
use dotrs::prelude::*;
use dotrs::System::Threading;

fn elapsed_millis_example() -> i64 {
    let mut sw = Stopwatch::start_new();
    Threading::sleep(TimeSpan::from_millis(10));
    sw.stop();
    sw.elapsed_millis()
}
```

## elapsed
[仕様を見る](../../docs/System.Diagnostics/Stopwatch.md#elapsed)

```rust
use dotrs::prelude::*;
use dotrs::System::Threading;

fn elapsed_example() -> TimeSpan {
    let mut sw = Stopwatch::start_new();
    Threading::sleep(TimeSpan::from_millis(10));
    sw.stop();
    sw.elapsed()
}
```
