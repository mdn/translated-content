---
title: "NavigationDestination: index プロパティ"
short-title: index
slug: Web/API/NavigationDestination/index
l10n:
  sourceCommit: 7e14795a6ef2bf5e760c315ce64800dd1cd98c29
---

{{APIRef("Navigation API")}}

**`index`** は {{domxref("NavigationDestination")}} インターフェイスの読み取り専用プロパティで、{{domxref("NavigateEvent.navigationType")}} が `traverse` の場合、移動先の {{domxref("NavigationHistoryEntry")}} の {{domxref("NavigationHistoryEntry.index", "index")}} の値を返します。それ以外の場合は `-1` を返します。

## 値

移動先の {{domxref("NavigationHistoryEntry")}} の `index` を表す数値、または -1 です。

## 例

```js
navigation.addEventListener("navigate", (event) => {
  console.log(event.destination.index);
});
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- [Modern client-side routing: the Navigation API](https://developer.chrome.com/docs/web-platform/navigation-api/)<sup>(英語)</sup>
- [Navigation API explainer](https://github.com/WICG/navigation-api/blob/main/README.md)<sup>(英語)</sup>
