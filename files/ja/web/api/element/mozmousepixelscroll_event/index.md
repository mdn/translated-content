---
title: "Element: MozMousePixelScroll イベント"
short-title: MozMousePixelScroll
slug: Web/API/Element/MozMousePixelScroll_event
l10n:
  sourceCommit: 195b87dbb0e63aab27700b606fc96c4cd7982f64
---

{{APIRef("UI Events")}}{{Non-standard_header}}

Firefox 専用の、標準外、かつ廃止予定の **`MozMousePixelScroll`** イベントは、マウスホイールなどが操作されたときに {{domxref("Element")}} で非同期に発生します。これは {{ domxref("MouseScrollEvent") }} インターフェイスで表されます。

> [!NOTE]
> この標準外の旧式のイベントは使用しないでください。代わりに、常に標準の {{domxref("Element.wheel_event", "wheel")}} イベントを使用してください。

## 構文

このイベント名を {{domxref("EventTarget/addEventListener", "addEventListener()")}} で使用してください。

```js-nolint
addEventListener("MozMousePixelScroll", (event) => { })
```

または、インターフェイスの[イベントハンドラープロパティ](/ja/docs/Web/API/Document_Object_Model/Events#onevent_プロパティの使用)に代入します。

```js-nolint
onMozMousePixelScroll = (event) => { }
```

## イベント型

{{domxref("WheelEvent")}} です。 {{domxref("MouseEvent")}}、{{domxref("UIEvent")}}、{{domxref("Event")}} を継承しています。

{{InheritanceDiagram("WheelEvent")}}

## スクロールした距離の取得

このイベントの {{domxref("UIEvent/detail", "detail")}} プロパティは、スクロール距離を行単位で示します。負の値はスクロール移動が下方向か右方向であることを示し、正の値は上方向か左方向であることを示します。

プラットフォームのネイティブマウスホイールイベントが行またはページ単位でスクロール距離を示している場合、`detail` の値はその値と、ターゲット要素を含む最も近い祖先のスクロール可能要素の行の高さまたはページの幅/高さを使用して計算されます。

> [!NOTE]
> macOSでは、スクロール距離（したがって `detail` の値）は加速スクロール距離に基づいて計算されます。

イベントが正当なものであれば、`detail` の値が 0 になることはありません。

## ブラウザーの互換性

{{Compat}}

## 関連情報

- {{ domxref("MouseScrollEvent") }}
- Gecko の古い行またはページのスクロールイベント: `DOMMouseScroll`
- Gecko 以外のブラウザーの古いマウスホイールイベント: `mousewheel`
- 標準化されたホイールイベント: `wheel`
