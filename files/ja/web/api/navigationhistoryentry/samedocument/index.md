---
title: "NavigationHistoryEntry: sameDocument プロパティ"
short-title: sameDocument
slug: Web/API/NavigationHistoryEntry/sameDocument
l10n:
  sourceCommit: 7e14795a6ef2bf5e760c315ce64800dd1cd98c29
---

{{APIRef("Navigation API")}}

**`sameDocument`** は {{domxref("NavigationHistoryEntry")}} インターフェイスの読み取り専用プロパティで、この履歴項目が現在の {{domxref("Document")}} の値と同じ `document` を参照し、かつ現在の文書が完全にアクティブな場合は `true`、それ以外の場合は `false` を返します。

## 値

論理値です。

## 例

```js
const current = navigation.currentEntry;
console.log(current.sameDocument);
// 常に true を返す
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- [Modern client-side routing: the Navigation API](https://developer.chrome.com/docs/web-platform/navigation-api/)<sup>(英語)</sup>
- [Navigation API explainer](https://github.com/WICG/navigation-api/blob/main/README.md)<sup>(英語)</sup>
