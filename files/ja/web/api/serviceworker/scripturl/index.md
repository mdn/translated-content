---
title: "ServiceWorker: scriptURL プロパティ"
short-title: scriptURL
slug: Web/API/ServiceWorker/scriptURL
l10n:
  sourceCommit: 118909727d715a42a27e3d368379bf959feca4af
---

{{APIRef("Service Workers API")}}{{SecureContext_Header}}{{AvailableInWorkers}}

**`scriptURL`** は {{domxref("ServiceWorker")}} インターフェイスの読み取り専用プロパティで、{{domxref("ServiceWorkerRegistration")}} の一部として定義された `ServiceWorker` のシリアライズ済みスクリプト URL を返します。この URL は、`ServiceWorker` を登録した文書と同一オリジン上になければなりません。

## 値

文字列です。

## 例

```js
const sw = navigator.serviceWorker.controller;
console.log(sw.scriptURL);
// https://example.com/scripts/service-worker.js
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}
