---
title: "ViewTransition: transitionRoot プロパティ"
short-title: transitionRoot
slug: Web/API/ViewTransition/transitionRoot
l10n:
  sourceCommit: 361dd9caf4ac5db8a73cc33e4d8ee43fa2e35fcc
---

{{APIRef("View Transition API")}}{{SeeCompatTable}}

**`transitionRoot`** は {{domxref("ViewTransition")}} インターフェイスの読み取り専用プロパティで、[ビュー遷移](/ja/docs/Web/API/View_Transition_API/Using) スコープのルートである {{domxref("Element")}} への参照です。

## 値

{{domxref("Element")}} です。

- 文書スコープのビュー遷移では、`transitionRoot` は {{domxref("Document.documentElement")}} プロパティへの参照です。標準的なウェブ文書では、このプロパティは {{htmlelement("html")}} 要素への参照です。
- [要素スコープのビュー遷移](/ja/docs/Web/API/View_Transition_API/Using_element-scoped) では、`transitionRoot` はビュー遷移の作成時に {{domxref("Element.startViewTransition()", "startViewTransition()")}} を呼び出した対象の `Element` への参照です。

## 例

### 基本的な使い方

このスニペットでは、`transitionRoot` を使ってビュー遷移が作成された要素への参照を取得する方法を示します。

```js
const myElement = document.querySelector(".my-element");

// ...

function handleVT() {
  const vt = myElement.startViewTransition(() => {
    updateDOMSomehow();
  });

  // ...

  // myElement への参照を返す
  vt.transitionRoot;
}
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- {{domxref("ViewTransitionTypeSet")}}
- [ビュー遷移 API](/ja/docs/Web/API/View_Transition_API)
- [ビュー遷移 API の使用](/ja/docs/Web/API/View_Transition_API/Using)
- [要素スコープのビュー遷移の使用](/ja/docs/Web/API/View_Transition_API/Using_element-scoped)
