---
title: "CSSMathSum: CSSMathSum() コンストラクター"
short-title: CSSMathSum()
slug: Web/API/CSSMathSum/CSSMathSum
l10n:
  sourceCommit: dbd34c7e56c48d4b23dc1fe27a3afe1182942881
---

{{APIRef("CSS Typed Object Model API")}}{{AvailableInWorkers}}

**`CSSMathSum()`** コンストラクターは、渡された引数の和を表す新しい {{domxref("CSSMathSum")}} オブジェクトを生成します。

数値の引数は、単位が `"number"` の {{domxref("CSSUnitValue")}} オブジェクトにラップされます。
すべての引数は、{{domxref("CSSMathSum/values", "values")}} プロパティの個別の項目として格納されます。

## 構文

```js-nolint
new CSSMathSum(arg1)
new CSSMathSum(arg1, arg2)
new CSSMathSum(arg1, arg2, /* …, */ argN)
```

### 引数

- `arg1`, …, `argN`
  - : 1 つ以上の数値または {{domxref("CSSNumericValue")}} オブジェクトです。

### 例外

- `SyntaxError` {{domxref("DOMException")}}
  - : 引数が渡されない場合に発生します。
- {{jsxref("TypeError")}}
  - : `arg1`, …, `argN` の型が互換性のない場合に発生します。

## 例

### 基本的な使い方

以下のコードは、3 つの値から `CSSMathSum` インスタンスを生成し、`operator` プロパティと `values` プロパティを読み戻します。

```js
const sum = new CSSMathSum(CSS.px(10), CSS.em(5), CSS.percent(50));

console.log(sum.constructor.name); // "CSSMathSum"
console.log(sum.operator); // 'sum'
console.log(sum.values); // CSSNumericArray {0: CSSUnitValue, 1: CSSUnitValue, 2: CSSUnitValue, length: 3}
console.log(sum.values[0]); // CSSUnitValue {value: 10, unit: "px"}
```

### 引数なし

引数なしで呼び出すと、コンストラクターは `SyntaxError` を発生させます。

```js
try {
  new CSSMathSum();
} catch (e) {
  console.log(e instanceof DOMException); // true
  console.log(e.name); // "SyntaxError"
}
```

### 互換性のない型の扱い

値が互換性のある型に解決されない場合、コンストラクターは `TypeError` を発生させます。
以下のコードでは、長さと時間を混在させ、エラーを出力します。

```js
try {
  // 長さ (px) と時間 (s) を混在: 互換性のない型
  new CSSMathSum(CSS.px(10), CSS.s(2));
} catch (e) {
  console.log(e instanceof TypeError); // true
  console.log(e.message);
}
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}
