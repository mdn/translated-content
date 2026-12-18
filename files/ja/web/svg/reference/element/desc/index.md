---
title: <desc>
slug: Web/SVG/Reference/Element/desc
l10n:
  sourceCommit: 22e5d6f90b94be456957fd055503e6014d173cc5
---

**`<desc>`** は [SVG](/ja/docs/Web/SVG) の要素で、SVG の[コンテナー要素](/ja/docs/Web/SVG/Reference/Element#コンテナー要素)または[グラフィック要素](/ja/docs/Web/SVG/Reference/Element#グラフィック要素)のアクセシブルな長文の説明を提供します。

`<desc>` 要素内のテキストはグラフィックの一部としてレンダリングされません。要素が可視テキストで記述できる場合、[`aria-describedby`](/ja/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-describedby) 属性でそのテキストを参照できます。`aria-describedby` を使用する場合、`<desc>` よりも優先されます。

`<desc>` 要素の隠しテキストは、`aria-describedby` の値で複数の ID を使用して、他の要素の可視テキストと連結することもできます。その場合、`<desc>` 要素は参照用の ID を提供しなければなりません。

## 使用コンテキスト

{{svginfo}}

## 属性

この要素には以下のグローバル属性のみが含まれます。

- [コア属性](/ja/docs/Web/SVG/Reference/Attribute#コア属性)
- [イベント属性](/ja/docs/Web/SVG/Reference/Attribute#イベント属性)

## DOM インターフェイス

この要素は {{domxref("SVGDescElement")}} インターフェイスを実装しています。

## 例

```css hidden
html,
body,
svg {
  height: 100%;
}
```

```html
<svg viewBox="0 0 10 10" xmlns="http://www.w3.org/2000/svg">
  <circle cx="5" cy="5" r="4">
    <desc>
      これは円です。この説明は、これをどのように記述できるかを示すためのものですが、このような単純な円を本当に説明する必要があるでしょうか？
    </desc>
  </circle>
</svg>
```

{{EmbedLiveSample('Example', 150, '100%')}}

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- {{SVGElement("title")}}
