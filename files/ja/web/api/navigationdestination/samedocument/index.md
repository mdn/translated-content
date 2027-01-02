---
title: "NavigationDestination: sameDocument プロパティ"
short-title: sameDocument
slug: Web/API/NavigationDestination/sameDocument
l10n:
  sourceCommit: 7e14795a6ef2bf5e760c315ce64800dd1cd98c29
---

{{APIRef("Navigation API")}}

**`sameDocument`** は {{domxref("NavigationDestination")}} インターフェイスの読み取り専用プロパティで、ナビゲーション先が現在の {{domxref("Document")}} の値と同じ `document` である場合は `true`、それ以外の場合は `false` を返します。

ナビゲーションが同一文書内か文書間かを確認するのに役立ちます。

## 値

論理値です。

## 例

```js
navigation.addEventListener("navigate", (event) => {
  console.log(event.destination.sameDocument);
});
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- [Modern client-side routing: the Navigation API](https://developer.chrome.com/docs/web-platform/navigation-api/)<sup>(英語)</sup>
- [Navigation API explainer](https://github.com/WICG/navigation-api/blob/main/README.md)<sup>(英語)</sup>
