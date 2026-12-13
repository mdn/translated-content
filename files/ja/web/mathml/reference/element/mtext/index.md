---
title: <mtext>
slug: Web/MathML/Reference/Element/mtext
l10n:
  sourceCommit: 7cabe7010a0ccfcf587ddac1571963eba102090d
---

**`<mtext>`** は [MathML](/ja/docs/Web/MathML) の要素で、コメントや注釈などの表記の意味を*もたない*任意のテキストをレンダリングするために使用されます。

表記の意味つきでテキストを表示するには、代わりに {{ MathMLElement("mi") }}、{{ MathMLElement("mn") }}、{{ MathMLElement("mo") }}、{{ MathMLElement("ms") }} を使用してください。

## 属性

この属性は[グローバル MathML 属性](/ja/docs/Web/MathML/Reference/Global_attributes)を受け入れます。

## 例

```html
<math display="block">
  <mtext>ピタゴラスの定理</mtext>
</math>

<math display="block">
  <mtext>/* ここにコメント */</mtext>
</math>
```

{{ EmbedLiveSample('examples', 700, 200, "", "") }}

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
