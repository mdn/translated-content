---
title: "NavigateEvent: scroll() メソッド"
short-title: scroll()
slug: Web/API/NavigateEvent/scroll
l10n:
  sourceCommit: 77ea71add6054857698eb7ac1bfec8c7afe9ad4f
---

{{APIRef("Navigation API")}}

**`scroll()`** は {{domxref("NavigateEvent")}} インターフェイスのメソッドで、ナビゲーション処理が完了する前にブラウザーによるスクロール動作を発生させたい場合に呼び出して、ナビゲーションに応答して発生するブラウザーによるスクロール動作を手動で開始できます。

## 構文

```js-nolint
scroll()
```

### 引数

なし。

### 返値

なし (`undefined`)。

### 例外

- `InvalidStateError` {{domxref("DOMException")}}
  - : 現在の {{domxref("Document")}} がまだアクティブでない場合、またはナビゲーションがキャンセルされた場合に発生します。
- `SecurityError` {{domxref("DOMException")}}
  - : ユーザーエージェントではなく、{{domxref("EventTarget.dispatchEvent", "dispatchEvent()")}} 呼び出しによってイベントが配信された場合に発生します。

## 例

### `scroll()` を使用したスクロールの処理

このナビゲーションへの介入の例では、`handler()` 関数は記事コンテンツを取得してレンダリングすることから始めますが、その後に二次的なコンテンツを取得してレンダリングします。二次的なコンテンツもレンダリングされるまで待つより、メインの記事コンテンツが利用可能になり次第、その位置にページをスクロールしてユーザーが操作できるようにする方が適切です。そのために、両者の間に `scroll()` 呼び出しを追加しています。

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
