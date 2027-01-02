---
title: <ellipse>
slug: Web/SVG/Reference/Element/ellipse
l10n:
  sourceCommit: 22e5d6f90b94be456957fd055503e6014d173cc5
---

**`<ellipse>`** は [SVG](/ja/docs/Web/SVG) の要素で、SVG の基本図形の一つです。中心の座標と x 軸、y 軸それぞれの半径を指定して楕円を作成します。

> [!NOTE]
> 楕円要素では楕円の傾きを指定することはできません（例えば、45 度の角度で傾斜した楕円を描画したい場合）が、{{SVGAttr("transform")}} 属性を使用することで回転させることは可能です。

## 使用コンテキスト

{{svginfo}}

## 属性

### グローバル属性

- [コア属性](/ja/docs/Web/SVG/Reference/Attribute#コア属性)
- [イベント属性](/ja/docs/Web/SVG/Reference/Attribute#イベント属性)

### ARIA 属性

- [ARIA 属性](/ja/docs/Web/SVG/Reference/Attribute#aria_属性)

### 特有の属性

- {{SVGAttr("cx")}}
  - : 楕円の中心の x 座標。
    _値の型_: [**\<length>**](/ja/docs/Web/SVG/Guides/Content_type#length) | [**\<percentage>**](/ja/docs/Web/SVG/Guides/Content_type#percentage); _デフォルト値_: `0`; _アニメーション_: **可**
- {{SVGAttr("cy")}}
  - : 楕円の中心の y 座標。
    _値の型_: [**\<length>**](/ja/docs/Web/SVG/Guides/Content_type#length) | [**\<percentage>**](/ja/docs/Web/SVG/Guides/Content_type#percentage); _デフォルト値_: `0`; _アニメーション_: **可**
- {{SVGAttr("rx")}}
  - : 楕円の x 軸の半径。
    _値の型_: `auto` | [**\<length>**](/ja/docs/Web/SVG/Guides/Content_type#length) | [**\<percentage>**](/ja/docs/Web/SVG/Guides/Content_type#percentage); _デフォルト値_: `auto`; _アニメーション_: **可**
- {{SVGAttr("ry")}}
  - : 楕円の y 軸の半径。
    _値の型_: `auto` | [**\<length>**](/ja/docs/Web/SVG/Guides/Content_type#length) | [**\<percentage>**](/ja/docs/Web/SVG/Guides/Content_type#percentage); _デフォルト値_: `auto`; _アニメーション_: **可**
- {{SVGAttr("pathLength")}}
  - : この属性は、使用単位でのパスの全長を指定します。
    _値の型_: [**\<number>**](/ja/docs/Web/SVG/Guides/Content_type#number) ; _デフォルト値_: _none_; _アニメーション_: **可**

> [!NOTE]
> SVG2 以降、`cx`、`cy`、`rx`、`ry` は幾何プロパティです。これらの属性は、その要素の CSS プロパティとしても使用できます。

## 例

```css hidden
html,
body,
svg {
  height: 100%;
}
```

```html
<svg viewBox="0 0 200 100" xmlns="http://www.w3.org/2000/svg">
  <ellipse cx="100" cy="50" rx="100" ry="50" />
</svg>
```

{{EmbedLiveSample('Example', 100, '100%')}}

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- その他の SVG 基本図形: **{{ SVGElement('circle') }}**, {{ SVGElement('line') }}, {{ SVGElement('polygon') }}, {{ SVGElement('polyline') }}, {{ SVGElement('rect') }}
