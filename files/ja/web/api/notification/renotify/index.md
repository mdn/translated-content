---
title: "Notification: renotify プロパティ"
short-title: renotify
slug: Web/API/Notification/renotify
l10n:
  sourceCommit: e4c0939929e1b3e1fa3fd3da82b827fca3ed4c79
---

{{APIRef("Web Notifications")}}{{SecureContext_Header}}{{SeeCompatTable}} {{AvailableInWorkers}}

**`renotify`** は {{domxref("Notification")}} インターフェイスの読み取り専用プロパティで、{{domxref("Notification.Notification","Notification()")}} コンストラクターの `renotify` オプションで指定され、新しい通知が古い通知を置き換えたときにユーザーに通知されるかどうかを指定します。

## 値

論理値です。`false` がデフォルト値です。`true` の場合、この通知によってユーザーに再通知します。

## 例

次のスニペットは静かな通知を発行するためのものです。
単純な `options` オブジェクトが生成され、通知が `Notification()` コンストラクターを使用して発行されます。

```js
const options = {
  body: "コードの提出に対して、新しいレビューコメントが 3 件追加されました。",
  renotify: true,
};

const n = new Notification("レビューに関する新しいアクティビティ", options);

console.log(n.renotify); // true
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- [通知 API の使用](/ja/docs/Web/API/Notifications_API/Using_the_Notifications_API)
