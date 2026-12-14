[仕様トップ](../../index.md) > [System.Text](../index.md) > FieldPad ｜ [この型のコード例一覧へ](../../../examples/System.Text/types/FieldPad.md)

# FieldPad

[`Encoding::encode_fixed_field`](../Encoding.md#encode_fixed_field) および [`Encoding::encode_fixed_field_lossy`](../Encoding.md#encode_fixed_field_lossy) で固定長フィールドの不足バイトを埋める際に使用するパディング文字種別を指定する列挙型です。ターゲットエンコーディングの表現体系（ASCII 系・EBCDIC 系・UTF-16/32 エンディアン・シフト制御）に応じて適切なバイト列へ自動展開されます。

* **名前空間：** `dotrs::System::Text`
* **対応する .NET 11 型：** なし（dotrs 独自拡張）
* **必要な Cargo Feature：** `encoding`（既定で有効）
* **導出トレイト：** `Clone`, `Copy`, `Debug`, `Default`, `PartialEq`, `Eq`, `Hash`

```rust
#[derive(Clone, Copy, Debug, Default, PartialEq, Eq, Hash)]
pub enum FieldPad {
    #[default]
    Space,
    FullwidthSpace,
    Zero,
    CustomSbcs(u8),
}
```

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点**
> * **エンコーディング対応パディング：** ASCII `0x20` / `0x30` を前提とせず、`Cp930` / `Cp939` では自動的に EBCDIC 空白（`0x40`）や EBCDIC 数字ゼロ（`0xF0`）へ、UTF-16 / UTF-32 では各エンディアンの 2 バイト / 4 バイト単位へと変換して埋めます。
> * **シフト付き全角空白（`FullwidthSpace`）の整合性保護：** `Cp930` / `Cp939` では `SO (0x0E)` + `[0x40, 0x40]` × `N` + `SI (0x0F)`、`Iso2022Jp` では `ESC $ B` + `[0x21, 0x21]` × `N` + `ESC ( B` のようにシフト対を自己完結させてからパディングし、文字単位が収まらない残りバイト端数（UTF-8 で 1〜2 バイト、Shift_JIS/EUC-JP で 1 バイト、EBCDIC で 3 バイト以下、ISO-2022-JP で 7 バイト以下）は半角空白で安全に補完します。

## バリアント一覧

| バリアント | ペイロード | エンコーディング別の展開バイト / 説明 |
| :--- | :--- | :--- |
| `Space`（既定） | なし | 半角空白。ASCII/UTF-8/JIS 系は `0x20`、EBCDIC (`Cp930`/`Cp939`) は `0x40`、UTF-16LE/BE は `[0x20, 0x00]` / `[0x00, 0x20]`、UTF-32LE/BE は 4 バイト表記 |
| `FullwidthSpace` | なし | 全角空白 `U+3000`。UTF-8 は `E3 80 80`、Shift_JIS は `81 40`、EUC-JP は `A1 A1`、EBCDIC は `0E (40 40)+ 0F`、ISO-2022-JP は `ESC $ B (21 21)+ ESC ( B`、UTF-16/32 は `0x3000` 各エンディアン表記（端数は半角空白補完）。`Ascii`/`Latin1` は厳密モードで `UnmappableChar('\u{3000}')` エラー（lossy 時は半角空白） |
| `Zero` | なし | 半角ゼロ `'0'`。ASCII/UTF-8/JIS 系は `0x30`、EBCDIC (`Cp930`/`Cp939`) は `0xF0`、UTF-16/32 は各エンディアン表記 |
| `CustomSbcs` | `u8` | 任意の 1 バイトパディング値。`Utf8`/`Utf8Bom`/`Ascii`/`EucJp` は `<= 0x7F`、`ShiftJis` は `<= 0x7F` または半角カナ `0xA1..=0xDF`、`Iso2022Jp` は `<= 0x7F` かつ `0x0E`/`0x0F`/`0x1B` 以外、EBCDIC は `0x0E`/`0x0F` 以外が有効（不正値指定時は厳密モードで `InvalidConfiguration` エラー、lossy 時は半角空白） |
