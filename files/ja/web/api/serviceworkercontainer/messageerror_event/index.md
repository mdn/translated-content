---
title: "ServiceWorkerContainer: messageerror イベント"
short-title: messageerror
slug: Web/API/ServiceWorkerContainer/messageerror_event
l10n:
  sourceCommit: 5019c0ab87d0e75a5505c0d12aac1e135e1877d7
---

{{APIRef("Service Workers API")}}{{SecureContext_Header}}{{AvailableInWorkers}}

**`messageerror`** イベントは、関連付けられたワーカー宛の受信メッセージをデシリアライズできない場合に {{domxref("ServiceWorkerContainer")}} に発生します。

このイベントはキャンセル不可で、バブリングしません。

## 構文

このイベント名を {{domxref("EventTarget/addEventListener", "addEventListener()")}} で使用してください。

```js-nolint
addEventListener("messageerror", (event) => { })
```

また、インターフェイスの[イベントハンドラープロパティ](/ja/docs/Web/API/Document_Object_Model/Events#onevent_プロパティの使用)に代入することもできます。

```js-nolint
onmessageerror = (event) => { }
```

## イベント型

{{domxref("MessageEvent")}} です。{{domxref("Event")}} を継承しています。

{{InheritanceDiagram("MessageEvent")}}

## 例

この例では、サービスワーカーが {{domxref("ServiceWorkerGlobalScope/fetch_event", "fetch")}} イベントからクライアントの ID を取得し、{{domxref("Client.postMessage")}} を使用してメッセージを送信します。

```js
// service-worker.js
async function messageClient(clientId) {
  const client = await self.clients.get(clientId);
  client.postMessage("こんにちは、クライアント！");
}

self.addEventListener("fetch", (event) => {
  messageClient(event.clientId);
  event.respondWith(() => {
    // …
  });
});
```

クライアントは、`messageerror` イベントを待ち受けることで、メッセージのデシリアライズエラーを監視できます。

```js
// main.js
navigator.serviceWorker.addEventListener("messageerror", (event) => {
  console.error("サービスワーカーからのメッセージの受信に失敗しました！");
});
```

また、スクリプトは `onmessageerror` を使用してメッセージのデシリアライズエラーを監視できます。ただし、既存の `onmessageerror` リスナーがある場合は置換されることに注意してください。

```js
// main.js
navigator.serviceWorker.onmessageerror = (event) => {
  console.error("サービスワーカーからのメッセージの受信に失敗しました！");
};
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- {{domxref("ServiceWorkerContainer/message_event", "message")}}
- {{domxref("Client.postMessage()")}}
- [サービスワーカーの使用](/ja/docs/Web/API/Service_Worker_API/Using_Service_Workers)
- [サービスワーカーの基本的なコード例](https://github.com/mdn/dom-examples/tree/main/service-worker/simple-service-worker)
- [ウェブワーカーの使用](/ja/docs/Web/API/Web_Workers_API/Using_web_workers)
