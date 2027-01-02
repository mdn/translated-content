---
title: "NavigateEvent: hashChange プロパティ"
short-title: hashChange
slug: Web/API/NavigateEvent/hashChange
l10n:
  sourceCommit: 7e14795a6ef2bf5e760c315ce64800dd1cd98c29
---

{{APIRef("Navigation API")}}

**`hashChange`** は {{domxref("NavigateEvent")}} インターフェイスの読み取り専用プロパティで、ナビゲーションがフラグメントナビゲーション（すなわち、同じ文書内のフラグメント識別子への移動）の場合は `true`、それ以外の場合は `false` を返します。

## 値

論理値です。ナビゲーションがフラグメントナビゲーションの場合は `true`、そうでない場合は `false` です。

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
