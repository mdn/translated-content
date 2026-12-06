---
title: <radialGradient>
slug: Web/SVG/Reference/Element/radialGradient
l10n:
  sourceCommit: 22e5d6f90b94be456957fd055503e6014d173cc5
---

**`<radialGradient>`** は [SVG](/ja/docs/Web/SVG) の要素で、グラフィック要素の塗りつぶしや線の描画に適用できる放射グラデーションを定義することができます。

> [!NOTE]
> CSS の {{cssxref('gradient/radial-gradient', 'radial-gradient()')}} と混同しないでください。 CSS のグラデーションは HTML 要素に対してのみ適用することができるのに対し、 SVG のグラデーションは SVG 要素にのみ適用できます。

## 使用コンテキスト

{{svginfo}}

## 属性

### グローバル属性

- [コア属性](/ja/docs/Web/SVG/Reference/Attribute#core_attributes)
- [イベント属性](/ja/docs/Web/SVG/Reference/Attribute#event_attributes)

### 特有の属性

- {{SVGAttr("cx")}}
  - : この属性は、放射グラデーションの終了円の x 座標を定義します。
    _値の型_: [**\<length>**](/ja/docs/Web/SVG/Guides/Content_type#length); _デフォルト値_: `50%`; _アニメーション_: **可**
- {{SVGAttr("cy")}}
  - : この属性は、放射グラデーションの終了円の y 座標を定義します。
    _値の型_: [**\<length>**](/ja/docs/Web/SVG/Guides/Content_type#length); _デフォルト値_: `50%`; _アニメーション_: **可**
- {{SVGAttr("fr")}}
  - : この属性は、放射グラデーションの開始円の半径を定義します。グラデーションは、 0% の{{SVGElement('stop','色経由点')}}が開始円の外周にマッピングされるように描画されます。
    _値の型_: [**\<length>**](/ja/docs/Web/SVG/Guides/Content_type#length); _デフォルト値_: `0%`; _アニメーション_: **可**
- {{SVGAttr("fx")}}
  - : この属性は、放射グラデーションの開始円の x 座標を定義します。
    _値の型_: [**\<length>**](/ja/docs/Web/SVG/Guides/Content_type#length); _デフォルト値_: `cx` と同じ; _アニメーション_: **可**
- {{SVGAttr("fy")}}
  - : この属性は、放射グラデーションの開始円の y 座標を定義します。
    _値の型_: [**\<length>**](/ja/docs/Web/SVG/Guides/Content_type#length); _デフォルト値_: `cy` と同じ; _アニメーション_: **可**
- {{SVGAttr("gradientUnits")}}
  - : この属性は、 `cx`, `cy`, `r`, `fx`, `fy`, `fr` の各属性の座標系を定義します。
    _値の型_: `userSpaceOnUse` | `objectBoundingBox`; _デフォルト値_: `objectBoundingBox`; _アニメーション_: **可**
- {{SVGAttr("gradientTransform")}}
  - : この属性は、グラデーションの座標系に対するさらなる[座標変換](/ja/docs/Web/SVG/Reference/Attribute/transform)を提供します。
    _値の型_: **[\<transform-list>](/ja/docs/Web/SVG/Guides/Content_type#transform-list)**; _デフォルト値_: 恒等変換; _アニメーション_: **可**
- {{SVGAttr("href")}}
  - : この属性は、テンプレートとして使用される他の `<radialGradient>` 要素への参照を定義します。
    _値の型_: [**\<URL>**](/ja/docs/Web/SVG/Guides/Content_type#url); _デフォルト値_: なし; _アニメーション_: **可**
- {{SVGAttr("r")}}
  - : この属性は、放射グラデーションの終了円の半径を定義します。グラデーションは、100% の{{SVGElement('stop','色経由点')}} が終了円の周囲にマッピングされるように描画されます。
    _値の型_: [**\<length>**](/ja/docs/Web/SVG/Guides/Content_type#length); _デフォルト値_: `50%`; _アニメーション_: **可**
- {{SVGAttr("spreadMethod")}}
  - : この属性は、グラデーションが、グラデーションを含むシェイプの境界の内側で開始または終了した場合の動作を示すものです。
    _値の型_: `pad` | `reflect` | `repeat`; _デフォルト値_: `pad`; _アニメーション_: **可**
- {{SVGAttr("xlink:href")}} {{deprecated_inline}}
  - : [\<IRI>](/ja/docs/Web/SVG/Guides/Content_type#iri) の参照で、テンプレートとして使用される他の `<radialGradient>` 要素を指します。
    _値の型_: [**\<IRI>**](/ja/docs/Web/SVG/Guides/Content_type#iri); _デフォルト値_: なし; _アニメーション_: **可**

## DOM インターフェイス

この要素は {{domxref("SVGRadialGradientElement")}} インターフェイスを実装しています。

## 例

```css hidden
html,
body,
svg {
  height: 100%;
}
```

```html
<svg
  viewBox="0 0 10 10"
  xmlns="http://www.w3.org/2000/svg"
  xmlns:xlink="http://www.w3.org/1999/xlink">
  <defs>
    <radialGradient id="myGradient">
      <stop offset="10%" stop-color="gold" />
      <stop offset="95%" stop-color="red" />
    </radialGradient>
  </defs>

  <!-- この放射グラデーションを使用 -->
  <circle cx="5" cy="5" r="4" fill="url('#myGradient')" />
</svg>
```

{{EmbedLiveSample('Example', 150, '100%')}}

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}
