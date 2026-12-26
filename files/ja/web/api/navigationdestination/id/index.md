---
title: "NavigationDestination: id プロパティ"
short-title: id
slug: Web/API/NavigationDestination/id
l10n:
  sourceCommit: 7e14795a6ef2bf5e760c315ce64800dd1cd98c29
---

{{APIRef("Navigation API")}}

**`id`** は {{domxref("NavigationDestination")}} インターフェイスの読み取り専用プロパティで、{{domxref("NavigateEvent.navigationType")}} が `traverse` の場合、移動先の {{domxref("NavigationHistoryEntry")}} の {{domxref("NavigationHistoryEntry.id", "id")}} の値を返します。それ以外の場合は空文字列を返します。

`id` は、履歴項目を常に表すユーザーエージェントが生成する一意の値で、履歴項目とストレージキャッシュなどの外部リソースを関連付けるために役立ちます。

## 値

移動先の {{domxref("NavigationHistoryEntry")}} の `id` を表す文字列、または空文字列です。

## 例

```js
navigation.addEventListener("navigate", (event) => {
  console.log(event.destination.id);
});
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- [Modern client-side routing: the Navigation API](https://developer.chrome.com/docs/web-platform/navigation-api/)<sup>(英語)</sup>
- [Navigation API explainer](https://github.com/WICG/navigation-api/blob/main/README.md)<sup>(英語)</sup>
