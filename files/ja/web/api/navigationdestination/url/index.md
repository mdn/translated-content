---
title: "NavigationDestination: url プロパティ"
short-title: url
slug: Web/API/NavigationDestination/url
l10n:
  sourceCommit: 7e14795a6ef2bf5e760c315ce64800dd1cd98c29
---

{{APIRef("Navigation API")}}

**`url`** は {{domxref("NavigationDestination")}} インターフェイスの読み取り専用プロパティで、移動先の URL を返します。

## 値

文字列です。

## 例

### `intercept()` を使用したナビゲーションの処理

```js
navigation.addEventListener("navigate", (event) => {
  // オリジンをまたぐナビゲーションやダウンロードリクエストなど、
  // このナビゲーションに介入すべきでない場合は早期に終了
  if (shouldNotIntercept(event)) {
    return;
  }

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
