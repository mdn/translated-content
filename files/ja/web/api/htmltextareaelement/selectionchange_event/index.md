---
title: "HTMLTextAreaElement: selectionchange イベント"
short-title: selectionchange
slug: Web/API/HTMLTextAreaElement/selectionchange_event
l10n:
  sourceCommit: 3869033353873623537ef2d810c1406a7299b49c
---

{{APIRef("Selection API")}}

**`selectionchange`** は[選択 API](/ja/docs/Web/API/Selection) のイベントで、{{HTMLElement("textarea")}} 要素内のテキストの選択範囲の広がりまたは方向が変化したとき、選択がキャレットであるか文字の範囲であるかにかかわらず発生します。

このイベントに関する一般的な情報は、[`HTMLInputElement`: `selectionchange` イベント](/ja/docs/Web/API/HTMLInputElement/selectionchange_event)を参照してください。

## 構文

このイベント名を {{domxref("EventTarget/addEventListener", "addEventListener()")}} で使用します。

```js-nolint
addEventListener("selectionchange", (event) => { })
```

または、インターフェイスの[イベントハンドラープロパティ](/ja/docs/Web/API/Document_Object_Model/Events#イベントハンドラープロパティの使用)に代入します。

```js-nolint
onselectionchange = (event) => { }
```

## イベント型

一般的な {{domxref("Event")}} です。

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}
