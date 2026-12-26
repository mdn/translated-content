---
title: "NavigateEvent: formData プロパティ"
short-title: formData
slug: Web/API/NavigateEvent/formData
l10n:
  sourceCommit: 7e14795a6ef2bf5e760c315ce64800dd1cd98c29
---

{{APIRef("Navigation API")}}

**`formData`** は {{domxref("NavigateEvent")}} インターフェイスの読み取り専用プロパティで、[`POST`](/ja/docs/Web/HTTP/Reference/Methods/POST) フォーム送信の場合に送信されたデータを表す {{domxref("FormData")}} オブジェクトを返します。それ以外の場合は `null` を返します。

## 値

{{domxref("FormData")}} オブジェクト、または `null` です。

## 例

```js
navigation.addEventListener("navigate", (event) => {
  // オリジンをまたぐナビゲーションなど、一部のナビゲーションには
  // 介入できません。ブラウザーが通常通り処理できるようにします。
  if (!event.canIntercept) {
    return;
  }

  // フラグメントナビゲーションやダウンロードには介入しません。
  if (event.hashChange || event.downloadRequest !== null) {
    return;
  }

  event.intercept({
    handler() {
      if (event.formData) {
        processFormDataAndUpdateUI(event.formData, event.signal);
      } else {
        doSinglePageAppNav(event.destination, event.signal);
      }
    },
  });
});
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- [Modern client-side routing: the Navigation API](https://developer.chrome.com/docs/web-platform/navigation-api/)<sup>(英語)</sup>
- [Navigation API explainer](https://github.com/WICG/navigation-api/blob/main/README.md)<sup>(英語)</sup>
