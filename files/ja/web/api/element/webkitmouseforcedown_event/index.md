---
title: "Element: webkitmouseforcedown イベント"
short-title: webkitmouseforcedown
slug: Web/API/Element/webkitmouseforcedown_event
l10n:
  sourceCommit: 195b87dbb0e63aab27700b606fc96c4cd7982f64
---

{{APIRef("Force Touch Events")}}{{Non-standard_header}}

要素で{{domxref("Element.mousedown_event", "mousedown")}}イベントが発生した後、マウスまたはトラックパッドのボタンに十分な圧力がかかり、「圧力クリック」と認定された場合、Safari は要素に **`webkitmouseforcedown`** イベントの送信を開始します。

**`webkitmouseforcedown`** は WebKit 固有のイベントです。これは[タッチ圧力イベント](/ja/docs/Web/API/Force_Touch_events)機能の一部です。

## 構文

このイベント名を {{domxref("EventTarget/addEventListener", "addEventListener()")}} で使用してください。

```js-nolint
addEventListener("webkitmouseforcedown", (event) => { })
```

または、インターフェイスの[イベントハンドラープロパティ](/ja/docs/Web/API/Document_Object_Model/Events#onevent_プロパティの使用)に代入します。

```js-nolint
onwebkitmouseforcedown = (event) => { }
```

## イベント型

{{domxref("MouseEvent")}} です。 {{domxref("UIEvent")}} および {{domxref("Event")}} を継承しています。

{{InheritanceDiagram("MouseEvent")}}

## 仕様書

_どの仕様書にも含まれていません。_ Apple は [Mac Developer Library で説明しています](https://developer.apple.com/library/archive/documentation/AppleApplications/Conceptual/SafariJSProgTopics/RespondingtoForceTouchEventsfromJavaScript.html)。

## ブラウザーの互換性

{{Compat}}

## 関連情報

- [学習: イベント入門](/ja/docs/Learn_web_development/Core/Scripting/Events)
- {{domxref("Element/webkitmouseforcewillbegin_event", "webkitmouseforcewillbegin")}}
- {{domxref("Element/webkitmouseforceup_event", "webkitmouseforceup")}}
- {{domxref("Element/webkitmouseforcechanged_event", "webkitmouseforcechanged")}}
