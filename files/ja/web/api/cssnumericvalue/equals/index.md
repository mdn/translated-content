---
title: "CSSNumericValue: equals() メソッド"
short-title: equals()
slug: Web/API/CSSNumericValue/equals
l10n:
  sourceCommit: 3e9a4ed4d90d0b1793999940290293df7feebba2
---

{{APIRef("CSS Typed Object Model API")}} {{AvailableInWorkers}}

**`equals()`** は {{domxref("CSSNumericValue")}} インターフェイスのメソッドで、渡されたすべての値が `CSSNumericValue` と同じ場合は `true` を、それ以外の場合は `false` を返します。

## 構文

```js-nolint
equals()
equals(number1)
equals(number1, number2)
equals(number1, number2, /* …, */ numberN)
```

### 引数

- `number1`, …, `numberN` {{optional_inline}}
  - : 数値または {{domxref("CSSNumericValue")}} です。
    数値は単位 `"number"` の {{domxref("CSSUnitValue")}} に変換されるため、`2` は [`CSS.number(2)`](/ja/docs/Web/API/CSS/factory_functions_static) として扱われます。

### 返値

渡されたすべての値が `CSSNumericValue` と同じ場合は `true`、それ以外の場合は `false` です。
値が渡されない場合、このメソッドは `true` を返します。
値の比較が {{domxref("CSSUnitValue")}} などの単一の値と、{{domxref("CSSMathSum")}} などの計算式でどのように行われるかは[解説](#解説)を参照してください。

### 例外

なし。

## 解説

このメソッドは、値が計算する結果ではなく、値の記述方法を比較します。

{{domxref("CSSUnitValue")}} で表されるような単一の値は、{{domxref("CSSUnitValue.value", "value")}} と {{domxref("CSSUnitValue.unit", "unit")}} が同じ場合に同じになります。
単位の変換は行われないため、どちらも 1 インチの長さでも `CSS.in(1)` は `CSS.cm(2.54)` と同じにはなりません。
長さと時間など、異なる型の値を比較すると、常に `false` を返します。

和を表す {{domxref("CSSMathSum")}} などの計算式は、計算の種類が同じで、含まれる値が同じ値かつ同じ順序の場合に同じになります。
したがって、`1px` と `2px` の和は、`2px` と `1px` の和とも、`3px` とも同じにはなりません。

この厳密な比較は意図的なものです。2 つの値が同じ方法で記述されているかを高速に確認できるためです。

## 例

### 単一の値と和の比較

値と単位が同じ値は同じになります。また、同じ値が同じ順序で含まれる和も同じになります。

```js
console.log(CSS.px(10).equals(CSS.px(10))); // true

const sum = new CSSMathSum(CSS.px(1), CSS.px(2));
console.log(sum.equals(new CSSMathSum(CSS.px(1), CSS.px(2)))); // true
```

和の値が異なる順序の場合、和とそれが加算して得られる単一の値と比較する場合、同じ長さが異なる単位で記述されている場合、または値の型が異なる場合、このメソッドは `false` を返します。

```js
console.log(sum.equals(new CSSMathSum(CSS.px(2), CSS.px(1)))); // false
console.log(sum.equals(CSS.px(3))); // false
console.log(CSS.in(1).equals(CSS.cm(2.54))); // false
console.log(CSS.px(1).equals(CSS.s(1))); // false
```

### 複数の値の比較

複数の値を渡す場合、それぞれが `CSSNumericValue` と同じである場合にのみ `true` を返します。
以下の最初の比較では、数値 `5` が `CSS.number(5)` に変換されるため、どちらの値も `CSSNumericValue` と同じになります。

```js
console.log(CSS.number(5).equals(5, CSS.number(5))); // true
console.log(CSS.px(10).equals(CSS.px(10), CSS.px(11))); // false
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- {{domxref("CSSUnitValue")}}
- {{domxref("CSSMathSum")}}
- [CSS 型付きオブジェクトモデルの使用](/ja/docs/Web/API/CSS_Typed_OM_API/Guide)
