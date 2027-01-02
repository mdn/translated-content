---
title: "HTMLTableCellElement: bgColor プロパティ"
short-title: bgColor
slug: Web/API/HTMLTableCellElement/bgColor
l10n:
  sourceCommit: ca6052779ddca9f6d99665f12c39aa2d85d85733
---

{{APIRef("HTML DOM")}}

**`HTMLTableCellElement.bgColor`** プロパティは、セルの背景色を設定するため、または存在する場合は古い [`bgColor`](/ja/docs/Web/HTML/Reference/Elements/td#bgcolor) 属性の値を取得するために使用されます。

> [!NOTE]
> このプロパティは非推奨となっており、背景色の設定には CSS を使用すべきです。代わりに {{cssxref("background-color")}} プロパティを使用してください。

## 値

以下の値型のどちらかを使用できます。

- 名前付き色、たとえば `red` や `blue`
- 16 進コード、たとえば, `#0000dd` や `#00d`

> [!NOTE]
> ここで受け入れられる値は、CSS の色値の一部に限定されています。{{cssxref("named-color")}} および 3 桁または 6 桁の {{cssxref("hex-color")}}（アルファチャンネルなし）のみが使用可能です。CSS ではすべての HTML 色値が有効ですが、その逆は当てはまりません。

## 例

代わりに CSS の `background-color` を使用してください。[HTML の表要素で `background-color` を使用する例](/ja/docs/Web/CSS/Reference/Properties/background-color#表への色付け) は、{{cssxref("background-color")}} ページにあります。

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- {{domxref("HTMLTableRowElement.bgColor")}}
