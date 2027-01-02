---
title: NavigationTransition
slug: Web/API/NavigationTransition
l10n:
  sourceCommit: 25abd448c8a088e9f333360dea0adbe8143e6b86
---

{{APIRef("Navigation API")}}

**`NavigationTransition`** は{{domxref("Navigation API", "ナビゲーション API", "", "nocode")}} のインターフェイスで、進行中のナビゲーション、つまり {{domxref("Navigation/navigatesuccess_event", "navigatesuccess")}} または {{domxref("Navigation/navigateerror_event", "navigateerror")}} の段階に達していないナビゲーションを表します。

このインターフェイスには、{{domxref("Navigation.transition")}} プロパティを介してアクセスします。
このプロパティは、[`intercept()`](/ja/docs/Web/API/NavigateEvent/intercept) ハンドラーが未解決の間（すなわち、[ナビゲーションへの介入中](/ja/docs/Web/API/Navigation/navigate_event#intercept_を使用したナビゲーションの処理)）のみ設定され、それ以外の場合は `null` です。

{{InheritanceDiagram}}

## インスタンスプロパティ

- {{domxref("NavigationTransition.committed", "committed")}} {{ReadOnlyInline}}
  - : {{domxref("Navigation.currentEntry")}} が更新され、ブラウザーに新しい URL が表示されたときに履行される {{jsxref("Promise")}} を返します。ナビゲーションはコミット済みになります。
- {{domxref("NavigationTransition.finished", "finished")}} {{ReadOnlyInline}}
  - : {{domxref("Navigation/navigatesuccess_event", "navigatesuccess")}} イベントが発生すると同時に履行される、または {{domxref("Navigation/navigateerror_event", "navigateerror")}} イベントが発生すると同時に拒否される {{jsxref("Promise")}} を返します。
- {{domxref("NavigationTransition.from", "from")}} {{ReadOnlyInline}}
  - : ナビゲーションの遷移元である {{domxref("NavigationHistoryEntry")}} を返します。
- {{domxref("NavigationTransition.navigationType", "navigationType")}} {{ReadOnlyInline}}
  - : 進行中のナビゲーションの種類を返します。
- {{domxref("NavigationTransition.to", "to")}} {{ReadOnlyInline}}
  - : ナビゲーションの遷移先である {{domxref("NavigationDestination")}} を返します。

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
- [Navigation API ライブデモ](https://mdn.github.io/dom-examples/navigation-api/)（[デモソースの確認](https://github.com/mdn/dom-examples/tree/main/navigation-api)<sup>(英語)</sup>）
