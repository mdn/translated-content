---
title: stop-opacity
slug: Web/SVG/Reference/Attribute/stop-opacity
l10n:
  sourceCommit: c2fd97474834e061404b992c8397d4ccc4439a71
---

**`stop-opacity`** 属性は、指定されたグラデーションの色経由点の不透明度を定義します。

グラデーションの計算に使用される不透明度の値は、`stop-opacity` の値と {{SVGAttr("stop-color")}} 属性の値の不透明度との積です。`stop-color` の値に明示的な不透明度情報が含まれていない場合、不透明度は `1` として扱われます。

> [!NOTE]
> プレゼンテーション属性である `stop-opacity` には、対応する CSS プロパティ {{cssxref("stop-opacity")}} があります。両方が指定されている場合は、CSS プロパティが優先されます。

この属性は次の SVG 要素で使用できます。

- {{SVGElement("stop")}}

## 使用上の注意

<table class="properties">
  <tbody>
    <tr>
      <th scope="row">値</th>
      <td>
        <code
          ><a href="/ja/docs/Web/SVG/Guides/Content_type#opacity_value"
            >&#x3C;opacity-value></a
          ></code
        >
      </td>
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

- `<opacity-value>`
  - : この値は、グラデーションの色経由点の不透明度を指定する `0` と `1` の間の {{cssxref("number")}} または {{cssxref("percentage")}} の値です。

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- CSS の {{cssxref("stop-opacity")}} プロパティ
- {{SVGAttr("stop-color")}}
- {{SVGAttr("opacity")}}
- {{SVGAttr("fill-opacity")}}
- {{SVGAttr("stroke-opacity")}}
