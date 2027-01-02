---
title: "HTMLTableColElement: vAlign プロパティ"
short-title: vAlign
slug: Web/API/HTMLTableColElement/vAlign
l10n:
  sourceCommit: ca6052779ddca9f6d99665f12c39aa2d85d85733
---

{{APIRef("HTML DOM")}}

**`vAlign`** は {{domxref("HTMLTableColElement")}} インターフェイスのプロパティで、表の {{htmlelement("col")}} 列要素内でテキストを垂直方向に整列する方法を示す文字列です。

> [!NOTE]
> このプロパティは非推奨であり、列内のテキストを垂直方向に整列するには CSS を使用する必要があります。優先度が高い CSS の {{cssxref("vertical-align")}} プロパティを代わりに使用してください。
>
> {{htmlelement("td")}} は {{htmlelement("col")}} の子要素ではないため、{{HTMLElement("col")}} 要素に直接設定することはできません。`td:nth-child(n)` などを使用して列のセルを選択する必要があります（`n` は列番号です）。

## 値

許可された値は `"top"`、`"middle"`、`"bottom"`、`"baseline"` です。

- `top`
  - : 列の上端にテキストを整列します。代わりに `vertical-align: top` を使用してください。
- `center`
  - : 列内のテキストを垂直方向に中央揃えします。`middle` の同義語です。代わりに `vertical-align: middle` を使用してください。
- `middle`
  - : 列内のテキストを垂直方向に中央揃えします。代わりに `vertical-align: middle` を使用してください。
- `bottom`
  - : 列の下端にテキストを整列します。代わりに `vertical-align: bottom` を使用してください。
- `baseline`
  - : `top` に似ていますが、文字の一部がセルの外側に出ないよう、テキストのベースラインをできるだけ上端に近づけます。

## 例

CSS の `vertical-align` を使用してください。列の {{htmlelement("td")}} 要素は {{htmlelement("col")}} の子要素ではないため、{{HTMLElement("col")}} に直接設定することはできません。`td:nth-child(n)` などを使用してセルを選択する必要があります（`n` は列番号です）。

{{cssxref(":nth-child()")}} ページで[例](/ja/docs/Web/CSS/Reference/Selectors/:nth-child#表の列のスタイル設定)を参照できます。

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- {{cssxref("vertical-align")}}
- {{cssxref(":nth-child()")}}
- [学習: 表のスタイル設定](/ja/docs/Learn_web_development/Core/Styling_basics/Tables)
