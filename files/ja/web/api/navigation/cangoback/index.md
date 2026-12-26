---
title: "Navigation: canGoBack プロパティ"
short-title: canGoBack
slug: Web/API/Navigation/canGoBack
l10n:
  sourceCommit: 7e14795a6ef2bf5e760c315ce64800dd1cd98c29
---

{{APIRef("Navigation API")}}

**`canGoBack`** は {{domxref("Navigation")}} インターフェイスの読み取り専用プロパティで、ナビゲーション履歴を後方に移動できる場合は `true` を返します（すなわち、{{domxref("Navigation.currentEntry", "currentEntry")}} が履歴項目のリストの先頭ではない場合）。
移動できない場合は `false` を返します。

## 値

論理値です。ナビゲーション履歴を後方に移動できる場合は `true`、それ以外の場合は `false` です。

## 例

```js
async function backHandler() {
  if (navigation.canGoBack) {
    await navigation.back().finished;
    // ナビゲーションが完了した後の必要なクリーンアップを処理
  } else {
    displayBanner("最初のページにいます");
  }
}

async function forwardHandler() {
  if (navigation.canGoForward) {
    await navigation.forward().finished;
    // ナビゲーションが完了した後の必要なクリーンアップを処理
  } else {
    displayBanner("最後のページにいます");
  }
}
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- [Modern client-side routing: the Navigation API](https://developer.chrome.com/docs/web-platform/navigation-api/)<sup>(英語)</sup>
- [Navigation API explainer](https://github.com/WICG/navigation-api/blob/main/README.md)<sup>(英語)</sup>
