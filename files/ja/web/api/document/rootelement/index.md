---
title: "Document: rootElement プロパティ"
short-title: rootElement
slug: Web/API/Document/rootElement
l10n:
  sourceCommit: ae380dd2b211ab497e064d4074ff81e71cb91a00
---

{{ApiRef("DOM")}}

**`rootElement`** は {{domxref("Document")}} インターフェイスの読み取り専用プロパティで、{{SVGElement("svg")}} 要素の場合は {{domxref("document")}} のルート要素である {{domxref("Element")}} を返し、それ以外の場合は `null` を返します。すべての文書のルート要素を返す {{domxref("Document.documentElement")}} に置き換えられて非推奨になりました。

## 値

{{SVGElement("svg")}} 要素の場合は {{domxref("document")}} のルート要素で、それ以外の場合は `null` です。

文書が空ではない SVG 要素の場合、`rootElement` は {{domxref("SVGSVGElement")}} となり、 `documentElement` と同じものになります。

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}
