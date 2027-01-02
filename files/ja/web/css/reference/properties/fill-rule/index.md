---
title: "`fill-rule` プロパティ"
short-title: fill-rule
slug: Web/CSS/Reference/Properties/fill-rule
l10n:
  sourceCommit: 880c2c4b113c6fe127ca3ae3603a56ef7a2eb9a6
---

**`fill-rule`** は [CSS](/ja/docs/Web/CSS) のプロパティで、SVG 図形のキャンバスのどの部分を、塗りつぶし対象である図形の内側とみなすかを決めるルールを定義します。これが存在する場合、要素の {{SVGAttr("fill-rule")}} 属性よりも優先されます。

`fill-rule` は、図形のどの領域を「図形の内側」とみなすかを明確にします。図形の内部をどのように決定するかをブラウザーに指示するために設定できる 2 つの値を提供します。円と同様に、交差するパスが存在しない図形の場合、塗りつぶす図形の内部境界は直感的に明らかです。交差するパスを含む複雑な図形（ベン図など）や、他のパスを囲むパス（ドーナツなど）は、図形のどの領域が図形の「内部」であり、{{cssxref("fill")}} プロパティによって塗りつぶすべきかを判断することが難しいため、このプロパティを使用すると便利です。

> [!NOTE]
> `fill-rule` プロパティは、 {{SVGElement("svg")}} に含まれる {{SVGElement("path")}}、{{SVGElement("polygon")}}、 {{SVGElement("polyline")}}、{{SVGElement("text")}}、{{SVGElement("textPath")}}、{{SVGElement("tspan")}} 要素に適用されます。他の SVG 要素、HTML 要素、または擬似要素には適用されません。

## 構文

```css
/* キーワード値 */
fill-rule: evenodd;
fill-rule: nonzero;

/* グローバル値 */
fill-rule: inherit;
fill-rule: initial;
fill-rule: revert;
fill-rule: revert-layer;
fill-rule: unset;
```

### 値

このプロパティは、以下のキーワード値のいずれかとして指定します。

- `nonzero`
  - : 図形内の各点について、図形の外縁より先まで届くようにランダムな方向へ光線を引きます。光線が図形を横切る箇所を調べます。カウントを 0 から始め、パスの区間が光線を左から右へ横切るたびに 1 を加え、右から左へ横切るたびに 1 を引きます。交差を数えた結果が 0 の場合、その点はパスの外側にあります。それ以外の場合は、内側にあります。

- `evenodd`
  - : 塗りつぶしルールのボックス内の各点から、ランダムな方向に光線を引きます。その図形のパス区間と光線が交差する回数を数えます。回数が奇数の場合、その点は内側にあり、偶数の場合は外側にあります。0 は偶数とみなします。

## 公式定義

{{CSSInfo}}

## 形式文法

{{csssyntax}}

## 例

### SVG 要素の塗りつぶしルールを定義

この例では、`fill-rule` の宣言方法、プロパティの効果、および CSS `fill-rule` プロパティが `fill-rule` 属性よりも優先される仕組みについて示しています。

#### HTML

SVG {{SVGElement("polygon")}} および {{SVGElement("path")}} 要素を使用して定義された 2 つの複雑な形状を持つ SVG を定義します。多角形には SVG `fill-rule` 属性が `evenodd` に設定され、星形のパスは既定の `nonzero` に設定されています。行を表示するには、SVG の {{SVGAttr("stroke")}} 属性を使用して概要を `red` に設定します（代わりに {{CSSXRef("stroke")}} プロパティを使用することもできます）。

```html hidden
<p>元の SVG</p>
```

```html
<svg viewBox="0 0 220 120" xmlns="http://www.w3.org/2000/svg">
  <polygon
    points="180,10 150,100 220,40 140,40 210,100"
    stroke="red"
    fill-rule="evenodd" />
  <path
    d="M 10,5 l 90,0 -80,80 0,-60 80,80 -90,0 z"
    stroke="red"
    fill-rule="nonzero" />
</svg>
```

```html hidden
<p><code>fill-rule: nonzero;</code></p>
<svg viewBox="0 0 220 120" xmlns="http://www.w3.org/2000/svg">
  <polygon
    points="180,10 150,100 220,40 140,40 210,100"
    stroke="red"
    fill-rule="evenodd" />
  <path
    d="M 10,5 l 90,0 -80,80 0,-60 80,80 -90,0 z"
    stroke="red"
    fill-rule="nonzero" />
</svg>
<p><code>fill-rule: evenodd;</code></p>
<svg viewBox="0 0 220 120" xmlns="http://www.w3.org/2000/svg">
  <polygon
    points="180,10 150,100 220,40 140,40 210,100"
    stroke="red"
    fill-rule="evenodd" />
  <path
    d="M 10,5 l 90,0 -80,80 0,-60 80,80 -90,0 z"
    stroke="red"
    fill-rule="nonzero" />
</svg>
```

上記の SVG は 3 回繰り返されていますが、簡潔にするため 1 つのコピーのみを示しています。

#### CSS

最初の SVG に内包されている図形には CSS は適用されていません。 2 つ目の SVG 内の図形は、 `nonzero` 値を使用するように設定します。 3 つ目の SVG では、入れ子になっているすべての図形が `evenodd` に設定されています。

```css hidden
svg {
  border: 1px solid;
  height: calc(33vh - 2.5em);
  margin-bottom: 10px;
}
p {
  margin: 0;
}
```

```css
svg:nth-of-type(2) > * {
  fill-rule: nonzero;
}
svg:nth-of-type(3) > * {
  fill-rule: evenodd;
}
```

#### 結果

{{EmbedLiveSample("Defining the fill rules for SVG elements", "300", "540")}}

`fill-rule` の値が `nonzero` の場合、図形の「内部」は図形全体になります。 `evenodd` の値は、一部の空間を空として定義します。最初の画像は、属性として含まれている `fill-rule` をレンダリングしています。CSS で `fill-rule` を宣言すると、2 つ目と 3 つ目の画像の属性値が上書きされます。

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- SVG の {{SVGAttr("fill-rule")}} 属性
- プレゼンテーションプロパティ: `fill-rule`, {{cssxref("clip-rule")}}, {{cssxref("color-interpolation-filters")}}, {{cssxref("fill-opacity")}}, {{cssxref("fill")}}, {{cssxref("marker-end")}}, {{cssxref("marker-mid")}}, {{cssxref("marker-start")}}, {{cssxref("shape-rendering")}}, {{cssxref("stop-color")}}, {{cssxref("stop-opacity")}}, {{cssxref("stroke")}}, {{cssxref("stroke-dasharray")}}, {{cssxref("stroke-dashoffset")}}, {{cssxref("stroke-linecap")}}, {{cssxref("stroke-linejoin")}}, {{cssxref("stroke-miterlimit")}}, {{cssxref("stroke-opacity")}}, {{cssxref("stroke-width")}}, {{cssxref("text-anchor")}}, {{cssxref("vector-effect")}}
- {{cssxref("opacity")}}
- {{cssxref("background-color")}}
- {{cssxref("color_value", "&lt;color>")}}
- {{cssxref("basic-shape")}} データ型
