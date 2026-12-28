---
title: "HTMLTableElement: bgColor プロパティ"
short-title: bgColor
slug: Web/API/HTMLTableElement/bgColor
l10n:
  sourceCommit: ca6052779ddca9f6d99665f12c39aa2d85d85733
---

{{APIRef("HTML DOM")}}

**`bgcolor`** は {{domxref("HTMLTableElement")}} のプロパティで、この表の背景色を表します。

> [!NOTE]
> この属性は使用しないでください。代わりに、 CSS の {{cssxref("background-color")}} プロパティをその要素の [`style`](/ja/docs/Web/API/HTMLElement/style) オブジェクトで変更するか、スタイルルールを使用するかしてください。

## 値

色の値を表す文字列です。

`null` 値に設定すると、その `null` 値は空文字列 (`""`) に変換されるため、`elt.bgColor = null` は `elt.bgColor = ""` と等価になります。

## 例

```js
// 表の背景色をライトブルーに設定
const t = document.getElementById("TableA");
t.bgColor = "lightblue";
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- {{cssxref("background-color")}}
