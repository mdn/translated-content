---
title: "NotificationEvent: notification プロパティ"
short-title: notification
slug: Web/API/NotificationEvent/notification
l10n:
  sourceCommit: 28848ba41c082db2a8c55e85c804bd06363afb57
---

{{APIRef("Web Notifications")}}{{AvailableInWorkers("service")}}

**`notification`** は {{domxref("NotificationEvent")}} インターフェイスの読み取り専用プロパティで、クリックされてイベントを発生させた {{domxref("Notification")}} のインスタンスを返します。{{domxref("Notification")}} は `tag` や `data` 属性など、Notification のインスタンス化時に設定された多くのプロパティへの読み取り専用アクセスを提供し、あとで `notificationclick` イベントで使用するための情報を保存できます。

## 返値

{{domxref("Notification")}} オブジェクト。

## 例

```js
self.addEventListener("notificationclick", (event) => {
  console.log("通知クリック時");

  // 通知にデータを添付して、`notificationclick` ハンドラーで
  // 処理できる
  console.log(`通知タグ: ${event.notification.tag}`);
  console.log(`通知データ: ${event.notification.data}`);
  event.notification.close();

  // 現在のページが開いているか確認し、
  // 開いていればフォーカス
  event.waitUntil(
    clients
      .matchAll({
        type: "window",
      })
      .then((clientList) => {
        for (const client of clientList) {
          if (client.url === "/" && "focus" in client) return client.focus();
        }
        if (clients.openWindow) return clients.openWindow("/");
      }),
  );
});
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}
