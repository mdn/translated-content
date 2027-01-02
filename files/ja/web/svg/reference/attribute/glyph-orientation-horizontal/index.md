---
title: glyph-orientation-horizontal
slug: Web/SVG/Reference/Attribute/glyph-orientation-horizontal
l10n:
  sourceCommit: ca6052779ddca9f6d99665f12c39aa2d85d85733
---

**`glyph-orientation-horizontal`** 属性は、各{{Glossary("glyph", "グリフ")}}がレンダリングされる際の現在のテキスト位置の進み量に影響します。

基準となる方向が水平で、`glyph-orientation-horizontal` の向き角度が 180 度の倍数である場合、現在のテキスト位置はグリフの水平メトリクスに従って増加します。それ以外の場合、この属性の値が 180 度の倍数でないときは、現在のテキスト位置はグリフの垂直メトリクスに従って増加します。

この属性は、水平の {{SVGAttr("writing-mode")}} で記述されたテキストにのみ適用されます。

> [!NOTE]
> プレゼンテーション属性であるため、`glyph-orientation-horizontal` には対応する CSS プロパティ {{cssxref("glyph-orientation-horizontal")}} があります。両方が指定された場合、CSS プロパティが優先されます。

この属性は以下の SVG 要素で使用できます。

- {{SVGElement("textPath")}}
- {{SVGElement("text")}}
- {{SVGElement("tspan")}}

## コンテキストのメモ

<table class="properties">
  <tbody>
    <tr>
      <th scope="row">値</th>
      <td>
        <code
          ><a href="/ja/docs/Web/SVG/Guides/Content_type#angle"
            >&#x3C;angle></a
          ></code
        >
      </td>
    </tr>
    <tr>
      <th scope="row">デフォルト値</th>
      <td><code>0deg</code></td>
    </tr>
    <tr>
      <th scope="row">アニメーション</th>
      <td>不可</td>
    </tr>
  </tbody>
</table>

- `<angle>`
  - : 角度の値は 0、90、180、270 度に制限されています。それ以外の角度が指定された場合、許可された値のうち最も近い値に丸められます。
    `0deg` の値は、すべてのグリフの上端が基準方向を向くように設定されることを示します。`90deg` の値は、基準方向から時計回りに 90 度の方向を示します。

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}
