---
title: "ServiceWorkerContainer: ready プロパティ"
short-title: ready
slug: Web/API/ServiceWorkerContainer/ready
l10n:
  sourceCommit: 981e2d17e897c6280fd27364746a34d8560d30d1
---

{{APIRef("Service Workers API")}}{{SecureContext_Header}}{{AvailableInWorkers}}

**`ready`** は {{domxref("ServiceWorkerContainer")}} インターフェイスの読み取り専用プロパティで、サービスワーカーがアクティブになるまでコードの実行を遅らせる方法を提供します。

このプロパティは、決して拒否しない {{jsxref("Promise")}} を返します。この Promise は、現在のページに関連する {{domxref("ServiceWorkerRegistration")}} にアクティブなワーカー（{{domxref("ServiceWorkerRegistration.active","active")}}）が存在するまで無期限に待機します。
その条件が満たされると、{{domxref("ServiceWorkerRegistration")}} で解決されます。

## 値

{{jsxref("Promise")}} です。これは決して拒否されず、アクティブなサービスワーカーが存在すると、最終的に {{domxref("ServiceWorkerRegistration")}} で解決される可能性があります。

## 例

### アクティブなサービスワーカーが存在するまでコードの実行を延期

```js
if ("serviceWorker" in navigator) {
  navigator.serviceWorker.ready.then((registration) => {
    console.log(`サービスワーカーがアクティブです: ${registration.active}`);

    // この時点で、registration.pushManager.subscribe() などの
    // アクティブなサービスワーカーを必要とするメソッドを呼び出すことができます
  });
} else {
  console.error("サービスワーカーをサポートしていません。");
}
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}
