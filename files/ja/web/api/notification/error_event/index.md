---
title: "Notification: error イベント"
short-title: error
slug: Web/API/Notification/error_event
l10n:
  sourceCommit: 60898650ee472d10cc15cb91c982fede0d0c5e34
---

{{APIRef("Web Notifications")}}{{securecontext_header}} {{AvailableInWorkers}}

**`error`** は {{domxref("Notification")}} インターフェイスのイベントで、{{domxref("Notification")}} に問題が起きたときに発生します（多くの場合、通知の表示を妨げるエラーです）。

## 構文

{{domxref("EventTarget/addEventListener", "addEventListener()")}} でこのイベント名を使用してください。

```js-nolint
addEventListener("error", (event) => { })
```

または、インターフェイスの[イベントハンドラープロパティ](/ja/docs/Web/API/Document_Object_Model/Events#onevent_プロパティの使用)に代入してください。

```js-nolint
onerror = (event) => { }
```

## イベント型

一般的な {{domxref("Event")}} です。

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- [通知 API の使用](/ja/docs/Web/API/Notifications_API/Using_the_Notifications_API)
