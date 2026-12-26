---
title: "NavigateEvent: sourceElement プロパティ"
short-title: sourceElement
slug: Web/API/NavigateEvent/sourceElement
l10n:
  sourceCommit: 06ab986fc58ffb4e12b9f9962ee3c2783ce1290b
---

{{APIRef("Navigation API")}}

**`sourceElement`** は {{domxref("NavigateEvent")}} インターフェイスの読み取り専用プロパティで、ナビゲーションが要素によって開始された場合に、ナビゲーションを開始した要素を表す {{domxref("Element")}} オブジェクトを返します。

ナビゲーションを開始する要素には、次のものがあります。

- HTML の {{htmlelement("a")}} 要素（または SVG の [`<a>`](/ja/docs/Web/SVG/Reference/Element/a) 要素）。
- {{htmlelement("area")}} 要素。
- 送信ボタン（[`<input type="submit">`](/ja/docs/Web/HTML/Reference/Elements/input/submit) または [`<button type="submit">`](/ja/docs/Web/HTML/Reference/Elements/button)）。
- 送信された {{htmlelement("form")}} 要素。

## 値

ナビゲーションを開始した要素を表す {{domxref("Element")}} オブジェクト、またはナビゲーションが要素によって開始されなかった場合は `null` です。

## 例

### イベントの `sourceElement` を取得

```js
navigation.addEventListener("navigate", (event) => {
  console.log(event.sourceElement);
});
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- [Modern client-side routing: the Navigation API](https://developer.chrome.com/docs/web-platform/navigation-api/)<sup>(英語)</sup>
- [Navigation API explainer](https://github.com/WICG/navigation-api/blob/main/README.md)<sup>(英語)</sup>
