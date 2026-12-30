---
title: markerUnits
slug: Web/SVG/Reference/Attribute/markerUnits
l10n:
  sourceCommit: 594ae0d4ffb6326a9529fe366d30ca633309ee30
---

**`markerUnits`** 属性は、{{SVGAttr("markerWidth")}} 属性と {{SVGAttr("markerHeight")}} 属性、および {{SVGElement("marker")}} の内容の座標系を定義します。

この属性は次の SVG 要素で使用できます。

- {{SVGElement("marker")}}

## 使用上の注意

<table class="properties">
  <tbody>
    <tr>
      <th scope="row">値</th>
      <td><code>userSpaceOnUse</code> | <code>strokeWidth</code></td>
    </tr>
    <tr>
      <th scope="row">デフォルト値</th>
      <td><code>strokeWidth</code></td>
    </tr>
    <tr>
      <th scope="row">アニメーション</th>
      <td>可</td>
    </tr>
  </tbody>
</table>

- `userSpaceOnUse`
  - : この値は、マーカーを参照するグラフィックオブジェクトに適用される現在のユーザー座標系（つまり、`marker`、`marker-start`、`marker-mid`、または `marker-end` プロパティを介して `<marker>` 要素を参照する要素のユーザー座標系）で、`markerWidth` 属性、`markerHeight` 属性、`<marker>` 要素の内容を表します。
- `strokeWidth`
  - : この値は、マーカーを参照するグラフィックオブジェクトに適用される現在のストローク幅（{{SVGAttr("stroke-width")}} 属性を参照）のユーザー単位の大きさを 1 単位とする座標系で、`markerWidth` 属性、`markerHeight` 属性、`<marker>` 要素の内容を表します。

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- {{SVGElement("marker")}}
- {{SVGAttr("markerWidth")}}
- {{SVGAttr("markerHeight")}}
- {{SVGAttr("stroke-width")}}
