---
title: "Element: activeViewTransition プロパティ"
short-title: activeViewTransition
slug: Web/API/Element/activeViewTransition
l10n:
  sourceCommit: 361dd9caf4ac5db8a73cc33e4d8ee43fa2e35fcc
---

{{APIRef("View Transition API")}}{{SeeCompatTable}}

**`activeViewTransition`** は、{{domxref("Element")}} インターフェイスの読み取り専用プロパティで、要素に対して現在アクティブな[ビュー遷移](/ja/docs/Web/API/View_Transition_API)を表す {{domxref("ViewTransition")}} インスタンスを返します。後で参照できるように保存する必要はなく、アクティブな[要素スコープのビュー遷移](/ja/docs/Web/API/View_Transition_API/Using_element-scoped)に一貫した方法でアクセスできるようにします。

要素スコープの {{domxref("ViewTransition")}} は、{{domxref("Element.startViewTransition()")}} の返値からもアクセスできます。

## 値

{{domxref("ViewTransition")}}。または、要素にアクティブなビュー遷移がない場合は `null` です。

## 例

### 基本的な使い方

このスニペットは、`activeViewTransition` を使用して進行中のビュー遷移への参照を取得する方法を示しています。

```js
const myElement = document.querySelector(".my-element");

// ...

function handleVT() {
  const vt = myElement.startViewTransition(() => {
    updateDOMSomehow();
  });
}

// 遷移がまだ進行中の場合は vt への参照を返す
myElement.activeViewTransition;
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- {{domxref("Element.startViewTransition()")}}
- {{domxref("Document.activeViewTransition")}}
- [要素スコープのビュー遷移の使用](/ja/docs/Web/API/View_Transition_API/Using_element-scoped)
- [ビュー遷移 API](/ja/docs/Web/API/View_Transition_API)
- {{domxref("ViewTransition")}}
