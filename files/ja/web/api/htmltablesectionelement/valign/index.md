---
title: "HTMLTableSectionElement: vAlign プロパティ"
short-title: vAlign
slug: Web/API/HTMLTableSectionElement/vAlign
l10n:
  sourceCommit: ca6052779ddca9f6d99665f12c39aa2d85d85733
---

{{APIRef("HTML DOM")}}

**`vAlign`** は {{domxref("HTMLTableSectionElement")}} インターフェイスのプロパティで、{{htmlelement("thead")}}、{{htmlelement("tbody")}}、{{htmlelement("tfoot")}} の表セクション内でテキストを垂直方向に整列する方法を示す文字列です。個々の行やセルで上書きすることができます。

> [!NOTE]
> このプロパティは非推奨です。代わりに CSS の {{cssxref("vertical-align")}} プロパティを使用して、セクション内のセルのテキストを垂直方向に整列させてください。

## 値

文字列で、許可された値は `"top"`、`"middle"`、`"bottom"`、`"baseline"` です。

- `top`
  - : セルの上端にテキストを整列します。代わりに `vertical-align: top` を使用してください。
- `center`
  - : セル内のテキストを垂直方向に中央揃えします。`middle` の同義語です。代わりに `vertical-align: middle` を使用してください。
- `middle`
  - : セル内のテキストを垂直方向に中央揃えします。代わりに `vertical-align: middle` を使用してください。
- `bottom`
  - : セルの下端にテキストを整列します。代わりに `vertical-align: bottom` を使用してください。
- `baseline`
  - : `top` に似ていますが、文字の一部がセルの外側に出ないよう、テキストのベースラインをできるだけ上端に近づけます。

## 例

CSS の {{cssxref("vertical-align")}} を代わりに使用してください。優先度が高くなる例として、[表のセル内での垂直方向の配置](/ja/docs/Web/CSS/Reference/Properties/vertical-align#表のセル内での垂直方向の配置)を参照してください。

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- {{cssxref("vertical-align")}}
- [学習: 表のスタイル設定](/ja/docs/Learn_web_development/Core/Styling_basics/Tables)
