---
title: "ServiceWorkerGlobalScope: paymentrequest イベント"
short-title: paymentrequest
slug: Web/API/ServiceWorkerGlobalScope/paymentrequest_event
l10n:
  sourceCommit: 60898650ee472d10cc15cb91c982fede0d0c5e34
---

{{APIRef("Web-Based Payment Handler API")}}{{SeeCompatTable}}{{SecureContext_Header}}{{AvailableInWorkers("service")}}

**`paymentrequest`** は {{domxref("ServiceWorkerGlobalScope")}} インターフェイスのイベントで、{{domxref("PaymentRequest.show()")}} メソッドを介して販売者ウェブサイト上で決済フローが開始された場合に決済アプリ上で発生します。

## 構文

このイベント名を {{domxref("EventTarget/addEventListener", "addEventListener()")}} で使用してください。

```js-nolint
addEventListener("paymentrequest", (event) => { })
```

また、インターフェイスの[イベントハンドラープロパティ](/ja/docs/Web/API/Document_Object_Model/Events#onevent_プロパティの使用)に代入することもできます。

```js-nolint
onpaymentrequest = (event) => { }
```

## イベント型

{{domxref("PaymentRequestEvent")}} です。{{domxref("ExtendableEvent")}} から継承しています。

{{InheritanceDiagram("PaymentRequestEvent")}}

## 例

{{domxref("PaymentRequest.show()")}} メソッドが呼び出されると、決済アプリのサービスワーカーに決済リクエストイベントが発行されます。このイベントは、決済アプリのサービスワーカー内でリスニングされ、決済プロセスの次の段階に入ります。

```js
let paymentRequestEvent;
const resolver = Promise.withResolvers();
let client;

// `self` はサービスワーカー内のグローバルオブジェクト
self.addEventListener("paymentrequest", async (e) => {
  if (paymentRequestEvent) {
    // 進行中の決済処理がある場合は拒否
    resolver.reject();
  }
  // 後で使用するためにイベントを保持
  paymentRequestEvent = e;

  // …
});
```

`paymentrequest` イベントを受信すると、決済アプリは {{domxref("PaymentRequestEvent.openWindow()")}} を呼んで決済ハンドラーウィンドウを開くことができます。決済ハンドラーウィンドウには、顧客が認証をしたり、配送先住所やオプションを選べたり、決済を承認したりできる、決済アプリのインターフェイスが表示されます。

決済が処理されたら、{{domxref("PaymentRequestEvent.respondWith()")}} を使用して、決済結果を販売者のウェブサイトに渡します。

この段階の詳細については、 [Receive a payment request event from the merchant](https://web.dev/articles/orchestrating-payment-transactions#receive-payment-request-event) を参照してください。

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- {{domxref("Web-based Payment Handler API", "ウェブベース決済ハンドラー API", "", "nocode")}}
- [Web-based payment apps overview](https://web.dev/articles/web-based-payment-apps-overview)
- [Setting up a payment method](https://web.dev/articles/setting-up-a-payment-method)
- [Life of a payment transaction](https://web.dev/articles/life-of-a-payment-transaction)
- [決済リクエスト API の使用](/ja/docs/Web/API/Payment_Request_API/Using_the_Payment_Request_API)
- [決済処理の概要](/ja/docs/Web/API/Payment_Request_API/Concepts)
