---
title: "HTMLTextAreaElement: select イベント"
short-title: select
slug: Web/API/HTMLTextAreaElement/select_event
l10n:
  sourceCommit: 3869033353873623537ef2d810c1406a7299b49c
---

{{APIRef("HTML DOM")}}

**`select`** は {{domxref("HTMLTextAreaElement")}} インターフェイスのイベントで、選択範囲の拡張または方向がプログラムによって変更されたとき、またはユーザーがテキストを選択したときに発生します。

このイベントに関する一般的な情報は、[`HTMLInputElement`: `select` イベント](/ja/docs/Web/API/HTMLInputElement/select_event)を参照してください。

## 構文

このイベント名を {{domxref("EventTarget/addEventListener", "addEventListener()")}} で使用します。

```js-nolint
addEventListener("select", (event) => { })
```

または、インターフェイスの[イベントハンドラープロパティ](/ja/docs/Web/API/Document_Object_Model/Events#イベントハンドラープロパティの使用)に代入します。

```js-nolint
onselect = (event) => { }
```

## イベント型

一般的な {{domxref("Event")}} です。

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}
