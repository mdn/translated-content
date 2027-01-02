---
title: "NavigationCurrentEntryChangeEvent: from プロパティ"
short-title: from
slug: Web/API/NavigationCurrentEntryChangeEvent/from
l10n:
  sourceCommit: 7e14795a6ef2bf5e760c315ce64800dd1cd98c29
---

{{APIRef("Navigation API")}}

**`from`** は {{domxref("NavigationCurrentEntryChangeEvent")}} インターフェイスの読み取り専用プロパティで、移動元の {{domxref("NavigationHistoryEntry")}} を返します。

## 値

{{domxref("NavigationHistoryEntry")}} オブジェクトです。

## 例

```js
navigation.addEventListener("currententrychange", (event) => {
  console.log(event.from);
});
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- [Modern client-side routing: the Navigation API](https://developer.chrome.com/docs/web-platform/navigation-api/)<sup>(英語)</sup>
- [Navigation API explainer](https://github.com/WICG/navigation-api/blob/main/README.md)<sup>(英語)</sup>
