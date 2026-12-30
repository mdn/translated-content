---
title: <mtd>
slug: Web/MathML/Reference/Element/mtd
l10n:
  sourceCommit: 7cabe7010a0ccfcf587ddac1571963eba102090d
---

**`<mtd>`** は [MathML](/ja/docs/Web/MathML) の要素で、表または行列のセルを表します。{{ MathMLElement("mtr") }} 要素内にのみ出現できます。この要素は、[HTML](/ja/docs/Web/HTML) の {{ HTMLElement("td") }} 要素に似ています。

## 属性

この要素の属性には、[グローバル MathML 属性](/ja/docs/Web/MathML/Reference/Global_attributes)に加え、以下の属性があります。

- `columnspan`
  - : セルが占める列数を示す非負の整数値です。
- `rowspan`
  - : セルが占める行数を示す非負の整数値です。

一部のブラウザーでは、以下の属性にも対応しています。

- `columnalign` {{Non-standard_Inline}}
  - : このセルの水平方向の揃えを指定し、{{ MathMLElement("mtable") }} または {{ MathMLElement("mtr") }} で指定された値を上書きします。
    指定可能な値は `left`、`center`、`right`です。
- `rowalign` {{Non-standard_Inline}}
  - : このセルの垂直方向の揃えを指定し、{{ MathMLElement("mtable") }} または {{ MathMLElement("mtr") }} で指定された値を上書きします。
    指定可能な値は `axis`、`baseline`、`bottom`、`center`、`top`です。

## 例

### mtable、mrow、mtr、mtd を使用した行列

```html
<math display="block">
  <mfrac>
    <mi>A</mi>
    <mn>2</mn>
  </mfrac>
  <mo>=</mo>
  <mrow>
    <mo>(</mo>
    <mtable>
      <mtr>
        <mtd><mn>1</mn></mtd>
        <mtd><mn>2</mn></mtd>
        <mtd><mn>3</mn></mtd>
      </mtr>
      <mtr>
        <mtd><mn>4</mn></mtd>
        <mtd><mn>5</mn></mtd>
        <mtd><mn>6</mn></mtd>
      </mtr>
      <mtr>
        <mtd><mn>7</mn></mtd>
        <mtd><mn>8</mn></mtd>
        <mtd><mn>9</mn></mtd>
      </mtr>
    </mtable>
    <mo>)</mo>
  </mrow>
</math>
```

{{EmbedLiveSample('matrix_using_mtable_mrow_mtr_and_mtd')}}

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
- {{ MathMLElement("mtr") }}
