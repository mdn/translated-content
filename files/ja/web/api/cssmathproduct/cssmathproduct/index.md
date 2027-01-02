---
title: "CSSMathProduct: CSSMathProduct() コンストラクター"
short-title: CSSMathProduct()
slug: Web/API/CSSMathProduct/CSSMathProduct
l10n:
  sourceCommit: dbd34c7e56c48d4b23dc1fe27a3afe1182942881
---

{{APIRef("CSS Typed Object Model API")}}{{AvailableInWorkers}}

**`CSSMathProduct()`** コンストラクターは、渡された引数の積を表す新しい {{domxref("CSSMathProduct")}} オブジェクトを生成します。

数値の引数は、単位が `"number"` の {{domxref("CSSUnitValue")}} オブジェクトにラップされます。
すべての引数は、{{domxref("CSSMathProduct/values", "values")}} プロパティの個別の項目として格納されます。

## 構文

```js-nolint
new CSSMathProduct(arg1)
new CSSMathProduct(arg1, arg2)
new CSSMathProduct(arg1, arg2, /* …, */ argN)
```

### 引数

- `arg1`, …, `argN`
  - : 1 つ以上の数値または {{domxref("CSSNumericValue")}} オブジェクトです。

### 例外

- `SyntaxError` {{domxref("DOMException")}}
  - : 引数が渡されない場合に発生します。
- {{jsxref("TypeError")}}
  - : `arg1`、…、`argN` の型を積に結合できない場合に発生します。
    これはまれです。長さと時間など、異なる単位の値を乗算することは許可され、複合型が生成されます。

## 例

### 基本的な使い方

以下のコードは、2 つの値から `CSSMathProduct` インスタンスを生成し、`operator` プロパティと `values` プロパティを読み戻します。

```js
const product = new CSSMathProduct(CSS.px(10), CSS.percent(50));

console.log(product.constructor.name); // "CSSMathProduct"
console.log(product.operator); // 'product'
console.log(product.values); // CSSNumericArray {0: CSSUnitValue, 1: CSSUnitValue, length: 2}
console.log(product.values[0]); // CSSUnitValue {value: 10, unit: "px"}
```

### 引数なし

引数なしで呼び出すと、コンストラクターは `SyntaxError` を発生させます。

```js
try {
  new CSSMathProduct();
} catch (e) {
  console.log(e instanceof DOMException); // true
  console.log(e.name); // "SyntaxError"
}
```

### 互換性のないパーセントの扱い

長さと時間を乗算すると、有効な複合型（多少特殊ですが）が生成されます。加算と異なり、乗算では引数が同じ次元を共有する必要はありません。

```js
const compound = new CSSMathProduct(CSS.px(10), CSS.s(2));

console.log(compound.constructor.name); // "CSSMathProduct"
console.log(compound.toString()); // "calc(10px * 2s)"
```

パーセントと異なる単位をそれぞれ混在させる複合値が 2 つ以上の引数として与えられ、積が互換性のある型に解決できない場合、より特殊な状況で `TypeError` が発生することがあります。
以下のコードでは、`percentageLength` はパーセントと長さを混在させ（パーセントは `"length"` に解決され）、`percentageAngle` はパーセントと角度を混在させます（パーセントは `"angle"` に解決されます）。
これらを乗算すると、それぞれのパーセントを共通の型に解決できないため失敗します。

```js
const percentageLength = CSS.percent(50).add(CSS.px(10)); // パーセントは "length" に解決
const percentageAngle = CSS.percent(50).add(CSS.deg(10)); // パーセントは "angle" に解決

try {
  new CSSMathProduct(percentageLength, percentageAngle);
} catch (e) {
  console.log(e instanceof TypeError); // true
  console.log(e.message);
}
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}
