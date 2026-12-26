---
title: "NavigationTransition: to プロパティ"
short-title: to
slug: Web/API/NavigationTransition/to
l10n:
  sourceCommit: 25abd448c8a088e9f333360dea0adbe8143e6b86
---

{{APIRef("Navigation API")}}

**`to`** は {{domxref("NavigationTransition")}} インターフェイスの読み取り専用プロパティで、遷移先の {{domxref("NavigationDestination")}} を返します。

これは {{domxref("NavigateEvent.destination")}} プロパティと似ていますが、それとは異なり、{{domxref("Navigation.navigate_event", "navigate")}} イベントハンドラー外でも利用できます。URL が変更される前に関数を呼び出す場合（事前コミット中やエラー時など）に特に役立ちます。

## 値

{{domxref("NavigationDestination")}} オブジェクトです。

## 例

### ナビゲーションエラーの処理

```js
navigation.onnavigateerror = (e) => {
  if (navigation.transition?.to?.url === loginPageURL) {
    /* ログインページへの移動が失敗したときに何かを実行 */
  }
};
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- [Modern client-side routing: the Navigation API](https://developer.chrome.com/docs/web-platform/navigation-api/)<sup>(英語)</sup>
- [Navigation API explainer](https://github.com/WICG/navigation-api/blob/main/README.md)<sup>(英語)</sup>
