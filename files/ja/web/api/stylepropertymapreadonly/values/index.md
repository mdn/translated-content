---
title: "StylePropertyMapReadOnly: values() メソッド"
short-title: values()
slug: Web/API/StylePropertyMapReadOnly/values
l10n:
  sourceCommit: 285179734bb0505a755c76aa556b6cb12d81b643
---

{{APIRef("CSS Typed Object Model API")}} {{AvailableInWorkers}}

**`StylePropertyMapReadOnly.values()`** メソッドは、`StylePropertyMapReadOnly` オブジェクトのそれぞれのインデックスに対応する値を含む新しい配列イテレーターを返します。

## 構文

```js-nolint
values()
```

### 引数

なし。

### 返値

新しい {{jsxref("Array")}} です。

## 例

### 基本的な使い方

この例では、 `values()` メソッドを使用して [`Element.computedStyleMap()`](/ja/docs/Web/API/Element/computedStyleMap) の中にある値にアクセスすることができます。

```js
// button 要素を取得
const buttonEl = document.querySelector("button");

// computedStyleMap() ですべての計算済みスタイルを取得
const allComputedStyles = buttonEl.computedStyleMap();

// values は CSS 値の反復可能なリストを返す
const vals = allComputedStyles.values();
console.log(vals.next().value); // CSSStyleValue を返す
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}
