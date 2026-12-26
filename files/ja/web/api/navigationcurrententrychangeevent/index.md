---
title: NavigationCurrentEntryChangeEvent
slug: Web/API/NavigationCurrentEntryChangeEvent
l10n:
  sourceCommit: 7e14795a6ef2bf5e760c315ce64800dd1cd98c29
---

{{APIRef("Navigation API")}}

**`NavigationCurrentEntryChangeEvent`** は {{domxref("Navigation API", "ナビゲーション API", "", "nocode")}} のインターフェイスで、{{domxref("Navigation/currententrychange_event", "currententrychange")}} イベントのイベントオブジェクトです。このイベントは、{{domxref("Navigation.currentEntry")}} が変更されたときに発生します。

このイベントは、同一文書ナビゲーション（例: {{domxref("Navigation.back", "back()")}} または {{domxref("Navigation.traverseTo", "traverseTo()")}}）、置換（すなわち、`history` を `replace` に設定した {{domxref("Navigation.navigate", "navigate()")}} の呼び出し）、または項目の状態を変更するその他の呼び出し（例: {{domxref("Navigation.updateCurrentEntry", "updateCurrentEntry()")}}、{{domxref("History API", "履歴 API", "", "nocode")}} の {{domxref("History.replaceState()")}}）で発生します。

このイベントはナビゲーションがコミットされた後に発生します。これは、表示されている URL が変更され、{{domxref("NavigationHistoryEntry")}} の更新が行われたことを意味します。{{domxref("Window/hashchange_event", "hashchange")}} イベントや {{domxref("Window/popstate_event", "popstate")}} イベントなどの古い API 機能から移行する際に役立ちます。

{{InheritanceDiagram}}

## コンストラクター

- {{domxref("NavigationCurrentEntryChangeEvent.NavigationCurrentEntryChangeEvent", "NavigationCurrentEntryChangeEvent()")}}
  - : 新しい `NavigationCurrentEntryChangeEvent` オブジェクトのインスタンスを作成します。

## インスタンスプロパティ

親である {{DOMxRef("Event")}} からプロパティを継承します。

- {{domxref("NavigationCurrentEntryChangeEvent.from", "from")}} {{ReadOnlyInline}}
  - : 移動元の {{domxref("NavigationHistoryEntry")}} を返します。
- {{domxref("NavigationCurrentEntryChangeEvent.navigationType", "navigationType")}} {{ReadOnlyInline}}
  - : 変更を発生させたナビゲーションの種類を返します。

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
- [Navigation API ライブデモ](https://mdn.github.io/dom-examples/navigation-api/)（[デモソースの確認](https://github.com/mdn/dom-examples/tree/main/navigation-api)<sup>(英語)</sup>）
