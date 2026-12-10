---
title: "Notification: requestPermission() 静的メソッド"
short-title: requestPermission()
slug: Web/API/Notification/requestPermission_static
l10n:
  sourceCommit: 7cd51a73ad94df604db79ccacbbe0513d0967650
---

{{APIRef("Web Notifications")}}{{securecontext_header}}

**`requestPermission()`** は {{domxref("Notification")}} インターフェイスの静的メソッドで、現在のオリジンによる通知の表示を許可するよう、ユーザーに要求します。

このメソッドは、許可されたか拒否されたかを示す文字列で履行される {{jsxref("Promise")}} を返します。

## 構文

```js-nolint
Notification.requestPermission()

// コールバックを使用する非推奨の構文
Notification.requestPermission(callback)
```

### 引数

- `callback` {{optional_inline}} {{deprecated_inline}}
  - : 省略可能なコールバック関数で、許可の値で呼び出されます。
    プロミスを返値にしたために非推奨になりました。

### 返値

{{jsxref("Promise")}} で、ユーザーが選択した許可を示す文字列で解決します。
この文字列の取りうる値は次の通りです。

- `granted`
  - : ユーザーは、現在のオリジンがシステム通知を表示することを明示的に許可しています。
- `denied`
  - : ユーザーは、現在のオリジンがシステム通知を表示することを明示的に拒否しています。
- `default`
  - : ユーザーの判断は不明です。この場合、アプリケーションは許可が拒否された場合と同様に動作します。

非推奨のコールバック構文では、このメソッドは `undefined` を返します。

## 例

次の基本的な HTML があるとします。

```html
<button>通知を表示</button>
```

次のように通知を送信できます。ここでは、通知に対応しているかどうか、現在のオリジンに通知を送信する許可があるかどうかを確認し、必要ならユーザーに許可を求めてから通知を送信する、比較的詳細なコード一式を示します。

許可の要求はユーザー操作に応じて行う必要があります。以下では、クリックイベントハンドラー内でこのメソッドを呼び出します。

```js
document.querySelector("button").addEventListener("click", notifyMe);

function notifyMe() {
  if (!("Notification" in window)) {
    // ブラウザーが通知に対応しているか確認
    alert("このブラウザーはデスクトップ通知には対応していません。");
  } else if (Notification.permission === "granted") {
    // 通知の許可がすでに得られているか確認
    // 得られている場合は通知を作成
    const notification = new Notification("こんにちは！");
    // …
  } else if (Notification.permission !== "denied") {
    // ユーザーに許可を求める
    Notification.requestPermission().then((permission) => {
      // ユーザーが許可したら通知を作成
      if (permission === "granted") {
        const notification = new Notification("こんにちは！");
        // …
      }
    });
  }

  // ユーザーが通知を拒否している場合は、
  // これ以上ユーザーに許可を求めない
}
```

このページではライブサンプルを表示しなくなりました。Chrome や Firefox は別オリジンの {{htmlelement("iframe")}} から通知の許可を要求できず、他のブラウザーもこれに続いているためです。動作する例を見るには、[To-do リストの例](https://github.com/mdn/dom-examples/tree/main/to-do-notifications)（[ライブ版のアプリ](https://mdn.github.io/dom-examples/to-do-notifications/)も参照）をご覧ください。

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- [通知 API の使用](/ja/docs/Web/API/Notifications_API/Using_the_Notifications_API)
