---
title: <g>
slug: Web/SVG/Reference/Element/g
l10n:
  sourceCommit: 22e5d6f90b94be456957fd055503e6014d173cc5
---

**`<g>`** は [SVG](/ja/docs/Web/SVG) の要素で、他の SVG 要素をグループ化するために用いられるコンテナーです。

`<g>` 要素に適用された座標変換は、そのすべての子要素に対して実行されます。また、そのプレゼンテーション属性の多くは子要素に継承されます。加えて、多数のオブジェクトをグループ化しておくと、後で {{SVGElement("use")}} 要素で参照することができます。

## 使用コンテキスト

{{svginfo}}

## 属性

### グローバル属性

- [コア属性](/ja/docs/Web/SVG/Reference/Attribute#core_attributes)
- [イベント属性](/ja/docs/Web/SVG/Reference/Attribute#event_attributes)

### ARIA 属性

- [ARIA 属性](/ja/docs/Web/SVG/Reference/Attribute#aria_attributes)

### 特有の属性

- [プレゼンテーション属性](/ja/docs/Web/SVG/Reference/Attribute#presentation_attributes)

要素に適用された[プレゼンテーション属性](/ja/docs/Web/SVG/Reference/Attribute#presentation_attributes)の多くは、その子要素に継承されます。
ただし、[幾何プロパティ](/ja/docs/Web/SVG/Reference/Attribute#geometry_properties)は、指定された要素でのみプレゼンテーション属性として有効であり、`<g>` 要素には効果がなく、その子要素にも渡されません。

継承されない属性には次のものがあります。

- {{SVGAttr("cx")}}、{{SVGAttr("cy")}}、{{SVGAttr("r")}}: {{SVGElement("circle")}}、{{SVGElement("ellipse")}}
- {{SVGAttr("rx")}}、{{SVGAttr("ry")}}: {{SVGElement("ellipse")}}、{{SVGElement("rect")}}
- {{SVGAttr("d")}}: {{SVGElement("path")}}
- {{SVGAttr("x")}}、{{SVGAttr("y")}}、{{SVGAttr("width")}}、{{SVGAttr("height")}}: {{SVGElement("foreignObject")}}、{{SVGElement("image")}}、{{SVGElement("rect")}}、{{SVGElement("svg")}}、{{SVGElement("symbol")}}、{{SVGElement("use")}}

プレゼンテーション属性でない属性は、`<g>` に有効な属性（{{SVGAttr("id")}} や {{SVGAttr("class")}} など）であっても、継承されません。

## DOM インターフェイス

この要素は {{domxref("SVGGElement")}} インターフェイスを実装しています。

## 例

```css hidden
html,
body,
svg {
  height: 100%;
}
```

```html
<svg viewBox="0 0 100 100" xmlns="http://www.w3.org/2000/svg">
  <!-- プレゼンテーション属性を継承するために g を使う -->
  <g fill="white" stroke="green" stroke-width="5">
    <circle cx="40" cy="40" r="25" />
    <circle cx="60" cy="60" r="25" />
  </g>
</svg>
```

{{EmbedLiveSample('Example', 100, '100%')}}

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}
