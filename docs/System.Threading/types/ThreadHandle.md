[仕様トップ](../../index.md) > [System.Threading](../index.md) > ThreadHandle ｜ [この型のコード例一覧へ](../../../examples/System.Threading/types/ThreadHandle.md)

# ThreadHandle

[`spawn_thread`](../Thread.md#spawn_thread) が返す OS スレッドハンドルです。スレッドの終了を待機してリソースを回収する [`join`](#join) メソッドを備え、[`join`](#join) されずにスコープを抜けた場合は `Drop` 実装によって OS リソースが自動的に解放・デタッチされます。

* **名前空間：** `dotrs::System::Threading::ThreadHandle`
* **対応する .NET 11 型：** `System.Threading.Thread`（スレッドの結合待機 `Thread.Join()` に相当するハンドル部）
* **必要な Cargo Feature：** なし（常時有効）

```rust
pub struct ThreadHandle { /* 内部フィールド非公開 */ }
```

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点**
> * **戻り値返却型ではなく `bool` による完了通知：** Rust 標準の `std::thread::JoinHandle<T>` はスレッドクロージャの戻り値 `T` とパニック結果 `Result<T, Box<dyn Any + Send>>` を返しますが、`dotrs` の `ThreadHandle` は `panic = "abort"` 前提の軽量 OS ラッパであり、`FnOnce()` クロージャの結果値を保持せず、[`join`](#join) は OS の待機呼び出し成功可否を `bool` で返します。結果をスレッド間で受け渡す場合は `Arc<Mutex<T>>` やチャネルを使用してください。
> * **ドロップ時の自動デタッチ／クローズ：** `ThreadHandle` を [`join`](#join) せずに破棄した場合でもリークは発生しません。Windows では `CloseHandle` によりスレッドハンドルを閉じ、Linux では `pthread_detach` によりスレッドをデタッチします（起動したスレッドの実行自体は継続します）。

---

## トレイト実装一覧

| トレイト | 条件 | 振る舞い・仕様 |
| :--- | :--- | :--- |
| `Send` | 無条件 | ハンドルの所有権を別スレッドへ移動できます（`Sync` は実装されません） |
| `Drop` | 無条件 | [`join`](#join) が呼ばれていない場合、Windows では `CloseHandle`、Linux では `pthread_detach` を実行して OS リソースを解放します |

---

## メソッド一覧

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `join` | `Thread.Join()` | `bool` | スレッドの完了を待機し、OS リソースを解放します | [例](../../../examples/System.Threading/types/ThreadHandle.md#join) |

---

## メソッド詳細

### join
[コード例を見る](../../../examples/System.Threading/types/ThreadHandle.md#join)

```rust
pub fn join(mut self) -> bool
```

このハンドルが指す OS スレッドの実行完了まで現在のスレッドをブロックして待機し、OS スレッドリソースを回収します。

* **引数：** なし（`self` を値で受け取り消費します）
* **戻り値：** 待機およびリソース回収に成功した場合は `true`、失敗した場合（無効なハンドルや OS API 失敗等）は `false`
* **プラットフォーム別の挙動：**
  * **Windows：** `WaitForSingleObject(handle, INFINITE) == 0` を判定したうえで `CloseHandle` を呼び出します。
  * **Linux：** `pthread_join(thread, null) == 0` を呼び出してスレッド終了を待機・回収します。
