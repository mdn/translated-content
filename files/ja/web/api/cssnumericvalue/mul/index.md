---
title: "CSSNumericValue: mul() メソッド"
short-title: mul()
slug: Web/API/CSSNumericValue/mul
l10n:
  sourceCommit: 3e9a4ed4d90d0b1793999940290293df7feebba2
---

{{APIRef("CSS Typed Object Model API")}} {{AvailableInWorkers}}

**`mul()`** は {{domxref("CSSNumericValue")}} インターフェイスのメソッドで、`CSSNumericValue` に指定された値を乗算した新しい値を返します。

## 構文

```js-nolint
mul()
mul(number1)
mul(number1, number2)
mul(number1, number2, /* …, */ numberN)
```

### 引数

- `number1`, …, `numberN` {{optional_inline}}
  - : 数値または {{domxref("CSSNumericValue")}} です。
    数値は単位 `"number"` の {{domxref("CSSUnitValue")}} に変換されるため、`2` は [`CSS.number(2)`](/ja/docs/Web/API/CSS/factory_functions_static) として扱われます。

### 返値

`CSSNumericValue` と指定されたすべての値が単一の値 (`CSSUnitValue` オブジェクト) で、すべての値または一つを除くすべての値が単位のない数値（単位が `"number"` の値）である場合は {{domxref("CSSUnitValue")}} を返します。
それ以外の場合は {{domxref("CSSMathProduct")}} を返します。

### 例外

- {{jsxref("TypeError")}}
  - : 値の型を積に組み合わせられない場合に発生します。
    ほとんどの型は互いに乗算できるため、この例外が発生するのはまれです。

## 解説

すべての値が単位のない数値である場合、それらを互いに乗算し、単位が `"number"` の単一の {{domxref("CSSUnitValue")}} として返します。
すべての値のうち一つを除いて単位のない数値である場合、残りの一つの値の単位を持つ単一の `CSSUnitValue` を返します。
例えば、`CSS.px(10).mul(2)` は `20px` を返します。

それ以外の場合、このメソッドはそれぞれの値を項として個別に保持する {{domxref("CSSMathProduct")}} を返します。
これは、単位を持つ値が二つ以上ある場合、単位が同じ場合でも常に発生します。
例えば、`CSS.px(2).mul(CSS.px(3))` は単一の値ではなく `calc(2px * 3px)` を返します。
単位を持つ値が {{domxref("CSSMathSum")}} などの計算式である場合も発生します。例えば、`CSS.px(1).add(CSS.percent(2)).mul(2)` は和と `2` の積を返します。
単位を持つ値を乗算すると複合型が生成され、これは {{domxref("CSSNumericValue.type()", "type()")}} が報告します。
例えば、長さ同士を乗算すると型は `{ length: 2 }` になり、これは面積であって長さではありません。

`CSSNumericValue` がすでに `CSSMathProduct` の場合、指定された値は既存の積に項として追加され、新しい積の項として既存の積を含めません。
結果の項は、最初に `CSSNumericValue`（すでに `CSSMathProduct` の場合はその項）の項、続いて指定された値を渡された順番で追加した項になります。

ほとんどの型は互いに乗算できます。例えば、長さと時間です。
長さとパーセント、角度とパーセントのように、パーセントと異なる種類の値がそれぞれ混在する二つの値の場合、そのパーセントを共通の型に解決できないため、`TypeError` が発生します。

## 例

### 単位のない数値を乗算

すべての値が単位のない数値、または一つを除くすべての値が単位のない数値である場合、結果は単一の `CSSUnitValue` になります。

```js
const scaled = CSS.px(10).mul(2, 3);
console.log(scaled.toString()); // "60px"

const numbers = CSS.number(2).mul(3);
console.log(numbers.toString()); // "6"
```

### 単位を持つ値を乗算

単位を持つ値が二つ以上ある場合、結果は複合型の `CSSMathProduct` になります。
それぞれの `mul()` 呼び出しで既存の積に値が追加されるため、以下の連鎖した呼び出しでは項が 4 つある単一の積が生成されます。

```js
const area = CSS.px(2).mul(CSS.px(3));
console.log(area.toString()); // "calc(2px * 3px)"
console.log(JSON.stringify(area.type())); // '{"length":2}'

const mathProduct = CSS.px(23)
  .mul(CSS.percent(4))
  .mul(CSS.cm(3))
  .mul(CSS.in(9));
console.log(mathProduct.toString()); // "calc(23px * 4% * 3cm * 9in)"
```

### 乗算できない値を乗算

以下のコードでは、`percentageLength` はパーセントと長さを混在させ、`percentageAngle` はパーセントと角度を混在させています。
これらを乗算すると、パーセントを共通の型に解決できないため、`TypeError` が発生します。

```js
const percentageLength = CSS.percent(50).add(CSS.px(10));
const percentageAngle = CSS.percent(50).add(CSS.deg(10));

try {
  percentageLength.mul(percentageAngle);
} catch (e) {
  console.log(e instanceof TypeError); // true
}
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- {{domxref("CSSNumericValue.div()")}}
- {{domxref("CSSMathProduct")}}
- [CSS 型付きオブジェクトモデルの使用](/ja/docs/Web/API/CSS_Typed_OM_API/Guide)
