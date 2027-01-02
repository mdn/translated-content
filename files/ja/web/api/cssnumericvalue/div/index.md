---
title: "CSSNumericValue: div() メソッド"
short-title: div()
slug: Web/API/CSSNumericValue/div
l10n:
  sourceCommit: 3e9a4ed4d90d0b1793999940290293df7feebba2
---

{{APIRef("CSS Typed Object Model API")}} {{AvailableInWorkers}}

{{domxref("CSSNumericValue")}} インターフェイスの **`div()`** メソッドは、`CSSNumericValue` を指定された値で除算した新しい値を返します。

## 構文

```js-nolint
div()
div(number1)
div(number1, number2)
div(number1, number2, /* …, */ numberN)
```

### 引数

- `number1`, …, `numberN` {{optional_inline}}
  - : 数値または {{domxref("CSSNumericValue")}} です。
    数値は単位 `"number"` の {{domxref("CSSUnitValue")}} に変換されるため、`2` は [`CSS.number(2)`](/ja/docs/Web/API/CSS/factory_functions_static) として扱われます。

### 返値

`CSSNumericValue` が単一の値 (`CSSUnitValue`) で、指定されたすべての値が単位のない数値である場合は {{domxref("CSSUnitValue")}} を返します。
それ以外の場合は {{domxref("CSSMathProduct")}} を返します。

### 例外

- {{jsxref("TypeError")}}
  - : 除算に一緒に使用できない型の値が指定された場合に発生します。
    ほとんどの型は互いに除算できるため、この例外が発生するのはまれです。
- {{jsxref("RangeError")}}
  - : 指定された値のいずれかが単位のない数値 `0` または `-0` の場合に発生します。

## 解説

このメソッドは指定された値をそれぞれ反転し（その値で 1 を除算）、`CSSNumericValue` と反転された値を乗算します。
{{domxref("CSSNumericValue.mul()", "mul()")}} と同じ規則に従いますが、一つ違いがあります。単位を持つ指定値を単一の値に反転できません。

`CSSNumericValue` が単一の値で、指定されたすべての値が単位のない数値である場合、結果は `CSSNumericValue` と同じ単位の単一の {{domxref("CSSUnitValue")}} になります。
例えば、`CSS.px(24).div(2)` は `12px` を返します。
`CSSNumericValue` が {{domxref("CSSMathSum")}} などの計算式である場合、単位のない数値で除算しても結果は `CSSMathProduct` になります。

指定された値に単位がある場合、それは {{domxref("CSSMathInvert")}} でラップされ、このメソッドは {{domxref("CSSMathProduct")}} を返します。
単位が同じ場合でもこの動作になります。
例えば、`CSS.px(10).div(CSS.px(2))` は `5` ではなく `calc(10px / 2px)` を返します。

`CSSNumericValue` がすでに `CSSMathProduct` の場合、反転された値は既存の積に項として追加され、新しい積の項として既存の積を含めません。
結果の項は、最初に `CSSNumericValue`（すでに `CSSMathProduct` の場合はその項）の項、続いて指定された値を渡された順番で反転した項になります。

単位のない数値 `0` で除算すると `RangeError` が発生します。
`CSS.px(0)` など、単位を持つゼロ値で除算しても発生しません。その値はすぐに反転されず、`CSSMathInvert` でラップされるためです。

ほとんどの型は互いに除算できます。例えば、長さと時間です。
長さとパーセント、角度とパーセントのように、パーセントと異なる種類の値がそれぞれ混在する二つの値の場合、そのパーセントを共通の型に解決できないため、`TypeError` が発生します。

## 例

### 単位のない数値で除算

指定されたすべての値が単位のない数値である場合、結果は単一の `CSSUnitValue` になります。

```js
const half = CSS.px(24).div(2);
console.log(half.toString()); // "12px"
```

### 単位を持つ値で除算

指定された値に単位がある場合、単位が同じ場合でも結果は `CSSMathProduct` になります。

```js
const ratio = CSS.px(10).div(CSS.px(2));
console.log(ratio.toString()); // "calc(10px / 2px)"
```

### ゼロで除算

単位のない数値 `0` で除算すると `RangeError` が発生しますが、ゼロの長さで除算すると発生しません。

```js
try {
  CSS.px(10).div(0);
} catch (e) {
  console.log(e instanceof RangeError); // true
}

console.log(CSS.px(10).div(CSS.px(0)).toString()); // "calc(10px / 0px)"
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- {{domxref("CSSNumericValue.mul()")}}
- {{domxref("CSSMathProduct")}}
- {{domxref("CSSMathInvert")}}
- [CSS 型付きオブジェクトモデルの使用](/ja/docs/Web/API/CSS_Typed_OM_API/Guide)
