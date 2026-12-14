---
title: requiredFeatures
slug: Web/SVG/Reference/Attribute/requiredFeatures
l10n:
  sourceCommit: 8ae90c06d95ae6d0ccae0feb06ccab676fafbd24
---

**`requiredFeatures`** 属性は、個々の文字列をホワイトスペースで区切った機能文字列のリストを受け取ります。ブラウザーが指定されたすべての機能に対応しているかを判定します。すべて対応している場合、この属性は `true` に評価され、その要素がレンダリングされます。それ以外の場合は `false` に評価され、現在の要素とその子要素はスキップされるためレンダリングされません。これにより、機能が利用できない場合にも適切に代替できる SVG を設計できます。

属性が存在しない場合、暗黙の評価値は `true` です。`requiredFeatures` 属性にヌル文字列または空文字列を指定した場合、属性は `false` に評価されます。

`requiredFeatures` は、{{SVGElement("switch")}} 要素と組み合わせて使用されることがよくあります。その他の状況で `requiredFeatures` を使用した場合、指定された要素をレンダリングするかどうかの単純なスイッチとして機能します。

この属性は、以下の SVG 要素で使用できます。

- {{SVGElement("a")}}
- {{SVGElement("animate")}}
- {{SVGElement("animateMotion")}}
- {{SVGElement("animateTransform")}}
- {{SVGElement("circle")}}
- {{SVGElement("clipPath")}}
- {{SVGElement("defs")}}
- {{SVGElement("ellipse")}}
- {{SVGElement("foreignObject")}}
- {{SVGElement("g")}}
- {{SVGElement("image")}}
- {{SVGElement("line")}}
- {{SVGElement("mask")}}
- {{SVGElement("path")}}
- {{SVGElement("pattern")}}
- {{SVGElement("polygon")}}
- {{SVGElement("polyline")}}
- {{SVGElement("rect")}}
- {{SVGElement("set")}}
- {{SVGElement("svg")}}
- {{SVGElement("switch")}}
- {{SVGElement("text")}}
- {{SVGElement("textPath")}}
- {{SVGElement("tspan")}}
- {{SVGElement("use")}}

## 例

```css hidden
html,
body,
svg {
  height: 100%;
}

text {
  fill: white;
}
```

```html
<svg viewBox="0 0 250 45" xmlns="http://www.w3.org/2000/svg">
  <g>
    <rect fill="forestgreen" x="10" y="10" height="25" width="230" />
    <text x="20" y="27">requiredFeatures 対応</text>
  </g>
  <g requiredFeatures="">
    <rect fill="crimson" x="10" y="10" height="25" width="230" />
    <text x="20" y="27">requiredFeatures 非対応</text>
  </g>
</svg>
```

{{EmbedLiveSample("Example", "250", "100")}}

## 使用上のメモ

<table class="properties">
  <tbody>
    <tr>
      <th scope="row">値</th>
      <td>
        <code
          ><a href="/ja/docs/Web/SVG/Guides/Content_type#list-of-ts"
            >&#x3C;list-of-features></a
          ></code
        >
      </td>
    </tr>
    <tr>
      <th scope="row">デフォルト値</th>
      <td>
        未定義の場合は <code>true</code>、ヌルまたは空文字列の場合は
        <code>false</code>
      </td>
    </tr>
    <tr>
      <th scope="row">アニメーション</th>
      <td>不可</td>
    </tr>
  </tbody>
</table>

