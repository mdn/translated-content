---
title: "HTMLImageElement: hspace プロパティ"
short-title: hspace
slug: Web/API/HTMLImageElement/hspace
l10n:
  sourceCommit: ca6052779ddca9f6d99665f12c39aa2d85d85733
---

{{APIRef("HTML DOM")}}

**`hspace`** は {{domxref("HTMLImageElement")}} インターフェイスの非推奨プロパティで、ページをレイアウトする際に {{HTMLElement("img")}} 要素の左右に何ピクセル分の空きを残すかを指定します。これは `<img>` 要素の [`hspace`](/ja/docs/Web/HTML/Reference/Elements/img#hspace) コンテンツ属性を反映します。

代わりに、CSS プロパティの {{cssxref("margin")}} または個別指定プロパティを使用して、画像の周囲に余白を設定できます。

## 値

画像の左側と右側に適用する水平方向のマージンの幅をピクセル単位で指定する整数値です。

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- {{cssxref("margin")}}
- {{domxref("HTMLImageElement.vspace")}}
