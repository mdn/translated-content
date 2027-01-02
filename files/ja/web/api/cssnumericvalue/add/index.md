---
title: "CSSNumericValue: add() メソッド"
short-title: add()
slug: Web/API/CSSNumericValue/add
l10n:
  sourceCommit: 3e9a4ed4d90d0b1793999940290293df7feebba2
---

{{APIRef("CSS Typed Object Model API")}} {{AvailableInWorkers}}

**`add()`** は {{domxref("CSSNumericValue")}} インターフェイスのメソッドで、`CSSNumericValue` と指定された値の合計である新しい値を返します。

## 構文

```js-nolint
add()
add(number1)
add(number1, number2)
add(number1, number2, /* …, */ numberN)
```

### 引数

- `number1`, …, `numberN` {{optional_inline}}
  - : 数値または {{domxref('CSSNumericValue')}} です。
    数値は単位 `"number"` の {{domxref("CSSUnitValue")}} に変換されるため、`2` は [`CSS.number(2)`](/ja/docs/Web/API/CSS/factory_functions_static) として扱われます。

### 返値

`CSSNumericValue` と指定されたすべての値が同じ単位である場合は {{domxref("CSSUnitValue")}} を返します。
そうでない場合は {{domxref("CSSMathSum")}} を返します。

### 例外

- {{jsxref("TypeError")}}
  - : 長さと時間など、互換性のない型の値が指定された場合に発生します。

## 解説

`CSSNumericValue` と指定されたすべての値が完全に同じ単位である場合、それらを加算した単一の {{domxref("CSSUnitValue")}} を返します。
例えば、`CSS.px(10).add(CSS.px(5))` は `15px` を返します。

それ以外の場合、このメソッドは各値を個別の項として保持する {{domxref("CSSMathSum")}} を返します。
単位は変換されません。したがって、`px`、`cm`、`in` の長さを加算すると、いずれも `px` で表せるにもかかわらず、3 つの項を持つ和になります。
このような項を結合するには、{{domxref("CSSNumericValue.to()", "to()")}} または {{domxref("CSSNumericValue.toSum()", "toSum()")}} を使用してください。

`CSSNumericValue` がすでに `CSSMathSum` である場合、指定された値は新しい和の中に既存の和を項として含めるのではなく、既存の和に追加の項として加えられます。
例えば、`CSS.px(1).add(CSS.percent(2)).add(CSS.em(3))` は、`1px`、`2%`、`3em` の 3 つの項を持つ和を返します。
結果の項は、最初に `CSSNumericValue`（すでに `CSSMathSum` の場合はその項）の項、続いて指定された値を渡された順番で並べます。

加算できる型である必要があります。例えば、同じ長さ同士、または長さとパーセントです。
長さと時間、または長さと単位のない数値を加算すると、`TypeError` が発生します。

## 例

### 同じ単位の値を加算

すべての値が同じ単位である場合、結果は単一の `CSSUnitValue` になります。

```js
const total = CSS.px(10).add(CSS.px(5), CSS.px(2));
console.log(total.toString()); // "17px"
```

### 異なる単位の値を加算

異なる単位の値は、`CSSMathSum` の個別の項として保持されます。
各 `add()` 呼び出しは既存の和に値を追加するため、以下の連鎖呼び出しは 4 つの項を持つ単一の和になります。

```js
const mathSum = CSS.px(23).add(CSS.percent(4)).add(CSS.cm(3)).add(CSS.in(9));
console.log(mathSum.toString()); // "calc(23px + 4% + 3cm + 9in)"
```

### 加算できない値を加算

長さと時間を加算すると `TypeError` が発生し、長さと単位のない数値を加算しても `TypeError` が発生します。

```js
try {
  CSS.px(1).add(CSS.s(1));
} catch (e) {
  console.log(e instanceof TypeError); // true
}

try {
  CSS.px(1).add(2);
} catch (e) {
  console.log(e instanceof TypeError); // true
}
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- {{domxref("CSSNumericValue.sub()")}}
- {{domxref("CSSMathSum")}}
- [CSS 型付きオブジェクトモデルの使用](/ja/docs/Web/API/CSS_Typed_OM_API/Guide)
