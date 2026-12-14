[仕様トップ](../../index.md) > [System](../index.md) > RawModeGuard ｜ [この型のコード例一覧へ](../../../examples/System/types/RawModeGuard.md)

# RawModeGuard

コンソール標準入力を Raw モードに維持し、値がスコープから外れて `Drop` されたときに元の端末設定へ自動復元する RAII ガード構造体です。[`Console::enable_raw_mode`](../Console.md#enable_raw_mode) の戻り値として取得します。

* **名前空間：** `dotrs::System::RawModeGuard`
* **対応する .NET 11 型：** なし（`dotrs` 独自拡張：RAII 端末 Raw モード管理ガード）
* **必要な Cargo Feature：** なし（常時有効）

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点**
> * **RAII による確実な端末モード復元：** `.NET` の `Console.ReadKey` は内部で都度コンソール入力を制御しますが、`dotrs` では TUI や対話ループ向けに [`Console::enable_raw_mode`](../Console.md#enable_raw_mode) が `RawModeGuard` を返し、早期リターン（`?` 演算子）時にも `Drop` によって端末が確実に元のカノニカル＋エコー有効モードへ戻ります。
> * **プラットフォームごとの保護処理：**
>   * **Windows：** 元の標準入力モード（`ENABLE_PROCESSED_INPUT`, `ENABLE_LINE_INPUT`, `ENABLE_ECHO_INPUT` 等の無効化前状態）および変更前の標準出力モードを保持し、`Drop` 時に `SetConsoleMode` で復元すると同時に、内部の未結合 UTF-16 サロゲートペア待機状態をリセットします。
>   * **Linux：** 元の `struct termios` 設定（`ICANON`, `ECHO`, `ISIG`, `ICRNL` 等の変更前状態）を保持し、`Drop` 時に内部キー入力バッファを消去したうえで `tcsetattr(STDIN_FILENO, TCSANOW, &orig)` により復元します。

---

## 構造とトレイト実装

`RawModeGuard` には公開フィールドおよび固有の公開メソッドはありません。[`Console::enable_raw_mode`](../Console.md#enable_raw_mode) でのみ生成されます。

| トレイト | 振る舞い |
| :--- | :--- |
| `Drop` | 生存期間終了時に OS の端末入力（Windows では出力も）モードを取得時の状態へ復元 |
| `core::fmt::Debug` | `RawModeGuard` として構造体名をフォーマット出力 |
| `Send` | 端末設定ハンドルを別スレッドへ移譲可能 |

---

## 利用上の注意

* ガードを即座に破棄（例：`let _ = Console::enable_raw_mode()?;`）すると直後に `Drop` が走り Raw モードが即解除されるため、必ず `let _raw_guard = Console::enable_raw_mode()?;` のように変数へ束縛して入力ループ全体を囲ってください。
* 標準入力がパイプやファイルリダイレクトなど対話端末（TTY）でない場合、[`Console::enable_raw_mode`](../Console.md#enable_raw_mode) は [`IoErrorKind::InvalidInput`](../../System.IO/types/IoError.md) を返して安全に失敗します。
* 生のキーイベント読み取り（[`Console::try_read_key`](../Console.md#try_read_key) / [`Console::poll_key`](../Console.md#poll_key) / [`Console::read_key`](../Console.md#read_key)）と組み合わせて [`KeyEvent`](./KeyEvent.md) を処理する際に使用します。
