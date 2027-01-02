---
title: <merror>
slug: Web/MathML/Reference/Element/merror
l10n:
  sourceCommit: 7cabe7010a0ccfcf587ddac1571963eba102090d
---

**`<merror>`** は [MathML](/ja/docs/Web/MathML) の要素で、コンテンツをエラーメッセージとして表示するために使用します。この要素は、他の入力から MathML を生成するプログラムが構文エラーを報告するための標準的な方法を提供することを目的としています。

## 属性

この要素は、[グローバル MathML 属性](/ja/docs/Web/MathML/Reference/Global_attributes)を受け入れます。

## 例

次の例では、LaTeX のような入力の構文解析エラーを示すために `<merror>` を使用しています。

```html
<math display="block">
  <mfrac>
    <merror>
      <mtext>Syntax error: \frac{1}</mtext>
    </merror>
    <mn>3</mn>
  </mfrac>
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
