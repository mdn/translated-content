---
title: "Element: gesturestart イベント"
short-title: gesturestart
slug: Web/API/Element/gesturestart_event
l10n:
  sourceCommit: 195b87dbb0e63aab27700b606fc96c4cd7982f64
---

{{APIRef}}{{Non-standard_header}}

**`gesturestart`** イベントは、複数の指がタッチ面に接触したとき、新しいジェスチャーを開始したときに発生します。ジェスチャー中は {{domxref("Element/gesturechange_event", "gesturechange")}} イベントが発生します。ジェスチャーが終了すると、{{domxref("Element/gestureend_event", "gestureend")}} イベントが発生します。

これは WebKit 固有のイベントです。

## 構文

このイベント名を {{domxref("EventTarget/addEventListener", "addEventListener()")}} で使用してください。

```js-nolint
addEventListener("gesturestart", (event) => { })
```

または、インターフェイスの[イベントハンドラープロパティ](/ja/docs/Web/API/Document_Object_Model/Events#onevent_プロパティの使用)に代入します。

```js-nolint
ongesturestart = (event) => { }
```

## イベント型

{{domxref("GestureEvent")}} です。{{domxref("Event")}} から継承しています。

{{InheritanceDiagram("GestureEvent")}}

## 仕様書

どの仕様書にも含まれていません。

## ブラウザーの互換性

{{Compat}}

## 関連情報

- [GestureEventClassReference at the Safari Developer Library](https://developer.apple.com/documentation/webkitjs/gestureevent)
