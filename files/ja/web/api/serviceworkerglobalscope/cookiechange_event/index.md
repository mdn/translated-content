---
title: "ServiceWorkerGlobalScope: cookiechange イベント"
short-title: cookiechange
slug: Web/API/ServiceWorkerGlobalScope/cookiechange_event
l10n:
  sourceCommit: 60898650ee472d10cc15cb91c982fede0d0c5e34
---

{{APIRef("Cookie Store API")}}{{SecureContext_Header}}{{AvailableInWorkers("service")}}

**`cookiechange`** は {{domxref("ServiceWorkerGlobalScope")}} インターフェイスのイベントで、サービスワーカーのクッキー変更購読リストで一致するクッキー変更が発生したときに発行されます。

このイベントはキャンセル不可で、バブリングしません。

## 構文

このイベント名を {{domxref("EventTarget/addEventListener", "addEventListener()")}} で使用してください。

```js-nolint
addEventListener("cookiechange", (event) => { })
```

また、インターフェイスの[イベントハンドラープロパティ](/ja/docs/Web/API/Document_Object_Model/Events#onevent_プロパティの使用)に代入することもできます。

```js-nolint
oncookiechange = (event) => { }
```

## イベント型

{{domxref("ExtendableCookieChangeEvent")}} です。{{domxref("ExtendableEvent")}} から継承しています。

{{InheritanceDiagram("ExtendableCookieChangeEvent")}}

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}
