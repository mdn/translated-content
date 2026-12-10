---
title: "Navigator: serviceWorker プロパティ"
short-title: serviceWorker
slug: Web/API/Navigator/serviceWorker
l10n:
  sourceCommit: 5d29bef0815f8cc4b5b152b9ee1ab53f002ee617
---

{{securecontext_header}}{{APIRef("Service Workers API")}}

**`serviceWorker`** は {{domxref("Navigator")}} インターフェイスの読み取り専用プロパティで、[関連付けられた文書](https://html.spec.whatwg.org/multipage/browsers.html#concept-document-window)に対応する {{domxref("ServiceWorkerContainer")}} オブジェクトを返します。このオブジェクトを通じて、サービスワーカーの登録、登録解除、更新、{{domxref("ServiceWorker")}} との通信ができます。

この機能はプライベートモードでは利用できない可能性があります。

ワーカーも同様に、{{domxref("WorkerNavigator.serviceWorker")}} を使って文書に対応する {{domxref("ServiceWorkerContainer")}} にアクセスできます。

## 値

{{domxref("ServiceWorkerContainer")}} です。

## 例

このコードは、ブラウザーがサービスワーカーに対応しているかをチェックします。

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

- {{domxref("Service Worker API", "", "", "nocode")}}
- [サービスワーカーの使用](/ja/docs/Web/API/Service_Worker_API/Using_Service_Workers)
