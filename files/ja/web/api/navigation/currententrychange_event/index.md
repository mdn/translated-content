---
title: "Navigation: currententrychange イベント"
short-title: currententrychange
slug: Web/API/Navigation/currententrychange_event
l10n:
  sourceCommit: 60898650ee472d10cc15cb91c982fede0d0c5e34
---

{{APIRef("Navigation API")}}

**`currententrychange`** は {{domxref("Navigation")}} インターフェイスのイベントで、{{domxref("Navigation.currentEntry")}} が変更されたときに発生します。

このイベントは次の場合に発生します。

- 同一文書ナビゲーション（例: {{domxref("Navigation.back", "back()")}} または {{domxref("Navigation.traverseTo", "traverseTo()")}}）。

- 置換（すなわち、`history` を `replace` に設定した {{domxref("Navigation.navigate", "navigate()")}} 呼び出し）。

- 項目の状態を変更するその他の呼び出し（例: {{domxref("Navigation.updateCurrentEntry", "updateCurrentEntry()")}}、または {{domxref("History API", "History API", "", "nocode")}} の {{domxref("History.replaceState()")}}）。

このイベントはナビゲーションがコミットされた後に発生します。これは、表示されている URL が変更され、{{domxref("NavigationHistoryEntry")}} の更新が行われたことを意味します。{{domxref("Window/hashchange_event", "hashchange")}} イベントや {{domxref("Window/popstate_event", "popstate")}} イベントなどの古い API 機能から移行する際に役立ちます。

## 構文

イベント名を {{domxref("EventTarget/addEventListener", "addEventListener()")}} で使用します。

```js-nolint
addEventListener("currententrychange", (event) => { })
```

または、インターフェイスの[イベントハンドラープロパティ](/ja/docs/Web/API/Document_Object_Model/Events#onevent_プロパティの使用)に代入します。

```js-nolint
oncurrententrychange = (event) => { }
```

## イベント型

{{domxref("NavigationCurrentEntryChangeEvent")}}です。{{domxref("Event")}} を継承します。

{{InheritanceDiagram("NavigationCurrentEntryChangeEvent")}}

## 例

ナビゲーションデータのレポート：

```js
navigation.addEventListener("currententrychange", () => {
  const data = navigation.currentEntry.getState();
  submitAnalyticsData(data.analytics);
});
```

項目ごとのイベントを設定：

```js
navigation.addEventListener("currententrychange", () => {
  navigation.currentEntry.addEventListener("dispose", genericDisposeHandler);
});
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- [Modern client-side routing: the Navigation API](https://developer.chrome.com/docs/web-platform/navigation-api/)<sup>(英語)</sup>
- [Navigation API explainer](https://github.com/WICG/navigation-api/blob/main/README.md)<sup>(英語)</sup>
