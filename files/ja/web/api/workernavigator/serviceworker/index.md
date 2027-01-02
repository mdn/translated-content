---
title: "WorkerNavigator: serviceWorker プロパティ"
short-title: serviceWorker
slug: Web/API/WorkerNavigator/serviceWorker
l10n:
  sourceCommit: e8fe043f7d2ad7cd9804d1bf96e0310949f1dac7
---

{{securecontext_header}}{{APIRef("Service Workers API")}}{{AvailableInWorkers("worker")}}

**`serviceWorker`** は {{domxref("WorkerNavigator")}} インターフェイスの読み取り専用プロパティで、[関連付けられた文書](https://html.spec.whatwg.org/multipage/browsers.html#concept-document-window)に対応する {{domxref("ServiceWorkerContainer")}} オブジェクトを返します。このオブジェクトを通じて、サービスワーカーの登録、登録解除、更新、{{domxref("ServiceWorker")}} との通信ができます。

この機能は、プライベートモードでは利用できない可能性があります。

## 値

{{domxref("ServiceWorkerContainer")}} です。

## 例

このコードは、ブラウザーがワーカー内でサービスワーカーの使用に対応しているかどうかを確認します。

```js
if ("serviceWorker" in navigator) {
  // 対応
}
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- {{domxref("Service Worker API", "サービスワーカー API", "", "nocode")}}
- [サービスワーカーの使用](/ja/docs/Web/API/Service_Worker_API/Using_Service_Workers)
