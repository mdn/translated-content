---
title: "HTMLImageElement: border プロパティ"
short-title: border
slug: Web/API/HTMLImageElement/border
l10n:
  sourceCommit: ca6052779ddca9f6d99665f12c39aa2d85d85733
---

{{APIRef("HTML DOM")}}

**`border`** は、{{domxref("HTMLImageElement")}} インターフェイスの非推奨プロパティで、画像を囲む境界線の太さをピクセル単位で指定します。デフォルト値である `0` は、境界線を描画しないことを示します。これは `<img>` 要素の [`border`](/ja/docs/Web/HTML/Reference/Elements/img#border) コンテンツ属性を反映します。

代わりに、CSS プロパティの {{cssxref("border")}} または個別指定プロパティを使用して、境界線の太さを設定するだけでなく、さまざまなスタイルオプションを適用できます。

## 値

画像を囲む境界線の太さを CSS ピクセル単位で指定した整数値が入った文字列です。`0` または空文字列は、境界線を描画しないことを意味します。`border` のデフォルト値は `0` です。

`null` 値を設定すると、その `null` 値は空文字列 (`""`) に変換されるため、`elt.border = null` は `elt.border = ""` と等価です。

## 例

### border 属性の設定

```js example-bad
const img = new Image();
img.src = "example.png";
img.border = "1";
```

非推奨の `border` プロパティを使用する代わりに、CSS の `border` プロパティを設定することを検討してください。

```js example-good
const img = new Image();
img.src = "example.png";
img.style.border = "1px solid black";
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}
