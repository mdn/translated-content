---
title: "Notification: icon プロパティ"
short-title: icon
slug: Web/API/Notification/icon
l10n:
  sourceCommit: 922949d1d9793e97e4cf9f2513a967e74b0171cf
---

{{APIRef("Web Notifications")}}{{securecontext_header}} {{AvailableInWorkers}}

**`icon`** は {{domxref("Notification")}} インターフェイスの読み取り専用プロパティで、通知を補足する小さな画像（アプリのロゴやメッセージの送信者の写真など）の URL を含む文字列を返します。通知のタイトルと本文の横に表示されます。

3 種類の画像オプションの比較については、[画像の異なる通知](/ja/docs/Web/API/ServiceWorkerRegistration/showNotification#画像の異なる通知)を参照してください。

## 値

文字列です。

## 例

[To-do リストアプリ](https://github.com/mdn/dom-examples/tree/main/to-do-notifications)（[ライブ実行のアプリを表示](https://mdn.github.io/dom-examples/to-do-notifications/)）では、 {{domxref("Notification.Notification","Notification()")}} コンストラクターを使用して通知を発行し、希望する本文、アイコン、タイトルを指定するために引数を渡します。

```js
const notification = new Notification("やることリスト", {
  body: text,
  icon: img,
});
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- [通知 API の使用](/ja/docs/Web/API/Notifications_API/Using_the_Notifications_API)
