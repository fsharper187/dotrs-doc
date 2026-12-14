[仕様トップ](../../index.md) > [System](../index.md) > KeyCode ｜ [この型のコード例一覧へ](../../../examples/System/types/KeyCode.md)

# KeyCode

キーボード入力の論理キー種別を表す列挙型です。[`KeyEvent`](./KeyEvent.md) の `code` フィールドに格納されます。

* **名前空間：** `dotrs::System::KeyCode`
* **対応する .NET 11 型：** `System.ConsoleKey`
* **必要な Cargo Feature：** なし（常時有効）

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点**
> * **文字・特殊キー・ファンクションキーの網羅的分類：** `.NET` の `ConsoleKey` は Windows 仮想キーコード準拠の多数の列挙定数を持ちますが、`dotrs` ではターミナルアプリケーションで標準的に扱う文字（`Char(char)`、Unicode マルチバイト文字対応）・編集/ナビゲーションキー・ファンクションキー（`F(u8)`）を Rust の `enum` で簡潔に表現しています。
> * **Shift+Tab の識別：** 端末の `\x1b[Z` または Windows コンソールでの Shift+Tab 入力は `KeyCode::BackTab`（`KeyModifiers::SHIFT` 付き）として区別されます。

---

## バリアント一覧

| バリアント | ペイロード | 説明 |
| :--- | :--- | :--- |
| `Char(char)` | `char` | 印字可能な ASCII / Unicode 文字、または `Ctrl+a..z`・`Ctrl+Space` 等の文字キー |
| `Enter` | なし | Enter / Return キー（`\r`, `\n`） |
| `Escape` | なし | Escape キー（`\x1b`） |
| `Backspace` | なし | Backspace キー（`0x7F`, `0x08`） |
| `Tab` | なし | Tab キー（`\t`） |
| `BackTab` | なし | Shift+Tab（`\x1b[Z` 等） |
| `Delete` | なし | Delete キー（`\x1b[3~` 等） |
| `Insert` | なし | Insert キー（`\x1b[2~` 等） |
| `Home` | なし | Home キー（`\x1b[H`, `\x1bOH`, `\x1b[1~`, `\x1b[7~` 等） |
| `End` | なし | End キー（`\x1b[F`, `\x1bOF`, `\x1b[4~`, `\x1b[8~` 等） |
| `PageUp` | なし | PageUp キー（`\x1b[5~` 等） |
| `PageDown` | なし | PageDown キー（`\x1b[6~` 等） |
| `Up` | なし | 上矢印キー（`\x1b[A`, `\x1bOA` 等） |
| `Down` | なし | 下矢印キー（`\x1b[B`, `\x1bOB` 等） |
| `Left` | なし | 左矢印キー（`\x1b[D`, `\x1bOD` 等） |
| `Right` | なし | 右矢印キー（`\x1b[C`, `\x1bOC` 等） |
| `F(u8)` | `u8` | ファンクションキー（`F(1)`〜`F(12)` 等、番号を `u8` で保持） |

---

## トレイト実装

| トレイト | 振る舞い |
| :--- | :--- |
| `Clone`, `Copy` | 軽量な値コピーとして複製 |
| `PartialEq`, `Eq`, `Hash` | バリアントおよび保持値の一致で比較・ハッシュ化 |
| `core::fmt::Debug` | バリアント名およびペイロード値を出力 |
