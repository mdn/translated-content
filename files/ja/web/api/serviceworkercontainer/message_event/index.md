---
title: "ServiceWorkerContainer: message イベント"
short-title: message
slug: Web/API/ServiceWorkerContainer/message_event
l10n:
  sourceCommit: 5019c0ab87d0e75a5505c0d12aac1e135e1877d7
---

{{APIRef("Service Workers API")}}{{SecureContext_Header}}{{AvailableInWorkers}}

**`message`** イベントは、サービスワーカーからメッセージを受信するために、サービスワーカーによって制御されるページで使用します。

このイベントはキャンセル不可で、バブリングしません。

## 構文

このイベント名を {{domxref("EventTarget/addEventListener", "addEventListener()")}} で使用してください。

```js-nolint
addEventListener("message", (event) => { })
```

また、インターフェイスの[イベントハンドラープロパティ](/ja/docs/Web/API/Document_Object_Model/Events#using_onevent_properties)に代入することもできます。

```js-nolint
onmessage = (event) => { }
```

## イベント型

{{domxref("MessageEvent")}} です。 {{domxref("Event")}} を継承しています。

{{InheritanceDiagram("MessageEvent")}}

## 例

この例では、サービスワーカーは [`fetch`](/ja/docs/Web/API/ServiceWorkerGlobalScope/fetch_event) イベントからクライアントの ID を取得し、[`Client.postMessage`](/ja/docs/Web/API/Client/postMessage) を使用してメッセージを送信します。

```js
// サービスワーカー内
async function messageClient(clientId) {
  const client = await clients.get(clientId);
  client.postMessage("こんにちはクライアント！");
}

addEventListener("fetch", (event) => {
  messageClient(event.clientId);
  event.respondWith(() => {
    // …
  });
});
```

クライアントは `message` イベントを待ち受けしてメッセージを受信できます。

```js
// main.js
navigator.serviceWorker.addEventListener("message", (message) => {
  console.log(message);
});
```

また、クライアントは `onmessage` イベントハンドラーでメッセージを受信することもできます。ただし、既存の `onmessage` リスナーがある場合は、それらが置換されることに注意してください。

```js
// main.js
navigator.serviceWorker.onmessage = (message) => {
  console.log(message);
};
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- [サービスワーカーの使用](/ja/docs/Web/API/Service_Worker_API/Using_Service_Workers)
- [サービスワーカーの基本的なコード例](https://github.com/mdn/dom-examples/tree/main/service-worker/simple-service-worker)
- [ウェブワーカーの使用](/ja/docs/Web/API/Web_Workers_API/Using_web_workers)
