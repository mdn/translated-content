---
title: "Element: gestureend イベント"
short-title: gestureend
slug: Web/API/Element/gestureend_event
l10n:
  sourceCommit: 195b87dbb0e63aab27700b606fc96c4cd7982f64
---

{{APIRef}}{{Non-standard_header}}

**`gestureend`** イベントは、タッチ面に複数の指が接触しなくなったとき、すなわちジェスチャーが終了したときに発生します。

これは WebKit 固有のイベントです。

## 構文

このイベント名を {{domxref("EventTarget/addEventListener", "addEventListener()")}} で使用してください。

```js-nolint
addEventListener("gestureend", (event) => { })
```

または、インターフェイスの[イベントハンドラープロパティ](/ja/docs/Web/API/Document_Object_Model/Events#onevent_プロパティの使用)に代入します。

```js-nolint
ongestureend = (event) => { }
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
