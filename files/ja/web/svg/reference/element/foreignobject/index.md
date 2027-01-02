---
title: <foreignObject>
slug: Web/SVG/Reference/Element/foreignObject
l10n:
  sourceCommit: 22e5d6f90b94be456957fd055503e6014d173cc5
---

**`<foreignObject>`** は [SVG](/ja/docs/Web/SVG) 要素で、異なる XML 名前空間の要素を含みます。ブラウザーのコンテキストでは、ほとんどの場合 (X)HTML です。

## 使用コンテキスト

{{svginfo}}

## 属性

### グローバル属性

- [コア属性](/ja/docs/Web/SVG/Reference/Attribute#core_attributes)
- [イベント属性](/ja/docs/Web/SVG/Reference/Attribute#event_attributes)

### ARIA 属性

- [ARIA 属性](/ja/docs/Web/SVG/Reference/Attribute#aria_attributes)

### 特有の属性

- {{SVGAttr("height")}}
  - : `foreignObject` の高さです。
    _値の型_: [**\<length>**](/ja/docs/Web/SVG/Guides/Content_type#length) | [**\<percentage>**](/ja/docs/Web/SVG/Guides/Content_type#percentage); _デフォルト値_: `auto`; _アニメーション_: **可**
- {{SVGAttr("width")}}
  - : `foreignObject` の幅です。
    _値の型_: [**\<length>**](/ja/docs/Web/SVG/Guides/Content_type#length) | [**\<percentage>**](/ja/docs/Web/SVG/Guides/Content_type#percentage); _デフォルト値_: `auto`; _アニメーション_: **可**
- {{SVGAttr("x")}}
  - : `foreignObject` の x 座標です。
    _値の型_: [**\<length>**](/ja/docs/Web/SVG/Guides/Content_type#length) | [**\<percentage>**](/ja/docs/Web/SVG/Guides/Content_type#percentage); _デフォルト値_: `0`; _アニメーション_: **可**
- {{SVGAttr("y")}}
  - : `foreignObject` の y 座標です。
    _値の型_: [**\<length>**](/ja/docs/Web/SVG/Guides/Content_type#length) | [**\<percentage>**](/ja/docs/Web/SVG/Guides/Content_type#percentage); _デフォルト値_: `0`; _アニメーション_: **可**

> [!NOTE]
> SVG2 以降、`x`, `y`, `width`, `height` は幾何プロパティであり、これらの属性は要素の CSS プロパティとして使用することもできます。

## DOM インターフェイス

この要素は {{domxref("SVGForeignObjectElement")}} インターフェイスを実装しています。

## 例

```css hidden
html,
body,
svg {
  height: 100%;
}
```

```html
<svg viewBox="0 0 200 200" xmlns="http://www.w3.org/2000/svg">
  <style>
    div {
      color: white;
      font: 18px serif;
      height: 100%;
      overflow: auto;
    }
  </style>

  <polygon points="5,5 195,10 185,185 10,195" />

  <!-- よくある用途: HTML テキストを SVG へ埋め込む -->
  <foreignObject x="20" y="20" width="160" height="160">
    <!--
      HTML 文書に埋め込まれた SVG のコンテキストでは
      XHTML 名前空間は省略できますが、SVG 文書内の
      コンテキストでは必須です。
    -->
    <div xmlns="http://www.w3.org/1999/xhtml">
      Lorem ipsum dolor sit amet, consectetur adipiscing elit. Sed mollis mollis
      mi ut ultricies. Nullam magna ipsum, porta vel dui convallis, rutrum
      imperdiet eros. Aliquam erat volutpat.
    </div>
  </foreignObject>
</svg>
```

{{EmbedLiveSample('Example', 150, '100%')}}

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}
