---
title: "ServiceWorkerContainer: getRegistrations() メソッド"
short-title: getRegistrations()
slug: Web/API/ServiceWorkerContainer/getRegistrations
l10n:
  sourceCommit: bc0237f139ee3a9db67a669ae1b6bf45ebba7f94
---

{{APIRef("Service Workers API")}}{{SecureContext_Header}}{{AvailableInWorkers}}

**`getRegistrations()`** は {{domxref("ServiceWorkerContainer")}} インターフェイスのメソッドで、この `ServiceWorkerContainer` に関するすべての {{domxref("ServiceWorkerRegistration")}} を配列で取得します。 このメソッドは、 {{domxref("ServiceWorkerRegistration")}} の配列に解決される {{jsxref("Promise")}} を返します。

## 構文

```js-nolint
getRegistrations()
```

### 引数

なし。

### 返値

{{jsxref("Promise")}} です。これは {{domxref("ServiceWorkerRegistration")}} オブジェクトの配列に解決されます。

## 例

```js
navigator.serviceWorker.getRegistrations().then((registrations) => {
  document.querySelector("#status").textContent =
    "ServiceWorkerRegistrations が見つかりました";
});
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}
