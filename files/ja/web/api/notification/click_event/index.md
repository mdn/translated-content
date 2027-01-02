---
title: "Notification: click イベント"
short-title: click
slug: Web/API/Notification/click_event
l10n:
  sourceCommit: 60898650ee472d10cc15cb91c982fede0d0c5e34
---

{{APIRef("Web Notifications")}}{{securecontext_header}} {{AvailableInWorkers}}

**`click`** は {{domxref("Notification")}} インターフェイスのイベントで、ユーザーが表示されている {{domxref("Notification")}} をクリックしたときに発生します。

デフォルトの動作は、この通知に関連した[閲覧コンテキスト](https://html.spec.whatwg.org/multipage/browsers.html#browsing-context)へフォーカスを移動することです。
この動作をさせたくない場合は、イベントオブジェクトの {{domxref("Event/preventDefault", "preventDefault()")}} を呼び出してください。

## 構文

{{domxref("EventTarget/addEventListener", "addEventListener()")}} でこのイベント名を使用してください。

```js-nolint
addEventListener("click", (event) => { })
```

または、インターフェイスの[イベントハンドラープロパティ](/ja/docs/Web/API/Document_Object_Model/Events#onevent_プロパティの使用)に代入してください。

```js-nolint
onclick = (event) => { }
```

## イベント型

一般的な {{domxref("Event")}} です。

## 例

次の例では、`onclick` ハンドラーを使って通知がクリックされたときにウェブページを新しいタブで開きます（`'_blank'` 引数を指定します）。

```js
notification.onclick = (event) => {
  event.preventDefault(); // 通知に関連するタブへのフォーカスを防ぐ
  window.open("https://www.mozilla.org", "_blank");
};
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- [通知 API の使用](/ja/docs/Web/API/Notifications_API/Using_the_Notifications_API)
