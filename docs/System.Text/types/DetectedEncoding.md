[仕様トップ](../../index.md) > [System.Text](../index.md) > DetectedEncoding ｜ [この型のコード例一覧へ](../../../examples/System.Text/types/DetectedEncoding.md)

# DetectedEncoding

[`Encoding::detect_detailed`](../Encoding.md#detect_detailed) が返す文字エンコーディング自動推定の詳細結果構造体です。推定されたエンコーディングに加え、信頼度スコア（`0..=100`）と先頭 BOM の有無を保持します。

* **名前空間：** `dotrs::System::Text`
* **対応する .NET 11 型：** なし（dotrs 独自拡張）
* **必要な Cargo Feature：** `encoding`（既定で有効）
* **導出トレイト：** `Clone`, `Copy`, `Debug`, `PartialEq`, `Eq`

```rust
#[derive(Clone, Copy, Debug, PartialEq, Eq)]
pub struct DetectedEncoding {
    pub encoding: Encoding,
    pub confidence: u8,
    pub has_bom: bool,
}
```

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点**
> * **信頼度スコアと BOM 有無の明示返却：** .NET の `StreamReader` は BOM のみに依存した判別が中心ですが、`dotrs` では 4 段階ヒューリスティックによる推定エンコーディングに加え、判定根拠の強さ（`confidence`）と BOM 検出有無（`has_bom`）を参照して業務ロジックでしきい値判定を行えます。
> * **信頼度の目安：**
>   * `100`：BOM 完全一致（`has_bom == true`、`Utf32Le` / `Utf32Be` / `Utf8Bom` / `Utf16Le` / `Utf16Be`）
>   * `97..=99`：非 ASCII 文字を含む有効な UTF-8
>   * `98`：有効な `ESC` シーケンスを含む `Iso2022Jp`
>   * `95` / `85`：純粋 ASCII（NUL なし `95` / NUL あり `85`）
>   * `92` / `90`：BOM なし UTF-32 / UTF-16（NUL 周期性判定）
>   * `75..=95` / `88`：日本語スコアリング（`ShiftJis` / `EucJp` / NUL なし純日本語 UTF-16）
>   * `50`：空入力（`Encoding::Utf8` として判定）
>   * `40`：いずれの基準にも当てはまらない場合の `Encoding::Latin1` フォールバック

## フィールド一覧

| フィールド | 型 | 説明 |
| :--- | :--- | :--- |
| `encoding` | [`Encoding`](../Encoding.md) | 最も可能性が高いと判定された文字エンコーディング |
| `confidence` | `u8` | 推定信頼度（`0..=100`、値が高いほど確実） |
| `has_bom` | `bool` | 入力先頭から BOM が検出された場合は `true`、それ以外は `false` |
