---
title: "Notification: body プロパティ"
short-title: body
slug: Web/API/Notification/body
l10n:
  sourceCommit: e4c0939929e1b3e1fa3fd3da82b827fca3ed4c79
---

{{APIRef("Web Notifications")}}{{securecontext_header}} {{AvailableInWorkers}}

**`body`** は {{domxref("Notification")}} インターフェイスの読み取り専用プロパティで、{{domxref("Notification.Notification","Notification()")}} コンストラクターの `body` オプションで指定された通知の本文の文字列を返します。

## 値

文字列です。

## 例

```js
function spawnNotification(theBody, theIcon, theTitle) {
  const options = {
    body: theBody,
    icon: theIcon,
  };
  const n = new Notification(theTitle, options);

  console.log(n.body);
}
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- [通知 API の使用](/ja/docs/Web/API/Notifications_API/Using_the_Notifications_API)
