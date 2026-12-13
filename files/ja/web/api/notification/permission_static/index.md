---
title: "Notification: permission 静的プロパティ"
short-title: permission
slug: Web/API/Notification/permission_static
l10n:
  sourceCommit: e4c0939929e1b3e1fa3fd3da82b827fca3ed4c79
---

{{APIRef("Web Notifications")}}{{securecontext_header}} {{AvailableInWorkers}}

`permission` は {{domxref("Notification")}} インターフェイスの読み取り専用の静的プロパティで、現在のオリジンでウェブ通知を表示することについてユーザーが与えた許可状態を示します。

## 値

文字列で、現在の許可の状態を表します。以下の値が可能です。

- `granted`
  - : 現在のオリジンがシステム通知を表示することについて、ユーザーが明示的な許可を与えている。
- `denied`
  - : 現在のオリジンがシステム通知を表示することについて、ユーザーが明示的に拒否している。
- `default`
  - : ユーザーの決定は分からない。この場合、アプリケーションは許可が `denied` であるかのように動作する。

## 例

以下のスニペットは、通知に対応しているか、現在のオリジンで通知を送信する許可が付与されているかを確認し、必要に応じて許可を要求してから通知を送信する例です。

```js
function notifyMe() {
  if (!("Notification" in window)) {
    // 通知に対応しているか確認
    alert("このブラウザーはデスクトップ通知に対応していません。");
  } else if (Notification.permission === "granted") {
    // 通知の表示許可がすでに付与されているか確認
    // 付与されていれば通知を作成
    const notification = new Notification("こんにちは！");
    // …
  } else if (Notification.permission !== "denied") {
    // ユーザーに通知の表示許可を要求
    Notification.requestPermission().then((permission) => {
      // ユーザーが許可した場合は通知を作成
      if (permission === "granted") {
        const notification = new Notification("こんにちは！");
        // …
      }
    });
  }

  // ユーザーが通知を拒否した場合は、これ以上煩わせない
}
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- [通知 API](/ja/docs/Web/API/Notifications_API)
- [通知 API の使用](/ja/docs/Web/API/Notifications_API/Using_the_Notifications_API)
- [権限 API](/ja/docs/Web/API/Permissions_API)
- [権限 API の使用](/ja/docs/Web/API/Permissions_API/Using_the_Permissions_API)
