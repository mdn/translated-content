---
title: "HTMLTableRowElement: align プロパティ"
short-title: align
slug: Web/API/HTMLTableRowElement/align
l10n:
  sourceCommit: ca6052779ddca9f6d99665f12c39aa2d85d85733
---

{{APIRef("HTML DOM")}}

**`align`** は {{domxref("HTMLTableRowElement")}} インターフェイスのプロパティで、{{htmlelement("tr")}} の表の行内でテキストを水平方向に整列する方法を示す文字列です。個々のセルで上書きすることができます。

> [!NOTE]
> このプロパティは非推奨であり、セル内のテキストを水平方向に整列するには CSS を使用する必要があります。優先度が高い CSS の {{cssxref("text-align")}} プロパティを代わりに使用してください。

## 値

許可される値は次のとおりです。

- `left`
  - : テキストを左揃えにします。代わりに `text-align: left` を使用してください。
- `right`
  - : テキストを右揃えにします。代わりに `text-align: right` を使用してください。
- `center`
  - : セル内のテキストを中央揃えします。代わりに `text-align: center` を使用してください。
- `justify`
  - : セル全体にテキストを広げます。代わりに `text-align: justify` を使用してください。
- `char`
  - : 完全には対応されていません。指定した文字にテキストを揃えます。対応している場合は、文字列を単一の文字とする `text-align: <string>` を使用してください。

## 例

代わりに CSS の `text-align` を使用してください。{{cssxref("text-align")}} ページで[表の整列の例](/ja/docs/Web/CSS/Reference/Properties/text-align#表の整列)を参照できます。

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- {{cssxref("text-align")}}
- [学習: 表のスタイル設定](/ja/docs/Learn_web_development/Core/Styling_basics/Tables)
