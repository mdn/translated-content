---
title: "CSSNumericValue: sub() メソッド"
short-title: sub()
slug: Web/API/CSSNumericValue/sub
l10n:
  sourceCommit: 3e9a4ed4d90d0b1793999940290293df7feebba2
---

{{APIRef("CSS Typed Object Model API")}} {{AvailableInWorkers}}

**`sub()`** は {{domxref("CSSNumericValue")}} インターフェイスのメソッドで、`CSSNumericValue` から指定された値を減算した新しい値を返します。

## 構文

```js-nolint
sub()
sub(number1)
sub(number1, number2)
sub(number1, number2, /* …, */ numberN)
```

### 引数

- `number1`、…、`numberN` {{optional_inline}}
  - : 数値または {{domxref("CSSNumericValue")}} です。
    数値は単位 `"number"` の {{domxref("CSSUnitValue")}} に変換されるため、`2` は [`CSS.number(2)`](/ja/docs/Web/API/CSS/factory_functions_static) として扱われます。

### 返値

`CSSNumericValue` と指定されたすべての値が同じ単位である場合は {{domxref("CSSUnitValue")}} を返します。
それ以外の場合は {{domxref("CSSMathSum")}} を返します。

### 例外

- {{jsxref("TypeError")}}
  - : 長さと時間など、互換性のない型の値が指定された場合に発生します。

## 解説

このメソッドは指定された値をそれぞれ符号反転して加算するため、{{domxref("CSSNumericValue.add()", "add()")}} と同じ規則に従います。

`CSSNumericValue` と指定されたすべての値が完全に同じ単位である場合、結果は単一の {{domxref("CSSUnitValue")}} になります。
例えば、`CSS.px(10).sub(CSS.px(3))` は `7px` を返します。

それ以外の場合、このメソッドはそれぞれの値を項として個別に保持する {{domxref("CSSMathSum")}} を返します。
`4%` などの単一の値は、符号を反転して和に加算されるため、和を文字列として記述すると `+ -4%` と表示されます。
和である計算式など、指定された値自体が計算式である場合は {{domxref("CSSMathNegate")}} でラップされ、`- (…)` と表示されます。
単位は変換されないため、`px` の長さから `cm` の長さを減算すると、二つの項を持つ和になります。

`CSSNumericValue` がすでに `CSSMathSum` の場合、符号反転された値は既存の和に項として追加され、新しい和の項として既存の和を含めません。
結果の項は、最初に `CSSNumericValue`（すでに `CSSMathSum` の場合はその項）の項、続いて指定された値を渡された順番で符号反転した項になります。

減算できる型である必要があります。例えば、二つの長さ、または長さとパーセントです。
長さから時間または単位のない数値を減算すると、`TypeError` が発生します。

## 例

### 同じ単位の値を減算

すべての値が同じ単位である場合、結果は単一の `CSSUnitValue` になります。

```js
const remaining = CSS.px(10).sub(CSS.px(3), CSS.px(2));
console.log(remaining.toString()); // "5px"
```

### 異なる単位の値を減算

単位が異なる値は、`CSSMathSum` の項として個別に保持されます。
それぞれの減算される値は符号反転されて和に加算されるため、結果は `-` ではなく `+ -` で記述されます。

```js
const mathSum = CSS.px(23).sub(CSS.percent(4)).sub(CSS.cm(3)).sub(CSS.in(9));
console.log(mathSum.toString()); // "calc(23px + -4% + -3cm + -9in)"
```

### 和を減算

指定された値自体が和である場合、それは `CSSMathNegate` でラップされ、`-` で記述されます。

```js
const composite = CSS.px(10).add(CSS.percent(5));
const result = CSS.px(100).sub(composite);
console.log(result.values[1].constructor.name); // "CSSMathNegate"
console.log(result.toString()); // "calc(100px - (10px + 5%))"
```

### 減算できない値を減算

長さから時間を減算すると、`TypeError` が発生します。

```js
try {
  CSS.px(1).sub(CSS.s(1));
} catch (e) {
  console.log(e instanceof TypeError); // true
}
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- {{domxref("CSSNumericValue.add()")}}
- {{domxref("CSSMathSum")}}
- {{domxref("CSSMathNegate")}}
- [CSS 型付きオブジェクトモデルの使用](/ja/docs/Web/API/CSS_Typed_OM_API/Guide)
