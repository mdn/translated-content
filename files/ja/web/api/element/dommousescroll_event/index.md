---
title: "Element: DOMMouseScroll イベント"
short-title: DOMMouseScroll
slug: Web/API/Element/DOMMouseScroll_event
l10n:
  sourceCommit: 195b87dbb0e63aab27700b606fc96c4cd7982f64
---

{{APIRef}}{{Non-standard_header}}

DOM の `DOMMouseScroll` イベントは、マウスホイールなどが操作され、前回のイベントから 1 行または 1 ページ以上スクロールした場合に非同期に発生します。このイベントは {{ domxref("MouseScrollEvent") }} インターフェイスで表されます。このイベントは Firefox でのみ実装されています。代わりに、標準の {{domxref("Element.wheel_event", "wheel")}} イベントを使用してください。

もしマウスホイールイベントの既定の動作を防ぎたいのであれば、Gecko 上でこのイベントだけを処理すればよいというわけではありません。なぜなら、ネイティブのマウスホイールイベントによるスクロール量が 1 行未満（システム設定がページスクロールの場合は 1 ページ未満）である場合、このイベントが発生しなくても他のマウスホイールイベントが発生する可能性があるからです。

Gecko 17 (Firefox 17) 以降では、ネイティブイベントごとに発生する `wheel` イベントの `preventDefault()` を呼び出す必要があります。

可能であれば、標準化された {{domxref("Element/wheel_event","wheel")}} イベントを使用してください。

## 構文

このイベント名を {{domxref("EventTarget/addEventListener", "addEventListener()")}} で使用してください。

```js-nolint
addEventListener("DOMMouseScroll", (event) => { })
```

または、インターフェイスの[イベントハンドラープロパティ](/ja/docs/Web/API/Document_Object_Model/Events#onevent_プロパティの使用)に代入します。

```js-nolint
onDOMMouseScroll = (event) => { }
```

## イベント型

{{domxref("WheelEvent")}} です。{{domxref("MouseEvent")}}、{{domxref("UIEvent")}}、{{domxref("Event")}} を継承しています。

{{InheritanceDiagram("WheelEvent")}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- {{ domxref("MouseScrollEvent") }}
- Gecko の古いピクセルスクロールイベント: `MozMousePixelScroll`
- Gecko 以外のブラウザーの古いマウスホイールイベント: `mousewheel`
- 標準化されたホイールイベント: `wheel`
