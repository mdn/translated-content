---
title: "Navigation: transition プロパティ"
short-title: transition
slug: Web/API/Navigation/transition
l10n:
  sourceCommit: 4a873b9316fad777692bc15abaacac2f7648b9e8
---

{{APIRef("Navigation API")}}

**`transition`** は {{domxref("Navigation")}} インターフェイスの読み取り専用プロパティで、進行中のナビゲーションの状態を表す {{domxref("NavigationTransition")}} オブジェクトを返し、これをナビゲーションの追跡に使用できます。

`Navigation.transition` は、[`intercept()`](/ja/docs/Web/API/NavigateEvent/intercept) ハンドラーが未解決の間（すなわち、[ナビゲーションへの介入時](/ja/docs/Web/API/Navigation/navigate_event#intercept_を使用したナビゲーションの処理)）のみ設定され、それ以外の場合は `null` です。

## 値

現在進行中のナビゲーションがない場合は `null`、それ以外の場合は {{domxref("NavigationTransition")}} オブジェクトです。

## 例

```js
async function handleTransition() {
  if (navigation.transition) {
    showLoadingSpinner();
    await navigation.transition.finished;
    hideLoadingSpinner();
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
