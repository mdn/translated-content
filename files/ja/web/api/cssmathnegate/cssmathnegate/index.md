---
title: "CSSMathNegate: CSSMathNegate() コンストラクター"
short-title: CSSMathNegate()
slug: Web/API/CSSMathNegate/CSSMathNegate
l10n:
  sourceCommit: 3e9a4ed4d90d0b1793999940290293df7feebba2
---

{{APIRef("CSS Typed Object Model API")}} {{AvailableInWorkers}}

**`CSSMathNegate()`** コンストラクターは、渡された値を符号反転する新しい {{domxref("CSSMathNegate")}} オブジェクトを生成します。

## 構文

```js-nolint
new CSSMathNegate(arg)
```

### 引数

- `arg`
  - : 符号反転する値を表す数値または {{domxref("CSSNumericValue")}} です。

### 例外

なし。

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
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}
