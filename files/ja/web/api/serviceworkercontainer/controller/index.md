---
title: "ServiceWorkerContainer: controller プロパティ"
short-title: controller
slug: Web/API/ServiceWorkerContainer/controller
l10n:
  sourceCommit: 981e2d17e897c6280fd27364746a34d8560d30d1
---

{{APIRef("Service Workers API")}}{{SecureContext_Header}}{{AvailableInWorkers}}

**`controller`** は {{domxref("ServiceWorkerContainer")}} インターフェイスの読み取り専用プロパティで、現在のページを制御している（この `ServiceWorkerContainer` に関連付けられている）アクティブな{{domxref("ServiceWorker","サービスワーカー","","nocode")}}を表します。ページにアクティブまたは起動中のサービスワーカーがない場合は `null` を返します。

これは {{domxref("ServiceWorkerRegistration.active")}} によって返されるのと同じオブジェクトです。

## 値

その状態が `activating` または `activated` の {{domxref("ServiceWorker")}} オブジェクト、またはアクティブなワーカーがない場合は `null` です。

リクエストが強制更新 (<kbd>Shift</kbd> + 更新) の場合も、このプロパティは `null` を返します。

## 例

### ページがサービスワーカーに制御されているかを確認

```js
if ("serviceWorker" in navigator) {
  // 1 回限りのチェックを行い、サービスワーカーが制御しているか確認
  if (navigator.serviceWorker.controller) {
    console.log(`このページを制御中: ${navigator.serviceWorker.controller}`);
  } else {
    console.log("このページは現在サービスワーカーによって制御されていません。");
  }
} else {
  console.log("サービスワーカーに対応していません。");
}
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}
