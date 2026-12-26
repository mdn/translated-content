---
title: "Navigation: activation プロパティ"
short-title: activation
slug: Web/API/Navigation/activation
l10n:
  sourceCommit: 7e14795a6ef2bf5e760c315ce64800dd1cd98c29
---

{{APIRef("Navigation API")}}

**`activation`** は {{domxref("Navigation")}} インターフェイスの読み取り専用プロパティで、この文書を「アクティブ化」した直近の文書間ナビゲーションに関する情報を含む {{domxref("NavigationActivation")}} オブジェクトを返します。このプロパティは、同一文書ナビゲーション中も一定です。

## 値

{{domxref("NavigationActivation")}} オブジェクト、または現在の文書が最初の `about:blank` 文書である場合は `null` です。

## 例

```js
if (navigation.activation) {
  console.log(navigation.activation.entry.url);
}
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- [Modern client-side routing: the Navigation API](https://developer.chrome.com/docs/web-platform/navigation-api/)<sup>(英語)</sup>
- [Navigation API explainer](https://github.com/WICG/navigation-api/blob/main/README.md)<sup>(英語)</sup>
