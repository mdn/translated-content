---
title: "Element: mouseup イベント"
short-title: mouseup
slug: Web/API/Element/mouseup_event
l10n:
  sourceCommit: 195b87dbb0e63aab27700b606fc96c4cd7982f64
---

{{APIRef("UI Events")}}

**`mouseup`** イベントは、ポインターが要素の中にあるときに、ポインティングデバイス（マウスやトラックパッドなど）のボタンが離されるとその要素 ({{domxref("Element")}}) に発行されます。

`mouseup` イベントは {{domxref("Element.mousedown_event", "mousedown")}} イベントに対応します。

これは、{{domxref("Element/pointerup_event", "pointerup")}} イベントとは動作が異なります。物理的なマウスを使用する場合、マウスのボタンが離されるたびに `mouseup` イベントが発行されます。一方、`pointerup` イベントは最後のボタンが離されたときにのみ発行され、ほかのボタンを押したままの状態で前のボタンを離しても発行されません。

## 構文

このイベント名を {{domxref("EventTarget/addEventListener", "addEventListener()")}} で使用してください。

```js-nolint
addEventListener("mouseup", (event) => { })
```

または、インターフェイスの[イベントハンドラープロパティ](/ja/docs/Web/API/Document_Object_Model/Events#onevent_プロパティの使用)に代入します。

```js-nolint
onmouseup = (event) => { }
```

## イベント型

{{domxref("MouseEvent")}} です。 {{domxref("UIEvent")}} および {{domxref("Event")}} を継承しています。

{{InheritanceDiagram("MouseEvent")}}

## 例

サンプルコードは [`mousemove` イベント](/ja/docs/Web/API/Element/mousemove_event#examples)を参照してください。

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- [学習: イベント入門](/ja/docs/Learn_web_development/Core/Scripting/Events)
- {{domxref("Element/mousedown_event", "mousedown")}}
- {{domxref("Element/mousemove_event", "mousemove")}}
- {{domxref("Element/click_event", "click")}}
- {{domxref("Element/dblclick_event", "dblclick")}}
- {{domxref("Element/mouseover_event", "mouseover")}}
- {{domxref("Element/mouseout_event", "mouseout")}}
- {{domxref("Element/mouseenter_event", "mouseenter")}}
- {{domxref("Element/mouseleave_event", "mouseleave")}}
- {{domxref("Element/contextmenu_event", "contextmenu")}}
- {{domxref("Element/pointerup_event", "pointerup")}}
