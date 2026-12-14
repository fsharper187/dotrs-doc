[仕様トップ](../index.md) > [System.Security.Cryptography](./index.md) > RandomNumberGenerator ｜ [このクラスのコード例一覧へ](../../examples/System.Security.Cryptography/RandomNumberGenerator.md)

# RandomNumberGenerator

OS の暗号論的擬似乱数生成器（CSPRNG）への安全なラッパーです。暗号鍵・ナンス・ソルト・セッショントークン等の生成に使用します。

OS からの乱数取得に失敗した場合、現在時刻やカウンタ等への安全でないフォールバックは一切行わず、出力バッファをゼロクリアしたうえで必ず [`CryptoError`](./types/CryptoError.md) を返します。

* **名前空間：** `dotrs::System::Security::Cryptography`（`dotrs::prelude::RandomNumberGenerator` でも再公開）
* **対応する .NET 11 型：** `System.Security.Cryptography.RandomNumberGenerator`
* **必要な Cargo Feature：** `crypto`

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点**
> * **静的メソッド専用のユニット構造体：** .NET 11 の `RandomNumberGenerator` はインスタンス生成用ファクトリメソッド `Create()` や派生可能な抽象クラス設計を持ちますが、`dotrs` ではインスタンス化不要の静的メソッド専用ユニット構造体（`pub struct RandomNumberGenerator;`）として提供されます。
> * **例外ではなく `CryptoResult<T>` を返却：** OS CSPRNG の呼び出し失敗時や不正なパラメータ指定時に `CryptographicException` / `ArgumentOutOfRangeException` を送出せず、`CryptoResult<T>`（`Result<T, CryptoError>`）を返します。失敗時はバッファを `zeroize_bytes` でゼロ消去してから `CryptoErrorKind::RandomGenerationFailed` を返します。
> * **固定長配列生成 `get_array<const N: usize>()` を提供：** ヒープ確保（`Vec<u8>`）を行わずにスタック上の `[u8; N]` へ直接乱数を生成できる `get_array` メソッドを備えています。鍵（32 バイト）やナンス（12 バイト）の生成に適しています。
> * **範囲指定乱数 `get_u32_below(upper_bound)`：** .NET の `RandomNumberGenerator.GetInt32(int toExclusive)` に相当する関数として、棄却サンプリングによってモジュロバイアスを排除した `u32` 一様乱数生成 `get_u32_below` を提供します（最小値指定版や `i32` 版はありません）。
> * **非暗号用途の疑似乱数との区別：** ゲームやシミュレーション等の非暗号用途で再現性が必要な場合は、CSPRNG ではなく [`System::Random`](../System/Random.md) を使用してください。

