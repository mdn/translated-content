---
title: "CSSMathNegate: value プロパティ"
short-title: value
slug: Web/API/CSSMathNegate/value
l10n:
  sourceCommit: 3e9a4ed4d90d0b1793999940290293df7feebba2
---

{{APIRef("CSS Typed Object Model API")}} {{AvailableInWorkers}}

**`value`** は {{domxref("CSSMathNegate")}} インターフェイスの読み取り専用プロパティで、符号反転される {{domxref("CSSNumericValue")}} を返します。

これはコンストラクターに渡された値で、すでに `CSSNumericValue` でない場合は {{domxref("CSSNumericValue")}} に変換されています。
コンストラクターに単位のない数値を渡した場合、このプロパティが返す値は、渡された値を単位 `"number"` の {{domxref("CSSUnitValue")}} でラップしたものになります。

## 値

{{domxref("CSSNumericValue")}} またはその派生型です。

## 例

### 基本的な使い方

以下のコードは、`CSSMathNegate` オブジェクトを生成し、`value` を読み取ります。

この場合、`CSS.px(10)` を渡したため、`value` は {{domxref("CSSUnitValue")}} になります。
`CSS.px(10).add(CSS.percent(5))` などの複合式を渡すと、`value` は {{domxref("CSSMathSum")}} を返します。

```js
const negated = new CSSMathNegate(CSS.px(10));

console.log(negated.value); // CSSUnitValue {value: 10, unit: "px"}
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- {{domxref("CSSMathInvert.value")}}
