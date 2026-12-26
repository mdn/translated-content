---
title: NavigationDestination
slug: Web/API/NavigationDestination
l10n:
  sourceCommit: 7e14795a6ef2bf5e760c315ce64800dd1cd98c29
---

{{APIRef("Navigation API")}}

**`NavigationDestination`** は {{domxref("Navigation API", "ナビゲーション API", "", "nocode")}} のインターフェイスで、現在のナビゲーションにおける移動先を表します。

このインターフェイスには、{{domxref("NavigateEvent.destination")}} プロパティを介してアクセスします。

{{InheritanceDiagram}}

## インスタンスプロパティ

- {{domxref("NavigationDestination.id", "id")}} {{ReadOnlyInline}}
  - : {{domxref("NavigateEvent.navigationType")}} が `traverse` の場合、移動先の {{domxref("NavigationHistoryEntry")}} の {{domxref("NavigationHistoryEntry.id", "id")}} の値を返します。それ以外の場合は空文字列を返します。
- {{domxref("NavigationDestination.index", "index")}} {{ReadOnlyInline}}
  - : {{domxref("NavigateEvent.navigationType")}} が `traverse` の場合、移動先の {{domxref("NavigationHistoryEntry")}} の {{domxref("NavigationHistoryEntry.index", "index")}} の値を返します。それ以外の場合は `-1` を返します。
- {{domxref("NavigationDestination.key", "key")}} {{ReadOnlyInline}}
  - : {{domxref("NavigateEvent.navigationType")}} が `traverse` の場合、移動先の {{domxref("NavigationHistoryEntry")}} の {{domxref("NavigationHistoryEntry.key", "key")}} の値を返します。それ以外の場合は空文字列を返します。
- {{domxref("NavigationDestination.sameDocument", "sameDocument")}} {{ReadOnlyInline}}
  - : ナビゲーション先が現在の {{domxref("Document")}} の値と同じ `document` である場合は `true`、それ以外の場合は `false` を返します。
- {{domxref("NavigationDestination.url", "url")}} {{ReadOnlyInline}}
  - : 移動先の URL を返します。

## インスタンスメソッド

- {{domxref("NavigationDestination.getState", "getState()")}}
  - : 移動先の {{domxref("NavigationHistoryEntry")}} またはナビゲーション操作（例: {{domxref("Navigation.navigate()", "navigate()")}}）に関連付けられた利用可能な状態の複製を、必要に応じて返します。

## 例

```js
navigation.addEventListener("navigate", (event) => {
  // オリジンをまたぐナビゲーションやダウンロードリクエストなど、
  // このナビゲーションに介入すべきでない場合は早期に終了
  if (shouldNotIntercept(event)) {
    return;
  }

  // NavigationDestination.url の値から構築された
  // URL() オブジェクトを返す
  const url = new URL(event.destination.url);

  if (url.pathname.startsWith("/articles/")) {
    event.intercept({
      async handler() {
        // URL はすでに変更されているため、新しいコンテンツを取得する間、
        // スピナーや読み込みページなどのプレースホルダーを表示
        renderArticlePagePlaceholder();

        // 新しいコンテンツを取得し、準備できたら表示
        const articleContent = await getArticleContent(url.pathname);
        renderArticlePage(articleContent);
      },
    });
  }
});
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- [Modern client-side routing: the Navigation API](https://developer.chrome.com/docs/web-platform/navigation-api/)<sup>(英語)</sup>
- [Navigation API explainer](https://github.com/WICG/navigation-api/blob/main/README.md)<sup>(英語)</sup>
- [Navigation API ライブデモ](https://mdn.github.io/dom-examples/navigation-api/)（[デモソースの確認](https://github.com/mdn/dom-examples/tree/main/navigation-api)<sup>(英語)</sup>）
