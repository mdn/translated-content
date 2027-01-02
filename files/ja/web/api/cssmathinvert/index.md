---
title: CSSMathInvert
slug: Web/API/CSSMathInvert
l10n:
  sourceCommit: 542f8a0bccdf6258fb687ee878b87513e4fd1711
---

{{APIRef("CSS Typed Object Model API")}} {{AvailableInWorkers}}

**`CSSMathInvert`** は [CSS 型付きオブジェクトモデル API](/ja/docs/Web/API/CSS_Object_Model) のインターフェイスで、{{domxref("CSSNumericValue")}} の逆数を表します。

{{InheritanceDiagram}}

## コンストラクター

- {{domxref("CSSMathInvert.CSSMathInvert", "CSSMathInvert()")}}
  - : 新しい `CSSMathInvert` オブジェクトを生成します。

## インスタンスプロパティ

_親インターフェイスである {{DOMxRef("CSSMathValue")}} から継承したプロパティがあります。_

- {{domxref("CSSMathInvert.value")}} {{ReadOnlyInline}}
  - : 逆数にする値を含む {{domxref("CSSNumericValue")}} オブジェクトを返します。

## 静的メソッド

_親インターフェイスである {{DOMxRef("CSSMathValue")}} から継承したメソッドがあります。_

## インスタンスメソッド

_親インターフェイスである {{DOMxRef("CSSMathValue")}} から継承したメソッドがあります。_

## 解説

{{domxref("CSSNumericValue.div", "div()")}} を使用してある {{domxref("CSSNumericValue")}} を別の値で除算する場合、除数が単位のない数値であれば、元の型の値にすぐに変換できます。

除数が異なる型の場合、結果を単一のオブジェクトに解決できません。
この場合、[CSS 型付きオブジェクトモデル API](/ja/docs/Web/API/CSS_Object_Model) は除数を `CSSMathInvert` として表します。

通常、`CSSMathInvert` を直接生成することはありません。
除数が単位のない数値ではない状態で `div()` を呼び出すと生成されます。結果は {{domxref("CSSMathProduct")}} となり、除数を保持するオペランドが `CSSMathInvert` です。これは、積のオペランドを走査するか、文字列 `"invert"` が {{domxref("CSSMathValue.operator")}} に含まれるかを確認することで見つけることができます。

`CSSMathInvert` は CSS の {{CSSXref("calc", "calc()")}} 構文を使用して、`calc(1 / <value>)` としてシリアライズされます。

## 例

### 単位のない数値ではない除数で CSSMathInvert を生成

この例では、除数が単位のない数値ではない場合に {{domxref("CSSNumericValue.div", "div()")}} を使用し、オペランドの 1つとして `CSSMathInvert` を持つ {{domxref("CSSMathProduct")}} を取得する方法を示します。
また、このオペランドの値とシリアライズ結果も出力します。

```js
const product = CSS.px(200).div(CSS.percent(4));

console.log(product.constructor.name); // "CSSMathProduct"
console.log(product.values[1].constructor.name); // "CSSMathInvert"
console.log(product.values[1].value); // CSSUnitValue {value: 4, unit: "percent"}
console.log(product.toString()); // "calc(200px / 4%)"
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- {{domxref("CSSNumericValue.div", "div()")}}
- {{domxref("CSSMathNegate")}}
- {{domxref("CSSMathValue.operator")}}
