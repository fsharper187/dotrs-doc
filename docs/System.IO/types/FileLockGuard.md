[仕様トップ](../../index.md) > [System.IO](../index.md) > FileLockGuard ｜ [この型のコード例一覧へ](../../../examples/System.IO/types/FileLockGuard.md)

# FileLockGuard

[`File::lock_exclusive`](../File.md#lock_exclusive)、[`File::try_lock_exclusive`](../File.md#try_lock_exclusive)、[`File::lock_shared`](../File.md#lock_shared)、[`File::try_lock_shared`](../File.md#try_lock_shared) が返す RAII ファイルロックガードです。保持している間は対象ファイルに対するアドバイザリ（またはハンドル単位）ロックを維持し、スコープを抜けて `Drop` されると自動的にロックを解放します。

* **名前空間：** `dotrs::System::IO`（`dotrs::prelude` には含まれないため `dotrs::System::IO::FileLockGuard` をインポートして使用します）
* **対応する .NET 11 型：** なし（`FileStream.Lock` / `Unlock` を RAII ガードとして安全化した `dotrs` 独自拡張）
* **必要な Cargo Feature：** `fs`

```rust
pub struct FileLockGuard { /* 内部フィールド非公開 */ }
```

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点**
> * **RAII 自動解放（`Drop` 実装）：** .NET の `FileStream.Lock` / `Unlock` は解放忘れや例外中断によるロックリークの危険がありますが、`FileLockGuard` は `Drop` 時に自動で `unlock` を実行します。また内部で `Arc<RawFile>` への参照を保持するため、ガードが破棄される前に元の `File` ハンドルが先閉鎖される問題を防ぎます。
> * **明示的解放によるエラー検知：** `Drop` 時はパニックを避けるためロック解放エラーを無視しますが、OS からの解放エラーを確実に検知したい場合は [`unlock`](#unlock) を明示的に呼び出して `IoResult<()>` を受け取ることができます。
> * **ファイル全体に対するロック：** `FileLockGuard` はオフセット・長さ指定の部分ロックではなく、ファイル全体に対する排他ロックまたは共有ロックを表現します。

## トレイト実装

* **`impl Drop for FileLockGuard`**
  * まだ [`unlock`](#unlock) により明示解放されていない場合、自動的に OS のロック解放を実行します（解放時のエラーは無視されます）。

## メソッド一覧

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `unlock` | `FileStream.Unlock` | [`IoResult<()>`](./IoError.md) | ガードを消費し、保持しているファイルロックを明示的に解放します | [例](../../../examples/System.IO/types/FileLockGuard.md#unlock) |

## メソッド詳細

### unlock
[コード例を見る](../../../examples/System.IO/types/FileLockGuard.md#unlock)

```rust
pub fn unlock(mut self) -> IoResult<()>
```

`FileLockGuard` の所有権を消費し、保持しているファイルロックを OS に対して即座に解放します。内部フラグを解放済みに更新するため、この後の `Drop` による二重解放は発生しません。

* **引数：** なし
* **戻り値：** 解放に成功した場合は `Ok(())`
* **エラー条件：** OS のロック解放呼び出しが失敗した場合は [`IoError`](./IoError.md) を返します
