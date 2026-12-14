---
title: stroke-opacity
slug: Web/SVG/Reference/Attribute/stroke-opacity
l10n:
  sourceCommit: 3c83d88f02f33f4066224e9f624a17dd2a0b0d19
---

**`stroke-opacity`** 属性は、図形のストロークに適用されるペイントサーバー（色、グラデーション、パターンなど）の不透明度を定義するプレゼンテーション属性です。

> [!NOTE]
> プレゼンテーション属性であるため、`stroke-opacity` には対応する CSS プロパティ {{cssxref("stroke-opacity")}}があります。両方が指定された場合、CSS プロパティが優先されます。

この属性は以下の SVG 要素で使用できます。

- {{SVGElement('circle')}}
- {{SVGElement('ellipse')}}
- {{SVGElement('path')}}
- {{SVGElement('line')}}
- {{SVGElement('polygon')}}
- {{SVGElement('polyline')}}
- {{SVGElement('rect')}}
- {{SVGElement('text')}}
- {{SVGElement('textPath')}}
- {{SVGElement('tspan')}}

## 例

```css hidden
html,
body,
svg {
  height: 100%;
}
```

```html
<svg viewBox="0 0 40 10" xmlns="http://www.w3.org/2000/svg">
  <!-- ストロークの既定の不透明度: 1 -->
  <circle cx="5" cy="5" r="4" stroke="green" />

  <!-- 数値によるストロークの不透明度 -->
  <circle cx="15" cy="5" r="4" stroke="green" stroke-opacity="0.7" />

  <!-- パーセントによるストロークの不透明度 -->
  <circle cx="25" cy="5" r="4" stroke="green" stroke-opacity="50%" />

  <!-- CSS プロパティによるストロークの不透明度 -->
  <circle cx="35" cy="5" r="4" stroke="green" style="stroke-opacity: .3;" />
</svg>
```

{{EmbedLiveSample("例", "100%", 150)}}

## 使用上のメモ

<table class="properties">
  <tbody>
    <tr>
      <th scope="row">値</th>
      <td>
        <code>[0-1]</code> |
        <strong
          ><a href="/ja/docs/Web/SVG/Guides/Content_type#paint"
            >&#x3C;percentage></a
          ></strong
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

ストロークは図形の塗りの一部を覆うため、`1` 以外の不透明度を持つストロークでは下側の塗りが部分的に表示されます。この効果を避けるには、{{SVGAttr("opacity")}} 属性で全体の不透明度を適用するか、{{SVGAttr("paint-order")}} 属性で塗りの後ろにストロークを配置することができます。

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- CSS の {{cssxref("stroke-opacity")}} プロパティ
