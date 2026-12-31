---
title: "CSSNumericValue: min() メソッド"
short-title: min()
slug: Web/API/CSSNumericValue/min
l10n:
  sourceCommit: 3e9a4ed4d90d0b1793999940290293df7feebba2
---

{{APIRef("CSS Typed Object Model API")}} {{AvailableInWorkers}}

**`min()`** は {{domxref("CSSNumericValue")}} インターフェイスのメソッドで、`CSSNumericValue` と指定された値の中から最も小さいものを返します。

## 構文

```js-nolint
min()
min(number1)
min(number1, number2)
min(number1, number2, /* …, */ numberN)
```

### 引数

- `number1`, …, `numberN` {{optional_inline}}
  - : 数値または {{domxref('CSSNumericValue')}} です。
    数値は単位 `"number"` の {{domxref("CSSUnitValue")}} に変換されるため、`2` は [`CSS.number(2)`](/ja/docs/Web/API/CSS/factory_functions_static) として扱われます。

### 返値

`CSSNumericValue` と指定されたすべての値が同じ単位である場合は {{domxref("CSSUnitValue")}} を返します。
それ以外の場合は {{domxref("CSSMathMin")}} を返します。

### 例外

- {{jsxref("TypeError")}}
  - : 長さと時間など、互換性のない型の値が指定された場合に発生します。

## 解説

`CSSNumericValue` と指定されたすべての値が完全に同じ単位である場合、このメソッドはそれらを比較し、最も小さい値を単一の {{domxref("CSSUnitValue")}} として返します。
例えば、`CSS.px(10).min(CSS.px(25))` は `10px` を返します。

それ以外の場合、このメソッドは CSS の {{cssxref("min()")}} 関数を表す {{domxref("CSSMathMin")}} を返し、それぞれの値を項として個別に保持します。
ブラウザーは、値が使用されるときにどの項が最小かを判断します。
例えば、`100px` と `50%` のどちらが小さいかは、要素の包含ブロックのサイズによって変わります。
単位は変換されないため、`cm` の長さと `in` の長さを比較しても、どちらも固定の長さであるにもかかわらず、`CSSMathMin`になります。

`CSSNumericValue` がすでに `CSSMathMin` の場合、指定された値は既存の項に追加され、新しい項として既存の `CSSMathMin` を含めません。
結果の項は、最初に `CSSNumericValue`（すでに `CSSMathMin` の場合はその項）の項、続いて指定された値を渡された順番で追加した項になります。

比較可能な型である必要があります。例えば、二つの長さ、または長さとパーセントです。
長さと時間、または長さと単位のない数値を比較すると、`TypeError` が発生します。

## 例

### 同じ単位の値の中から最小を検索

すべての値が同じ単位である場合、結果は単一の `CSSUnitValue` になります。

```js
const smallest = CSS.px(10).min(CSS.px(25), CSS.px(5));
console.log(smallest.toString()); // "5px"
```

### 異なる単位の値を比較

単位が異なる場合、値を同じ単位に変換できる場合でも、結果は `CSSMathMin` になります。

```js
const atMost = CSS.px(100).min(CSS.percent(50));
console.log(atMost.toString()); // "min(100px, 50%)"

const lengths = CSS.cm(1).min(CSS.in(0.393701));
console.log(lengths.toString()); // "min(1cm, 0.393701in)"
```

### 比較できない値を比較

長さと時間を比較すると、`TypeError` が発生します。

```js
try {
  CSS.px(1).min(CSS.s(1));
} catch (e) {
  console.log(e instanceof TypeError); // true
}
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- {{domxref("CSSNumericValue.max()")}}
- {{domxref("CSSMathMin")}}
- CSS の {{cssxref("min()")}} 関数
- [CSS 型付きオブジェクトモデルの使用](/ja/docs/Web/API/CSS_Typed_OM_API/Guide)
