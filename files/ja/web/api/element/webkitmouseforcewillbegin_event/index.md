---
title: "Element: webkitmouseforcewillbegin イベント"
short-title: webkitmouseforcewillbegin
slug: Web/API/Element/webkitmouseforcewillbegin_event
l10n:
  sourceCommit: 195b87dbb0e63aab27700b606fc96c4cd7982f64
---

{{APIRef("Force Touch Events")}}{{Non-standard_header}}

macOS 版の Safari は、標準外の **`webkitmouseforcewillbegin`** イベントを、最初の {{domxref("Element/mousedown_event", "mousedown")}} イベントを発生させる前に {{domxref("Element")}} で発生させます。

クリックが[タッチ圧力イベント](/ja/docs/Web/API/Force_Touch_events)になった場合、既定のタッチ圧力アクションを起動しないようシステムに指示することができます。

ユーザーがタッチ圧力イベントをアクティブにするのに十分な圧力をかけた場合、既定のタッチ圧力アクションを実行しないように macOS に指示するには、{{domxref("Event.preventDefault", "preventDefault()")}} を `webkitmouseforcewillbegin` イベントオブジェクトで呼び出してください。

**`webkitmouseforcewillbegin`** は WebKit 固有のイベントです。これは[タッチ圧力イベント](/ja/docs/Web/API/Force_Touch_events)機能の一部です。

## 構文

このイベント名を {{domxref("EventTarget/addEventListener", "addEventListener()")}} で使用してください。

```js-nolint
addEventListener("webkitmouseforcewillbegin", (event) => { })
```

または、インターフェイスの[イベントハンドラープロパティ](/ja/docs/Web/API/Document_Object_Model/Events#onevent_プロパティの使用)に代入します。

```js-nolint
onwebkitmouseforcewillbegin = (event) => { }
```

## イベント型

{{domxref("MouseEvent")}} です。{{domxref("UIEvent")}} および {{domxref("Event")}} を継承しています。

{{InheritanceDiagram("MouseEvent")}}

## 仕様書

_どの仕様書にも含まれていません。_ Apple は [Mac Developer Library で説明しています](https://developer.apple.com/library/archive/documentation/AppleApplications/Conceptual/SafariJSProgTopics/RespondingtoForceTouchEventsfromJavaScript.html)。

## ブラウザーの互換性

{{Compat}}

## 関連情報

- [学習: イベント入門](/ja/docs/Learn_web_development/Core/Scripting/Events)
- {{domxref("Element/webkitmouseforcedown_event", "webkitmouseforcedown")}}
- {{domxref("Element/webkitmouseforceup_event", "webkitmouseforceup")}}
- {{domxref("Element/webkitmouseforcechanged_event", "webkitmouseforcechanged")}}
