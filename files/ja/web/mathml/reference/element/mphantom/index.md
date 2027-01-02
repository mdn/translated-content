---
title: <mphantom>
slug: Web/MathML/Reference/Element/mphantom
l10n:
  sourceCommit: c263f06fa14ed56153e345006bb459c9df014b98
---

**`<mphantom>`** は [MathML](/ja/docs/Web/MathML) の要素で、不可視でレンダリングされますが、高さ、幅、ベースライン位置などの寸法は維持されます。

## 属性

この要素は、[グローバル MathML 属性](/ja/docs/Web/MathML/Reference/Global_attributes)を受け入れます。

## 例

```html
<math display="block">
  <mrow>
    <mi>x</mi>
    <mo>+</mo>
    <mphantom>
      <mi>y</mi>
      <mo>+</mo>
    </mphantom>
    <mi>z</mi>
  </mrow>
</math>
```

{{EmbedLiveSample("Examples")}}

## 技術的概要

<table class="properties">
  <tr>
    <th scope="row">
      <a href="/ja/docs/Web/Accessibility/ARIA/Reference/Roles">暗黙の ARIA ロール</a>
    </th>
    <td>
      なし
    </td>
  </tr>
</table>

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- {{ MathMLElement("mspace") }}
- {{ MathMLElement("mpadded") }}
