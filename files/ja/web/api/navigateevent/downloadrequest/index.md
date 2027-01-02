---
title: "NavigateEvent: downloadRequest プロパティ"
short-title: downloadRequest
slug: Web/API/NavigateEvent/downloadRequest
l10n:
  sourceCommit: 7e14795a6ef2bf5e760c315ce64800dd1cd98c29
---

{{APIRef("Navigation API")}}

**`downloadRequest`** は {{domxref("NavigateEvent")}} インターフェイスの読み取り専用プロパティで、ダウンロードナビゲーションの場合（例えば、`download` 属性を持つ {{htmlelement("a")}} 要素または {{htmlelement("area")}} 要素）、ダウンロードが要求されたファイルのファイル名を返します。それ以外の場合は `null` を返します。

## 値

ダウンロードが要求されたファイルのファイル名を含む文字列、または `null` です。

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
