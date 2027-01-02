---
title: zoomAndPan
slug: Web/SVG/Reference/Attribute/zoomAndPan
l10n:
  sourceCommit: ca6052779ddca9f6d99665f12c39aa2d85d85733
---

**`zoomAndPan`** 属性は、SVG 文書を変倍およびパン操作できるかどうかを指定します。

この文脈における変倍とは、最外部の SVG 文書の断片に対する補助的な拡大・縮小および平行移動座標変換の効果を意味します。

パンとは、ユーザーインターフェイスの操作に応じた SVG 文書断片上の平行移動 (すなわち、移動) 変換を表します。

この属性は次の SVG 要素で使用できます。

- {{SVGElement("svg")}}
- {{SVGElement("view")}}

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
  viewBox="0 0 200 200"
  xmlns="http://www.w3.org/2000/svg"
  zoomAndPan="disable">
  <filter id="diffuseLighting" x="0" y="0" width="100%" height="100%">
    <feDiffuseLighting in="SourceGraphic" zoomAndPan="1">
      <fePointLight x="60" y="60" z="20" />
    </feDiffuseLighting>
  </filter>

  <rect x="0" y="0" width="200" height="200" filter="url(#diffuseLighting)" />
</svg>
```

{{EmbedLiveSample("例", "200", "200")}}

## 使用上の注意

<table class="properties">
  <tbody>
    <tr>
      <th scope="row">値</th>
      <td><code>disable</code> | <code>magnify</code></td>
    </tr>
    <tr>
      <th scope="row">デフォルト値</th>
      <td><code>magnify</code></td>
    </tr>
    <tr>
      <th scope="row">アニメーション</th>
      <td>不可</td>
    </tr>
  </tbody>
</table>

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}
