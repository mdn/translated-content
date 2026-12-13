---
title: "Notification: navigate プロパティ"
short-title: navigate
slug: Web/API/Notification/navigate
l10n:
  sourceCommit: 74b73e8310d2ecfecd3e4a2aa21e5b54f43d7387
---

{{APIRef("Web Notifications")}}{{securecontext_header}} {{AvailableInWorkers}}

**`navigate`** は {{domxref("Notification")}} インターフェイスの読み取り専用プロパティで、ユーザーが通知を有効化したときにユーザーエージェントが移動する URL を含みます。

これは、{{domxref("Notification.Notification", "Notification()")}} コンストラクターまたは {{domxref("ServiceWorkerRegistration.showNotification()")}} の `navigate` オプションで指定された URL がある場合、その解決済みの値です。

通常、非永続的通知を有効化すると、その {{domxref("Notification")}} オブジェクトで {{domxref("Notification.click_event", "click")}} イベントが発生し、永続的通知を有効化すると、{{domxref("ServiceWorkerGlobalScope")}} で {{domxref("ServiceWorkerGlobalScope.notificationclick_event", "notificationclick")}} イベントが発生します。

ナビゲーション URL が設定された通知をユーザーが有効化すると、ユーザーエージェントはこれらのイベントを発生させず、指定された URL に移動します。これにより、イベントハンドラーを必要とせず、通知から特定のページへユーザーを誘導できます。

## 値

{{glossary("URL")}} を含む文字列です。ナビゲーション URL が設定されていない場合は、空文字列です。

## 例

### navigate プロパティ値の読み取り

`navigate` プロパティは、ナビゲーション URL が設定されている場合は解決済みの URL 文字列を返し、設定されていない場合は空文字列を返します。

```js
const notification = new Notification("Alice からの新しいメッセージ", {
  body: "ねえ、昼食に行く時間ある？",
  navigate: "/messages/alice",
});

// 解決済みの絶対 URL を含む
console.log(notification.navigate); // 例: "https://example.com/messages/alice"

// navigate オプションがない場合、プロパティは空文字列
const basic = new Notification("こんにちは！");
console.log(basic.navigate); // ""
```

### サービスワーカーでの navigate の使用

サービスワーカーを通じて永続的通知を使用する場合、`navigate` オプションを使うと、{{domxref("ServiceWorkerGlobalScope.notificationclick_event", "notificationclick")}} イベントを処理せずに、通知の有効化時にページを開くことができます。

```js
// サービスワーカー内
self.registration.showNotification("注文を発送しました！", {
  body: "注文 #1234 を発送しました。",
  navigate: "/orders/1234",
});
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- [通知 API の使用](/ja/docs/Web/API/Notifications_API/Using_the_Notifications_API)
- {{domxref("Notification.Notification", "Notification()")}} コンストラクター
- {{domxref("ServiceWorkerRegistration.showNotification()")}}
