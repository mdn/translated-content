---
title: "NavigationHistoryEntry: url プロパティ"
short-title: url
slug: Web/API/NavigationHistoryEntry/url
l10n:
  sourceCommit: 7e14795a6ef2bf5e760c315ce64800dd1cd98c29
---

{{APIRef("Navigation API")}}

**`url`** は {{domxref("NavigationHistoryEntry")}} インターフェイスの読み取り専用プロパティで、この履歴項目の絶対 URL を返します。項目が現在の文書とは異なる文書（`sameDocument` プロパティが `false`）に対応し、かつその文書の {{httpheader("Referrer-Policy")}} ヘッダーが `no-referrer` または `origin` に設定されている場合、このプロパティは `null` を返します。現在の文書が完全にアクティブでない場合は、空文字列を返します。

## 値

URL を表す文字列、または `null` です。

## 例

```js
const current = navigation.currentEntry;
console.log(current.url);
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- [Modern client-side routing: the Navigation API](https://developer.chrome.com/docs/web-platform/navigation-api/)<sup>(英語)</sup>
- [Navigation API explainer](https://github.com/WICG/navigation-api/blob/main/README.md)<sup>(英語)</sup>
