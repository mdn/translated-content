---
title: "StylePropertyMapReadOnly: size プロパティ"
short-title: size
slug: Web/API/StylePropertyMapReadOnly/size
l10n:
  sourceCommit: 285179734bb0505a755c76aa556b6cb12d81b643
---

{{APIRef("CSS Typed Object Model API")}} {{AvailableInWorkers}}

**`size`** は {{domxref("StylePropertyMapReadOnly")}} インターフェイスの読み取り専用プロパティで、`StylePropertyMapReadOnly` オブジェクトの大きさを表す正の整数を返します。

### 値

正の整数です。

## 例

### 基本的な使い方

ここでは `size` プロパティを使用して、ボタン要素の {{domxref('Element.computedStyleMap()','computedStyleMap')}} に含まれる項目の合計数を返します。

```js
// 要素を取得
const buttonEl = document.querySelector("button");

// computedStyleMap() ですべての計算済みスタイルを取得
const allComputedStyles = buttonEl.computedStyleMap();

// size を使用してマップ内にあるスタイルの数を取得します
const amountStyles = allComputedStyles.size;
console.log(amountStyles); // 338 を出力
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}
