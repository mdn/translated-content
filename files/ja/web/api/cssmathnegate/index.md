---
title: CSSMathNegate
slug: Web/API/CSSMathNegate
l10n:
  sourceCommit: 3e9a4ed4d90d0b1793999940290293df7feebba2
---

{{APIRef("CSS Typed Object Model API")}} {{AvailableInWorkers}}

**`CSSMathNegate`** は [CSS 型付きオブジェクトモデル API](/ja/docs/Web/API/CSS_Object_Model) のインターフェイスで、{{domxref("CSSNumericValue")}} の符号反転を表します。

{{InheritanceDiagram}}

## コンストラクター

- {{domxref("CSSMathNegate.CSSMathNegate", "CSSMathNegate()")}}
  - : 新しい `CSSMathNegate` オブジェクトを生成します。

## インスタンスプロパティ

_親インターフェイスである {{DOMxRef("CSSMathValue")}} から継承したプロパティがあります。_

- {{domxref("CSSMathNegate.value")}} {{ReadOnlyInline}}
  - : {{domxref("CSSNumericValue")}} オブジェクトを返します。

## 静的メソッド

_親インターフェイスである {{DOMxRef("CSSMathValue")}} から継承したメソッドがあります。_

## インスタンスメソッド

_親インターフェイスである {{DOMxRef("CSSMathValue")}} から継承したメソッドがあります。_

## 解説

`CSSMathNegate` は、数値に単項マイナスを適用することに対応します（`x` が `-x` になります）。

通常、`CSSMathNegate` を直接生成することはありません。
{{domxref("CSSNumericValue.sub", "sub()")}} が引数を加算する前に適用する内部の符号反転処理によって生成されます。{{domxref("CSSMathSum")}}、{{domxref("CSSMathProduct")}}、{{domxref("CSSMathMin")}}、{{domxref("CSSMathMax")}}、{{domxref("CSSMathClamp")}}、{{domxref("CSSMathInvert")}} を符号反転すると、それらは `CSSMathNegate` でラップされます。
単純な {{domxref("CSSUnitValue")}}（長さ、パーセントなど）を符号反転すると、代わりにその `value` の符号が直接反転されるため、単純な値を減算しても通常は `CSSMathNegate` は生成されません。

計算値を読み取る際にも `CSSMathNegate` が現れることがあります。例えば、値を減算する {{cssxref("calc", "calc()")}} 式で設定されたプロパティに対して {{domxref("StylePropertyMapReadOnly.get", "get()")}} を使用すると、オペランドに `CSSMathNegate` が含まれる可能性がある {{domxref("CSSMathSum")}} が返されます。
文字列 `"negate"` が {{domxref("CSSMathValue.operator", "operator")}} プロパティに含まれるかを確認することで識別できます。

`CSSMathNegate` は CSS の {{CSSXref("calc", "calc()")}} 構文を使用して `calc(-<value>)` としてシリアライズされます。

## 例

### 基本的な使い方

以下のコードは、長さから `CSSMathNegate` オブジェクトを生成し、コンストラクター名、`value`、オブジェクトのシリアライズ（{{domxref("CSSStyleValue/toString", "toString()")}}）を出力します。

```js
const negated = new CSSMathNegate(CSS.px(10));

console.log(negated.constructor.name); // "CSSMathNegate"
console.log(negated.value); // CSSUnitValue {value: 10, unit: "px"}
console.log(negated.toString()); // "calc(-10px)"
```

単位のない数値を `arg` に渡すと、単位が `"number"` の {{domxref("CSSUnitValue")}} に変換されることに注意してください。

```js
const negatedNumber = new CSSMathNegate(4);

console.log(negatedNumber.value); // CSSUnitValue {value: 4, unit: "number"}
console.log(negatedNumber.toString()); // "calc(-4)"
```

### 複合値を減算

{{domxref("CSSNumericValue.sub", "sub()")}} は、減算される値自体が単純な {{domxref("CSSUnitValue")}} ではなく、`CSSMathSum` などの複合値である場合、`CSSMathNegate` を生成します。

これは以下のコードで示されます。
包含ブロックのサイズが不明な場合、`px` と `percent` を単一の値に結合できないため、`composite` の値は `CSSMathSum` として表されます。
この値を減算すると、`composite` の値は `CSSMathNegate` でラップされます。

```js
const composite = CSS.px(10).add(CSS.percent(5)); // CSSMathSum: calc(10px + 5%)
const result = CSS.px(100).sub(composite);

console.log(result.constructor.name); // "CSSMathSum"
console.log(result.values[1].constructor.name); // "CSSMathNegate"
console.log(result.values[1].value); // CSSMathSum {values: CSSNumericArray, operator: "sum"}
console.log(result.toString()); // "calc(100px - (10px + 5%))"
```

### `calc()` を構文解析

単一の値に解決できない {{cssxref("calc", "calc()")}} 式を {{domxref("CSSStyleValue/parse_static", "CSSStyleValue.parse()")}} を使用して構文解析すると、`CSSMathNegate` が生成されることがあります。

例えば、以下のコードでは、{{domxref("CSSStyleValue/parse_static", "CSSStyleValue.parse()")}} が、パーセントから長さを減算する `width` プロパティの値を構文解析します（レイアウトまで結合できません）。
結果は {{domxref("CSSMathSum")}} になり、配列の最初の値は `CSSUnitValue`、2 番目の値は `calc()` 関数に渡された第 2 オペランドの符号反転を表す `CSSMathNegate` オブジェクトです。

```js
const width = CSSStyleValue.parse("width", "calc(50% - 10px)");

console.log(width.constructor.name); // "CSSMathSum"
console.log(width.values[0]); // CSSUnitValue {value: 50, unit: 'percent'}
console.log(width.values[1]); // CSSMathNegate {value: CSSUnitValue, operator: 'negate'}
console.log(width.values[1].value); // CSSUnitValue {value: 10, unit: "px"}

console.log(width.toString()); // "calc(50% - 10px)"
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- {{domxref("CSSNumericValue.sub", "sub()")}}
- {{domxref("CSSStyleValue/parse_static", "CSSStyleValue.parse()")}}
- {{domxref("CSSMathInvert")}}
- {{domxref("CSSMathValue.operator")}}
