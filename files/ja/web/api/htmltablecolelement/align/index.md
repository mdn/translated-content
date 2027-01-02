---
title: "HTMLTableColElement: align プロパティ"
short-title: align
slug: Web/API/HTMLTableColElement/align
l10n:
  sourceCommit: ca6052779ddca9f6d99665f12c39aa2d85d85733
---

{{APIRef("HTML DOM")}}

**`align`** は {{domxref("HTMLTableColElement")}} インターフェイスのプロパティで、表の {{htmlelement("col")}} 列要素内でテキストを水平方向に整列する方法を示す文字列です。

> [!NOTE]
> このプロパティは非推奨であり、列内のテキストを水平方向に整列するには CSS を使用する必要があります。優先度が高い CSS の {{cssxref("text-align")}} プロパティを代わりに使用してください。
>
> {{htmlelement("td")}} は {{htmlelement("col")}} の子要素ではないため、{{HTMLElement("col")}} 要素に直接設定することはできません。`td:nth-last-child(n)` などを使用して列のセルを選択する必要があります（`n` は末尾から数えた列番号です）。

## 値

許可される値は次のとおりです。

- `left`
  - : テキストを左揃えにします。代わりに {{HTMLElement("td")}} または {{HTMLElement("th")}} に直接 `text-align: left` を適用してください。
- `right`
  - : テキストを右揃えにします。代わりに `<td>` または `<th>` に直接 `text-align: right` を適用してください。
- `center`
  - : セル内のテキストを中央揃えします。代わりに `text-align: center` を使用してください。

## 例

{{htmlelement("td")}} 要素と {{htmlelement("th")}} 要素に CSS の `text-align` を使用してください。列の {{htmlelement("td")}} 要素は {{htmlelement("col")}} の子要素ではないため、{{HTMLElement("col")}} 要素に HTML の `align` 属性や CSS の `text-align` プロパティを設定しても効果はありません。代わりに、[`:is(td, tr):nth-child(n)`](/ja/docs/Web/CSS/Reference/Selectors/:nth-child)（`n` は列番号）などを使用して列のセルを選択してください。

{{cssxref(":nth-child()")}} ページで[例](/ja/docs/Web/CSS/Reference/Selectors/:nth-child#表の列のスタイル設定)を参照できます。

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- {{cssxref("text-align")}}
- {{cssxref(":nth-child()")}}
- {{cssxref(":nth-last-child()")}}
- [学習: 表のスタイル設定](/ja/docs/Learn_web_development/Core/Styling_basics/Tables)
