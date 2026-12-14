[サンプル集トップ](../index.md) > [System.Text](./index.md) > EncodingWriter ｜ [仕様リファレンスへ戻る](../../docs/System.Text/EncodingWriter.md)

# EncodingWriter コード例

`EncodingWriter<W>` のコンパイル可能な Panic-Free コード例です（`feature = "encoding"`）。

## new
[仕様を見る](../../docs/System.Text/EncodingWriter.md#new)

```rust
use dotrs::prelude::*;

fn encode_to_cp939() -> IoResult<Vec<u8>> {
    let mut writer = EncodingWriter::new(Vec::new(), Encoding::Cp939);
    writer.write_str("ABC漢字")?;
    writer.finish()
}
```

## new_lossy
[仕様を見る](../../docs/System.Text/EncodingWriter.md#new_lossy)

```rust
use dotrs::prelude::*;

fn encode_lossy_to_sjis() -> IoResult<Vec<u8>> {
    let mut writer = EncodingWriter::new_lossy(Vec::new(), Encoding::ShiftJis);
    writer.write_str("Hello😀日本語")?;
    writer.finish() // "Hello?日本語" の Shift_JIS バイト列
}
```

## with_options
[仕様を見る](../../docs/System.Text/EncodingWriter.md#with_options)

```rust
use dotrs::prelude::*;
use dotrs::System::Text::EncodingOptions;

fn encode_strict_jis_symbols() -> IoResult<Vec<u8>> {
    let options = EncodingOptions::new().with_accept_compat_variants_on_encode(false);
    let mut writer = EncodingWriter::with_options(Vec::new(), Encoding::EucJp, options, false);
    writer.write_str("〜−")?;
    writer.finish()
}
```

## encoding
[仕様を見る](../../docs/System.Text/EncodingWriter.md#encoding)

```rust
use dotrs::prelude::*;

fn inspect_writer_encoding() -> Option<u32> {
    let writer = EncodingWriter::new(Vec::new(), Encoding::Utf16Be);
    writer.encoding().code_page() // Some(1201)
}
```

## write_str
[仕様を見る](../../docs/System.Text/EncodingWriter.md#write_str)

```rust
use dotrs::prelude::*;

fn write_multiple_strings() -> IoResult<Vec<u8>> {
    let mut writer = EncodingWriter::new(Vec::new(), Encoding::Iso2022Jp);
    writer.write_str("あ")?;
    writer.write_str("い")?;
    writer.write_str("う")?;
    // 連続した JIS X 0208 文字は単一の ESC $ B ... ESC ( B にまとまる
    writer.finish()
}
```

## flush_shift_state
[仕様を見る](../../docs/System.Text/EncodingWriter.md#flush_shift_state)

```rust
use dotrs::prelude::*;

fn write_record_separated_ebcdic() -> IoResult<Vec<u8>> {
    let mut writer = EncodingWriter::new(Vec::new(), Encoding::Cp930);
    writer.write_str("漢字")?;
    // レコード境界で明示的に SI (0x0F) を書き出して初期 SBCS 状態へ戻す
    writer.flush_shift_state()?;
    writer.write_str("123")?;
    writer.finish()
}
```

## finish
[仕様を見る](../../docs/System.Text/EncodingWriter.md#finish)

```rust
use dotrs::prelude::*;

fn finish_empty_utf8_bom() -> IoResult<Vec<u8>> {
    let writer = EncodingWriter::new(Vec::new(), Encoding::Utf8Bom);
    // 空のまま finish() しても BOM (EF BB BF) が出力され、下位 flush() も実行される
    writer.finish()
}
```

## write
[仕様を見る](../../docs/System.Text/EncodingWriter.md#write)

```rust
use dotrs::prelude::*;

fn write_split_utf8_bytes() -> IoResult<Vec<u8>> {
    let mut writer = EncodingWriter::new(Vec::new(), Encoding::Utf16Le);
    let src = "😀日本語".as_bytes();
    // 1 バイトずつ書き込んでも内部で UTF-8 文字境界を復元して変換
    for chunk in src.chunks(1) {
        writer.write_all(chunk)?;
    }
    writer.finish()
}
```

## flush
[仕様を見る](../../docs/System.Text/EncodingWriter.md#flush)

```rust
use dotrs::prelude::*;

fn write_and_flush() -> IoResult<Vec<u8>> {
    let mut writer = EncodingWriter::new(Vec::new(), Encoding::Utf8);
    writer.write_str("ログ行\n")?;
    writer.flush()?;
    writer.finish()
}
```
