---
title: "Notification: silent プロパティ"
short-title: silent
slug: Web/API/Notification/silent
l10n:
  sourceCommit: 79f5e2c8ed9833f409e9054e69e02798b83422d1
---

{{APIRef("Web Notifications")}}{{SecureContext_Header}} {{AvailableInWorkers}}

**`silent`** は {{domxref("Notification")}} インターフェイスの読み取り専用プロパティで、通知を静かに行うかどうか、つまり端末の設定にかかわらず音や振動を発生させないようにするかを指定します。
この動作は {{domxref("Notification.Notification","Notification()")}} コンストラクターの `silent` オプションで制御します。

## 値

論理値または `null` です。値が `true` の場合、通知は静かに行われます。デフォルト値の `null` の場合は、端末のデフォルト設定に従います。

## 例

次のスニペットは静かな通知を発生させます。`options` オブジェクトを生成し、ボタンがクリックされたときに {{DOMxRef("Notification.Notification","Notification()")}} コンストラクターを使って通知を発生させます。
通知の許可がまだ付与されていない場合にユーザーへ許可を求める、簡単な権限処理も含まれています。

```js
const btn = document.querySelector("button");

const options = {
  body: "No annoying pings or vibrations?",
  silent: true,
};

function requestSilentNotification() {
  const n = new Notification("サイレント通知", options);
  console.log(n.silent); // true が返るはず
}

btn.addEventListener("click", () => {
  if (Notification.permission === "granted") {
    requestSilentNotification();
  } else {
    Notification.requestPermission().then((permission) => {
      if (permission === "granted") {
        requestSilentNotification();
      } else {
        console.log("通知が許可されませんでした");
      }
    });
  }
});
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- [通知 API の使用](/ja/docs/Web/API/Notifications_API/Using_the_Notifications_API)
