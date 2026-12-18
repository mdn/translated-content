---
title: <mroot>
slug: Web/MathML/Reference/Element/mroot
l10n:
  sourceCommit: c263f06fa14ed56153e345006bb459c9df014b98
---

**`<mroot>`** は [MathML](/ja/docs/Web/MathML) の要素で、明示的な根指数を持つ累乗根を表示するために使用します。引数は 2 つで、構文は `<mroot> 基数 根指数 </mroot>` です。

## 属性

この要素は、[グローバル MathML 属性](/ja/docs/Web/MathML/Reference/Global_attributes)を受け入れます。

## 例

```html
<math display="block">
  <mroot>
    <mi>x</mi>
    <mn>3</mn>
  </mroot>
</math>
```

{{EmbedLiveSample('Examples')}}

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

- {{ MathMLElement("msqrt") }} （根指数のない平方根）
