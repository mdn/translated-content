---
title: "Navigation: navigateerror イベント"
short-title: navigateerror
slug: Web/API/Navigation/navigateerror_event
l10n:
  sourceCommit: 60898650ee472d10cc15cb91c982fede0d0c5e34
---

{{APIRef("Navigation API")}}

**`navigateerror`** は {{domxref("Navigation")}} インターフェイスのイベントで、ナビゲーションが失敗したときに発生します。

例えば、ネットワークがダウンしている場合、ナビゲーションを処理するために呼び出された {{domxref("Window/fetch", "fetch()")}} メソッドは失敗し、エラーは `navigateerror` に送られます。

## 構文

イベント名を {{domxref("EventTarget/addEventListener", "addEventListener()")}} で使用します。

```js-nolint
addEventListener("navigateerror", (event) => { })
```

または、インターフェイスの[イベントハンドラープロパティ](/ja/docs/Web/API/Document_Object_Model/Events#onevent_プロパティの使用)に代入します。

```js-nolint
onnavigateerror = (event) => { }
```

## イベント型

{{domxref("ErrorEvent")}} です。{{domxref("Event")}} を継承します。

{{InheritanceDiagram("ErrorEvent")}}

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
