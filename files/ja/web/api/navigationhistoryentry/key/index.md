---
title: "NavigationHistoryEntry: key プロパティ"
short-title: key
slug: Web/API/NavigationHistoryEntry/key
l10n:
  sourceCommit: 7e14795a6ef2bf5e760c315ce64800dd1cd98c29
---

{{APIRef("Navigation API")}}

**`key`** は {{domxref("NavigationHistoryEntry")}} インターフェイスの読み取り専用プロパティで、履歴項目の `key` を返します。現在の文書が完全にアクティブでない場合は空文字列を返します。これは、項目リスト内で履歴項目のスロットを表すユーザーエージェントが生成する一意の値です。このスロットへの移動には {{domxref("Navigation.traverseTo()")}} を使用します。リスト内の項目が置換された場合（すなわち、{{domxref("NavigateEvent.navigationType")}} が `replace` の場合）は、同じ `key` が他の項目で再利用されます。

履歴項目の {{domxref("NavigationHistoryEntry.id", "id")}}とは異なります。`id` は、項目リスト内のスロットではなく特定の履歴項目を常に表すユーザーエージェントが生成する一意の値です。ストレージキャッシュなどの外部リソースとの関連付けに役立ちます。

## 値

{{domxref("NavigationHistoryEntry")}} の `key` を表す文字列です。

## 例

### 基本的な使い方

```js
const current = navigation.currentEntry;
console.log(current.key);
```

### ホームボタンの設定

```js
function initHomeBtn() {
  // 最初に読み込まれた項目のキーを取得
  // ユーザーが常にこのビューに戻れるようにする
  const { key } = navigation.currentEntry;
  backToHomeButton.onclick = () => {
    navigation.traverseTo(key);
  };
}
// リンククリックなどの navigate イベントに介入し、
// 単一ページナビゲーションに置き換える
navigation.addEventListener("navigate", (event) => {
  event.intercept({
    async handler() {
      // 別のビューへ移動
      // 「ホーム」ボタンは常に動作する
    },
  });
});
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- [Modern client-side routing: the Navigation API](https://developer.chrome.com/docs/web-platform/navigation-api/)<sup>(英語)</sup>
- [Navigation API explainer](https://github.com/WICG/navigation-api/blob/main/README.md)<sup>(英語)</sup>
