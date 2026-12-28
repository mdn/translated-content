---
title: "StylePropertyMapReadOnly: keys() メソッド"
short-title: keys()
slug: Web/API/StylePropertyMapReadOnly/keys
l10n:
  sourceCommit: 285179734bb0505a755c76aa556b6cb12d81b643
---

{{APIRef("CSS Typed Object Model API")}} {{AvailableInWorkers}}

**`StylePropertyMapReadOnly.keys()`** メソッドは、`StylePropertyMapReadOnly` の各項目のキーを含む新しい配列イテレーターを返します。

## 構文

```js-nolint
keys()
```

### 引数

なし。

### 返値

新しい {{jsxref("Array")}} です。

## 例

### 基本的な使い方

この例では、 `keys()` メソッドを使用して {{domxref('Element.computedStyleMap()')}} の中にあるプロパティにアクセスすることができます。

```js
// button 要素を取得
const buttonEl = document.querySelector("button");

// computedStyleMap() ですべての計算済みスタイルを取得
const allComputedStyles = buttonEl.computedStyleMap();

// keys はプロパティの反復可能なリストを返す
const props = allComputedStyles.keys();
console.log(props.next().value); // align-content を返す
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}