## メソッド一覧

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `fill_bytes` | `RandomNumberGenerator.Fill(Span<byte>)` | `CryptoResult<()>` | OS の CSPRNG で指定スライスを埋めます | [例](../../examples/System.Security.Cryptography/RandomNumberGenerator.md#fill_bytes) |
| `get_bytes` | `RandomNumberGenerator.GetBytes(int)` | `CryptoResult<Vec<u8>>` | 指定バイト長の暗号論的乱数ベクタを生成します | [例](../../examples/System.Security.Cryptography/RandomNumberGenerator.md#get_bytes) |
| `get_array` | 独自拡張（`GetBytes` 固定長配列版） | `CryptoResult<[u8; N]>` | ヒープ確保なしで固定長 `N` バイトの乱数配列を生成します | [例](../../examples/System.Security.Cryptography/RandomNumberGenerator.md#get_array) |
| `get_u32_below` | `RandomNumberGenerator.GetInt32(int)` 相当 | `CryptoResult<u32>` | `[0, upper_bound)` の範囲でバイアスのない `u32` 乱数を生成します | [例](../../examples/System.Security.Cryptography/RandomNumberGenerator.md#get_u32_below) |

## メソッド詳細

### fill_bytes
[コード例を見る](../../examples/System.Security.Cryptography/RandomNumberGenerator.md#fill_bytes)

```rust
pub fn fill_bytes(dest: &mut [u8]) -> CryptoResult<()>
```

OS の暗号論的乱数生成器（`dotrs_pal::fill_random_bytes`）を呼び出し、可変バイトスライス `dest` の全要素を暗号論的乱数で上書きします。

* **引数：**
  * `dest: &mut [u8]` — 乱数を書き込む出力先スライス
* **戻り値：** 乱数生成に成功した場合は `Ok(())`
* **エラー条件：** OS からの乱数取得に失敗した場合、安全でないフォールバックを行わずに `dest` を `zeroize_bytes` でゼロクリアし、`Err(CryptoError)`（`CryptoErrorKind::RandomGenerationFailed`）を返します
* **境界挙動：** `dest.is_empty()` が `true`（長さ `0`）の場合は OS 呼び出しを行わず即座に `Ok(())` を返します

### get_bytes
[コード例を見る](../../examples/System.Security.Cryptography/RandomNumberGenerator.md#get_bytes)

```rust
pub fn get_bytes(len: usize) -> CryptoResult<Vec<u8>>
```

指定されたバイト長 `len` の `Vec<u8>` を確保し、内部で `RandomNumberGenerator::fill_bytes` を呼び出して暗号論的乱数を生成して返します。

* **引数：**
  * `len: usize` — 生成する乱数のバイト長
* **戻り値：** 暗号論的乱数で満たされた長さ `len` の `Vec<u8>`（`CryptoResult<Vec<u8>>`）
* **エラー条件：** OS からの乱数取得に失敗した場合は `CryptoErrorKind::RandomGenerationFailed` を返します
* **境界挙動：** `len == 0` の場合は空の `Vec::new()` と同等のベクタを `Ok` で返します

### get_array
[コード例を見る](../../examples/System.Security.Cryptography/RandomNumberGenerator.md#get_array)

```rust
pub fn get_array<const N: usize>() -> CryptoResult<[u8; N]>
```

ヒープメモリ確保を行わず、コンパイル時定数長 `N` バイトの固定長配列 `[u8; N]` を暗号論的乱数で満たして返します。暗号鍵やナンスなどの固定長シークレット生成に適しています。

* **型パラメータ：**
  * `const N: usize` — 生成する配列のバイト長
* **引数：** なし
* **戻り値：** 暗号論的乱数で満たされた `[u8; N]`（`CryptoResult<[u8; N]>`）
* **エラー条件：** OS からの乱数取得に失敗した場合は `CryptoErrorKind::RandomGenerationFailed` を返します
* **境界挙動：** `N == 0` の場合は OS 呼び出しを行わず `Ok([])` を返します

### get_u32_below
[コード例を見る](../../examples/System.Security.Cryptography/RandomNumberGenerator.md#get_u32_below)

```rust
pub fn get_u32_below(upper_bound: u32) -> CryptoResult<u32>
```

`0` 以上 `upper_bound` 未満（半開区間 `[0, upper_bound)`）の範囲で、モジュロバイアスを完全に排除した暗号論的 `u32` 一様乱数を生成します。内部では `get_array::<4>()` で取得した 32 bit 値を棄却サンプリング（`u32::MAX - (u32::MAX % upper_bound)` 未満のみを採用）し、使用した一時バイト配列は直ちにゼロ消去します。

* **引数：**
  * `upper_bound: u32` — 乱数の上限値（この値自体は戻り値に含まれません）
* **戻り値：** `0 <= value < upper_bound` を満たす `u32` 乱数（`CryptoResult<u32>`）
* **エラー条件：**
  * `upper_bound == 0` の場合は `CryptoErrorKind::InvalidParameter` を返します
  * OS からの乱数取得に失敗した場合は `CryptoErrorKind::RandomGenerationFailed` を返します
* **境界挙動：** `upper_bound == 1` の場合は OS 呼び出しを行わず即座に `Ok(0)` を返します。`upper_bound == u32::MAX` の場合は `0..u32::MAX` の範囲で有効に動作します
