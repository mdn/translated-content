---
title: "HTMLImageElement: align プロパティ"
short-title: align
slug: Web/API/HTMLImageElement/align
l10n:
  sourceCommit: ca6052779ddca9f6d99665f12c39aa2d85d85733
---

{{APIRef("HTML DOM")}}

**`align`** は {{domxref("HTMLImageElement")}} インターフェイスの非推奨プロパティで、コンテナーに対して画像をどのように配置するかを示す文字列です。これは `<img>` 要素の [`align`](/ja/docs/Web/HTML/Reference/Elements/img#align) コンテンツ属性を反映します。

代わりに CSS プロパティ {{cssxref("vertical-align")}} を使用する必要があり、その名前にもかかわらず実際に画像に対しても機能します。また、 {{cssxref("float")}} プロパティを使って、画像を左または右マージンに浮動させることができます。

## 値

文字列で、値は `top`、`middle`、`bottom`、`left`、`right` のいずれかです。それぞれの意味については、HTML の [`<img>`](/ja/docs/Web/HTML/Reference/Elements/img#align) リファレンスを参照してください。

## 例

### align 属性の設定

```js example-bad
const img = new Image();
img.src = "example.png";
img.align = "top";
```

非推奨の `align` プロパティを使用する代わりに、CSS の `vertical-align` プロパティを設定することを検討してください。

```js example-good
const img = new Image();
img.src = "example.png";
img.style.verticalAlign = "top";
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}
