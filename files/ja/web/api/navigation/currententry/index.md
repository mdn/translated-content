---
title: "Navigation: currentEntry プロパティ"
short-title: currentEntry
slug: Web/API/Navigation/currentEntry
l10n:
  sourceCommit: 7e14795a6ef2bf5e760c315ce64800dd1cd98c29
---

{{APIRef("Navigation API")}}

**`currentEntry`** は {{domxref("Navigation")}} インターフェイスの読み取り専用プロパティで、現在ユーザーがナビゲートしている位置を表す {{domxref("NavigationHistoryEntry")}} オブジェクトを返します。

## 値

{{domxref("NavigationHistoryEntry")}} オブジェクトです。

## 例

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
