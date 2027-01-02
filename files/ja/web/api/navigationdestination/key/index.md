---
title: "NavigationDestination: key プロパティ"
short-title: key
slug: Web/API/NavigationDestination/key
l10n:
  sourceCommit: 7e14795a6ef2bf5e760c315ce64800dd1cd98c29
---

{{APIRef("Navigation API")}}

**`key`** は {{domxref("NavigationDestination")}} インターフェイスの読み取り専用プロパティで、{{domxref("NavigateEvent.navigationType")}} が `traverse` の場合、移動先の {{domxref("NavigationHistoryEntry")}} の {{domxref("NavigationHistoryEntry.key", "key")}} の値を返します。それ以外の場合は空文字列を返します。

`key` は、履歴項目リスト内で履歴項目のスロットを表すユーザーエージェントが生成する一意の値です。履歴内のこの位置へ移動するには {{domxref("Navigation.traverseTo()")}} を使用します。リスト内の項目が置換された場合（すなわち、{{domxref("NavigateEvent.navigationType")}} が `replace` の場合）は、同じ `key` が他の項目で再利用されます。

## 値

移動先の {{domxref("NavigationHistoryEntry")}} の `key` を表す文字列、または空文字列です。

## 例

```js
navigation.addEventListener("navigate", (event) => {
  console.log(event.destination.key);
});
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- [Modern client-side routing: the Navigation API](https://developer.chrome.com/docs/web-platform/navigation-api/)<sup>(英語)</sup>
- [Navigation API explainer](https://github.com/WICG/navigation-api/blob/main/README.md)<sup>(英語)</sup>
