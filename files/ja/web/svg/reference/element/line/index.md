---
title: <line>
slug: Web/SVG/Reference/Element/line
l10n:
  sourceCommit: 22e5d6f90b94be456957fd055503e6014d173cc5
---

**`<line>`** は [SVG](/ja/docs/Web/SVG) の要素で、2 つの点をつなぐ直線を作成するために使用する SVG の基本図形です。

## 使用コンテキスト

{{svginfo}}

## 属性

### グローバル属性

- [コア属性](/ja/docs/Web/SVG/Reference/Attribute#core_attributes)
- [イベント属性](/ja/docs/Web/SVG/Reference/Attribute#event_attributes)

### ARIA 属性

- [ARIA 属性](/ja/docs/Web/SVG/Reference/Attribute#aria_attributes)

### 特有の属性

- {{SVGAttr('x1')}}
  - : 線の始点の X 座標を定義します。
    _値の型_: [**\<length>**](/ja/docs/Web/SVG/Guides/Content_type#length) | [**\<percentage>**](/ja/docs/Web/SVG/Guides/Content_type#percentage) | [**\<number>**](/ja/docs/Web/SVG/Guides/Content_type#number); _デフォルト値_: `0`; _アニメーション_: **可**
- {{SVGAttr('x2')}}
  - : 線の終点の X 座標を定義します。
    _値の型_: [**\<length>**](/ja/docs/Web/SVG/Guides/Content_type#length) | [**\<percentage>**](/ja/docs/Web/SVG/Guides/Content_type#percentage) | [**\<number>**](/ja/docs/Web/SVG/Guides/Content_type#number); _デフォルト値_: `0`; _アニメーション_: **可**
- {{SVGAttr('y1')}}
  - : 線の始点の Y 座標を定義します。
    _値の型_: [**\<length>**](/ja/docs/Web/SVG/Guides/Content_type#length) | [**\<percentage>**](/ja/docs/Web/SVG/Guides/Content_type#percentage) | [**\<number>**](/ja/docs/Web/SVG/Guides/Content_type#number); _デフォルト値_: `0`; _アニメーション_: **可**
- {{SVGAttr('y2')}}
  - : 線の終点の Y 座標を定義します。
    _値の型_: [**\<length>**](/ja/docs/Web/SVG/Guides/Content_type#length) | [**\<percentage>**](/ja/docs/Web/SVG/Guides/Content_type#percentage) | [**\<number>**](/ja/docs/Web/SVG/Guides/Content_type#number); _デフォルト値_: `0`; _アニメーション_: **可**
- {{SVGAttr("pathLength")}}
  - : パス全体の長さをユーザーの単位で定義します。
    _値の型_: [**\<number>**](/ja/docs/Web/SVG/Guides/Content_type#number); _デフォルト値_: なし; _アニメーション_: **可**

## DOM インターフェイス

この要素は {{domxref("SVGLineElement")}} インターフェイスを実装しています。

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
  <line x1="0" y1="80" x2="100" y2="20" stroke="black" />

  <!-- 線の色を指定しなかった場合、線は表示されません -->
</svg>
```

{{EmbedLiveSample('Example', 100, 100)}}

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- その他の SVG 基本図形: {{ SVGElement('circle') }}, {{ SVGElement('ellipse') }}, {{ SVGElement('polygon') }}, **{{ SVGElement('polyline') }}**, {{ SVGElement('rect') }}
