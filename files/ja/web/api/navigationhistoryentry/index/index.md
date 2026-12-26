---
title: "NavigationHistoryEntry: index プロパティ"
short-title: index
slug: Web/API/NavigationHistoryEntry/index
l10n:
  sourceCommit: 7e14795a6ef2bf5e760c315ce64800dd1cd98c29
---

{{APIRef("Navigation API")}}

**`index`** は {{domxref("NavigationHistoryEntry")}} インターフェイスの読み取り専用プロパティで、履歴項目リスト内（すなわち、{{domxref("Navigation.entries()")}} が返すリスト内）における履歴項目のインデックスを返します。項目がリストに存在しない場合、または現在の文書が完全にアクティブでない場合は `-1` を返します。

## 値

履歴項目リスト内の項目の `index` を表す数値、またはこの項目がリストに存在しない場合は `-1` です。

## 例

```js
const current = navigation.currentEntry;
console.log(current.index);
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- [Modern client-side routing: the Navigation API](https://developer.chrome.com/docs/web-platform/navigation-api/)<sup>(英語)</sup>
- [Navigation API explainer](https://github.com/WICG/navigation-api/blob/main/README.md)<sup>(英語)</sup>
