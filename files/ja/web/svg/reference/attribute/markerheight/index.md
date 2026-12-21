---
title: markerHeight
slug: Web/SVG/Reference/Attribute/markerHeight
l10n:
  sourceCommit: c2fd97474834e061404b992c8397d4ccc4439a71
---

**`markerHeight`** 属性は、{{SVGElement("marker")}} を {{SVGAttr("viewBox")}} 属性と {{SVGAttr("preserveAspectRatio")}} 属性に従ってレンダリングするときに、収めるビューポートの高さを表します。

この属性は次の SVG 要素で使用できます。

- {{SVGElement("marker")}}

## 使用上の注意

<table class="properties">
  <tbody>
    <tr>
      <th scope="row">値</th>
      <td>
        {{cssxref("length-percentage")}} |
        {{cssxref("number")}}
      </td>
    </tr>
    <tr>
      <th scope="row">デフォルト値</th>
      <td><code>3</code></td>
    </tr>
    <tr>
      <th scope="row">アニメーション</th>
      <td>可</td>
    </tr>
  </tbody>
</table>

- `<length-percentage>`
  - : この値は、マーカーの絶対的または相対的な高さを定義します。
    相対値は、{{SVGAttr("viewBox")}} 属性と {{SVGAttr("preserveAspectRatio")}} 属性で指定される高さを基準にします。
- `<number>`
  - : この値は、{{SVGAttr("markerUnits")}} 属性で定義される単位を使用してマーカーの高さを定義します。

値が 0 の場合は要素のレンダリングが無効になり、負の値はエラーになります。

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- {{SVGElement("marker")}}
- {{SVGAttr("markerWidth")}}
- {{SVGAttr("markerUnits")}}
- {{SVGAttr("viewBox")}}
- {{SVGAttr("preserveAspectRatio")}}
