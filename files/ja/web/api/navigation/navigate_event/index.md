---
title: "Navigation: navigate イベント"
short-title: navigate
slug: Web/API/Navigation/navigate_event
l10n:
  sourceCommit: 60898650ee472d10cc15cb91c982fede0d0c5e34
---

{{APIRef("Navigation API")}}

**`navigate`** は {{domxref("Navigation")}} インターフェイスのイベントで、[あらゆる種類のナビゲーション](https://github.com/WICG/navigation-api#appendix-types-of-navigations)<sup>(英語)</sup>が開始されたときに発生し、必要に応じて介入することができます。

## 構文

イベント名を {{domxref("EventTarget/addEventListener", "addEventListener()")}} で使用します。

```js-nolint
addEventListener("navigate", (event) => { })
```

または、インターフェイスの[イベントハンドラープロパティ](/ja/docs/Web/API/Document_Object_Model/Events#onevent_プロパティの使用)に代入します。

```js-nolint
onnavigate = (event) => { }
```

## イベント型

{{domxref("NavigateEvent")}}です。{{domxref("Event")}} を継承します。

{{InheritanceDiagram("NavigateEvent")}}

## 例

### `intercept()` を使用したナビゲーションの処理

```js
navigation.addEventListener("navigate", (event) => {
  // オリジンをまたぐナビゲーションやダウンロードリクエストなど、
  // 介入すべきでない場合は早期に終了
  if (shouldNotIntercept(event)) {
    return;
  }

  const url = new URL(event.destination.url);

  if (url.pathname.startsWith("/articles/")) {
    event.intercept({
      async handler() {
        // URL はすでに変更されているため、
        // 新しいコンテンツを取得する間、スピナーや読み込みページなどを表示
        renderArticlePagePlaceholder();

        // 新しいコンテンツを取得し、準備できたら表示
        const articleContent = await getArticleContent(url.pathname);
        renderArticlePage(articleContent);
      },
    });
  }
});
```

> [!NOTE]
> Navigation API が利用できる前は、同様の処理を行うには、リンク上のすべてのクリックイベントを待ち受け、`event.preventDefault()` を実行し、適切な {{domxref("History.pushState()")}} 呼び出しを行った上で、新しい URL に基づいてページビューを設定する必要がありました。また、ユーザーが開始したリンククリックのみを処理でき、すべてのナビゲーションには対応できませんでした。

### `scroll()` を使用したスクロールの処理

このナビゲーション介入の例では、`handler()` 関数は記事コンテンツを取得してレンダリングすることから始めますが、その後に二次的なコンテンツを取得してレンダリングします。二次的なコンテンツもレンダリングされるまで待つより、メインの記事コンテンツが利用可能になり次第、その位置にページをスクロールしてユーザーが操作できるようにする方が適切です。そのために、両者の間に {{domxref("NavigateEvent.scroll", "scroll()")}} 呼び出しを追加しています。

```js
navigation.addEventListener("navigate", (event) => {
  if (shouldNotIntercept(navigateEvent)) {
    return;
  }
  const url = new URL(event.destination.url);

  if (url.pathname.startsWith("/articles/")) {
    event.intercept({
      async handler() {
        const articleContent = await getArticleContent(url.pathname);
        renderArticlePage(articleContent);

        event.scroll();

        const secondaryContent = await getSecondaryContent(url.pathname);
        addSecondaryContent(secondaryContent);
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
