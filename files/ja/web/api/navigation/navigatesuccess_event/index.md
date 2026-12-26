---
title: "Navigation: navigatesuccess イベント"
short-title: navigatesuccess
slug: Web/API/Navigation/navigatesuccess_event
l10n:
  sourceCommit: 60898650ee472d10cc15cb91c982fede0d0c5e34
---

{{APIRef("Navigation API")}}

**`navigatesuccess`** は {{domxref("Navigation")}} インターフェイスのイベントで、ナビゲーションが正常に完了したときに発生します。

介入されたナビゲーションの場合、{{domxref("NavigateEvent.intercept", "intercept()")}} ハンドラーが返すすべてのプロミスが履行された後に発生します。{{domxref("NavigationTransition.finished")}} プロミスも同時に履行されます。

## 構文

イベント名を {{domxref("EventTarget/addEventListener", "addEventListener()")}} で使用します。

```js-nolint
addEventListener("navigatesuccess", (event) => { })
```

または、インターフェイスの[イベントハンドラープロパティ](/ja/docs/Web/API/Document_Object_Model/Events#onevent_プロパティの使用)に代入します。

```js-nolint
onnavigatesuccess = (event) => { }
```

## イベント型

一般的な {{domxref("Event")}} です。

## 例

ナビゲーションが成功した場合、以前表示していた進行状況インジケーターを非表示にすることで処理できます。次のとおりです。

```js
navigation.addEventListener("navigatesuccess", (event) => {
  loadingIndicator.hidden = true;
});
```

失敗した場合は、エラーメッセージを表示できます。

```js
navigation.addEventListener("navigateerror", (event) => {
  loadingIndicator.hidden = true; // インジケーターも非表示
  showMessage(`ページの読み込みに失敗しました: ${event.message}`);
});
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- [Modern client-side routing: the Navigation API](https://developer.chrome.com/docs/web-platform/navigation-api/)<sup>(英語)</sup>
- [Navigation API explainer](https://github.com/WICG/navigation-api/blob/main/README.md)<sup>(英語)</sup>
