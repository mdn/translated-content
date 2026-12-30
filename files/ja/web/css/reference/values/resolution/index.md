---
title: "`<resolution>` データ型"
short-title: <resolution>
slug: Web/CSS/Reference/Values/resolution
l10n:
  sourceCommit: c88e03530319b73272fd4f9a9f6ebe878f026004
---

**`<resolution>`** は [CSS](/ja/docs/Web/CSS) の [データ型](/ja/docs/Web/CSS/Reference/Values/Data_types) で、[解像度](/ja/docs/Web/CSS/Reference/At-rules/@media/resolution)を[メディアクエリー](/ja/docs/Web/CSS/Guides/Media_queries)で記述するのに使われ、出力機器のピクセル密度である解像度を表します。

画面では、長さは物理的な値ではなく、 _CSS_ のインチ、センチメートル、またはピクセルと関連づけられます。

## 構文

`<resolution>` データ型は、厳密に正の {{cssxref("&lt;number&gt;")}} のすぐ後ろに解像度の単位を続けます。他の CSS の寸法と同じく、単位のリテラルと数字の間に空白はありません。

### 単位

- `dpi`
  - : [1 インチあたりのドット数](https://ja.wikipedia.org/wiki/Dpi)を表します。画面でよく使われるのは 72 または 96 dpi です。印刷物の dpi は通常、これより大きくなります。1 インチは 2.54 cm なので、`1dpi ≈ 0.39dpcm` です。
- `dpcm`
  - : [センチメートルあたりのドット数](https://ja.wikipedia.org/wiki/Dpi)を表します。1 インチは 2.54 cm なので、`1dpcm ≈ 2.54dpi` です。
- `dppx`
  - : ピクセル ([`px`](/ja/docs/Web/CSS/Reference/Values/length#px)) あたりのドット数を表します。CSS の `in` と CSS の `px` の比率は 1:96 で固定なので、`1dppx` は `96dpi` と同じです。これは {{cssxref("image-resolution")}} で定義される、CSS の画像の既定の解像度に一致します。
- `x`
  - : `dppx` の別名です。

> [!NOTE]
> 仮に値 `0` に対しすべての単位が同じ解像度を表すとしても、単位を省略してはいけません。言い換えると `0` は無効で、`0dpi`、`0dpcm`、`0dppx` のどれも表しません。

## 例

### メディアクエリーで使用する

```css
@media print and (resolution >= 300dpi) {
  /* … */
}

@media (resolution: 120dpcm) {
  /* … */
}

@media (resolution >= 2dppx) {
  /* … */
}

@media (resolution: 1x) {
  /* … */
}
```

### 有効な解像度

```plain example-good
96dpi
50.82dpcm
3dppx
```

### 無効な解像度

```plain example-bad
72 dpi     数値と単位の間に空白は許可されていません。
ten dpi    数値は数字のみで表す必要があります。
0          単位は必須です。
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- [resolution](/ja/docs/Web/CSS/Reference/At-rules/@media/resolution) メディア特性
- {{cssxref("image-resolution")}} プロパティ
- [メディアクエリーの使用](/ja/docs/Web/CSS/Guides/Media_queries/Using)
