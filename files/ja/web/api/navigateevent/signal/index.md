---
title: "NavigateEvent: signal プロパティ"
short-title: signal
slug: Web/API/NavigateEvent/signal
l10n:
  sourceCommit: 77ea71add6054857698eb7ac1bfec8c7afe9ad4f
---

{{APIRef("Navigation API")}}

**`signal`** は {{domxref("NavigateEvent")}} インターフェイスの読み取り専用プロパティで、{{domxref("AbortSignal")}} を返します。ナビゲーションがキャンセルされた場合（例えば、ユーザーがブラウザーの「停止」ボタンを押した場合、または別のナビゲーションが開始されたことにより進行中のナビゲーションがキャンセルされた場合）、このシグナルは中止状態になります。

## 値

{{domxref("AbortSignal")}} オブジェクトです。

## 例

ここでの基本的な考え方は、`signal` プロパティを関連する {{domxref("Window/fetch", "fetch()")}} 操作に渡せるという点です。ナビゲーションがキャンセルされた場合に `fetch()` 操作を安全に中止できるため、不要になったフェッチに帯域幅を浪費することを避けられます。

```js
navigation.addEventListener("navigate", (event) => {
  event.intercept({
    async handler() {
      // …

      await fetch(`/img/some-image.jpg`, { signal: event.signal });

      // …
    },
  });
});
```

> [!NOTE]
> より詳しい例については、[例: 次へ/前へボタン](https://github.com/WICG/navigation-api#example-nextprevious-buttons)<sup>(英語)</sup>を参照してください。

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- [Modern client-side routing: the Navigation API](https://developer.chrome.com/docs/web-platform/navigation-api/)<sup>(英語)</sup>
- [Navigation API explainer](https://github.com/WICG/navigation-api/blob/main/README.md)<sup>(英語)</sup>
