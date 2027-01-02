---
title: <mover>
slug: Web/MathML/Reference/Element/mover
l10n:
  sourceCommit: 7cabe7010a0ccfcf587ddac1571963eba102090d
---

**`<mover>`** は [MathML](/ja/docs/Web/MathML) の要素で、式の上にアクセントまたはリミットを付けるために使用します。構文は `<mover> 基数 真上付き文字 </mover>` です。

## 属性

この要素の属性には、[グローバル MathML 属性](/ja/docs/Web/MathML/Reference/Global_attributes)に加え、以下の属性があります。

- `accent`
  - : オーバースクリプトをアクセントとして扱うか（本体の近くに大きく描画するか）を示す [`<boolean>`](/ja/docs/Web/MathML/Reference/Values#mathml_固有の型)です。

## 例

```html
<math display="block">
  <mover accent="true">
    <mrow>
      <mi>x</mi>
      <mo>+</mo>
      <mi>y</mi>
      <mo>+</mo>
      <mi>z</mi>
    </mrow>
    <mo>&#x23DE;<!--TOP CURLY BRACKET--></mo>
  </mover>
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

## 関連情報

- {{ MathMLElement("munder") }} （真下付き）
- {{ MathMLElement("munderover") }} （真下付きと真上付きの組）
