---
title: "HTMLTableRowElement: bgColor プロパティ"
short-title: bgColor
slug: Web/API/HTMLTableRowElement/bgColor
l10n:
  sourceCommit: ca6052779ddca9f6d99665f12c39aa2d85d85733
---

{{APIRef("HTML DOM")}}

**`HTMLTableRowElement.bgColor`** プロパティは、行の背景色を設定するため、または存在する場合は古い [`bgColor`](/ja/docs/Web/HTML/Reference/Elements/tr#bgcolor) 属性の値を取得するために使用されます。

> [!NOTE]
> このプロパティは非推奨であり、背景色の設定には CSS を使用する必要があります。代わりに {{cssxref("background-color")}} プロパティを使用してください。

## 値

次のいずれかの値型を使用できます。

- 名前付き色（`red` や `blue` など）
- 16 進コード（`#0000dd` など）

> [!NOTE]
> ここで受け入れられる値は CSS の色値の一部です。HTML の色値は CSS で再利用できますが、その逆はできません。未知の色は意図したものとは異なる表示になる可能性があります。

## 例

代わりに CSS の `background-color` を使用してください。{{cssxref("background-color")}} ページで[例](/ja/docs/Web/CSS/Reference/Properties/background-color#表への色付け)を参照できます。

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- {{domxref("HTMLTableCellElement.bgColor")}}
