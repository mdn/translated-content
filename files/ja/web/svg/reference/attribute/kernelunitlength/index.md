---
title: kernelUnitLength
slug: Web/SVG/Reference/Attribute/kernelUnitLength
l10n:
  sourceCommit: d35e3fd4bc6b80049899b45d74ed71dc996adfc7
---

**`kernelUnitLength`** 属性は、使用される文脈によって意味が 2 つあります。照明フィルタープリミティブでは、x 座標と y 座標に対する意図された距離を示します。{{SVGElement("feConvolveMatrix")}}では、カーネル行列における連続する列と行の間の意図された距離を示します。

この属性は次の SVG 要素で使用できます。

- {{SVGElement("feConvolveMatrix")}}
- {{SVGElement("feDiffuseLighting")}}
- {{SVGElement("feSpecularLighting")}}

## feConvolveMatrix

{{SVGElement("feConvolveMatrix")}}では、`kernelUnitLength` は、{{SVGAttr("kernelMatrix")}}における連続する列と行の間の距離を、現在のフィルター単位（すなわち、{{SVGAttr("primitiveUnits")}} 属性の値によって決定される単位）で示します。それぞれに対応する距離です。`kernelUnitLength` の値を指定すると、カーネルは拡大縮小可能な抽象座標系で定義されます。属性が指定されていない場合、デフォルト値はオフスクリーンビットマップ上の 1 ピクセルであり、ピクセルベースの座標系であるため、拡大縮小できない場合があります。

負の値またはゼロが指定された場合は、デフォルト値が代わりに使用されます。

<table class="properties">
  <tbody>
    <tr>
      <th scope="row">値</th>
      <td>
        <code
          ><a href="/ja/docs/Web/SVG/Guides/Content_type#number-optional-number"
            >&#x3C;number-optional-number></a
          ></code
        >
      </td>
    </tr>
    <tr>
      <th scope="row">デフォルト値</th>
      <td><em>オフスクリーンビットマップ上のピクセル</em></td>
    </tr>
    <tr>
      <th scope="row">アニメーション</th>
      <td>可</td>
    </tr>
  </tbody>
</table>

- `<number-optional-number>`
  - : 最初の数値は x 値です。2 番目の数値は y 値です。x 値が指定されていない場合は、x と同じ値がデフォルトになります。

## feDiffuseLighting

{{SVGElement("feDiffuseLighting")}}では、`kernelUnitLength` は、表面法線の計算式における x 座標と y 座標に対する距離を、現在のフィルター単位（すなわち、{{SVGAttr("primitiveUnits")}} 属性の値によって決定される単位）で示します。それぞれに対応する距離です。

最初の数値は x 値です。2 番目の数値は y 値です。y 値が指定されていない場合は、x と同じ値がデフォルトになります。`kernelUnitLength` の値を指定すると、カーネルは拡大縮小可能な抽象座標系で定義されます。属性が指定されていない場合、x 値と y 値は指定された位置に対するごく小さな差分を表します。場合によっては、中間画像のオフスクリーンビットマップ上の 1 ピクセルとして実装されることがあります。ピクセルベースの座標系であるため、拡大縮小できない場合があります。

負の値またはゼロが指定された場合は、デフォルト値が代わりに使用されます。

<table class="properties">
  <tbody>
    <tr>
      <th scope="row">値</th>
      <td>
        <code
          ><a href="/ja/docs/Web/SVG/Guides/Content_type#number-optional-number"
            >&#x3C;number-optional-number></a
          ></code
        >
      </td>
    </tr>
    <tr>
      <th scope="row">デフォルト値</th>
      <td><em>オフスクリーンビットマップ上のピクセル</em></td>
    </tr>
    <tr>
      <th scope="row">アニメーション</th>
      <td>可</td>
    </tr>
  </tbody>
</table>

## feSpecularLighting

{{SVGElement("feSpecularLighting")}}では、`kernelUnitLength` は、表面法線の計算式における x 座標と y 座標に対する距離を、現在のフィルター単位（すなわち、{{SVGAttr("primitiveUnits")}} 属性の値によって決定される単位）で示します。それぞれに対応する距離です。

最初の数値は x 値です。2 番目の数値は y 値です。y 値が指定されていない場合は、x と同じ値がデフォルトになります。`kernelUnitLength` の値を指定すると、カーネルは拡大縮小可能な抽象座標系で定義されます。属性が指定されていない場合、x 値と y 値は指定された位置に対するごく小さな差分を表します。場合によっては、中間画像のオフスクリーンビットマップ上の 1 ピクセルとして実装されることがあります。ピクセルベースの座標系であるため、拡大縮小できない場合があります。

負の値またはゼロが指定された場合は、デフォルト値が代わりに使用されます。

<table class="properties">
  <tbody>
    <tr>
      <th scope="row">値</th>
      <td>
        <code
          ><a href="/ja/docs/Web/SVG/Guides/Content_type#number-optional-number"
            >&#x3C;number-optional-number></a
          ></code
        >
      </td>
    </tr>
    <tr>
      <th scope="row">デフォルト値</th>
      <td><em>オフスクリーンビットマップ上のピクセル</em></td>
    </tr>
    <tr>
      <th scope="row">アニメーション</th>
      <td>可</td>
    </tr>
  </tbody>
</table>

## 仕様書

{{Specifications}}
