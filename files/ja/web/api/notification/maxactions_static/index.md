---
title: "Notification: maxActions 静的プロパティ"
short-title: maxActions
slug: Web/API/Notification/maxActions_static
l10n:
  sourceCommit: d8fc2b7782ba35a3f2708ffe5b5b4b9c44c8715f
---

{{APIRef("Web Notifications")}}{{SecureContext_Header}} {{AvailableInWorkers}}

**`maxActions`** は {{domxref("Notification")}} インターフェイスの読み取り専用の静的プロパティで、通知に表示できるアクションの最大数を返します。

## 値

整数です。

## 解説

通知アクションは、[永続的通知](/ja/docs/Web/API/Notifications_API#永続的通知と非永続的通知)内に表示されるボタンまたはコントロールです。
アクションは、{{domxref("ServiceWorkerRegistration.showNotification", "showNotification()")}} メソッドの第二引数にある [`actions`](/ja/docs/Web/API/ServiceWorkerRegistration/showNotification#actions) オプションで設定します。

ブラウザーは通常、個々の通知に表示するアクションの最大数を制限します。
`maxActions` プロパティはその上限、つまりユーザーエージェントが尊重する {{domxref("Notification.actions")}} 配列の最大要素数を返します。

## 例

### 表示できるアクションの最大数を記録する

以下のスニペットは、対応するアクションの最大数をログ出力します。

```js
const maxActions = Notification.maxActions;
console.log(
  `この端末はそれぞれの通知を ${maxActions} アクションずつ表示することができます。`,
);
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- [通知 API の使用](/ja/docs/Web/API/Notifications_API/Using_the_Notifications_API)
- {{domxref("Notification.actions")}}
