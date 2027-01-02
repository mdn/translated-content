---
title: "ServiceWorkerContainer: controllerchange イベント"
short-title: controllerchange
slug: Web/API/ServiceWorkerContainer/controllerchange_event
l10n:
  sourceCommit: 60898650ee472d10cc15cb91c982fede0d0c5e34
---

{{APIRef("Service Workers API")}}{{SecureContext_Header}}{{AvailableInWorkers}}

**`controllerchange`** は {{domxref("ServiceWorkerContainer")}} インターフェイスのイベントで、文書の関連する {{domxref("ServiceWorkerRegistration")}} が新しいアクティブ ({{domxref("ServiceWorkerRegistration.active","active")}}) ワーカーを取得したときに発生します。

## 構文

このイベント名を {{domxref("EventTarget/addEventListener", "addEventListener()")}} で使用してください。

```js-nolint
addEventListener("controllerchange", (event) => { })
```

また、インターフェイスの[イベントハンドラープロパティ](/ja/docs/Web/API/Document_Object_Model/Events#using_onevent_properties)に代入することもできます。

```js-nolint
oncontrollerchange = (event) => { }
```

## イベント型

一般的な {{domxref("Event")}} です。

## 例

```js
navigator.serviceWorker.addEventListener("controllerchange", () => {
  console.log("現在の閲覧コンテキストのコントローラーが変更されました。");
});
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}
