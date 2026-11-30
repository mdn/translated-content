---
title: "ServiceWorkerGlobalScope: notificationclick イベント"
short-title: notificationclick
slug: Web/API/ServiceWorkerGlobalScope/notificationclick_event
l10n:
  sourceCommit: 5019c0ab87d0e75a5505c0d12aac1e135e1877d7
---

{{APIRef("Web Notifications")}}{{SecureContext_Header}}{{AvailableInWorkers("service")}}

**`notificationclick`** は {{domxref("ServiceWorkerGlobalScope")}} インターフェイスのイベントで、{{domxref("ServiceWorkerRegistration.showNotification()")}} によって生成されたシステム通知がクリックされたことを示すために発生します。

メインスレッドまたはサービスワーカー以外のワーカーで {{domxref("Notification.Notification","Notification()")}} コンストラクターを使って作成された通知では、代わりに {{domxref("Notification/click_event", "click")}} イベントが {{domxref("Notification")}} オブジェクト自体に発生します。

このイベントはキャンセル不可で、バブリングしません。

## 構文

イベント名は {{domxref("EventTarget/addEventListener", "addEventListener()")}} で使用してください。

```js-nolint
addEventListener("notificationclick", (event) => { })
```

または、このインターフェイスの[イベントハンドラープロパティ](/ja/docs/Web/API/Document_Object_Model/Events#using_onevent_properties)にイベントハンドラーを代入します。

```js-nolint
onnotificationclick = (event) => { }
```

## イベント型

{{domxref("NotificationEvent")}} です。{{domxref("ExtendableEvent")}} および {{domxref("Event")}} を継承しています。

{{InheritanceDiagram("NotificationEvent")}}

## 例

`notificationclick` イベント名は {{domxref("EventTarget/addEventListener", "addEventListener()")}} で使用してください。

```js
self.addEventListener("notificationclick", (event) => {
  console.log("On notification click: ", event.notification.tag);
  event.notification.close();

  // 対象のウィンドウが開いているか確認し、
  // 開いていればフォーカス
  event.waitUntil(
    clients
      .matchAll({
        type: "window",
      })
      .then((clientList) => {
        for (const client of clientList) {
          if (
            client.url === new URL("/", self.location.origin).href &&
            "focus" in client
          ) {
            return client.focus();
          }
        }
        if (clients.openWindow) return clients.openWindow("/");
      }),
  );
});
```

または、`onnotificationclick` イベントハンドラープロパティを使用します。ただし、`onnotificationclick` で追加された他のイベントリスナーがある場合、このプロパティによって置き換えられます。

```js
self.onnotificationclick = (event) => {
  console.log("On notification click: ", event.notification.tag);
  event.notification.close();

  // 対象のウィンドウが開いているか確認し、
  // 開いていればフォーカス
  event.waitUntil(
    clients
      .matchAll({
        type: "window",
      })
      .then((clientList) => {
        for (const client of clientList) {
          if (
            client.url === new URL("/", self.location.origin).href &&
            "focus" in client
          ) {
            return client.focus();
          }
        }
        if (clients.openWindow) return clients.openWindow("/");
      }),
  );
};
```

`notificationclick` イベントハンドラー内で `event.action` を使って、イベントのアクションを処理できます。

```js
navigator.serviceWorker.register("sw.js");
Notification.requestPermission().then((result) => {
  if (result === "granted") {
    navigator.serviceWorker.ready.then((registration) => {
      // "Archive" をタイトルとするアクション付き通知を表示
      registration.showNotification("New mail from Alice", {
        actions: [
          {
            action: "archive",
            title: "Archive",
          },
        ],
      });
    });
  }
});

self.addEventListener("notificationclick", (event) => {
  event.notification.close();
  if (event.action === "archive") {
    // ユーザーが "Archive" アクションを選択
    archiveEmail();
  } else {
    // ユーザーが通知本文を選択（例：クリック）
    clients.openWindow("/inbox");
  }
});
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- [サービスワーカー API](/ja/docs/Web/API/Service_Worker_API)
- [通知 API](/ja/docs/Web/API/Notifications_API)
