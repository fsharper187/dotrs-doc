[仕様トップ](../index.md) > [System](./index.md) > Random ｜ [このクラスのコード例一覧へ](../../examples/System/Random.md)

# Random

Xoshiro256** アルゴリズムによる高速な疑似乱数生成器と、OS 暗号論的乱数（CSPRNG）のユーティリティメソッドを提供する構造体です。シード指定による再現可能な乱数列生成、範囲指定・シャッフル・選択・文字列生成に加え、暗号用途向けの静的 CSPRNG 呼び出しを備えています。

* **名前空間：** `dotrs::System::Random`（`dotrs::prelude::Random` でも再公開）
* **対応する .NET 11 型：** `System.Random`（`fill_secure_bytes` / `create_secure_hex_string` は `System.Security.Cryptography.RandomNumberGenerator` 相当）
* **必要な Cargo Feature：** なし（常時有効）

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点**
> * **暗号用途と疑似乱数の分離：** `Random::new()` は OS CSPRNG から 256 bit シードを取得して初期化しますが、万一 OS 乱数取得に失敗した場合でもパニックせず現在時刻とスタックアドレスを混合したフォールバックシードで安全に初期化します。秘密鍵や認証トークン等の暗号用途には、必ず `Random::fill_secure_bytes`・`Random::create_secure_hex_string`・[`Guid::create`](./Guid.md#create) または `System::Security::Cryptography::RandomNumberGenerator`（`feature = "crypto"`）を使用してください。
> * **境界不正時の Panic-Free 挙動：** `.NET` の `Random.Next(min, max)` は `min > max` で `ArgumentOutOfRangeException` を送出しますが、`dotrs` の `next_i32(min, max_exclusive)` / `next_i64(min, max_exclusive)` は `min >= max_exclusive` でもパニックせず `min` を返します。境界エラーを明示的に検出したい場合は `Option` を返す `try_next_i32` / `try_next_i64` を使用してください。
> * **アルゴリズムと再現性：** `from_seed(seed)` は SplitMix64 で状態を展開したうえで Xoshiro256** を駆動するため、プラットフォーム間で同一シードから同一乱数列を再現できます。

---

## トレイト実装

| トレイト | 振る舞い |
| :--- | :--- |
| `Clone` | 内部状態 `[u64; 4]` を複製して独立した同一シーケンスを生成可能 |
| `core::fmt::Debug` | 内部状態を含むデバッグ表現を出力 |
| `Default` | `Random::new()` を呼び出して初期化 |

---

## メソッド一覧

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `new()` | `new Random()` | `Random` | OS CSPRNG シードで初期化 | [例](../../examples/System/Random.md#new) |
| `from_seed(seed)` | `new Random(int)` | `Random` | 固定シードから再現可能に初期化 | [例](../../examples/System/Random.md#from_seed) |
| `next_u64(&mut self)` | `NextInt64()` 相当 | `u64` | 64 bit 符号なし疑似乱数を生成 | [例](../../examples/System/Random.md#next_u64) |
| `next_u32(&mut self)` | 独自拡張 | `u32` | 32 bit 符号なし疑似乱数を生成 | [例](../../examples/System/Random.md#next_u32) |
| `try_next_i64(&mut self, min, max_exclusive)` | `NextInt64(long, long)` 検証版 | `Option<i64>` | `[min, max_exclusive)` 乱数（不正範囲は `None`） | [例](../../examples/System/Random.md#try_next_i64) |
| `try_next_i32(&mut self, min, max_exclusive)` | `Next(int, int)` 検証版 | `Option<i32>` | `[min, max_exclusive)` 32 bit 乱数（不正範囲は `None`） | [例](../../examples/System/Random.md#try_next_i32) |
| `next_i64(&mut self, min, max_exclusive)` | `NextInt64(long, long)` | `i64` | `[min, max_exclusive)` 乱数（不正範囲は `min`） | [例](../../examples/System/Random.md#next_i64) |
| `next_i32(&mut self, min, max_exclusive)` | `Next(int, int)` | `i32` | `[min, max_exclusive)` 32 bit 乱数（不正範囲は `min`） | [例](../../examples/System/Random.md#next_i32) |
| `next_f64(&mut self)` | `NextDouble()` | `f64` | `[0.0, 1.0)` の浮動小数点乱数を生成 | [例](../../examples/System/Random.md#next_f64) |
| `fill_bytes(&mut self, dest)` | `NextBytes(Span<byte>)` | `()` | 疑似乱数でバイトスライスを埋める | [例](../../examples/System/Random.md#fill_bytes) |
| `fill_secure_bytes(dest)` | `RandomNumberGenerator.Fill` | `bool` | OS 暗号論的乱数でバイトスライスを埋める | [例](../../examples/System/Random.md#fill_secure_bytes) |
| `shuffle(&mut self, slice)` | `Random.Shuffle<T>` | `()` | スライス要素をインプレースシャッフル | [例](../../examples/System/Random.md#shuffle) |
| `choose(&mut self, slice)` | `Random.GetItems` 単一選択版 | `Option<&T>` | スライスから 1 要素を等確率で参照取得 | [例](../../examples/System/Random.md#choose) |
| `choose_mut(&mut self, slice)` | 独自拡張 | `Option<&mut T>` | スライスから 1 要素を等確率で可変取得 | [例](../../examples/System/Random.md#choose_mut) |
| `get_hex_string(&mut self, char_len, lowercase)` | `Random.GetHexString` | `String` | 指定文字数の 16 進文字列を生成 | [例](../../examples/System/Random.md#get_hex_string) |
| `create_secure_hex_string(char_len, lowercase)` | `RandomNumberGenerator.GetHexString` | [`IoResult`](../System.IO/types/IoError.md)`<String>` | OS 暗号論的乱数で 16 進文字列を生成 | [例](../../examples/System/Random.md#create_secure_hex_string) |
| `get_string(&mut self, choices, length)` | `Random.GetString` | `Option<String>` | 指定文字集合から指定長文字列を生成 | [例](../../examples/System/Random.md#get_string) |

---

## メソッド詳細

### new

[コード例を見る](../../examples/System/Random.md#new)

```rust
pub fn new() -> Self
```

OS の暗号論的乱数から 32 バイトを読み取って Xoshiro256** の初期状態を設定した `Random` を生成します。状態が全ゼロになった場合は `[1, 0, 0, 0]` に補正します。

* **引数：** なし
* **戻り値：** 初期化された `Random`
* **境界挙動：** OS 乱数取得に失敗した場合でもパニックせず、モノトニック時刻・UTC 時刻・スタックアドレスの混合値を用いて `from_seed` でフォールバック初期化します。

### from_seed

[コード例を見る](../../examples/System/Random.md#from_seed)

```rust
pub fn from_seed(seed: u64) -> Self
```

64 bit シードを SplitMix64 により 256 bit 状態へ展開して `Random` を生成します。テストやシミュレーションの再現性確保に使用します。

* **引数：**
  * `seed: u64` — 64 bit 初期シード値
* **戻り値：** 初期化された `Random`
* **境界挙動：** 展開後の状態が全ゼロになった場合は `[1, 0, 0, 0]` に自動補正されます。

### next_u64

[コード例を見る](../../examples/System/Random.md#next_u64)

```rust
pub fn next_u64(&mut self) -> u64
```

Xoshiro256** により `[0, u64::MAX]` の範囲の一様な 64 bit 符号なし疑似乱数を 1 つ生成して内部状態を進めます。

* **引数：** `&mut self`
* **戻り値：** 生成された `u64` 値
* **境界挙動：** すべての 64 bit パターンをとり得ます。

### next_u32

[コード例を見る](../../examples/System/Random.md#next_u32)

```rust
pub fn next_u32(&mut self) -> u32
```

`next_u64()` の上位 32 bit を抽出して 32 bit 符号なし疑似乱数を返します。

* **引数：** `&mut self`
* **戻り値：** 生成された `u32` 値
* **境界挙動：** パニックを発生させません。

### try_next_i64

[コード例を見る](../../examples/System/Random.md#try_next_i64)

```rust
pub fn try_next_i64(&mut self, min: i64, max_exclusive: i64) -> Option<i64>
```

`min <= value < max_exclusive` の半開区間から、剰余バイアスを除去した（リジェクションサンプリングによる）一様な 64 bit 符号付き整数乱数を生成します。

* **引数：**
  * `min: i64` — 最小値（範囲に含む）
  * `max_exclusive: i64` — 最大値（範囲に含まない）
* **戻り値：** 有効範囲なら `Some(i64)`、`min >= max_exclusive` なら `None`
* **境界挙動：** 差分計算は `i128` 上で行われるため `i64::MIN`〜`i64::MAX` にまたがる広い範囲でもオーバーフローしません。範囲幅が 0 に丸まる場合も安全に `None` を返します。

### try_next_i32

[コード例を見る](../../examples/System/Random.md#try_next_i32)

```rust
pub fn try_next_i32(&mut self, min: i32, max_exclusive: i32) -> Option<i32>
```

`min <= value < max_exclusive` の半開区間から、偏りのない 32 bit 符号付き整数乱数を生成します。

* **引数：**
  * `min: i32` — 最小値（範囲に含む）
  * `max_exclusive: i32` — 最大値（範囲に含まない）
* **戻り値：** 有効範囲なら `Some(i32)`、`min >= max_exclusive` なら `None`
* **境界挙動：** `min >= max_exclusive` を指定してもパニックせず `None` を返します。

### next_i64

[コード例を見る](../../examples/System/Random.md#next_i64)

```rust
pub fn next_i64(&mut self, min: i64, max_exclusive: i64) -> i64
```

`[min, max_exclusive)` の範囲で偏りのない 64 bit 符号付き整数乱数を生成します。

* **引数：**
  * `min: i64` — 最小値（範囲に含む）
  * `max_exclusive: i64` — 最大値（範囲に含まない）
* **戻り値：** 範囲内の `i64` 値
* **境界挙動：** `min >= max_exclusive` の場合はパニックせず `min` を返します。不正範囲を検知したい場合は `try_next_i64` を使用してください。

### next_i32

[コード例を見る](../../examples/System/Random.md#next_i32)

```rust
pub fn next_i32(&mut self, min: i32, max_exclusive: i32) -> i32
```

`[min, max_exclusive)` の範囲で偏りのない 32 bit 符号付き整数乱数を生成します。

* **引数：**
  * `min: i32` — 最小値（範囲に含む）
  * `max_exclusive: i32` — 最大値（範囲に含まない）
* **戻り値：** 範囲内の `i32` 値
* **境界挙動：** `min >= max_exclusive` の場合はパニックせず `min` を返します。不正範囲を検知したい場合は `try_next_i32` を使用してください。

### next_f64

[コード例を見る](../../examples/System/Random.md#next_f64)

```rust
pub fn next_f64(&mut self) -> f64
```

`0.0 <= value < 1.0` の範囲の一様な倍精度浮動小数点乱数（53 bit 仮数部精度）を返します。

* **引数：** `&mut self`
* **戻り値：** `[0.0, 1.0)` の `f64` 値
* **境界挙動：** 戻り値が `1.0` に到達することはありません。

### fill_bytes

[コード例を見る](../../examples/System/Random.md#fill_bytes)

```rust
pub fn fill_bytes(&mut self, dest: &mut [u8])
```

疑似乱数（`next_u64()` のリトルエンディアンバイト表現）で `dest` スライスの全バイトを埋めます。

* **引数：**
  * `dest: &mut [u8]` — 乱数を書き込むバッファ
* **戻り値：** なし
* **境界挙動：** 空スライスを渡した場合は何も書き込まずそのまま返ります。

### fill_secure_bytes

[コード例を見る](../../examples/System/Random.md#fill_secure_bytes)

```rust
pub fn fill_secure_bytes(dest: &mut [u8]) -> bool
```

インスタンスを必要としない関連関数です。OS の暗号論的乱数生成器を直接呼び出して `dest` スライス全体を埋めます。セッション鍵・ノンス・トークン生成などのセキュリティ用途に使用します。

* **引数：**
  * `dest: &mut [u8]` — 暗号論的乱数を書き込むバッファ
* **戻り値：** 成功時は `true`、OS 乱数取得に失敗した場合は `false`
* **境界挙動：** 失敗時もパニックせず `false` を返します（呼び出し元で必ず戻り値を検査してください）。

### shuffle

[コード例を見る](../../examples/System/Random.md#shuffle)

```rust
pub fn shuffle<T>(&mut self, slice: &mut [T])
```

Fisher-Yates アルゴリズムにより `slice` の要素をインプレース（追加メモリ割り当てなし）で無作為に並べ替えます。

* **引数：**
  * `slice: &mut [T]` — 並べ替え対象の可変スライス
* **戻り値：** なし
* **境界挙動：** 要素数 `0` または `1` のスライスを渡してもパニックせずそのまま返ります。

### choose

[コード例を見る](../../examples/System/Random.md#choose)

```rust
pub fn choose<'a, T>(&mut self, slice: &'a [T]) -> Option<&'a T>
```

スライスから 1 要素を等確率で選択し、その不変参照を返します。

* **引数：**
  * `slice: &'a [T]` — 選択元スライス
* **戻り値：** 選択された要素への `Some(&'a T)`。`slice` が空の場合は `None`
* **境界挙動：** 空スライスでパニックせず `None` を返します。

### choose_mut

[コード例を見る](../../examples/System/Random.md#choose_mut)

```rust
pub fn choose_mut<'a, T>(&mut self, slice: &'a mut [T]) -> Option<&'a mut T>
```

スライスから 1 要素を等確率で選択し、その可変参照を返します。

* **引数：**
  * `slice: &'a mut [T]` — 選択元の可変スライス
* **戻り値：** 選択された要素への `Some(&'a mut T)`。`slice` が空の場合は `None`
* **境界挙動：** 空スライスでパニックせず `None` を返します。

### get_hex_string

[コード例を見る](../../examples/System/Random.md#get_hex_string)

```rust
pub fn get_hex_string(&mut self, char_len: usize, lowercase: bool) -> String
```

疑似乱数を使用して、指定された文字数 `char_len` の 16 進文字列を生成します。

* **引数：**
  * `char_len: usize` — 生成する 16 進文字数
  * `lowercase: bool` — `true` で小文字（`0-9a-f`）、`false` で大文字（`0-9A-F`）
* **戻り値：** `char_len` 文字の 16 進 `String`
* **境界挙動：** `char_len == 0` なら空文字列、奇数文字数（例：`15`）の場合は末尾バイトの上位ニブルのみを使用して正確に指定長を返します。

### create_secure_hex_string

[コード例を見る](../../examples/System/Random.md#create_secure_hex_string)

```rust
pub fn create_secure_hex_string(
    char_len: usize,
    lowercase: bool,
) -> crate::io::IoResult<String>
```

インスタンス不要の関連関数です。OS の暗号論的乱数生成器を用いて、指定文字数 `char_len` の 16 進文字列を生成します。API キーやワンタイムトークン等の生成に適しています。

* **引数：**
  * `char_len: usize` — 生成する 16 進文字数
  * `lowercase: bool` — `true` で小文字、`false` で大文字
* **戻り値：** 生成された `String` を含む [`IoResult`](../System.IO/types/IoError.md)`<String>`
* **エラー条件 / 境界挙動：** `char_len == 0` の場合は OS 乱数を呼ばず `Ok(String::new())` を返します。`char_len > 0` で OS 乱数生成に失敗した場合は `IoErrorKind::Other` を返します。

### get_string

[コード例を見る](../../examples/System/Random.md#get_string)

```rust
pub fn get_string(&mut self, choices: &[char], length: usize) -> Option<String>
```

指定された文字スライス `choices` から重複を許して等確率に文字を選び、`length` 文字の文字列を生成します。

* **引数：**
  * `choices: &[char]` — 候補文字のスライス（マルチバイト Unicode 文字も指定可）
  * `length: usize` — 生成する文字数（バイト数ではなく `char` 単位の個数）
* **戻り値：** 生成された文字列の `Some(String)`。ただし `choices` が空かつ `length > 0` の場合は `None`
* **境界挙動：** `length == 0` の場合は `choices` が空であっても `Some(String::new())` を返します。`choices` に同じ文字を複数回含めた場合は、その出現頻度に応じた重み付きで選択されます。
