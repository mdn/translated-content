---
title: "NotificationEvent: action プロパティ"
short-title: action
slug: Web/API/NotificationEvent/action
l10n:
  sourceCommit: 2ccbd062264d0a2a34f185a3386cb272f42c50f5
---

{{APIRef("Web Notifications")}}{{AvailableInWorkers("service")}}

**`action`** は {{domxref("NotificationEvent")}} インターフェイスの読み取り専用プロパティで、ユーザーがクリックした通知ボタンの文字列 ID を返します。ユーザーがアクションボタン以外の場所で通知をクリックした場合、または通知にボタンがない場合、この値は空の文字列になります。通知 ID は、actions 配列属性を介して通知を作成するときに設定され、通知が置き換えられない限り変更できません。

## 値

文字列です。

## 例

```js
self.registration.showNotification("新着記事があります", {
  actions: [{ action: "get", title: "今すぐ取得" }],
});

self.addEventListener("notificationclick", (event) => {
  event.notification.close();
  if (event.action === "get") {
    synchronizeReader();
  } else {
    clients.openWindow("/reader");
  }
});
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}
