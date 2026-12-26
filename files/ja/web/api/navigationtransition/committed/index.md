---
title: "NavigationTransition: committed プロパティ"
short-title: committed
slug: Web/API/NavigationTransition/committed
l10n:
  sourceCommit: e37e6f1ca594cd444b243be19637171790bbb656
---

{{APIRef("Navigation API")}}

**`committed`** は {{domxref("NavigationTransition")}} インターフェイスの読み取り専用プロパティで、{{domxref("Navigation.currentEntry")}} が更新され、ブラウザーに新しい URL が表示されたときに履行される {{jsxref("Promise")}} を返します。ナビゲーションはこの時点でコミット済みになります。これは、ナビゲーションのすべての[事前コミットハンドラー](/ja/docs/Web/API/NavigateEvent/intercept#precommithandlerによる事前コミット処理)が履行された後に発生します。

いずれかの事前コミットハンドラーが拒否された場合、`committed` プロミスは拒否されます。

## 値

`undefined` に解決する {{jsxref("Promise")}} です。

## 例

```js
async function lockInNavigation() {
  await navigation.transition.committed;
  // ナビゲーションが正常にコミット済み
}
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- [Modern client-side routing: the Navigation API](https://developer.chrome.com/docs/web-platform/navigation-api/)<sup>(英語)</sup>
- [Navigation API explainer](https://github.com/WICG/navigation-api/blob/main/README.md)<sup>(英語)</sup>
