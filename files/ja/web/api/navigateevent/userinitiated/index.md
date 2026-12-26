---
title: "NavigateEvent: userInitiated プロパティ"
short-title: userInitiated
slug: Web/API/NavigateEvent/userInitiated
l10n:
  sourceCommit: 06ab986fc58ffb4e12b9f9962ee3c2783ce1290b
---

{{APIRef("Navigation API")}}

**`userInitiated`** は {{domxref("NavigateEvent")}} インターフェイスの読み取り専用プロパティで、ナビゲーションがユーザーによって開始された場合（例えば、リンクをクリック、フォームを送信、ブラウザーの「戻る」/「進む」ボタンを押した場合）は `true`、それ以外の場合は `false` を返します。

> [!NOTE]
> [付録: ナビゲーションの種類](https://github.com/WICG/navigation-api#appendix-types-of-navigations)<sup>(英語)</sup>にある表は、どのナビゲーションの種類がユーザーによって開始されるかを示しています。

## 値

論理値です。ナビゲーションがユーザーによって開始された場合は `true`、そうでない場合は `false` です。

## 例

### イベントの `userInitiated` を取得

```js
navigation.addEventListener("navigate", (event) => {
  console.log(event.userInitiated);
});
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- [Modern client-side routing: the Navigation API](https://developer.chrome.com/docs/web-platform/navigation-api/)<sup>(英語)</sup>
- [Navigation API explainer](https://github.com/WICG/navigation-api/blob/main/README.md)<sup>(英語)</sup>
