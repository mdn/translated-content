---
title: "NavigateEvent: info プロパティ"
short-title: info
slug: Web/API/NavigateEvent/info
l10n:
  sourceCommit: 7e14795a6ef2bf5e760c315ce64800dd1cd98c29
---

{{APIRef("Navigation API")}}

**`info`** は {{domxref("NavigateEvent")}} インターフェイスの読み取り専用プロパティで、ナビゲーションを開始した操作（例えば、{{domxref("Navigation.back()")}} または {{domxref("Navigation.navigate()")}}）によって渡された `info` データ値を返します。`info` データが渡されなかった場合は `undefined` を返します。

## 値

ナビゲーションを開始した操作によって渡された `info` の値、または渡されなかった場合は `undefined` です。

## 例

`info` の使用例として、特定の経路にどのように到達したかによって、異なる単一ページナビゲーションのレンダリングを開始することができます。例えば、写真ギャラリーアプリを考えます。さまざまな経路を介して、同じ写真の URL と状態に到達できる場合があります。経路ごとに写真を表示するための異なるアニメーションを使用したい場合があります。

```js
navigation.addEventListener("navigate", (event) => {
  if (isPhotoNavigation(event)) {
    event.intercept({
      async handler() {
        switch (event.info?.via) {
          case "go-left": {
            await animateLeft();
            break;
          }
          case "go-right": {
            await animateRight();
            break;
          }
          case "gallery": {
            await animateZoomFromThumbnail(event.info.thumbnail);
            break;
          }
        }

        // TODO: 写真を実際に読み込む。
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
- `info` を渡すことができるメソッド — {{domxref("Navigation.back()")}}、{{domxref("Navigation.forward()")}}、{{domxref("Navigation.navigate()")}}、{{domxref("Navigation.reload()")}}、{{domxref("Navigation.traverseTo()")}}
