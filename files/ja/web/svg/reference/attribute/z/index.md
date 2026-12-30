---
title: z
slug: Web/SVG/Reference/Attribute/z
l10n:
  sourceCommit: d35e3fd4bc6b80049899b45d74ed71dc996adfc7
---

**`z`** 属性は、{{SVGElement("filter")}} 要素の {{SVGAttr("primitiveUnits")}} 属性によって確立された座標系における、光源の z 軸上の位置を定義します。初期座標系では正の z 軸がコンテンツを見る人の方を向いており、z 軸に沿った 1 単位は x 軸および y 軸に沿った 1 単位に等しいものとします。

## 要素

以下の節で説明する SVG 要素でこの属性を使用できます。

### `<fePointLight>`

{{SVGElement("fePointLight")}} では、`z` は {{SVGElement("filter")}} 要素の {{SVGAttr("primitiveUnits")}} 属性によって確立された座標系における、光源の z 軸上の位置を定義します。

<table class="properties">
  <tbody>
    <tr>
      <th scope="row">値</th>
      <td>{{cssxref("number")}}</td>
    </tr>
    <tr>
      <th scope="row">デフォルト値</th>
      <td><code>1</code></td>
    </tr>
    <tr>
      <th scope="row">アニメーション</th>
      <td>可</td>
    </tr>
  </tbody>
</table>

### `<feSpotLight>`

{{SVGElement("feSpotLight")}} では、`z` は {{SVGElement("filter")}} 要素の {{SVGAttr("primitiveUnits")}} 属性によって確立された座標系における、光源の z 軸上の位置を定義します。

<table class="properties">
  <tbody>
    <tr>
      <th scope="row">値</th>
      <td>{{cssxref("number")}}</td>
    </tr>
    <tr>
      <th scope="row">デフォルト値</th>
      <td><code>1</code></td>
    </tr>
    <tr>
      <th scope="row">アニメーション</th>
      <td>可</td>
    </tr>
  </tbody>
</table>

## 例

```css hidden
html,
body,
svg {
  height: 100%;
}
```

```html
<svg viewBox="0 0 420 200" xmlns="http://www.w3.org/2000/svg">
  <filter id="diffuseLighting1" x="0" y="0" width="100%" height="100%">
    <feDiffuseLighting in="SourceGraphic">
      <fePointLight x="60" y="60" z="10" />
    </feDiffuseLighting>
  </filter>
  <filter id="diffuseLighting2" x="0" y="0" width="100%" height="100%">
    <feDiffuseLighting in="SourceGraphic">
      <fePointLight x="340" y="60" z="50" />
    </feDiffuseLighting>
  </filter>

  <rect x="0" y="0" width="200" height="200" filter="url(#diffuseLighting1)" />
  <rect
    x="200"
    y="0"
    width="200"
    height="200"
    filter="url(#diffuseLighting2)" />
</svg>
```

{{EmbedLiveSample("例", "420", "200")}}

## 仕様書

{{Specifications}}