- `<list-of-features>`
  - : ホワイトスペースで区切られた機能文字列のリストです。ブラウザーが指定されたすべての機能に対応しているかを判定します。許可された値のリストは、後述の[機能文字列](#機能文字列)を参照してください。

## 機能文字列

次に示すものは、`requiredFeatures` 属性で使用する機能文字列です。同じ機能文字列は、{{domxref("DOMImplementation")}} インターフェイスに対する SVG DOM の対応の一部である [`hasFeature`](/ja/docs/Web/API/DOMImplementation/hasFeature) メソッド呼び出しにも適用されます。機能文字列が属性、プロパティ、要素の集合に直接対応する場合もあれば、ブラウザーの機能を表す場合もあります。機能文字列の形式と名前は SVG 1.0 から SVG 1.1 に変更されています。SVG 1.0 の機能文字列はここでは列挙していません。一部のブラウザーは互換性のため SVG 1.0 の機能文字列に対応していますが、SVG 1.0 の機能文字列は非推奨とされています。

- `http://www.w3.org/TR/SVG11/feature#SVG`
  - : 次の機能の少なくとも 1つに対応しています。
    - `http://www.w3.org/TR/SVG11/feature#SVG-static`
    - `http://www.w3.org/TR/SVG11/feature#SVG-animation`
    - `http://www.w3.org/TR/SVG11/feature#SVG-dynamic`
    - `http://www.w3.org/TR/SVG11/feature#SVGDOM`

- `http://www.w3.org/TR/SVG11/feature#SVGDOM`
  - : 次の機能の少なくとも 1つに対応しています。
    - `http://www.w3.org/TR/SVG11/feature#SVGDOM-static`
    - `http://www.w3.org/TR/SVG11/feature#SVGDOM-animation`
    - `http://www.w3.org/TR/SVG11/feature#SVGDOM-dynamic`

- `http://www.w3.org/TR/SVG11/feature#SVG-static`
  - : ブラウザーは次の機能をすべて対応しています。
    - `http://www.w3.org/TR/SVG11/feature#CoreAttribute`
    - `http://www.w3.org/TR/SVG11/feature#Structure`
    - `http://www.w3.org/TR/SVG11/feature#ContainerAttribute`
    - `http://www.w3.org/TR/SVG11/feature#ConditionalProcessing`
    - `http://www.w3.org/TR/SVG11/feature#Image`
    - `http://www.w3.org/TR/SVG11/feature#Style`
    - `http://www.w3.org/TR/SVG11/feature#ViewportAttribute`
    - `http://www.w3.org/TR/SVG11/feature#Shape`
    - `http://www.w3.org/TR/SVG11/feature#Text`
    - `http://www.w3.org/TR/SVG11/feature#PaintAttribute`
    - `http://www.w3.org/TR/SVG11/feature#OpacityAttribute`
    - `http://www.w3.org/TR/SVG11/feature#GraphicsAttribute`
    - `http://www.w3.org/TR/SVG11/feature#Marker`
    - `http://www.w3.org/TR/SVG11/feature#ColorProfile`
    - `http://www.w3.org/TR/SVG11/feature#Gradient`
    - `http://www.w3.org/TR/SVG11/feature#Pattern`
    - `http://www.w3.org/TR/SVG11/feature#Clip`
    - `http://www.w3.org/TR/SVG11/feature#Mask`
    - `http://www.w3.org/TR/SVG11/feature#Filter`
    - `http://www.w3.org/TR/SVG11/feature#XlinkAttribute`
    - `http://www.w3.org/TR/SVG11/feature#Font`
    - `http://www.w3.org/TR/SVG11/feature#Extensibility`

- `http://www.w3.org/TR/SVG11/feature#SVGDOM-static`
  - : ブラウザーは、`http://www.w3.org/TR/SVG11/feature#SVG-static` に対応するすべての言語機能の DOM インターフェイスとメソッドに対応しています。
- `http://www.w3.org/TR/SVG11/feature#SVG-animation`
  - : ブラウザーは、`http://www.w3.org/TR/SVG11/feature#SVG-static` のすべての言語機能に加え、`http://www.w3.org/TR/SVG11/feature#Animation` 機能に対応しています。
- `http://www.w3.org/TR/SVG11/feature#SVGDOM-animation`
  - : ブラウザーは、`http://www.w3.org/TR/SVG11/feature#SVG-animation` に対応するすべての言語機能の DOM インターフェイスとメソッドに対応しています。
- `http://www.w3.org/TR/SVG11/feature#SVG-dynamic`
  - : ブラウザーは、`http://www.w3.org/TR/SVG11/feature#SVG-animation` のすべての言語機能に加え、次の機能に対応しています。
    - `http://www.w3.org/TR/SVG11/feature#Hyperlinking`
    - `http://www.w3.org/TR/SVG11/feature#Scripting`
    - `http://www.w3.org/TR/SVG11/feature#View`
    - `http://www.w3.org/TR/SVG11/feature#Cursor`
    - `http://www.w3.org/TR/SVG11/feature#GraphicalEventsAttribute`
    - `http://www.w3.org/TR/SVG11/feature#DocumentEventsAttribute`
    - `http://www.w3.org/TR/SVG11/feature#AnimationEventsAttribute`

- `http://www.w3.org/TR/SVG11/feature#SVGDOM-dynamic`
  - : ブラウザーは、`http://www.w3.org/TR/SVG11/feature#SVG-dynamic` に対応するすべての言語機能の DOM インターフェイスとメソッドに対応しています。
- `http://www.w3.org/TR/SVG11/feature#CoreAttribute`
  - : ブラウザーは、{{SVGAttr("id")}}、{{SVGAttr("xml:lang")}}、{{SVGAttr("xml:space")}} 属性に対応しています。
- `http://www.w3.org/TR/SVG11/feature#Structure`
  - : ブラウザーは、{{SVGElement("svg")}}、{{SVGElement("g")}}、{{SVGElement("defs")}}、{{SVGElement("desc")}}、{{SVGElement("title")}}、{{SVGElement("metadata")}}、{{SVGElement("symbol")}}、{{SVGElement("use")}} 要素に対応しています。
- `http://www.w3.org/TR/SVG11/feature#BasicStructure`
  - : ブラウザーは、{{SVGElement("svg")}}、{{SVGElement("g")}}、{{SVGElement("defs")}}、{{SVGElement("desc")}}、{{SVGElement("title")}}、{{SVGElement("metadata")}}、{{SVGElement("use")}} 要素に対応しています。
- `http://www.w3.org/TR/SVG11/feature#ContainerAttribute`
  - : ブラウザーは `enable-background` 属性に対応しています。
- `http://www.w3.org/TR/SVG11/feature#ConditionalProcessing`
  - : ブラウザーは、{{SVGElement("switch")}} 要素と、`requiredFeatures`、{{SVGAttr("requiredExtensions")}}、{{SVGAttr("systemLanguage")}} 属性に対応しています。
- `http://www.w3.org/TR/SVG11/feature#Image`
  - : ブラウザーは {{SVGElement("image")}} 要素に対応しています。
- `http://www.w3.org/TR/SVG11/feature#Style`
  - : ブラウザーは {{SVGElement("style")}} 要素に対応しています。
- `http://www.w3.org/TR/SVG11/feature#ViewportAttribute`
  - : ブラウザーは {{SVGAttr("clip")}} 属性と {{SVGAttr("overflow")}} 属性に対応しています。
- `http://www.w3.org/TR/SVG11/feature#Shape`
  - : ブラウザーは、{{SVGElement("rect")}}、{{SVGElement("circle")}}、{{SVGElement("line")}}、{{SVGElement("polyline")}}、{{SVGElement("polygon")}}、{{SVGElement("ellipse")}}、{{SVGElement("path")}} 要素に対応しています。
- `http://www.w3.org/TR/SVG11/feature#Text`
  - : ブラウザーは、{{SVGElement("text")}}、{{SVGElement("tspan")}}、`<tref>`、{{SVGElement("textPath")}}、`<glyphRef>` 要素に対応しています。
- `http://www.w3.org/TR/SVG11/feature#BasicText`
  - : ブラウザーは {{SVGElement("text")}} 要素に対応しています。
- `http://www.w3.org/TR/SVG11/feature#PaintAttribute`
  - : ブラウザーは、{{SVGAttr("color")}}、{{SVGAttr("fill")}}、{{SVGAttr("fill-rule")}}、{{SVGAttr("stroke")}}、{{SVGAttr("stroke-dasharray")}}、{{SVGAttr("stroke-dashoffset")}}、{{SVGAttr("stroke-linecap")}}、{{SVGAttr("stroke-linejoin")}}、{{SVGAttr("stroke-miterlimit")}}、{{SVGAttr("stroke-width")}}、{{SVGAttr("color-interpolation")}}、`color-rendering` 属性に対応しています。
- `http://www.w3.org/TR/SVG11/feature#BasicPaintAttribute`
  - : ブラウザーは、{{SVGAttr("color")}}、{{SVGAttr("fill")}}、{{SVGAttr("fill-rule")}}、{{SVGAttr("stroke")}}、{{SVGAttr("stroke-dasharray")}}、{{SVGAttr("stroke-dashoffset")}}、{{SVGAttr("stroke-linecap")}}、{{SVGAttr("stroke-linejoin")}}、{{SVGAttr("stroke-miterlimit")}}、{{SVGAttr("stroke-width")}}、`color-rendering` 属性に対応しています。
- `http://www.w3.org/TR/SVG11/feature#OpacityAttribute`
  - : ブラウザーは、{{SVGAttr("opacity")}}、{{SVGAttr("stroke-opacity")}}、{{SVGAttr("fill-opacity")}} 属性に対応しています。
- `http://www.w3.org/TR/SVG11/feature#GraphicsAttribute`
  - : ブラウザーは、{{SVGAttr("display")}}、{{SVGAttr("image-rendering")}}、{{SVGAttr("pointer-events")}}、{{SVGAttr("shape-rendering")}}、{{SVGAttr("text-rendering")}}、{{SVGAttr("visibility")}} 属性に対応しています。
- `http://www.w3.org/TR/SVG11/feature#BasicGraphicsAttribute`
  - : ブラウザーは、{{SVGAttr("display")}}、{{SVGAttr("visibility")}} 属性に対応しています。
- `http://www.w3.org/TR/SVG11/feature#Marker`
  - : ブラウザーは {{SVGElement("marker")}} 要素に対応しています。
- `http://www.w3.org/TR/SVG11/feature#Gradient`
  - : ブラウザーは、{{SVGElement("linearGradient")}}、{{SVGElement("radialGradient")}}、{{SVGElement("stop")}} 要素に対応しています。
- `http://www.w3.org/TR/SVG11/feature#Pattern`
  - : ブラウザーは {{SVGElement("pattern")}} 要素に対応しています。
- `http://www.w3.org/TR/SVG11/feature#Clip`
  - : ブラウザーは、{{SVGElement("clipPath")}} 要素と、{{SVGAttr("clip-path")}}、{{SVGAttr("clip-rule")}} 属性に対応しています。
- `http://www.w3.org/TR/SVG11/feature#BasicClip`
  - : ブラウザーは、{{SVGElement("clipPath")}} 要素と {{SVGAttr("clip-path")}} 属性に対応しています。
- `http://www.w3.org/TR/SVG11/feature#Mask`
  - : ブラウザーは {{SVGElement("mask")}} 要素に対応しています。
- `http://www.w3.org/TR/SVG11/feature#Filter`
  - : ブラウザーは、{{SVGElement("filter")}}、{{SVGElement("feBlend")}}、{{SVGElement("feColorMatrix")}}、{{SVGElement("feComponentTransfer")}}、{{SVGElement("feComposite")}}、{{SVGElement("feConvolveMatrix")}}、{{SVGElement("feDiffuseLighting")}}、{{SVGElement("feDisplacementMap")}}、{{SVGElement("feFlood")}}、{{SVGElement("feGaussianBlur")}}、{{SVGElement("feImage")}}、{{SVGElement("feMerge")}}、{{SVGElement("feMergeNode")}}、{{SVGElement("feMorphology")}}、{{SVGElement("feOffset")}}、{{SVGElement("feSpecularLighting")}}、{{SVGElement("feTile")}}、{{SVGElement("feDistantLight")}}、{{SVGElement("fePointLight")}}、{{SVGElement("feSpotLight")}}、{{SVGElement("feFuncR")}}、{{SVGElement("feFuncG")}}、{{SVGElement("feFuncB")}}、{{SVGElement("feFuncA")}} 要素に対応しています。
- `http://www.w3.org/TR/SVG11/feature#BasicFilter`
  - : ブラウザーは、{{SVGElement("filter")}}、{{SVGElement("feBlend")}}、{{SVGElement("feColorMatrix")}}、{{SVGElement("feComponentTransfer")}}、{{SVGElement("feComposite")}}、{{SVGElement("feFlood")}}、{{SVGElement("feGaussianBlur")}}、{{SVGElement("feImage")}}、{{SVGElement("feMerge")}}、{{SVGElement("feMergeNode")}}、{{SVGElement("feOffset")}}、{{SVGElement("feTile")}}、{{SVGElement("feFuncR")}}、{{SVGElement("feFuncG")}}、{{SVGElement("feFuncB")}}、{{SVGElement("feFuncA")}} 要素に対応しています。
- `http://www.w3.org/TR/SVG11/feature#DocumentEventsAttribute`
  - : ブラウザーは、`onunload`、`onabort`、`onerror`、`onresize`、`onscroll`、`onzoom` の[イベント属性](/ja/docs/Web/SVG/Reference/Attribute#イベント属性)に対応しています。
- `http://www.w3.org/TR/SVG11/feature#GraphicalEventsAttribute`
  - : ブラウザーは、`onfocusin`、`onfocusout`、`onactivate`、`onclick`、`onmousedown`、`onmouseup`、`onmouseover`、`onmousemove`、`onmouseout`、`onload` の[イベント属性](/ja/docs/Web/SVG/Reference/Attribute#イベント属性)に対応しています。
- `http://www.w3.org/TR/SVG11/feature#AnimationEventsAttribute`
  - : ブラウザーは、`onbegin`、`onend`、`onrepeat`、`onload` の[イベント属性](/ja/docs/Web/SVG/Reference/Attribute#イベント属性)に対応しています。
- `http://www.w3.org/TR/SVG11/feature#Cursor`
  - : ブラウザーは `<cursor>` 要素に対応しています。
- `http://www.w3.org/TR/SVG11/feature#Hyperlinking`
  - : ブラウザーは {{SVGElement("a")}} 要素に対応しています。
- `http://www.w3.org/TR/SVG11/feature#XlinkAttribute`
  - : ブラウザーは、{{SVGAttr("xlink:type")}}、{{SVGAttr("xlink:href")}}、`xlink:role`、{{SVGAttr("xlink:arcrole")}}、{{SVGAttr("xlink:title")}}、{{SVGAttr("xlink:show")}}、{{SVGAttr("xlink:actuate")}} 属性に対応しています。
- `http://www.w3.org/TR/SVG11/feature#View`
  - : ブラウザーは {{SVGElement("view")}} 要素に対応しています。
- `http://www.w3.org/TR/SVG11/feature#Script`
  - : ブラウザーは {{SVGElement("script")}} 要素に対応しています。
- `http://www.w3.org/TR/SVG11/feature#Animation`
  - : ブラウザーは、{{SVGElement("animate")}}、{{SVGElement("set")}}、{{SVGElement("animateMotion")}}、{{SVGElement("animateTransform")}}、{{SVGElement("mpath")}} 要素に対応しています。
- `http://www.w3.org/TR/SVG11/feature#Font`
  - : ブラウザーは、`<font>`、`<font-face>`、`<glyph>`、`<missing-glyph>`、`<hkern>`、`<vkern>`、`<font-face-src>`、`<font-face-uri>`、`<font-face-format>`、`<font-face-name>` 要素に対応しています。
- `http://www.w3.org/TR/SVG11/feature#BasicFont`
  - : ブラウザーは、`<font>`、`<font-face>`、`<glyph>`、`<missing-glyph>`、`<hkern>`、`<font-face-src>`、`<font-face-name>` 要素に対応しています。
- `http://www.w3.org/TR/SVG11/feature#Extensibility`
  - : ブラウザーは {{SVGElement("foreignObject")}} 要素に対応しています。

## 機能対応のテスト

### SVG

```html
<svg width="450" height="1170" xmlns="http://www.w3.org/2000/svg">
  <!-- テスト: http://www.w3.org/TR/SVG11/feature#SVG -->
  <rect class="ko" x="10" y="10" height="25" width="430" />
  <rect
    class="ok"
    x="10"
    y="10"
    height="25"
    width="430"
    requiredFeatures="http://www.w3.org/TR/SVG11/feature#SVG" />
  <text x="20" y="27">http://www.w3.org/TR/SVG11/feature#SVG</text>

  <!-- テスト: http://www.w3.org/TR/SVG11/feature#SVGDOM -->
  <rect class="ko" x="10" y="35" height="25" width="430" />
  <rect
    class="ok"
    x="10"
    y="35"
    height="25"
    width="430"
    requiredFeatures="http://www.w3.org/TR/SVG11/feature#SVGDOM" />
  <text x="20" y="52">http://www.w3.org/TR/SVG11/feature#SVGDOM</text>

  <!-- テスト: http://www.w3.org/TR/SVG11/feature#SVG-static -->
  <rect class="ko" x="10" y="60" height="25" width="430" />
  <rect
    class="ok"
    x="10"
    y="60"
    height="25"
    width="430"
    requiredFeatures="http://www.w3.org/TR/SVG11/feature#SVG-static" />
  <text x="20" y="77">http://www.w3.org/TR/SVG11/feature#SVG-static</text>

  <!-- テスト: http://www.w3.org/TR/SVG11/feature#SVGDOM-static -->
  <rect class="ko" x="10" y="85" height="25" width="430" />
  <rect
    class="ok"
    x="10"
    y="85"
    height="25"
    width="430"
    requiredFeatures="http://www.w3.org/TR/SVG11/feature#SVGDOM-static" />
  <text x="20" y="102">http://www.w3.org/TR/SVG11/feature#SVGDOM-static</text>

  <!-- テスト: http://www.w3.org/TR/SVG11/feature#SVG-animation -->
  <rect class="ko" x="10" y="110" height="25" width="430" />
  <rect
    class="ok"
    x="10"
    y="110"
    height="25"
    width="430"
    requiredFeatures="http://www.w3.org/TR/SVG11/feature#SVG-animation" />
  <text x="20" y="127">http://www.w3.org/TR/SVG11/feature#SVG-animation</text>

  <!-- テスト: http://www.w3.org/TR/SVG11/feature#SVGDOM-animation -->
  <rect class="ko" x="10" y="135" height="25" width="430" />
  <rect
    class="ok"
    x="10"
    y="135"
    height="25"
    width="430"
    requiredFeatures="http://www.w3.org/TR/SVG11/feature#SVGDOM-animation" />
  <text x="20" y="152">
    http://www.w3.org/TR/SVG11/feature#SVGDOM-animation
  </text>

  <!-- テスト: http://www.w3.org/TR/SVG11/feature#SVG-dynamic -->
  <rect class="ko" x="10" y="160" height="25" width="430" />
  <rect
    class="ok"
    x="10"
    y="160"
    height="25"
    width="430"
    requiredFeatures="http://www.w3.org/TR/SVG11/feature#SVG-dynamic" />
  <text x="20" y="177">http://www.w3.org/TR/SVG11/feature#SVG-dynamic</text>

  <!-- テスト: http://www.w3.org/TR/SVG11/feature#SVGDOM-dynamic -->
  <rect class="ko" x="10" y="185" height="25" width="430" />
  <rect
    class="ok"
    x="10"
    y="185"
    height="25"
    width="430"
    requiredFeatures="http://www.w3.org/TR/SVG11/feature#SVGDOM-dynamic" />
  <text x="20" y="202">http://www.w3.org/TR/SVG11/feature#SVGDOM-dynamic</text>

  <!-- テスト: http://www.w3.org/TR/SVG11/feature#CoreAttribute -->
  <rect class="ko" x="10" y="210" height="25" width="430" />
  <rect
    class="ok"
    x="10"
    y="210"
    height="25"
    width="430"
    requiredFeatures="http://www.w3.org/TR/SVG11/feature#CoreAttribute" />
  <text x="20" y="227">http://www.w3.org/TR/SVG11/feature#CoreAttribute</text>

  <!-- テスト: http://www.w3.org/TR/SVG11/feature#Structure -->
  <rect class="ko" x="10" y="235" height="25" width="430" />
  <rect
    class="ok"
    x="10"
    y="235"
    height="25"
    width="430"
    requiredFeatures="http://www.w3.org/TR/SVG11/feature#Structure" />
  <text x="20" y="252">http://www.w3.org/TR/SVG11/feature#Structure</text>

  <!-- テスト: http://www.w3.org/TR/SVG11/feature#BasicStructure -->
  <rect class="ko" x="10" y="260" height="25" width="430" />
  <rect
    class="ok"
    x="10"
    y="260"
    height="25"
    width="430"
    requiredFeatures="http://www.w3.org/TR/SVG11/feature#BasicStructure" />
  <text x="20" y="277">http://www.w3.org/TR/SVG11/feature#BasicStructure</text>

  <!-- テスト: http://www.w3.org/TR/SVG11/feature#ContainerAttribute -->
  <rect class="ko" x="10" y="285" height="25" width="430" />
  <rect
    class="ok"
    x="10"
    y="285"
    height="25"
    width="430"
    requiredFeatures="http://www.w3.org/TR/SVG11/feature#ContainerAttribute" />
  <text x="20" y="302">
    http://www.w3.org/TR/SVG11/feature#ContainerAttribute
  </text>

  <!-- テスト: http://www.w3.org/TR/SVG11/feature#ConditionalProcessing -->
  <rect class="ko" x="10" y="310" height="25" width="430" />
  <rect
    class="ok"
    x="10"
    y="310"
    height="25"
    width="430"
    requiredFeatures="http://www.w3.org/TR/SVG11/feature#ConditionalProcessing" />
  <text x="20" y="327">
    http://www.w3.org/TR/SVG11/feature#ConditionalProcessing
  </text>

  <!-- テスト: http://www.w3.org/TR/SVG11/feature#Image -->
  <rect class="ko" x="10" y="335" height="25" width="430" />
  <rect
    class="ok"
    x="10"
    y="335"
    height="25"
    width="430"
    requiredFeatures="http://www.w3.org/TR/SVG11/feature#Image" />
  <text x="20" y="352">http://www.w3.org/TR/SVG11/feature#Image</text>

  <!-- テスト: http://www.w3.org/TR/SVG11/feature#Style -->
  <rect class="ko" x="10" y="360" height="25" width="430" />
  <rect
    class="ok"
    x="10"
    y="360"
    height="25"
    width="430"
    requiredFeatures="http://www.w3.org/TR/SVG11/feature#Style" />
  <text x="20" y="377">http://www.w3.org/TR/SVG11/feature#Style</text>

  <!-- テスト: http://www.w3.org/TR/SVG11/feature#ViewportAttribute -->
  <rect class="ko" x="10" y="385" height="25" width="430" />
  <rect
    class="ok"
    x="10"
    y="385"
    height="25"
    width="430"
    requiredFeatures="http://www.w3.org/TR/SVG11/feature#ViewportAttribute" />
  <text x="20" y="402">
    http://www.w3.org/TR/SVG11/feature#ViewportAttribute
  </text>

  <!-- テスト: http://www.w3.org/TR/SVG11/feature#Shape -->
  <rect class="ko" x="10" y="410" height="25" width="430" />
  <rect
    class="ok"
    x="10"
    y="410"
    height="25"
    width="430"
    requiredFeatures="http://www.w3.org/TR/SVG11/feature#Shape" />
  <text x="20" y="427">http://www.w3.org/TR/SVG11/feature#Shape</text>

  <!-- テスト: http://www.w3.org/TR/SVG11/feature#Text -->
  <rect class="ko" x="10" y="435" height="25" width="430" />
  <rect
    class="ok"
    x="10"
    y="435"
    height="25"
    width="430"
    requiredFeatures="http://www.w3.org/TR/SVG11/feature#Text" />
  <text x="20" y="452">http://www.w3.org/TR/SVG11/feature#Text</text>

  <!-- テスト: http://www.w3.org/TR/SVG11/feature#BasicText -->
  <rect class="ko" x="10" y="460" height="25" width="430" />
  <rect
    class="ok"
    x="10"
    y="460"
    height="25"
    width="430"
    requiredFeatures="http://www.w3.org/TR/SVG11/feature#BasicText" />
  <text x="20" y="477">http://www.w3.org/TR/SVG11/feature#BasicText</text>

  <!-- テスト: http://www.w3.org/TR/SVG11/feature#PaintAttribute -->
  <rect class="ko" x="10" y="485" height="25" width="430" />
  <rect
    class="ok"
    x="10"
    y="485"
    height="25"
    width="430"
    requiredFeatures="http://www.w3.org/TR/SVG11/feature#PaintAttribute" />
  <text x="20" y="502">http://www.w3.org/TR/SVG11/feature#PaintAttribute</text>

  <!-- テスト: http://www.w3.org/TR/SVG11/feature#BasicPaintAttribute -->
  <rect class="ko" x="10" y="510" height="25" width="430" />
  <rect
    class="ok"
    x="10"
    y="510"
    height="25"
    width="430"
    requiredFeatures="http://www.w3.org/TR/SVG11/feature#BasicPaintAttribute" />
  <text x="20" y="527">
    http://www.w3.org/TR/SVG11/feature#BasicPaintAttribute
  </text>

  <!-- テスト: http://www.w3.org/TR/SVG11/feature#OpacityAttribute -->
  <rect class="ko" x="10" y="535" height="25" width="430" />
  <rect
    class="ok"
    x="10"
    y="535"
    height="25"
    width="430"
    requiredFeatures="http://www.w3.org/TR/SVG11/feature#OpacityAttribute" />
  <text x="20" y="552">
    http://www.w3.org/TR/SVG11/feature#OpacityAttribute
  </text>

  <!-- テスト: http://www.w3.org/TR/SVG11/feature#GraphicsAttribute -->
  <rect class="ko" x="10" y="560" height="25" width="430" />
  <rect
    class="ok"
    x="10"
    y="560"
    height="25"
    width="430"
    requiredFeatures="http://www.w3.org/TR/SVG11/feature#GraphicsAttribute" />
  <text x="20" y="577">
    http://www.w3.org/TR/SVG11/feature#GraphicsAttribute
  </text>

  <!-- テスト: http://www.w3.org/TR/SVG11/feature#BasicGraphicsAttribute -->
  <rect class="ko" x="10" y="585" height="25" width="430" />
  <rect
    class="ok"
    x="10"
    y="585"
    height="25"
    width="430"
    requiredFeatures="http://www.w3.org/TR/SVG11/feature#BasicGraphicsAttribute" />
  <text x="20" y="602">
    http://www.w3.org/TR/SVG11/feature#BasicGraphicsAttribute
  </text>

  <!-- テスト: http://www.w3.org/TR/SVG11/feature#Marker -->
  <rect class="ko" x="10" y="610" height="25" width="430" />
  <rect
    class="ok"
    x="10"
    y="610"
    height="25"
    width="430"
    requiredFeatures="http://www.w3.org/TR/SVG11/feature#Marker" />
  <text x="20" y="627">http://www.w3.org/TR/SVG11/feature#Marker</text>

  <!-- テスト: http://www.w3.org/TR/SVG11/feature#ColorProfile -->
  <rect class="ko" x="10" y="635" height="25" width="430" />
  <rect
    class="ok"
    x="10"
    y="635"
    height="25"
    width="430"
    requiredFeatures="http://www.w3.org/TR/SVG11/feature#ColorProfile" />
  <text x="20" y="652">http://www.w3.org/TR/SVG11/feature#ColorProfile</text>

  <!-- テスト: http://www.w3.org/TR/SVG11/feature#Gradient -->
  <rect class="ko" x="10" y="660" height="25" width="430" />
  <rect
    class="ok"
    x="10"
    y="660"
    height="25"
    width="430"
    requiredFeatures="http://www.w3.org/TR/SVG11/feature#Gradient" />
  <text x="20" y="677">http://www.w3.org/TR/SVG11/feature#Gradient</text>

  <!-- テスト: http://www.w3.org/TR/SVG11/feature#Pattern -->
  <rect class="ko" x="10" y="685" height="25" width="430" />
  <rect
    class="ok"
    x="10"
    y="685"
    height="25"
    width="430"
    requiredFeatures="http://www.w3.org/TR/SVG11/feature#Pattern" />
  <text x="20" y="702">http://www.w3.org/TR/SVG11/feature#Pattern</text>

  <!-- テスト: http://www.w3.org/TR/SVG11/feature#Clip -->
  <rect class="ko" x="10" y="710" height="25" width="430" />
  <rect
    class="ok"
    x="10"
    y="710"
    height="25"
    width="430"
    requiredFeatures="http://www.w3.org/TR/SVG11/feature#Clip" />
  <text x="20" y="727">http://www.w3.org/TR/SVG11/feature#Clip</text>

  <!-- テスト: http://www.w3.org/TR/SVG11/feature#BasicClip -->
  <rect class="ko" x="10" y="735" height="25" width="430" />
  <rect
    class="ok"
    x="10"
    y="735"
    height="25"
    width="430"
    requiredFeatures="http://www.w3.org/TR/SVG11/feature#BasicClip" />
  <text x="20" y="752">http://www.w3.org/TR/SVG11/feature#BasicClip</text>

  <!-- テスト: http://www.w3.org/TR/SVG11/feature#Mask -->
  <rect class="ko" x="10" y="760" height="25" width="430" />
  <rect
    class="ok"
    x="10"
    y="760"
    height="25"
    width="430"
    requiredFeatures="http://www.w3.org/TR/SVG11/feature#Mask" />
  <text x="20" y="777">http://www.w3.org/TR/SVG11/feature#Mask</text>

  <!-- テスト: http://www.w3.org/TR/SVG11/feature#Filter -->
  <rect class="ko" x="10" y="785" height="25" width="430" />
  <rect
    class="ok"
    x="10"
    y="785"
    height="25"
    width="430"
    requiredFeatures="http://www.w3.org/TR/SVG11/feature#Filter" />
  <text x="20" y="802">http://www.w3.org/TR/SVG11/feature#Filter</text>

  <!-- テスト: http://www.w3.org/TR/SVG11/feature#BasicFilter -->
  <rect class="ko" x="10" y="810" height="25" width="430" />
  <rect
    class="ok"
    x="10"
    y="810"
    height="25"
    width="430"
    requiredFeatures="http://www.w3.org/TR/SVG11/feature#BasicFilter" />
  <text x="20" y="827">http://www.w3.org/TR/SVG11/feature#BasicFilter</text>

  <!-- テスト: http://www.w3.org/TR/SVG11/feature#DocumentEventsAttribute -->
  <rect class="ko" x="10" y="835" height="25" width="430" />
  <rect
    class="ok"
    x="10"
    y="835"
    height="25"
    width="430"
    requiredFeatures="http://www.w3.org/TR/SVG11/feature#DocumentEventsAttribute" />
  <text x="20" y="852">
    http://www.w3.org/TR/SVG11/feature#DocumentEventsAttribute
  </text>

  <!-- テスト: http://www.w3.org/TR/SVG11/feature#GraphicalEventsAttribute -->
  <rect class="ko" x="10" y="860" height="25" width="430" />
  <rect
    class="ok"
    x="10"
    y="860"
    height="25"
    width="430"
    requiredFeatures="http://www.w3.org/TR/SVG11/feature#GraphicalEventsAttribute" />
  <text x="20" y="877">
    http://www.w3.org/TR/SVG11/feature#GraphicalEventsAttribute
  </text>

  <!-- テスト: http://www.w3.org/TR/SVG11/feature#AnimationEventsAttribute -->
  <rect class="ko" x="10" y="885" height="25" width="430" />
  <rect
    class="ok"
    x="10"
    y="885"
    height="25"
    width="430"
    requiredFeatures="http://www.w3.org/TR/SVG11/feature#AnimationEventsAttribute" />
  <text x="20" y="902">
    http://www.w3.org/TR/SVG11/feature#AnimationEventsAttribute
  </text>

  <!-- テスト: http://www.w3.org/TR/SVG11/feature#Cursor -->
  <rect class="ko" x="10" y="910" height="25" width="430" />
  <rect
    class="ok"
    x="10"
    y="910"
    height="25"
    width="430"
    requiredFeatures="http://www.w3.org/TR/SVG11/feature#Cursor" />
  <text x="20" y="927">http://www.w3.org/TR/SVG11/feature#Cursor</text>

  <!-- テスト: http://www.w3.org/TR/SVG11/feature#Hyperlinking -->
  <rect class="ko" x="10" y="935" height="25" width="430" />
  <rect
    class="ok"
    x="10"
    y="935"
    height="25"
    width="430"
    requiredFeatures="http://www.w3.org/TR/SVG11/feature#Hyperlinking" />
  <text x="20" y="952">http://www.w3.org/TR/SVG11/feature#Hyperlinking</text>

  <!-- テスト: http://www.w3.org/TR/SVG11/feature#XlinkAttribute -->
  <rect class="ko" x="10" y="960" height="25" width="430" />
  <rect
    class="ok"
    x="10"
    y="960"
    height="25"
    width="430"
    requiredFeatures="http://www.w3.org/TR/SVG11/feature#XlinkAttribute" />
  <text x="20" y="977">http://www.w3.org/TR/SVG11/feature#XlinkAttribute</text>

  <!-- テスト: http://www.w3.org/TR/SVG11/feature#View -->
  <rect class="ko" x="10" y="1010" height="25" width="430" />
  <rect
    class="ok"
    x="10"
    y="1010"
    height="25"
    width="430"
    requiredFeatures="http://www.w3.org/TR/SVG11/feature#View" />
  <text x="20" y="1027">http://www.w3.org/TR/SVG11/feature#View</text>

  <!-- テスト: http://www.w3.org/TR/SVG11/feature#Script -->
  <rect class="ko" x="10" y="1035" height="25" width="430" />
  <rect
    class="ok"
    x="10"
    y="1035"
    height="25"
    width="430"
    requiredFeatures="http://www.w3.org/TR/SVG11/feature#Script" />
  <text x="20" y="1052">http://www.w3.org/TR/SVG11/feature#Script</text>

  <!-- テスト: http://www.w3.org/TR/SVG11/feature#Animation -->
  <rect class="ko" x="10" y="1060" height="25" width="430" />
  <rect
    class="ok"
    x="10"
    y="1060"
    height="25"
    width="430"
    requiredFeatures="http://www.w3.org/TR/SVG11/feature#Animation" />
  <text x="20" y="1077">http://www.w3.org/TR/SVG11/feature#Animation</text>

  <!-- テスト: http://www.w3.org/TR/SVG11/feature#Font -->
  <rect class="ko" x="10" y="1085" height="25" width="430" />
  <rect
    class="ok"
    x="10"
    y="1085"
    height="25"
    width="430"
    requiredFeatures="http://www.w3.org/TR/SVG11/feature#Font" />
  <text x="20" y="1102">http://www.w3.org/TR/SVG11/feature#Font</text>

  <!-- テスト: http://www.w3.org/TR/SVG11/feature#BasicFont -->
  <rect class="ko" x="10" y="1110" height="25" width="430" />
  <rect
    class="ok"
    x="10"
    y="1110"
    height="25"
    width="430"
    requiredFeatures="http://www.w3.org/TR/SVG11/feature#BasicFont" />
  <text x="20" y="1127">http://www.w3.org/TR/SVG11/feature#BasicFont</text>

  <!-- テスト: http://www.w3.org/TR/SVG11/feature#Extensibility -->
  <rect class="ko" x="10" y="1135" height="25" width="430" />
  <rect
    class="ok"
    x="10"
    y="1135"
    height="25"
    width="430"
    requiredFeatures="http://www.w3.org/TR/SVG11/feature#Extensibility" />
  <text x="20" y="1152">http://www.w3.org/TR/SVG11/feature#Extensibility</text>
</svg>
```

### CSS

```css
.ko {
  fill: #990000;
}

.ok {
  fill: #006600;
}

rect {
  stroke: black;
  stroke-width: 2px;
}

text {
  fill: white;
  font: 12px sans-serif;
}
```

### 結果

{{EmbedLiveSample("機能対応のテスト", "400", "400")}}

## 仕様書

{{Specifications}}
