[仕様トップ](../../index.md) > [System](../index.md) > KeyEvent ｜ [この型のコード例一覧へ](../../../examples/System/types/KeyEvent.md)

# KeyEvent

コンソール端末から読み取られた 1 回のキー押下イベント（論理キー種別 [`KeyCode`](./KeyCode.md) と修飾キーフラグ [`KeyModifiers`](./KeyModifiers.md) の組）を表す構造体です。[`Console::read_key`](../Console.md#read_key)・[`Console::poll_key`](../Console.md#poll_key)・[`Console::try_read_key`](../Console.md#try_read_key) の戻り値として利用されるほか、ANSI / VT エスケープシーケンスのデコーダ `parse_ansi_sequence` を備えています。

* **名前空間：** `dotrs::System::KeyEvent`
* **対応する .NET 11 型：** `System.ConsoleKeyInfo`
* **必要な Cargo Feature：** なし（常時有効）

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点**
> * **論理キーと文字の統合表現：** `.NET` の `ConsoleKeyInfo` は `KeyChar` (`char`) と `Key` (`ConsoleKey`) を別プロパティで保持しますが、`dotrs` では [`KeyCode`](./KeyCode.md) 列挙型に統合しています（文字キーは `KeyCode::Char(char)`、矢印やファンクションキーは専用バリアント）。
> * **プラットフォーム統一の Ctrl+文字 正規化：** `0x01`〜`0x1A`（Ctrl+A〜Ctrl+Z）の入力は Windows・Linux 双方で `KeyCode::Char('a'..='z')` + `KeyModifiers::CONTROL` として統一表現されます（`0x00` は `KeyCode::Char(' ')` + `KeyModifiers::CONTROL`）。
> * **ANSI / VT パーサーの公開：** テストや独自ストリーム処理向けに、`KeyEvent::parse_ansi_sequence(&[u8])` をプラットフォーム非依存の公開関数として提供しています。

---

## フィールド一覧

| フィールド | 型 | 説明 |
| :--- | :--- | :--- |
| `code` | [`KeyCode`](./KeyCode.md) | 押下されたキーの論理種別（文字・制御キー・矢印・`F(u8)` 等） |
| `modifiers` | [`KeyModifiers`](./KeyModifiers.md) | 同時に押下された修飾キー（`Shift` / `Control` / `Alt`）のビットフラグ |

---

## トレイト実装

| トレイト | 振る舞い |
| :--- | :--- |
| `Clone`, `Copy` | 軽量な値コピーとして複製 |
| `PartialEq`, `Eq`, `Hash` | `code` と `modifiers` の完全一致で比較・ハッシュ化 |
| `core::fmt::Debug` | `KeyEvent { code: ..., modifiers: ... }` 形式で出力 |

---

## メソッド一覧

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `new(code, modifiers)` | `new ConsoleKeyInfo(...)` | `KeyEvent` | キー種別と修飾キーから `KeyEvent` を構築 | [例](../../../examples/System/types/KeyEvent.md#new) |
| `parse_ansi_sequence(bytes)` | 独自拡張 | `Option<(KeyEvent, usize)>` | ANSI / VT シーケンスまたは UTF-8 入力から 1 イベントを解析 | [例](../../../examples/System/types/KeyEvent.md#parse_ansi_sequence) |

---

## メソッド詳細

### new

[コード例を見る](../../../examples/System/types/KeyEvent.md#new)

```rust
pub const fn new(code: KeyCode, modifiers: KeyModifiers) -> Self
```

指定された [`KeyCode`](./KeyCode.md) と [`KeyModifiers`](./KeyModifiers.md) から `KeyEvent` を生成します。

* **引数：**
  * `code: KeyCode` — 論理キー種別
  * `modifiers: KeyModifiers` — 修飾キーの組み合わせ
* **戻り値：** 構築された `KeyEvent`
* **境界挙動：** `const` 関数であるためコンパイル時定数やパターン比較用の期待値構築に利用できます。

### parse_ansi_sequence

[コード例を見る](../../../examples/System/types/KeyEvent.md#parse_ansi_sequence)

```rust
pub fn parse_ansi_sequence(bytes: &[u8]) -> Option<(KeyEvent, usize)>
```

ANSI / VT エスケープシーケンス（CSI / SS3 / Linux コンソール形式 / xterm 修飾子パラメータ / Alt プレフィックス）または ASCII 制御文字・UTF-8 マルチバイト文字を含むバイト列の先頭から 1 イベントをデコードし、`(KeyEvent, 消費バイト数)` を返します。

主な対応入力は次のとおりです。

* **単一制御・ASCII 文字：** `\r`/`\n` (`Enter`), `\t` (`Tab`), `0x7F`/`0x08` (`Backspace`), `0x00` (`Char(' ')` + `CONTROL`), `0x01..=0x1A` (`Char('a'..='z')` + `CONTROL`), `0x20..=0x7E` (`Char(c)`)
* **UTF-8 マルチバイト文字：** 先頭バイトからバイト長（2〜4 バイト）を判定し、有効な UTF-8 なら `Char(ch)` とそのバイト数を返却（絵文字 4 バイトを含む）
* **エスケープ関連：** 単独 `\x1b` または `\x1b\x1b`（1 バイト消費の `Escape`）、`\x1b` + 非 CSI/SS3 キー（`ALT` 付与、`\x1b\x03` のような `CONTROL | ALT` も可）、単独 2 バイト `\x1b[`（`Char('[')` + `ALT`）、`\x1bO` + 未知文字（`Char('O')` + `ALT`）
* **CSI / SS3 / Linux コンソール：** 矢印（`\x1b[A..D`, `\x1bOA..D`）、`Home`/`End`/`Insert`/`Delete`/`PageUp`/`PageDown`（`\x1b[H`, `\x1b[F`, `\x1bOH`, `\x1bOF`, `\x1b[1~`..`\x1b[8~`）、`BackTab`（`\x1b[Z`、`SHIFT` 付与）、ファンクションキー `F1`..`F12`（`\x1bOP..S`, `\x1b[[A..E`, `\x1b[11~`..`\x1b[24~`）、xterm 修飾子付きパラメータ（例：`\x1b[1;5C`, `\x1b[15;5~`）

* **引数：**
  * `bytes: &[u8]` — 解析対象の入力バイト列
* **戻り値：** 解析できた場合は `Some((KeyEvent, consumed_len))`、入力不足または不正・未対応シーケンスの場合は `None`
* **境界挙動：** 空スライス `b""`、途中で切れた UTF-8 バイト列（例：`&[0xE3, 0x81]`）、終端文字のない不完全な CSI シーケンス（例：`b"\x1b[1;"`）、範囲外の先頭バイト（`0x80..=0xC1`, `0xF5..=0xFF`）に対してはパニックせず `None` を返します。
