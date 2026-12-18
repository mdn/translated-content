---
title: "Notification: actions プロパティ"
short-title: actions
slug: Web/API/Notification/actions
l10n:
  sourceCommit: 66be0a23be754791266009f1044e2238c27332b4
---

{{APIRef("Web Notifications")}}{{SecureContext_Header}} {{AvailableInWorkers}}

**`actions`** は {{domxref("Notification")}} インターフェイスの読み取り専用プロパティで、ユーザーが通知とやり取りするために選択することができるアクションを提供します。

## 値

読み取り専用のアクションの配列です。
配列のそれぞれの要素は、以下のメンバーを持つオブジェクトです。

- `action`
  - : 文字列で、通知に表示されるユーザーのアクションを識別します。
- `title`
  - : 文字列で、ユーザーに表示されるアクションテキストを示します。
- `icon`
  - : 文字列で、アクションとともに表示されるアイコンの URL です。
- `navigate` {{optional_inline}} {{experimental_inline}}
  - : ユーザーがこのアクションを有効化したときに移動する URL を含む文字列です。
    設定されている場合、ユーザーエージェントは {{domxref("ServiceWorkerGlobalScope.notificationclick_event", "notificationclick")}} イベントを発生させる代わりにこの URL へ移動します。
    詳細は {{domxref("Notification.navigate")}} を参照してください。

## 解説

通知アクションは、[永続的通知](/ja/docs/Web/API/Notifications_API#永続的通知と非永続的通知)内に表示されるボタンまたはコントロールです。
アクションは、{{domxref("ServiceWorkerRegistration.showNotification", "showNotification()")}} メソッドの第二引数にある [`actions`](/ja/docs/Web/API/ServiceWorkerRegistration/showNotification#actions) オプションで設定します。
非永続的通知ではアクションを使用できません。
`actions` プロパティが `null` 以外の値である `options` オブジェクトを {{domxref("Notification/Notification", "Notification()")}} コンストラクターに渡すと、`TypeError` が発生します。

アクションに対応するボタンをクリックすると、[`navigate`](#navigate) オプションが指定されている場合は、その URL に移動します。
指定されていない場合は、選択されたアクション（および関連付けられた `Notification` インスタンス）を含む [`notificationclick`](/ja/docs/Web/API/ServiceWorkerGlobalScope/notificationclick_event) イベントがサービスワーカー上で発生します。これにより、ユーザーがページに切り替えなくてもサービスワーカーが処理できます。

> [!NOTE]
> ブラウザーは通常、個々の通知に表示するアクションの最大数を制限します。
> 上限を確認するには、静的プロパティ {{domxref("Notification.maxActions_static", "Notification.maxActions")}} を確認してください。

## 例

### 基本的な使い方

次のコードは、サービスワーカーが `notificationclick` イベントを待ち受け、クリックされたアクションとすべてのアクションの配列を取得する方法を示します。

```js
// sw.js
self.addEventListener("notificationclick", (event) => {
  const clickedAction = event.action; // 例: "reply"、または通知本文がクリックされた場合は ""

  // 定義済みのアクションをすべて取得
  const notification = event.notification; // Notification オブジェクト
  console.log(notification.actions); // すべてのアクションオブジェクトの配列

  notification.close();
});
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- [通知 API の使用](/ja/docs/Web/API/Notifications_API/Using_the_Notifications_API)
- {{domxref("Notification.maxActions_static", "Notification.maxActions")}}
