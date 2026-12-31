---
title: "CSSNumericArray: forEach() メソッド"
short-title: forEach()
slug: Web/API/CSSNumericArray/forEach
l10n:
  sourceCommit: e03cdadd99259770aefef875de5a988aeda6aff0
---

{{APIRef("CSS Typed Object Model API")}} {{AvailableInWorkers}}

**`forEach()`** は {{domxref("CSSNumericArray")}} インターフェイスのメソッドで、オブジェクト内の各項目について指定された関数を一度ずつ実行します。

## 構文

```js-nolint
forEach(callbackFn)
forEach(callbackFn, thisArg)
```

### 引数

- `callbackFn`
  - : 各要素について実行する関数です。次の 3 つの引数を取ります。
    - `currentValue`
      - : 処理中の項目です。
    - `index` {{optional_inline}}
      - : 処理中の現在の要素のインデックスです。
    - `array` {{optional_inline}}
      - : `forEach()` が呼び出された `CSSNumericArray` です。
- `thisArg` {{optional_inline}}
  - : `callbackFn` の実行時に `this` として使用する値です。

### 返値

なし ({{jsxref("undefined")}})。

## 例

### forEach() を使用した反復処理

```js
const sum = new CSSMathSum(CSS.px(10), CSS.em(5), CSS.percent(50));

sum.values.forEach((value, index) => {
  console.log(index, value.toString());
});
// 0 "10px"
// 1 "5em"
// 2 "50%"
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- {{domxref("CSSNumericArray.entries()")}}
- {{domxref("CSSNumericArray.keys()")}}
- {{domxref("CSSNumericArray.length")}}
- {{domxref("CSSNumericArray.values()")}}
- [CSS 型付きオブジェクトモデルの使用](/ja/docs/Web/API/CSS_Typed_OM_API/Guide)
- [CSS 型付きオブジェクトモデル API](/ja/docs/Web/API/CSS_Typed_OM_API)
