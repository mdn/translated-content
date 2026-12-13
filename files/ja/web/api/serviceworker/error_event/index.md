---
title: "ServiceWorker: error イベント"
short-title: error
slug: Web/API/ServiceWorker/error_event
l10n:
  sourceCommit: 60898650ee472d10cc15cb91c982fede0d0c5e34
---

{{APIRef("Service Workers API")}}{{SecureContext_Header}}{{AvailableInWorkers}}

`error` イベントは、サービスワーカーでエラーが発生すると発生します。

## 構文

このイベント名を {{domxref("EventTarget/addEventListener", "addEventListener()")}} で使用してください。

```js-nolint
addEventListener("error", (event) => { })
```

また、インターフェイスの[イベントハンドラープロパティ](/ja/docs/Web/API/Document_Object_Model/Events#using_onevent_properties)に代入することもできます。

```js-nolint
onerror = (event) => { }
```

## イベント型

一般的な {{domxref("Event")}} です。

## 例

以下のコードでは、{{domxref("ServiceWorker")}} オブジェクトのハンドルを {{domxref("ServiceWorkerRegistration.active")}} で取得し、結果オブジェクトに `onerror` ハンドラーを設定しています。

```js
// 制御下にあるページで
if (navigator.serviceWorker) {
  navigator.serviceWorker.register("service-worker.js");

  navigator.serviceWorker.ready.then((registration) => {
    registration.active.onerror = (event) => {
      console.log("サービスワーカーでエラーが発生しました！");
    };
  });
}
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}
