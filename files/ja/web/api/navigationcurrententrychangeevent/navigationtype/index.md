---
title: "NavigationCurrentEntryChangeEvent: navigationType プロパティ"
short-title: navigationType
slug: Web/API/NavigationCurrentEntryChangeEvent/navigationType
l10n:
  sourceCommit: 7e14795a6ef2bf5e760c315ce64800dd1cd98c29
---

{{APIRef("Navigation API")}}

**`navigationType`** は {{domxref("NavigationCurrentEntryChangeEvent")}} インターフェイスの読み取り専用プロパティで、変更を発生させたナビゲーションの種類を返します。{{domxref("Navigation.updateCurrentEntry()")}} によって変更が発生した場合、このプロパティは `null` になることがあります。

## 値

ナビゲーションの種類を表す列挙値です。

指定可能な値は次のとおりです。

- `push`: 新しい場所へ移動し、新しい項目を履歴リストに追加します。
- `reload`: {{domxref("Navigation.currentEntry")}} を再読み込みします。
- `replace`: {{domxref("Navigation.currentEntry")}} が新しい履歴項目に置換されます。この新しい項目は同じ {{domxref("NavigationHistoryEntry.key", "key")}} を再利用しますが、異なる {{domxref("NavigationHistoryEntry.id", "id")}} が割り当てられます。
- `traverse`: ブラウザーが既存の履歴項目から別の既存の履歴項目へ移動します。

## 例

```js
navigation.addEventListener("currententrychange", (event) => {
  console.log(event.navigationType);
});
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- [Modern client-side routing: the Navigation API](https://developer.chrome.com/docs/web-platform/navigation-api/)<sup>(英語)</sup>
- [Navigation API explainer](https://github.com/WICG/navigation-api/blob/main/README.md)<sup>(英語)</sup>
