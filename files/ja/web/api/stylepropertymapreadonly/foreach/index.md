---
title: "StylePropertyMapReadOnly: forEach() メソッド"
short-title: forEach()
slug: Web/API/StylePropertyMapReadOnly/forEach
l10n:
  sourceCommit: 285179734bb0505a755c76aa556b6cb12d81b643
---

{{APIRef("CSS Typed Object Model API")}} {{AvailableInWorkers}}

**`StylePropertyMapReadOnly.forEach()`** メソッドは、指定された関数を {{domxref('StylePropertyMapReadOnly')}} のそれぞれの要素に対して 1 回ずつ呼び出します。

## 構文

```js-nolint
forEach(callbackFn)
forEach(callbackFn, thisArg)
```

### 引数

- `callbackFn`
  - : それぞれの要素に対して呼び出す関数であり、 3 つの引数を取ります。
    - `currentValue`
      - : 処理しようとしている現在の要素の値です。
    - `index` {{optional_inline}}
      - : 処理しようとしている現在の要素の位置です。
    - `array` {{optional_inline}}
      - : `forEach()` が呼び出された StylePropertyMapReadOnly です。

- `thisArg` {{Optional_inline}}
  - : `callback` を実行するときに **`this`** として使用する値（すなわち、`Object` への参照）です。

### 返値

なし ({{jsxref("undefined")}})。

## 例

### 基本的な使い方

以下のコードは、取得した {{domxref('Element.computedStyleMap()')}} に対して `forEach()` を使用する例です。

```js
// button 要素を取得
const buttonEl = document.querySelector(".example");

// computedStyleMap() ですべての計算済みスタイルを取得
const allComputedStyles = buttonEl.computedStyleMap();

// forEach() ですべてのプロパティと値の組に対してコードを実行
allComputedStyles.forEach((elem, index, arr) => {
  // 組ごとに実行するコード
});
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}
