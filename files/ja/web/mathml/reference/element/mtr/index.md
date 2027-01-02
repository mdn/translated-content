---
title: <mtr>
slug: Web/MathML/Reference/Element/mtr
l10n:
  sourceCommit: 702cd9e4d2834e13aea345943efc8d0c03d92ec9
---

**`<mtr>`** は [MathML](/ja/docs/Web/MathML) の要素で、表または行列の行を表します。{{ MathMLElement("mtable") }} 要素内にのみ出現し、その子要素はセルを表す {{ MathMLElement("mtd") }} 要素です。この要素は、[HTML](/ja/docs/Web/HTML) の {{ HTMLElement("tr") }} 要素に似ています。

## 属性

この要素の属性には、[グローバル MathML 属性](/ja/docs/Web/MathML/Reference/Global_attributes)があります。一部のブラウザーでは、以下の属性にも対応しています。

- `columnalign` {{Non-standard_Inline}}
  - : この行について、{{ MathMLElement("mtable") }} で指定されたセルの水平方向の揃えを上書きします。スペース区切りの複数の値を指定でき、対応する列に適用されます（例: `columnalign="left center right"`）。指定可能な値は `left`、`center`、`right`です。
- `rowalign` {{Non-standard_Inline}}
  - : この行について、{{ MathMLElement("mtable") }} で指定されたセルの垂直方向の揃えを上書きします。指定可能な値は `axis`、`baseline`、`bottom`、`center`、`top`です。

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

- {{ MathMLElement("mtable") }}
- {{ MathMLElement("mtd") }}
