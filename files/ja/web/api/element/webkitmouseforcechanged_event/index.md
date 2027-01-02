---
title: "Element: webkitmouseforcechanged イベント"
short-title: webkitmouseforcechanged
slug: Web/API/Element/webkitmouseforcechanged_event
l10n:
  sourceCommit: 195b87dbb0e63aab27700b606fc96c4cd7982f64
---

{{APIRef("Force Touch Events")}}{{Non-standard_header}}

標準外の **`webkitmouseforcechanged`** イベントは、トラックパッド/タッチ画面の圧力が変化するたびに Safari によって発生します。

**`webkitmouseforcechanged`** は私有の WebKit 固有のイベントで、Apple が[タッチ圧力イベント](/ja/docs/Web/API/Force_Touch_events)機能に対応するために導入しました。

このイベントは {{domxref("Element/mousedown_event", "mousedown")}} イベントの後に発生し始め、{{domxref("Element/mouseup_event", "mouseup")}} イベントが発生する前に停止します。

## 構文

このイベント名を {{domxref("EventTarget/addEventListener", "addEventListener()")}} で使用してください。

```js-nolint
addEventListener("webkitmouseforcechanged", (event) => { })
```

または、インターフェイスの[イベントハンドラープロパティ](/ja/docs/Web/API/Document_Object_Model/Events#onevent_プロパティの使用)に代入します。

```js-nolint
onwebkitmouseforcechanged = (event) => { }
```

## イベント型

{{domxref("MouseEvent")}} です。{{domxref("UIEvent")}} および {{domxref("Event")}} を継承しています。

{{InheritanceDiagram("MouseEvent")}}

## 仕様書

_どの仕様書にも含まれていません。_ Apple は[Mac Developer Library で説明しています](https://developer.apple.com/library/archive/documentation/AppleApplications/Conceptual/SafariJSProgTopics/RespondingtoForceTouchEventsfromJavaScript.html)。

## ブラウザーの互換性

{{Compat}}

## 関連情報

- [学習: イベント入門](/ja/docs/Learn_web_development/Core/Scripting/Events)
- {{domxref("Element/webkitmouseforcewillbegin_event", "webkitmouseforcewillbegin")}}
- {{domxref("Element/webkitmouseforcedown_event", "webkitmouseforcedown")}}
- {{domxref("Element/webkitmouseforceup_event", "webkitmouseforceup")}}
