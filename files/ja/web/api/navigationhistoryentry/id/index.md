---
title: "NavigationHistoryEntry: id プロパティ"
short-title: id
slug: Web/API/NavigationHistoryEntry/id
l10n:
  sourceCommit: 7e14795a6ef2bf5e760c315ce64800dd1cd98c29
---

{{APIRef("Navigation API")}}

**`id`** は {{domxref("NavigationHistoryEntry")}} インターフェイスの読み取り専用プロパティで、履歴項目の `id` を返します。現在の文書が完全にアクティブでない場合は空文字列を返します。これは特定の履歴項目を常に表すユーザーエージェントが生成する一意の値で、ストレージキャッシュなどの外部リソースとの関連付けに役立ちます。

履歴項目の {{domxref("NavigationHistoryEntry.key", "key")}}とは異なります。`key` は、項目自体ではなく項目リスト内での履歴項目のスロットを表すユーザーエージェントが生成する一意の値です。このスロットへの移動には {{domxref("Navigation.traverseTo()")}} を使用します。リスト内の項目が置換された場合（すなわち、{{domxref("NavigateEvent.navigationType")}} が `replace` の場合）は、同じ `key` が他の項目で再利用されます。

## 値

{{domxref("NavigationHistoryEntry")}} の `id` を表す文字列です。

## 例

```js
const current = navigation.currentEntry;
console.log(current.id);
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- [Modern client-side routing: the Navigation API](https://developer.chrome.com/docs/web-platform/navigation-api/)<sup>(英語)</sup>
- [Navigation API explainer](https://github.com/WICG/navigation-api/blob/main/README.md)<sup>(英語)</sup>
