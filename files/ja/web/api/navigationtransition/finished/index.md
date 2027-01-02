---
title: "NavigationTransition: finished プロパティ"
short-title: finished
slug: Web/API/NavigationTransition/finished
l10n:
  sourceCommit: 7e14795a6ef2bf5e760c315ce64800dd1cd98c29
---

{{APIRef("Navigation API")}}

**`finished`** は {{domxref("NavigationTransition")}} インターフェイスの読み取り専用プロパティで、{{domxref("Navigation/navigatesuccess_event", "navigatesuccess")}} イベントが発生すると同時に履行される、または {{domxref("Navigation/navigateerror_event", "navigateerror")}} イベントが発生すると同時に拒否される {{jsxref("Promise")}} を返します。

## 値

`undefined` に解決する {{jsxref("Promise")}} です。

## 例

```js
async function cleanupNavigation() {
  await navigation.transition.finished;
  // ナビゲーションが正常に完了
  // 継続中の監視をクリーンアップ
}
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- [Modern client-side routing: the Navigation API](https://developer.chrome.com/docs/web-platform/navigation-api/)<sup>(英語)</sup>
- [Navigation API explainer](https://github.com/WICG/navigation-api/blob/main/README.md)<sup>(英語)</sup>
